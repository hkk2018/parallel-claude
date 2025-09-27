---
allowed-tools: Bash, Read, LS
---

# 清理已合併 Worktree (Cleanup Merged Worktrees)

此命令自動識別並清理已成功合併到主分支的 worktree，釋放系統資源並維護清潔的開發環境。

## 用法 (Usage)
```
/worktree:cleanup-merged [--dry-run] [--force] [--keep-recent]
```

## 指示 (Instructions)

### 1. 識別已合併的 Worktree

```bash
# 掃描所有 worktree 的合併狀態
echo "🔍 掃描已合併的 worktree..."

# 更新主分支參考
git fetch origin main >/dev/null 2>&1

worktrees=$(git worktree list --porcelain | grep -E "^worktree|^branch" | paste - -)

if [ -z "$worktrees" ]; then
    echo "📭 沒有發現 worktree"
    exit 0
fi

total_count=$(echo "$worktrees" | wc -l)
echo "📊 發現 $total_count 個 worktree 進行分析"

# 初始化分類陣列
merged_worktrees=()
safe_to_delete=()
has_uncommitted=()
recently_active=()
should_preserve=()
```

### 2. 分析每個 Worktree 的合併狀態

```bash
# 檢查每個 worktree 的合併狀態
analyze_merge_status() {
    echo "$worktrees" | while read -r line; do
        worktree_path=$(echo "$line" | grep -o 'worktree [^[:space:]]*' | cut -d' ' -f2)
        branch_name=$(echo "$line" | grep -o 'branch [^[:space:]]*' | cut -d' ' -f2)

        if [ -d "$worktree_path" ]; then
            feature_name=$(basename "$worktree_path" | sed 's/^feature-//')

            echo "正在分析: $feature_name ($branch_name)"

            cd "$worktree_path" || continue

            # 1. 檢查分支是否已合併到主分支
            is_merged="no"
            if git merge-base --is-ancestor HEAD origin/main 2>/dev/null; then
                is_merged="yes"
                echo "  ✅ 分支已合併到 main"
            else
                echo "  ❌ 分支未合併到 main"
                cd - >/dev/null
                continue
            fi

            # 2. 檢查是否有未提交的變更
            uncommitted_changes=$(git status --porcelain)
            has_changes="no"
            if [ -n "$uncommitted_changes" ]; then
                has_changes="yes"
                echo "  ⚠️ 發現未提交的變更"
                has_uncommitted+=("$feature_name:$worktree_path:$branch_name")
                cd - >/dev/null
                continue
            else
                echo "  ✅ 工作目錄乾淨"
            fi

            # 3. 檢查最後活動時間
            last_commit_time=$(git log -1 --format="%ct" 2>/dev/null || echo "0")
            current_time=$(date +%s)
            hours_since_last_commit=$(( (current_time - last_commit_time) / 3600 ))

            if [ "$1" = "--keep-recent" ] && [ $hours_since_last_commit -lt 24 ]; then
                echo "  🕒 最近活動 ($hours_since_last_commit 小時前) - 保留"
                recently_active+=("$feature_name:$worktree_path:$branch_name:$hours_since_last_commit")
                cd - >/dev/null
                continue
            fi

            # 4. 檢查功能狀態
            feature_status="unknown"
            if [ -f ".claude/features/$feature_name/execution/status.md" ]; then
                feature_status=$(grep "status:" ".claude/features/$feature_name/execution/status.md" | cut -d: -f2 | tr -d ' ')
            fi

            # 5. 檢查是否有活躍的代理
            active_agents=0
            if [ -d ".claude/features/$feature_name/progress" ]; then
                for progress_file in ".claude/features/$feature_name/progress"/*.md; do
                    if [ -f "$progress_file" ] && grep -q "status: in_progress" "$progress_file"; then
                        active_agents=$((active_agents + 1))
                    fi
                done
            fi

            if [ $active_agents -gt 0 ]; then
                echo "  ⚡ 發現 $active_agents 個活躍代理 - 暫時保留"
                should_preserve+=("$feature_name:$worktree_path:$branch_name:活躍代理")
                cd - >/dev/null
                continue
            fi

            # 6. 檢查是否被其他功能依賴
            dependency_check=$(grep -r "depends.*$feature_name" .claude/features/*/dependencies.md 2>/dev/null || echo "")
            if [ -n "$dependency_check" ]; then
                echo "  🔗 被其他功能依賴 - 保留"
                should_preserve+=("$feature_name:$worktree_path:$branch_name:依賴關係")
                cd - >/dev/null
                continue
            fi

            # 7. 記錄為安全可刪除
            echo "  🗑️ 安全可刪除"
            safe_to_delete+=("$feature_name:$worktree_path:$branch_name:$feature_status:$hours_since_last_commit")
            merged_worktrees+=("$feature_name:$worktree_path:$branch_name")

            cd - >/dev/null
        fi
    done
}

analyze_merge_status "$@"
```

### 3. 備份重要資料

```bash
# 在刪除前備份重要資料
backup_worktree_data() {
    local feature_name="$1"
    local worktree_path="$2"

    echo "  💾 備份 $feature_name 的重要資料..."

    # 創建備份目錄
    backup_dir=".claude/backups/worktrees/$(date +%Y%m%d)"
    mkdir -p "$backup_dir"

    cd "$worktree_path" || return

    # 備份功能文檔
    if [ -d ".claude/features/$feature_name" ]; then
        cp -r ".claude/features/$feature_name" "$backup_dir/$feature_name-$(date +%H%M%S)"
        echo "    ✅ 已備份功能文檔"
    fi

    # 備份最終提交資訊
    git log --oneline -10 > "$backup_dir/$feature_name-commits.log"
    echo "    ✅ 已備份提交歷史"

    # 備份分支資訊
    cat > "$backup_dir/$feature_name-info.txt" << EOF
功能名稱: $feature_name
Worktree 路徑: $worktree_path
分支名稱: $(git branch --show-current)
最後提交: $(git log -1 --format="%h %s (%cr)")
合併時間: $(date)
EOF

    echo "    ✅ 已備份分支資訊"

    cd - >/dev/null
}
```

### 4. 執行清理操作

```bash
# 執行清理操作
execute_cleanup() {
    if [ "$1" = "--dry-run" ]; then
        echo ""
        echo "🔍 乾跑模式 - 顯示將要清理的 worktree:"

        if [ ${#safe_to_delete[@]} -eq 0 ]; then
            echo "  📭 沒有可清理的 worktree"
            return
        fi

        for item in "${safe_to_delete[@]}"; do
            IFS=: read -r name path branch status hours <<< "$item"
            echo "  🗑️ $name ($branch) - 最後活動: ${hours}小時前"
        done

        echo ""
        echo "💾 將要備份:"
        for item in "${safe_to_delete[@]}"; do
            IFS=: read -r name path branch status hours <<< "$item"
            echo "  📦 $name - 功能文檔和提交歷史"
        done

        return
    fi

    if [ ${#safe_to_delete[@]} -eq 0 ]; then
        echo ""
        echo "✅ 沒有需要清理的 worktree"
        return
    fi

    echo ""
    echo "🧹 開始清理 ${#safe_to_delete[@]} 個已合併的 worktree..."

    cleaned_count=0
    failed_count=0

    for item in "${safe_to_delete[@]}"; do
        IFS=: read -r name path branch status hours <<< "$item"

        echo ""
        echo "🗑️ 清理 worktree: $name"

        # 詢問確認 (除非使用 --force)
        if [ "$1" != "--force" ]; then
            echo "  確認清理 $name? (最後活動: ${hours}小時前) [y/N]"
            read -r confirmation
            if [ "$confirmation" != "y" ] && [ "$confirmation" != "Y" ]; then
                echo "  ⏭️ 跳過 $name"
                continue
            fi
        fi

        # 備份重要資料
        backup_worktree_data "$name" "$path"

        # 刪除 worktree
        if git worktree remove "$path" 2>/dev/null; then
            echo "  ✅ 已移除 worktree: $path"

            # 刪除遠端分支 (如果存在)
            if git ls-remote --heads origin "$branch" | grep -q "$branch"; then
                if git push origin --delete "$branch" 2>/dev/null; then
                    echo "  ✅ 已刪除遠端分支: $branch"
                else
                    echo "  ⚠️ 無法刪除遠端分支: $branch"
                fi
            fi

            # 刪除本地分支
            if git branch -D "$branch" 2>/dev/null; then
                echo "  ✅ 已刪除本地分支: $branch"
            else
                echo "  ⚠️ 無法刪除本地分支: $branch"
            fi

            cleaned_count=$((cleaned_count + 1))
        else
            echo "  ❌ 無法移除 worktree: $path"
            failed_count=$((failed_count + 1))
        fi
    done

    echo ""
    echo "🧹 清理完成:"
    echo "  ✅ 成功清理: $cleaned_count 個 worktree"
    if [ $failed_count -gt 0 ]; then
        echo "  ❌ 清理失敗: $failed_count 個 worktree"
    fi
}

execute_cleanup "$@"
```

### 5. 報告無法清理的 Worktree

```bash
# 報告無法清理的 worktree 及原因
report_preserved_worktrees() {
    echo ""
    echo "📋 保留的 Worktree 報告:"

    if [ ${#has_uncommitted[@]} -gt 0 ]; then
        echo ""
        echo "⚠️ 有未提交變更 (${#has_uncommitted[@]}):"
        for item in "${has_uncommitted[@]}"; do
            IFS=: read -r name path branch <<< "$item"
            echo "  🟡 $name - 請先提交或恢復變更"
            echo "     指令: cd $path && git status"
        done
    fi

    if [ ${#recently_active[@]} -gt 0 ]; then
        echo ""
        echo "🕒 最近活動 (${#recently_active[@]}):"
        for item in "${recently_active[@]}"; do
            IFS=: read -r name path branch hours <<< "$item"
            echo "  🟢 $name - ${hours}小時前有活動"
        done
    fi

    if [ ${#should_preserve[@]} -gt 0 ]; then
        echo ""
        echo "🔒 應該保留 (${#should_preserve[@]}):"
        for item in "${should_preserve[@]}"; do
            IFS=: read -r name path branch reason <<< "$item"
            echo "  🔵 $name - $reason"
        done
    fi
}

report_preserved_worktrees
```

### 6. 系統清理建議

```bash
# 提供系統優化建議
provide_cleanup_recommendations() {
    echo ""
    echo "💡 系統優化建議:"

    # 檢查剩餘的 worktree 數量
    remaining_worktrees=$(git worktree list | wc -l)
    remaining_worktrees=$((remaining_worktrees - 1))  # 減去主 worktree

    if [ $remaining_worktrees -gt 10 ]; then
        echo "  📊 系統仍有 $remaining_worktrees 個 worktree"
        echo "     建議: 定期運行清理以維持性能"
    elif [ $remaining_worktrees -le 5 ]; then
        echo "  ✨ 系統 worktree 數量已優化 ($remaining_worktrees 個)"
    fi

    # 檢查磁碟空間釋放
    if [ $cleaned_count -gt 0 ]; then
        echo "  💾 已釋放 $cleaned_count 個 worktree 的磁碟空間"
        echo "     建議: 運行 git gc 進一步優化"
    fi

    # 檢查備份大小
    backup_size=$(du -sh .claude/backups 2>/dev/null | cut -f1 || echo "0")
    if [ "$backup_size" != "0" ]; then
        echo "  📦 備份總大小: $backup_size"
        echo "     建議: 定期清理舊備份 (保留最近30天)"
    fi

    # 自動清理建議
    echo ""
    echo "🔄 自動化建議:"
    echo "  📅 建議每週運行: /worktree:cleanup-merged --keep-recent"
    echo "  🗂️ 定期備份清理: find .claude/backups -mtime +30 -delete"
    echo "  📊 性能監控: /worktree:status-all"
}

provide_cleanup_recommendations
```

### 7. 清理後驗證

```bash
# 驗證清理結果
validate_cleanup_results() {
    echo ""
    echo "✅ 清理驗證報告:"

    # 重新掃描 worktree
    current_worktrees=$(git worktree list | wc -l)
    current_worktrees=$((current_worktrees - 1))  # 減去主 worktree

    echo "  📊 當前 worktree 數量: $current_worktrees"

    # 檢查是否有損壞的 worktree
    echo "  🔍 檢查 worktree 完整性:"
    git worktree list | while read -r line; do
        worktree_path=$(echo "$line" | awk '{print $1}')
        if [ ! -d "$worktree_path" ]; then
            echo "    ⚠️ 發現損壞的 worktree 引用: $worktree_path"
            echo "    💡 運行: git worktree prune"
        fi
    done

    # 檢查孤兒分支
    echo "  🔍 檢查孤兒分支:"
    orphan_branches=$(git for-each-ref --format='%(refname:short)' refs/heads/ | while read -r branch; do
        if [ "$branch" != "main" ] && [ "$branch" != "master" ]; then
            if ! git worktree list | grep -q "$branch"; then
                echo "$branch"
            fi
        fi
    done)

    if [ -n "$orphan_branches" ]; then
        echo "    ⚠️ 發現孤兒分支:"
        echo "$orphan_branches" | while read -r branch; do
            echo "      🌿 $branch"
        done
        echo "    💡 考慮運行: git branch -D <branch_name>"
    else
        echo "    ✅ 沒有發現孤兒分支"
    fi

    # 清理建議
    echo ""
    echo "🧹 進一步清理建議:"
    echo "  🗂️ 清理 Git: git gc --prune=now"
    echo "  📦 清理備份: find .claude/backups -type d -mtime +30 -exec rm -rf {} +"
    echo "  🧾 清理日誌: find .claude -name '*.log' -mtime +7 -delete"
}

if [ "$1" != "--dry-run" ]; then
    validate_cleanup_results
fi
```

## 輸出格式

```bash
cat << EOF

🧹 Worktree 清理完成

📊 清理統計:
├─ 掃描的 worktree: $total_count
├─ 已清理: $cleaned_count
├─ 清理失敗: $failed_count
├─ 有未提交變更: ${#has_uncommitted[@]}
├─ 最近活動保留: ${#recently_active[@]}
└─ 因依賴保留: ${#should_preserve[@]}

💾 備份資訊:
├─ 備份位置: .claude/backups/worktrees/$(date +%Y%m%d)
├─ 備份內容: 功能文檔、提交歷史、分支資訊
└─ 備份大小: $backup_size

🎯 系統狀態:
├─ 剩餘 worktree: $remaining_worktrees 個
├─ 系統負載: $(if [ $remaining_worktrees -le 8 ]; then echo "正常"; else echo "偏高"; fi)
└─ 建議操作: $(if [ $remaining_worktrees -gt 10 ]; then echo "繼續清理"; else echo "定期維護"; fi)

下一步建議:
  🔄 Git 清理: git gc --prune=now
  📊 系統狀態: /worktree:status-all
  📅 定期清理: /worktree:cleanup-merged --keep-recent (每週)

EOF
```

## 錯誤處理

```bash
# 處理清理過程中的錯誤
handle_cleanup_errors() {
    # 檢查 Git 倉庫
    if ! git rev-parse --git-dir > /dev/null 2>&1; then
        echo "❌ 這不是 Git 倉庫"
        exit 1
    fi

    # 檢查主分支連線
    if ! git ls-remote origin main >/dev/null 2>&1; then
        echo "⚠️ 無法連接到 origin/main - 可能影響合併狀態檢查"
    fi

    # 檢查寫入權限
    if ! touch .claude/backups/.test 2>/dev/null; then
        echo "⚠️ 無法創建備份目錄 - 將跳過備份步驟"
    else
        rm -f .claude/backups/.test
    fi

    # 處理強制刪除的風險
    if [ "$1" = "--force" ]; then
        echo "⚠️ 強制模式已啟用 - 將不詢問確認"
        echo "💡 建議先運行 --dry-run 檢查要刪除的內容"
    fi
}

handle_cleanup_errors "$@"
```

## 重要筆記

- 安全的已合併 worktree 自動識別
- 完整的資料備份機制
- 支援乾跑模式和強制清理
- 智能保留邏輯 (活躍代理、依賴關係、最近活動)
- 系統完整性驗證
- 提供進一步優化建議