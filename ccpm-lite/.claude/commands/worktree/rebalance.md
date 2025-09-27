---
allowed-tools: Bash, Read, Write, LS, Task
---

# Worktree 負載重新平衡 (Worktree Rebalance)

此命令分析當前 worktree 的資源使用情況，重新分配代理負載，優化系統性能和並發效率。

## 用法 (Usage)
```
/worktree:rebalance [--dry-run] [--aggressive]
```

## 指示 (Instructions)

### 1. 系統負載分析

```bash
# 收集系統資源資訊
echo "🔍 分析系統負載狀況..."

# 獲取所有 worktree
worktrees=$(git worktree list --porcelain | grep -E "^worktree|^branch" | paste - -)
total_worktrees=$(echo "$worktrees" | wc -l)

if [ $total_worktrees -eq 0 ]; then
    echo "📭 沒有發現活躍的 worktree"
    exit 0
fi

echo "📊 發現 $total_worktrees 個 worktree 進行分析"

# 初始化分析變數
total_agents=0
high_load_worktrees=()
idle_worktrees=()
balanced_worktrees=()
resource_bottlenecks=()

# 設定閾值
MAX_AGENTS_PER_WORKTREE=8
OPTIMAL_AGENTS_PER_WORKTREE=4
MAX_TOTAL_AGENTS=32
IDLE_THRESHOLD_HOURS=2
```

### 2. 每個 Worktree 的負載分析

```bash
# 分析每個 worktree 的負載
analyze_worktree_load() {
    echo "$worktrees" | while read -r line; do
        worktree_path=$(echo "$line" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)
        branch_name=$(echo "$line" | grep -o 'branch [^[:space:]]*' | cut -d' ' -f2)

        if [ -d "$worktree_path" ]; then
            feature_name=$(basename "$worktree_path" | sed 's/^feature-//')

            echo "正在分析 worktree: $feature_name"

            cd "$worktree_path" || continue

            # 計算活躍代理數量
            active_agents=0
            idle_agents=0
            stuck_agents=0
            total_tasks=0
            completed_tasks=0

            if [ -d ".claude/features/$feature_name/progress" ]; then
                for progress_file in ".claude/features/$feature_name/progress"/*.md; do
                    if [ -f "$progress_file" ]; then
                        total_tasks=$((total_tasks + 1))

                        # 檢查代理狀態
                        if grep -q "status: in_progress" "$progress_file"; then
                            # 檢查最後活動時間
                            last_update=$(stat -f "%m" "$progress_file" 2>/dev/null || stat -c "%Y" "$progress_file" 2>/dev/null)
                            current_time=$(date +%s)
                            hours_since_update=$(( (current_time - last_update) / 3600 ))

                            if [ $hours_since_update -gt $IDLE_THRESHOLD_HOURS ]; then
                                stuck_agents=$((stuck_agents + 1))
                            else
                                active_agents=$((active_agents + 1))
                            fi
                        elif grep -q "status: completed" "$progress_file"; then
                            completed_tasks=$((completed_tasks + 1))
                        elif grep -q "status: pending" "$progress_file"; then
                            idle_agents=$((idle_agents + 1))
                        fi
                    fi
                done
            fi

            # 計算負載指標
            load_ratio=0
            if [ $total_tasks -gt 0 ]; then
                load_ratio=$((active_agents * 100 / total_tasks))
            fi

            progress_ratio=0
            if [ $total_tasks -gt 0 ]; then
                progress_ratio=$((completed_tasks * 100 / total_tasks))
            fi

            # 分類 worktree
            if [ $active_agents -gt $MAX_AGENTS_PER_WORKTREE ]; then
                high_load_worktrees+=("$feature_name:$active_agents:$total_tasks:$worktree_path")
                echo "  🔴 高負載: $active_agents 個活躍代理 (超過 $MAX_AGENTS_PER_WORKTREE)"
            elif [ $active_agents -eq 0 ] && [ $idle_agents -gt 0 ]; then
                idle_worktrees+=("$feature_name:$idle_agents:$total_tasks:$worktree_path")
                echo "  🟡 閒置: $idle_agents 個待機代理"
            elif [ $stuck_agents -gt 2 ]; then
                resource_bottlenecks+=("$feature_name:$stuck_agents:$total_tasks:$worktree_path")
                echo "  🟠 瓶頸: $stuck_agents 個停滯代理"
            else
                balanced_worktrees+=("$feature_name:$active_agents:$total_tasks:$worktree_path")
                echo "  🟢 平衡: $active_agents 個活躍代理"
            fi

            total_agents=$((total_agents + active_agents))

            cd - >/dev/null
        fi
    done
}

analyze_worktree_load
```

### 3. 負載重分配策略

```bash
# 生成重分配計畫
generate_rebalance_plan() {
    echo ""
    echo "⚖️ 負載重分配分析:"
    echo "  總代理數: $total_agents / $MAX_TOTAL_AGENTS"
    echo "  高負載 worktree: ${#high_load_worktrees[@]}"
    echo "  閒置 worktree: ${#idle_worktrees[@]}"
    echo "  瓶頸 worktree: ${#resource_bottlenecks[@]}"
    echo ""

    rebalance_actions=()

    # 處理高負載 worktree
    if [ ${#high_load_worktrees[@]} -gt 0 ]; then
        echo "🔴 高負載處理策略:"

        for item in "${high_load_worktrees[@]}"; do
            IFS=: read -r name agents tasks path <<< "$item"

            excess_agents=$((agents - OPTIMAL_AGENTS_PER_WORKTREE))

            echo "  📊 $name: $agents 代理 → 建議減少 $excess_agents 個"

            # 策略 1: 暫停低優先級任務
            echo "    策略 1: 暫停低優先級任務"
            rebalance_actions+=("pause_low_priority:$name:$excess_agents")

            # 策略 2: 任務合併
            if [ $tasks -gt $agents ]; then
                echo "    策略 2: 合併相似任務"
                rebalance_actions+=("merge_tasks:$name:$((tasks - agents))")
            fi

            # 策略 3: 重新排程到閒置 worktree
            if [ ${#idle_worktrees[@]} -gt 0 ]; then
                echo "    策略 3: 轉移部分任務到閒置 worktree"
                rebalance_actions+=("transfer_tasks:$name:${idle_worktrees[0]%:*}:$excess_agents")
            fi
        done
    fi

    # 處理閒置 worktree
    if [ ${#idle_worktrees[@]} -gt 0 ]; then
        echo ""
        echo "🟡 閒置資源活用策略:"

        for item in "${idle_worktrees[@]}"; do
            IFS=: read -r name agents tasks path <<< "$item"

            echo "  📊 $name: $agents 個待機代理"

            # 策略 1: 接收轉移任務
            if [ ${#high_load_worktrees[@]} -gt 0 ]; then
                echo "    策略 1: 接收高負載 worktree 的任務"
                rebalance_actions+=("accept_transfers:$name:$agents")
            fi

            # 策略 2: 提前準備後續任務
            echo "    策略 2: 提前分析後續依賴任務"
            rebalance_actions+=("prepare_dependencies:$name")

            # 策略 3: 進行代碼審查和測試
            echo "    策略 3: 執行代碼審查和測試任務"
            rebalance_actions+=("quality_assurance:$name")
        done
    fi

    # 處理瓶頸 worktree
    if [ ${#resource_bottlenecks[@]} -gt 0 ]; then
        echo ""
        echo "🟠 瓶頸解決策略:"

        for item in "${resource_bottlenecks[@]}"; do
            IFS=: read -r name agents tasks path <<< "$item"

            echo "  📊 $name: $agents 個停滯代理"

            echo "    策略 1: 重啟停滯的代理"
            rebalance_actions+=("restart_stuck:$name:$agents")

            echo "    策略 2: 分析阻塞原因"
            rebalance_actions+=("analyze_bottleneck:$name")

            echo "    策略 3: 重新分配任務類型"
            rebalance_actions+=("reassign_tasks:$name")
        done
    fi
}

generate_rebalance_plan
```

### 4. 執行重分配操作

```bash
# 執行重分配計畫
execute_rebalance() {
    if [ "$1" = "--dry-run" ]; then
        echo ""
        echo "🔍 乾跑模式 - 僅顯示將要執行的操作:"

        for action in "${rebalance_actions[@]}"; do
            echo "  📋 $action"
        done

        return
    fi

    echo ""
    echo "⚡ 開始執行負載重分配..."

    for action in "${rebalance_actions[@]}"; do
        IFS=: read -r action_type target_worktree extra1 extra2 <<< "$action"

        case $action_type in
            "pause_low_priority")
                echo "  ⏸️ 暫停 $target_worktree 中的 $extra1 個低優先級任務"
                pause_low_priority_tasks "$target_worktree" "$extra1"
                ;;

            "merge_tasks")
                echo "  🔗 合併 $target_worktree 中的 $extra1 個相似任務"
                merge_similar_tasks "$target_worktree" "$extra1"
                ;;

            "transfer_tasks")
                echo "  📤 從 $target_worktree 轉移 $extra2 個任務到 $extra1"
                transfer_tasks "$target_worktree" "$extra1" "$extra2"
                ;;

            "accept_transfers")
                echo "  📥 準備 $target_worktree 接收轉移任務"
                prepare_for_transfers "$target_worktree"
                ;;

            "prepare_dependencies")
                echo "  🔮 $target_worktree 開始分析後續依賴"
                prepare_dependency_analysis "$target_worktree"
                ;;

            "quality_assurance")
                echo "  🔍 $target_worktree 開始品質保證任務"
                start_quality_assurance "$target_worktree"
                ;;

            "restart_stuck")
                echo "  🔄 重啟 $target_worktree 中的停滯代理"
                restart_stuck_agents "$target_worktree"
                ;;

            "analyze_bottleneck")
                echo "  🔬 分析 $target_worktree 的瓶頸原因"
                analyze_bottleneck_causes "$target_worktree"
                ;;

            "reassign_tasks")
                echo "  🔀 重新分配 $target_worktree 的任務類型"
                reassign_task_types "$target_worktree"
                ;;
        esac

        sleep 1  # 避免系統過載
    done
}
```

### 5. 重分配操作實現

```bash
# 暫停低優先級任務
pause_low_priority_tasks() {
    local worktree_name="$1"
    local count="$2"

    # 找到對應的 worktree 路徑
    local worktree_path
    worktree_path=$(echo "$worktrees" | grep "$worktree_name" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)

    if [ -d "$worktree_path" ]; then
        cd "$worktree_path" || return

        # 識別低優先級任務並暫停
        if [ -d ".claude/features/$worktree_name/progress" ]; then
            paused_count=0

            for progress_file in ".claude/features/$worktree_name/progress"/*.md; do
                if [ -f "$progress_file" ] && [ $paused_count -lt $count ]; then
                    if grep -q "status: in_progress" "$progress_file" && grep -q "priority: low" "$progress_file"; then
                        sed -i 's/status: in_progress/status: paused/' "$progress_file"
                        echo "    ⏸️ 已暫停: $(basename "$progress_file" .md)"
                        paused_count=$((paused_count + 1))
                    fi
                fi
            done
        fi

        cd - >/dev/null
    fi
}

# 合併相似任務
merge_similar_tasks() {
    local worktree_name="$1"
    local target_merges="$2"

    local worktree_path
    worktree_path=$(echo "$worktrees" | grep "$worktree_name" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)

    if [ -d "$worktree_path" ]; then
        cd "$worktree_path" || return

        # 分析相似任務並合併
        echo "    🔍 分析相似任務模式..."

        # 使用 Task 工具進行智能任務合併
        Task:
          description: "任務合併分析"
          subagent_type: "general-purpose"
          prompt: |
            在 worktree 中工作：$worktree_path

            分析 .claude/features/$worktree_name/progress/ 中的任務，識別可以合併的相似任務。

            合併標準：
            - 相同的檔案模式或目錄
            - 相似的工作類型 (例如都是 API 端點)
            - 可以並行執行的小任務

            為每個合併組創建新的合併任務檔案，並更新原始任務狀態為 "merged_into: {new_task_id}"

            目標: 減少 $target_merges 個重複或相似的任務

        cd - >/dev/null
    fi
}

# 轉移任務
transfer_tasks() {
    local source_worktree="$1"
    local target_worktree="$2"
    local task_count="$3"

    echo "    📤 從 $source_worktree 轉移 $task_count 個任務到 $target_worktree"

    # 識別可轉移的任務（獨立性強、依賴少的任務）
    local source_path target_path
    source_path=$(echo "$worktrees" | grep "$source_worktree" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)
    target_path=$(echo "$worktrees" | grep "$target_worktree" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)

    if [ -d "$source_path" ] && [ -d "$target_path" ]; then
        # 實現任務轉移邏輯
        echo "    🔍 分析可轉移的獨立任務..."

        # 在這裡實現任務轉移的具體邏輯
        # 包括依賴檢查、任務複製、狀態更新等
    fi
}

# 重啟停滯代理
restart_stuck_agents() {
    local worktree_name="$1"

    local worktree_path
    worktree_path=$(echo "$worktrees" | grep "$worktree_name" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)

    if [ -d "$worktree_path" ]; then
        cd "$worktree_path" || return

        echo "    🔄 重啟停滯的代理..."

        if [ -d ".claude/features/$worktree_name/progress" ]; then
            for progress_file in ".claude/features/$worktree_name/progress"/*.md; do
                if [ -f "$progress_file" ]; then
                    # 檢查最後活動時間
                    last_update=$(stat -f "%m" "$progress_file" 2>/dev/null || stat -c "%Y" "$progress_file" 2>/dev/null)
                    current_time=$(date +%s)
                    hours_since_update=$(( (current_time - last_update) / 3600 ))

                    if [ $hours_since_update -gt $IDLE_THRESHOLD_HOURS ] && grep -q "status: in_progress" "$progress_file"; then
                        echo "    🔄 重啟代理: $(basename "$progress_file" .md)"

                        # 重置代理狀態
                        sed -i 's/status: in_progress/status: restarted/' "$progress_file"
                        echo "restarted_at: $(date -u +'%Y-%m-%dT%H:%M:%SZ')" >> "$progress_file"

                        # 使用 Task 工具重新啟動代理
                        Task:
                          description: "重啟停滯代理"
                          subagent_type: "general-purpose"
                          prompt: |
                            繼續執行任務: $(basename "$progress_file" .md)

                            工作目錄: $worktree_path
                            進度檔案: $progress_file

                            檢查之前的進度，從中斷點繼續執行。
                            如果發現阻塞問題，請嘗試替代方法或報告具體問題。
                    fi
                fi
            done
        fi

        cd - >/dev/null
    fi
}

# 其他支援函式的實現...
prepare_for_transfers() { echo "    📥 準備接收轉移任務..."; }
prepare_dependency_analysis() { echo "    🔮 開始依賴分析..."; }
start_quality_assurance() { echo "    🔍 開始品質保證..."; }
analyze_bottleneck_causes() { echo "    🔬 分析瓶頸原因..."; }
reassign_task_types() { echo "    🔀 重新分配任務..."; }
```

### 6. 重分配後驗證

```bash
# 驗證重分配效果
validate_rebalance_results() {
    echo ""
    echo "✅ 重分配完成 - 驗證結果:"

    # 重新收集負載資訊
    new_total_agents=0
    improved_worktrees=0

    echo "$worktrees" | while read -r line; do
        worktree_path=$(echo "$line" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)
        feature_name=$(basename "$worktree_path" | sed 's/^feature-//')

        if [ -d "$worktree_path" ]; then
            cd "$worktree_path" || continue

            # 重新計算代理數量
            new_active_agents=0
            if [ -d ".claude/features/$feature_name/progress" ]; then
                for progress_file in ".claude/features/$feature_name/progress"/*.md; do
                    if [ -f "$progress_file" ] && grep -q "status: in_progress" "$progress_file"; then
                        new_active_agents=$((new_active_agents + 1))
                    fi
                done
            fi

            echo "  📊 $feature_name: $new_active_agents 個活躍代理"

            if [ $new_active_agents -le $MAX_AGENTS_PER_WORKTREE ]; then
                improved_worktrees=$((improved_worktrees + 1))
            fi

            new_total_agents=$((new_total_agents + new_active_agents))

            cd - >/dev/null
        fi
    done

    echo ""
    echo "📈 重分配效果:"
    echo "  總代理數: $total_agents → $new_total_agents"
    echo "  改善的 worktree: $improved_worktrees / $total_worktrees"

    if [ $new_total_agents -lt $total_agents ]; then
        echo "  🎉 成功減少了 $((total_agents - new_total_agents)) 個並發代理"
    fi

    if [ $new_total_agents -le $MAX_TOTAL_AGENTS ]; then
        echo "  ✅ 系統負載已在合理範圍內"
    else
        echo "  ⚠️ 系統負載仍然偏高，可能需要進一步優化"
    fi
}

if [ "$1" != "--dry-run" ]; then
    execute_rebalance "$@"
    validate_rebalance_results
else
    execute_rebalance "$@"
fi
```

## 輸出格式

```bash
cat << EOF

⚖️ Worktree 負載重分配完成

📊 重分配統計:
├─ 處理的高負載 worktree: ${#high_load_worktrees[@]}
├─ 活用的閒置 worktree: ${#idle_worktrees[@]}
├─ 解決的瓶頸 worktree: ${#resource_bottlenecks[@]}
└─ 執行的重分配操作: ${#rebalance_actions[@]}

🎯 負載優化結果:
├─ 總代理數優化: $total_agents → $new_total_agents
├─ 平衡的 worktree 比例: $((improved_worktrees * 100 / total_worktrees))%
└─ 系統效率提升: $(if [ $new_total_agents -lt $total_agents ]; then echo "是"; else echo "需進一步優化"; fi)

下一步建議:
  📈 監控負載: /worktree:status-all
  🔄 定期重分配: /worktree:rebalance (建議每日執行)
  📊 性能報告: /worktree:performance-report

EOF
```

## 重要筆記

- 智能負載分析和自動重分配
- 支援乾跑模式進行安全測試
- 多策略負載平衡方法
- 自動瓶頸檢測和解決
- 保持任務依賴關係的完整性
- 最小化對正在執行任務的干擾