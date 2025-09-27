---
allowed-tools: Bash, Read, LS
---

# 合併就緒檢查 (Merge Ready Check)

此命令識別已完成且可安全合併回主分支的 worktree，並提供合併建議和優先級排序。

## 用法 (Usage)
```
/worktree:merge-ready
```

## 指示 (Instructions)

### 1. 掃描所有 Worktree

```bash
# 獲取所有 worktree 清單
echo "🔍 掃描合併就緒的 worktree..."

worktrees=$(git worktree list --porcelain | grep -E "^worktree|^branch" | paste - -)

if [ -z "$worktrees" ]; then
    echo "📭 沒有發現 worktree"
    exit 0
fi

# 計算總數
total_count=$(echo "$worktrees" | wc -l)
echo "📊 發現 $total_count 個 worktree 進行分析"
```

### 2. 分析每個 Worktree 的合併就緒狀態

```bash
# 分析變數初始化
ready_for_merge=()
needs_attention=()
conflicts_detected=()
testing_required=()

echo "$worktrees" | while read -r line; do
    worktree_path=$(echo "$line" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)
    branch_name=$(echo "$line" | grep -o 'branch [^[:space:]]*' | cut -d' ' -f2)

    if [ -d "$worktree_path" ]; then
        feature_name=$(basename "$worktree_path" | sed 's/^feature-//')

        echo "正在分析: $feature_name ($worktree_path)"

        # 檢查功能完成狀態
        cd "$worktree_path" || continue

        # 1. 檢查功能狀態
        feature_status="unknown"
        if [ -f ".claude/features/$feature_name/execution/status.md" ]; then
            feature_status=$(grep "status:" ".claude/features/$feature_name/execution/status.md" | cut -d: -f2 | tr -d ' ')
        fi

        # 2. 檢查 Git 狀態
        git_status=$(git status --porcelain)
        has_uncommitted=$([ -n "$git_status" ] && echo "yes" || echo "no")

        # 3. 檢查測試狀態
        test_passing="unknown"
        if [ -f ".claude/features/$feature_name/testing/results.md" ]; then
            test_passing=$(grep "overall_status:" ".claude/features/$feature_name/testing/results.md" | cut -d: -f2 | tr -d ' ')
        fi

        # 4. 檢查與主分支的衝突
        git fetch origin main >/dev/null 2>&1
        merge_conflicts=$(git merge-tree $(git merge-base HEAD origin/main) HEAD origin/main | grep -c "<<<<<<< " || echo "0")

        # 5. 檢查代理狀態
        active_agents=0
        if [ -d ".claude/features/$feature_name/progress" ]; then
            for progress_file in ".claude/features/$feature_name/progress"/*.md; do
                if [ -f "$progress_file" ] && grep -q "status: in_progress" "$progress_file"; then
                    ((active_agents++))
                fi
            done
        fi

        # 6. 計算合併分數
        merge_score=0
        blocking_issues=()

        # 功能完成檢查
        if [ "$feature_status" = "completed" ]; then
            merge_score=$((merge_score + 30))
        else
            blocking_issues+=("功能狀態: $feature_status")
        fi

        # Git 狀態檢查
        if [ "$has_uncommitted" = "no" ]; then
            merge_score=$((merge_score + 20))
        else
            blocking_issues+=("有未提交的變更")
        fi

        # 測試檢查
        if [ "$test_passing" = "passed" ]; then
            merge_score=$((merge_score + 25))
        elif [ "$test_passing" = "unknown" ]; then
            blocking_issues+=("測試狀態未知")
        else
            blocking_issues+=("測試失敗: $test_passing")
        fi

        # 衝突檢查
        if [ "$merge_conflicts" -eq 0 ]; then
            merge_score=$((merge_score + 15))
        else
            blocking_issues+=("$merge_conflicts 個合併衝突")
        fi

        # 代理狀態檢查
        if [ "$active_agents" -eq 0 ]; then
            merge_score=$((merge_score + 10))
        else
            blocking_issues+=("$active_agents 個活躍代理")
        fi

        # 分類 worktree
        if [ $merge_score -ge 90 ]; then
            ready_for_merge+=("$feature_name:$merge_score:$worktree_path:$branch_name")
        elif [ $merge_score -ge 70 ]; then
            needs_attention+=("$feature_name:$merge_score:$worktree_path:$(IFS=,; echo "${blocking_issues[*]}")")
        elif [ "$merge_conflicts" -gt 0 ]; then
            conflicts_detected+=("$feature_name:$merge_conflicts:$worktree_path")
        else
            testing_required+=("$feature_name:$merge_score:$worktree_path:$(IFS=,; echo "${blocking_issues[*]}")")
        fi

        cd - >/dev/null
    fi
done
```

### 3. 生成合併建議報告

```bash
# 創建詳細的合併報告
generate_merge_report() {
    cat << EOF
╭─────────────────────────────────────────────────────────╮
│                   🎯 合併就緒分析報告                   │
├─────────────────────────────────────────────────────────┤
│ 分析時間: $(date)                                      │
│ 掃描的 Worktree: $total_count                          │
├─────────────────────────────────────────────────────────┤
EOF

    # 就緒合併清單
    if [ ${#ready_for_merge[@]} -gt 0 ]; then
        echo "│ ✅ 就緒合併 (${#ready_for_merge[@]})                                     │"
        echo "├─────────────────────────────────────────────────────────┤"

        # 按分數排序
        printf '%s\n' "${ready_for_merge[@]}" | sort -t: -k2 -nr | while IFS=: read -r name score path branch; do
            printf "│ 🟢 %-20s [%3d/100] %s │\n" "$name" "$score" "$branch"
        done
        echo "├─────────────────────────────────────────────────────────┤"
    fi

    # 需要注意清單
    if [ ${#needs_attention[@]} -gt 0 ]; then
        echo "│ ⚠️ 需要注意 (${#needs_attention[@]})                                     │"
        echo "├─────────────────────────────────────────────────────────┤"

        printf '%s\n' "${needs_attention[@]}" | while IFS=: read -r name score path issues; do
            printf "│ 🟡 %-20s [%3d/100]                 │\n" "$name" "$score"
            echo "│     問題: $issues"
        done
        echo "├─────────────────────────────────────────────────────────┤"
    fi

    # 衝突檢測清單
    if [ ${#conflicts_detected[@]} -gt 0 ]; then
        echo "│ ⚡ 衝突檢測 (${#conflicts_detected[@]})                                   │"
        echo "├─────────────────────────────────────────────────────────┤"

        printf '%s\n' "${conflicts_detected[@]}" | while IFS=: read -r name conflicts path; do
            printf "│ 🔴 %-20s (%d 個衝突)                │\n" "$name" "$conflicts"
        done
        echo "├─────────────────────────────────────────────────────────┤"
    fi

    # 需要測試清單
    if [ ${#testing_required[@]} -gt 0 ]; then
        echo "│ 🧪 需要測試 (${#testing_required[@]})                                    │"
        echo "├─────────────────────────────────────────────────────────┤"

        printf '%s\n' "${testing_required[@]}" | while IFS=: read -r name score path issues; do
            printf "│ 🟠 %-20s [%3d/100]                 │\n" "$name" "$score"
        done
        echo "├─────────────────────────────────────────────────────────┤"
    fi

    echo "╰─────────────────────────────────────────────────────────╯"
}

generate_merge_report
```

### 4. 智能合併建議

```bash
# 生成智能建議
generate_merge_recommendations() {
    echo ""
    echo "💡 智能合併建議:"

    # 檢查是否有就緒的功能
    if [ ${#ready_for_merge[@]} -gt 0 ]; then
        echo "  🎉 ${#ready_for_merge[@]} 個功能已就緒合併!"
        echo ""
        echo "  建議合併順序 (按分數排序):"

        printf '%s\n' "${ready_for_merge[@]}" | sort -t: -k2 -nr | head -3 | while IFS=: read -r name score path branch; do
            echo "    1. $name (分數: $score) - 運行: /worktree:merge $name"
        done

        echo ""
        echo "  批量合併指令:"
        echo "    /worktree:merge-batch $(printf '%s\n' "${ready_for_merge[@]}" | cut -d: -f1 | tr '\n' ' ')"
    fi

    # 檢查衝突處理建議
    if [ ${#conflicts_detected[@]} -gt 0 ]; then
        echo ""
        echo "  ⚡ 衝突解決建議:"

        printf '%s\n' "${conflicts_detected[@]}" | while IFS=: read -r name conflicts path; do
            echo "    🔴 $name: 運行 /worktree:resolve-conflicts $name"
        done
    fi

    # 檢查測試建議
    if [ ${#testing_required[@]} -gt 0 ]; then
        echo ""
        echo "  🧪 測試執行建議:"

        printf '%s\n' "${testing_required[@]}" | head -3 | while IFS=: read -r name score path issues; do
            echo "    🟠 $name: 運行 /feature:test $name"
        done
    fi

    # 資源優化建議
    total_active=$(echo "$worktrees" | wc -l)
    ready_count=${#ready_for_merge[@]}

    if [ $ready_count -gt 0 ] && [ $total_active -gt 8 ]; then
        echo ""
        echo "  🚀 資源優化建議:"
        echo "    系統負載較高 ($total_active 個 worktree)"
        echo "    建議先合併 $ready_count 個就緒功能以釋放資源"
        echo "    運行: /worktree:cleanup-merged"
    fi
}

generate_merge_recommendations
```

### 5. 合併風險評估

```bash
# 評估合併風險
assess_merge_risks() {
    echo ""
    echo "⚠️ 合併風險評估:"

    # 檢查同時合併的風險
    if [ ${#ready_for_merge[@]} -gt 3 ]; then
        echo "  📊 批量合併風險: 中等"
        echo "     原因: 同時合併 ${#ready_for_merge[@]} 個功能可能增加整合複雜度"
        echo "     建議: 分批合併，每批最多 3 個功能"
    fi

    # 檢查相依性風險
    echo ""
    echo "  🔗 相依性檢查:"

    for ready_item in "${ready_for_merge[@]}"; do
        name=$(echo "$ready_item" | cut -d: -f1)
        path=$(echo "$ready_item" | cut -d: -f3)

        # 檢查是否有其他功能依賴此功能
        dependent_features=()

        echo "$worktrees" | while read -r line; do
            other_path=$(echo "$line" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)
            other_name=$(basename "$other_path" | sed 's/^feature-//')

            if [ "$other_name" != "$name" ] && [ -d "$other_path" ]; then
                if [ -f "$other_path/.claude/features/$other_name/dependencies.md" ]; then
                    if grep -q "$name" "$other_path/.claude/features/$other_name/dependencies.md"; then
                        dependent_features+=("$other_name")
                    fi
                fi
            fi
        done

        if [ ${#dependent_features[@]} -gt 0 ]; then
            echo "    ⚡ $name 被以下功能依賴: ${dependent_features[*]}"
            echo "       建議: 優先合併以解除阻塞"
        fi
    done
}

assess_merge_risks
```

### 6. 生成合併計畫

```bash
# 創建自動化合併計畫
create_merge_plan() {
    if [ ${#ready_for_merge[@]} -eq 0 ]; then
        echo ""
        echo "📋 目前沒有可合併的功能"
        return
    fi

    echo ""
    echo "📋 建議合併計畫:"
    echo ""

    # 第一批: 高分且無依賴的功能
    echo "  第一批 (立即合併):"
    printf '%s\n' "${ready_for_merge[@]}" | sort -t: -k2 -nr | head -2 | while IFS=: read -r name score path branch; do
        echo "    ✅ $name (分數: $score)"
        echo "       指令: cd $path && git checkout main && git merge $branch"
    done

    # 第二批: 其餘功能
    if [ ${#ready_for_merge[@]} -gt 2 ]; then
        echo ""
        echo "  第二批 (次輪合併):"
        printf '%s\n' "${ready_for_merge[@]}" | sort -t: -k2 -nr | tail -n +3 | while IFS=: read -r name score path branch; do
            echo "    ⏳ $name (分數: $score)"
        done
    fi

    echo ""
    echo "  自動化執行指令:"
    echo "    /worktree:execute-merge-plan"
}

create_merge_plan
```

## 輸出格式

```bash
# 最終輸出摘要
cat << EOF

🎯 合併就緒摘要
├─ 就緒合併: ${#ready_for_merge[@]} 個功能
├─ 需要注意: ${#needs_attention[@]} 個功能
├─ 衝突檢測: ${#conflicts_detected[@]} 個功能
└─ 需要測試: ${#testing_required[@]} 個功能

下一步操作:
  📈 查看詳細狀態: /worktree:status-all
  🔀 執行合併: /worktree:merge <feature_name>
  🧹 清理已合併: /worktree:cleanup-merged
  ⚡ 解決衝突: /worktree:resolve-conflicts <feature_name>

EOF
```

## 錯誤處理

```bash
# 處理常見錯誤
handle_merge_check_errors() {
    # 檢查 Git 倉庫
    if ! git rev-parse --git-dir > /dev/null 2>&1; then
        echo "❌ 這不是 Git 倉庫"
        exit 1
    fi

    # 檢查網路連線 (用於 fetch)
    if ! git ls-remote origin >/dev/null 2>&1; then
        echo "⚠️ 無法連接到 origin - 某些檢查可能不準確"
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

handle_merge_check_errors
```

## 重要筆記

- 此命令提供合併就緒功能的全面分析
- 使用評分系統量化合併就緒狀態
- 自動檢測合併衝突和相依性問題
- 提供風險評估和智能建議
- 支援批量合併計畫生成