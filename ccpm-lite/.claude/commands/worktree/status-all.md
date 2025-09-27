---
allowed-tools: Bash, Read, LS
---

# 全域 Worktree 狀態監控 (Global Worktree Status)

此命令提供所有活躍 worktree 的綜合狀態監控和資源使用分析。

## 用法 (Usage)
```
/worktree:status-all
```

## 指示 (Instructions)

### 1. 收集 Worktree 資訊

```bash
# 獲取所有 worktree 清單
echo "🔍 掃描所有 Worktree..."

# 解析 git worktree list 輸出
worktrees=$(git worktree list --porcelain | grep -E "^worktree|^branch" | paste - -)

if [ -z "$worktrees" ]; then
    echo "📭 沒有發現 worktree"
    echo "💡 使用 /feature:execute <name> 創建第一個功能 worktree"
    exit 0
fi

echo "📊 發現 worktree 數量: $(echo "$worktrees" | wc -l)"
```

### 2. 狀態分析和統計

```bash
# 統計變數初始化
total_worktrees=0
active_features=0
completed_features=0
total_agents=0
system_load=0

# 創建狀態報告
cat > /tmp/worktree_status.md << 'EOF'
# 🚀 Multi-Worktree Status Dashboard

## 系統概覽
EOF

# 分析每個 worktree
echo "$worktrees" | while read -r line; do
    worktree_path=$(echo "$line" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)
    branch_name=$(echo "$line" | grep -o 'branch [^[:space:]]*' | cut -d' ' -f2)

    if [ -d "$worktree_path" ]; then
        ((total_worktrees++))

        # 提取功能名稱
        feature_name=$(basename "$worktree_path" | sed 's/^feature-//')

        echo "分析 Worktree: $feature_name ($worktree_path)"

        # 檢查功能狀態
        if [ -f "$worktree_path/.claude/features/$feature_name/execution/status.md" ]; then
            status=$(grep "status:" "$worktree_path/.claude/features/$feature_name/execution/status.md" | cut -d: -f2 | tr -d ' ')

            case $status in
                "completed")
                    ((completed_features++))
                    status_icon="🟢"
                    ;;
                "in_progress")
                    ((active_features++))
                    status_icon="🟡"
                    ;;
                *)
                    status_icon="🔵"
                    ;;
            esac

            # 計算完成度
            if [ -f "$worktree_path/.claude/features/$feature_name/task-breakdown.md" ]; then
                total_tasks=$(grep -c "#### Task" "$worktree_path/.claude/features/$feature_name/task-breakdown.md" 2>/dev/null || echo 0)
                completed_tasks=0

                if [ -d "$worktree_path/.claude/features/$feature_name/progress" ]; then
                    for progress_file in "$worktree_path/.claude/features/$feature_name/progress"/*.md; do
                        if [ -f "$progress_file" ] && grep -q "status: completed" "$progress_file"; then
                            ((completed_tasks++))
                        fi
                    done
                fi

                if [ $total_tasks -gt 0 ]; then
                    completion_percentage=$((completed_tasks * 100 / total_tasks))
                else
                    completion_percentage=0
                fi
            else
                completion_percentage=0
            fi

            # 計算活躍代理數
            active_agent_count=0
            if [ -d "$worktree_path/.claude/features/$feature_name/progress" ]; then
                for progress_file in "$worktree_path/.claude/features/$feature_name/progress"/*.md; do
                    if [ -f "$progress_file" ] && grep -q "status: in_progress" "$progress_file"; then
                        ((active_agent_count++))
                    fi
                done
            fi

            total_agents=$((total_agents + active_agent_count))

            # 生成進度條
            progress_bar=$(generate_progress_bar $completion_percentage)

            echo "$status_icon $feature_name [$progress_bar] $completion_percentage% ($active_agent_count agents)"
        else
            echo "🔵 $feature_name [▒▒▒▒▒▒▒▒▒▒] 0% (未開始)"
        fi
    fi
done
```

### 3. 進度條生成函數

```bash
# 生成視覺進度條
generate_progress_bar() {
    local percentage=$1
    local bar_length=10
    local filled_length=$((percentage * bar_length / 100))
    local empty_length=$((bar_length - filled_length))

    local bar=""
    for ((i=0; i<filled_length; i++)); do
        bar+="█"
    done
    for ((i=0; i<empty_length; i++)); do
        bar+="▒"
    done

    echo "$bar"
}
```

### 4. 系統資源監控

```bash
# 系統資源使用分析
analyze_system_resources() {
    echo "💻 系統資源分析:"

    # CPU 使用率 (簡化版本)
    if command -v top >/dev/null 2>&1; then
        cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1 2>/dev/null || echo "N/A")
    else
        cpu_usage="N/A"
    fi

    # 記憶體使用 (簡化版本)
    if command -v free >/dev/null 2>&1; then
        memory_usage=$(free | grep Mem | awk '{printf("%.0f", $3/$2 * 100.0)}' 2>/dev/null || echo "N/A")
    else
        memory_usage="N/A"
    fi

    # Git worktree 數量限制
    max_worktrees=8
    worktree_usage=$((total_worktrees * 100 / max_worktrees))

    echo "  CPU 使用率: ${cpu_usage}%"
    echo "  記憶體使用: ${memory_usage}%"
    echo "  Worktree 使用: $worktree_usage% ($total_worktrees/$max_worktrees)"
}
```

### 5. 智能建議生成

```bash
# 基於狀態生成智能建議
generate_recommendations() {
    echo "💡 智能建議:"

    # 檢查完成的功能
    if [ $completed_features -gt 0 ]; then
        echo "  🎉 $completed_features 個功能已完成，可考慮合併"
        echo "     運行: /worktree:merge-ready"
    fi

    # 檢查資源使用
    if [ $total_agents -lt 20 ] && [ $total_worktrees -lt 8 ]; then
        echo "  📈 系統資源充足，可啟動更多功能開發"
        echo "     運行: /feature:design <new-feature>"
    fi

    # 檢查停滯的功能
    if [ $active_features -eq 0 ] && [ $total_worktrees -gt 0 ]; then
        echo "  ⚠️ 所有功能都已停止，檢查是否需要重新啟動"
        echo "     運行: /worktree:restart-stalled"
    fi

    # 檢查負載平衡
    if [ $total_agents -gt 25 ]; then
        echo "  ⚡ 代理負載較高，考慮優化資源分配"
        echo "     運行: /worktree:rebalance"
    fi
}
```

## 輸出格式 (Output Format)

```bash
# 主要輸出生成
cat << EOF
╭─────────────────────────────────────────────────────────╮
│                 🚀 Multi-Worktree Dashboard              │
├─────────────────────────────────────────────────────────┤
│ Active Worktrees: $active_features/$total_worktrees          Total Agents: $total_agents/32     │
│ System Load: ${cpu_usage}%               Memory Usage: ${memory_usage}%        │
├─────────────────────────────────────────────────────────┤
EOF

# 列出所有 worktree 狀態
git worktree list --porcelain | grep -E "^worktree|^branch" | paste - - | while read -r line; do
    worktree_path=$(echo "$line" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)
    feature_name=$(basename "$worktree_path" | sed 's/^feature-//')

    if [ -f "$worktree_path/.claude/features/$feature_name/execution/status.md" ]; then
        # 獲取狀態資訊
        completion=$(get_completion_percentage "$worktree_path" "$feature_name")
        agent_count=$(get_active_agent_count "$worktree_path" "$feature_name")
        status_icon=$(get_status_icon "$worktree_path" "$feature_name")
        progress_bar=$(generate_progress_bar $completion)

        printf "│ %s %-20s [%s] %3d%% (%d agents)   │\n" \
            "$status_icon" "$feature_name" "$progress_bar" "$completion" "$agent_count"
    fi
done

cat << EOF
├─────────────────────────────────────────────────────────┤
│ Ready for Merge: $(list_ready_features)                           │
│ Next in Queue: $(get_next_completion_estimate)               │
│ Blocked: $(list_blocked_features)                                           │
╰─────────────────────────────────────────────────────────╯

EOF

# 系統資源和建議
analyze_system_resources
echo
generate_recommendations
```

## 高級功能

### 1. 實時監控模式
```bash
# 實時監控 (每 30 秒更新)
if [ "$1" = "--watch" ]; then
    while true; do
        clear
        echo "🔄 實時監控模式 (按 Ctrl+C 退出)"
        echo "最後更新: $(date)"
        echo

        # 執行主要狀態檢查
        main_status_check

        sleep 30
    done
fi
```

### 2. 輸出格式選項
```bash
# 支援不同輸出格式
case "$1" in
    "--json")
        # JSON 格式輸出 (適合程式化處理)
        generate_json_output
        ;;
    "--csv")
        # CSV 格式輸出 (適合電子表格)
        generate_csv_output
        ;;
    "--summary")
        # 簡化摘要輸出
        generate_summary_output
        ;;
    *)
        # 預設的視覺化輸出
        generate_visual_output
        ;;
esac
```

### 3. 效能歷史追蹤
```bash
# 記錄效能歷史資料
log_performance_metrics() {
    local timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

    cat >> .claude/metrics/performance.log << EOF
$timestamp,$total_worktrees,$active_features,$total_agents,$cpu_usage,$memory_usage
EOF

    echo "📊 效能指標已記錄"
}
```

## 錯誤處理

```bash
# 處理常見錯誤情況
handle_errors() {
    # 檢查 Git 倉庫
    if ! git rev-parse --git-dir > /dev/null 2>&1; then
        echo "❌ 這不是 Git 倉庫"
        exit 1
    fi

    # 檢查權限
    if ! git worktree list > /dev/null 2>&1; then
        echo "❌ 無法存取 Git worktree 資訊"
        exit 1
    fi

    # 檢查損壞的 worktree
    git worktree list | while read -r line; do
        worktree_path=$(echo "$line" | awk '{print $1}')
        if [ ! -d "$worktree_path" ]; then
            echo "⚠️ 發現損壞的 worktree: $worktree_path"
            echo "💡 運行: git worktree prune"
        fi
    done
}
```

## 重要筆記

- 此命令提供所有 worktree 的統一視圖
- 支援實時監控和多種輸出格式
- 自動檢測和報告系統瓶頸
- 提供基於狀態的智能建議
- 兼容 submodule 和複雜專案結構