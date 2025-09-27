---
allowed-tools: Bash, Read, LS
---

# 功能開發狀態監控 (Feature Development Status)

此命令提供功能開發過程的實時狀態監控和進度報告。

## 用法 (Usage)
```
/feature:status <feature_name>
```

## 飛行前檢查 (Pre-flight Check)

```bash
# 檢查功能目錄是否存在
if ! test -d .claude/features/$ARGUMENTS; then
  echo "❌ 功能 '$ARGUMENTS' 不存在"
  echo "💡 可用的功能:"
  ls .claude/features/ 2>/dev/null || echo "  (無)"
  exit 1
fi

echo "✅ 功能目錄已找到"
```

## 指示 (Instructions)

### 1. 狀態資訊收集

```bash
# 收集基本資訊
echo "🔍 收集狀態資訊..."

feature_name=$ARGUMENTS
current_time=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

# 檢查各階段完成狀態
design_status="❌ 未開始"
if test -f .claude/features/$ARGUMENTS/design.md; then
  design_status="✅ 已完成"
fi

analyze_status="❌ 未開始"
if test -f .claude/features/$ARGUMENTS/task-breakdown.md; then
  analyze_status="✅ 已完成"
fi

execute_status="❌ 未開始"
if test -f .claude/features/$ARGUMENTS/execution/status.md; then
  execute_status="🔄 執行中"
fi
```

### 2. 任務進度分析

```bash
# 分析任務執行進度
if test -f .claude/features/$ARGUMENTS/task-breakdown.md; then
  total_tasks=$(grep -c "#### Task" .claude/features/$ARGUMENTS/task-breakdown.md)
  echo "📊 總任務數: $total_tasks"
else
  total_tasks=0
fi

# 統計各狀態的任務數量
completed_tasks=0
in_progress_tasks=0
pending_tasks=0
blocked_tasks=0

if test -d .claude/features/$ARGUMENTS/progress; then
  for progress_file in .claude/features/$ARGUMENTS/progress/*.md; do
    if test -f "$progress_file"; then
      if grep -q "status: completed" "$progress_file"; then
        ((completed_tasks++))
      elif grep -q "status: in_progress" "$progress_file"; then
        ((in_progress_tasks++))
      elif grep -q "status: blocked" "$progress_file"; then
        ((blocked_tasks++))
      else
        ((pending_tasks++))
      fi
    fi
  done
fi

# 計算完成百分比
if [ $total_tasks -gt 0 ]; then
  completion_percentage=$((completed_tasks * 100 / total_tasks))
else
  completion_percentage=0
fi
```

### 3. 活躍代理監控

```bash
# 檢查活躍代理
active_agents=()
agent_details=""

if test -d .claude/features/$ARGUMENTS/progress; then
  for progress_file in .claude/features/$ARGUMENTS/progress/*.md; do
    if test -f "$progress_file" && grep -q "status: in_progress" "$progress_file"; then
      task_id=$(basename "$progress_file" .md)
      agent_type=$(grep "agent_type:" "$progress_file" | cut -d: -f2 | tr -d ' ')
      task_desc=$(grep -A1 "# 任務進度:" "$progress_file" | tail -1 | tr -d '#' | tr -d ' ')

      active_agents+=("$task_id")
      agent_details="$agent_details\n  🤖 Agent-$task_id: $task_desc ($agent_type)"
    fi
  done
fi

active_count=${#active_agents[@]}
```

### 4. 時間估算和預測

```bash
# 計算預估完成時間
calculate_eta() {
  if test -f .claude/features/$ARGUMENTS/task-breakdown.md; then
    # 提取總預估工時
    total_hours=$(grep "estimated_total_hours:" .claude/features/$ARGUMENTS/task-breakdown.md | cut -d: -f2 | tr -d ' ')

    # 基於並行化因子計算實際時間
    parallel_factor=$(grep "parallelization_factor:" .claude/features/$ARGUMENTS/task-breakdown.md | cut -d: -f2 | tr -d ' ')

    if [ ! -z "$total_hours" ] && [ ! -z "$parallel_factor" ]; then
      actual_hours=$(echo "$total_hours / $parallel_factor" | bc -l)
      remaining_percentage=$((100 - completion_percentage))
      remaining_hours=$(echo "$actual_hours * $remaining_percentage / 100" | bc -l)

      echo "預估剩餘時間: ${remaining_hours%.*} 小時"
    else
      echo "預估剩餘時間: 計算中..."
    fi
  else
    echo "預估剩餘時間: 資料不足"
  fi
}

eta=$(calculate_eta)
```

### 5. 問題和阻塞檢測

```bash
# 檢測問題和阻塞
issues=()
blocked_details=""

if test -d .claude/features/$ARGUMENTS/progress; then
  for progress_file in .claude/features/$ARGUMENTS/progress/*.md; do
    if test -f "$progress_file"; then
      # 檢查是否有標記的問題
      if grep -q "## 遇到的問題" "$progress_file"; then
        task_id=$(basename "$progress_file" .md)
        issue_desc=$(grep -A3 "## 遇到的問題" "$progress_file" | tail -1)
        if [ ! -z "$issue_desc" ] && [ "$issue_desc" != "- (無)" ]; then
          issues+=("$task_id")
          blocked_details="$blocked_details\n  ⚠️ Task-$task_id: $issue_desc"
        fi
      fi

      # 檢查是否需要協調
      if grep -q "## 協調需求" "$progress_file"; then
        task_id=$(basename "$progress_file" .md)
        coord_need=$(grep -A3 "## 協調需求" "$progress_file" | tail -1)
        if [ ! -z "$coord_need" ] && [ "$coord_need" != "- (無)" ]; then
          blocked_details="$blocked_details\n  🔄 Task-$task_id: 需要協調 - $coord_need"
        fi
      fi
    fi
  done
fi

issue_count=${#issues[@]}
```

## 輸出格式 (Output Format)

```bash
# 生成狀態報告
cat << EOF
🚀 功能開發狀態: $feature_name
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 總體進度
  完成度: $completion_percentage% ($completed_tasks/$total_tasks 任務)
  ████████████████████ $completion_percentage%

📋 開發階段
  設計規劃: $design_status
  任務切割: $analyze_status
  並行執行: $execute_status

🎯 任務狀態
  ✅ 已完成: $completed_tasks
  🔄 進行中: $in_progress_tasks
  ⏸️  等待中: $pending_tasks
  ⚠️  被阻塞: $blocked_tasks

🤖 活躍代理 ($active_count 個)$agent_details

⏰ 時間預估
  $eta

EOF

# 如果有問題，顯示問題詳情
if [ $issue_count -gt 0 ]; then
  cat << EOF
⚠️  檢測到問題 ($issue_count 個)$blocked_details

EOF
fi

# 顯示詳細任務狀態
if [ $total_tasks -gt 0 ]; then
  echo "📝 詳細任務狀態"
  echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

  if test -f .claude/features/$ARGUMENTS/task-breakdown.md; then
    # 逐個顯示任務狀態
    while read -r task_line; do
      if [[ $task_line == *"#### Task"* ]]; then
        task_id=$(echo "$task_line" | grep -o "Task [0-9.]*" | head -1 | tr -d ' ')
        task_name=$(echo "$task_line" | cut -d: -f2- | tr -d ' ')

        # 檢查進度檔案
        progress_file=".claude/features/$ARGUMENTS/progress/${task_id}.md"
        if test -f "$progress_file"; then
          status=$(grep "status:" "$progress_file" | cut -d: -f2 | tr -d ' ')
          progress=$(grep "progress_percentage:" "$progress_file" | cut -d: -f2 | tr -d ' ')

          case $status in
            "completed")   status_icon="✅" ;;
            "in_progress") status_icon="🔄" ;;
            "blocked")     status_icon="⚠️" ;;
            *)             status_icon="⏸️" ;;
          esac

          echo "  $status_icon $task_id: $task_name ($progress%)"
        else
          echo "  ⏸️ $task_id: $task_name (尚未開始)"
        fi
      fi
    done < .claude/features/$ARGUMENTS/task-breakdown.md
  fi
fi

cat << EOF

🔄 監控命令
  實時狀態: /feature:status $feature_name
  詳細日誌: cat .claude/features/$feature_name/execution/status.md
  進度檔案: ls .claude/features/$feature_name/progress/

💡 快速操作
  繼續執行: /feature:execute $feature_name
  查看設計: cat .claude/features/$feature_name/design.md
  任務詳情: cat .claude/features/$feature_name/task-breakdown.md

EOF

# 如果有建議操作
if [ $completion_percentage -eq 100 ]; then
  echo "🎉 功能開發已完成！運行: /feature:integrate $feature_name"
elif [ $active_count -eq 0 ] && [ $completed_tasks -lt $total_tasks ]; then
  echo "💡 建議：運行 /feature:execute $feature_name 繼續開發"
elif [ $issue_count -gt 0 ]; then
  echo "⚠️ 建議：解決阻塞問題後繼續開發"
fi
```

## 高級狀態分析

### 性能指標計算
```bash
# 計算開發效率指標
if test -f .claude/features/$ARGUMENTS/execution/status.md; then
  start_time=$(grep "started:" .claude/features/$ARGUMENTS/execution/status.md | cut -d: -f2- | tr -d ' ')

  # 計算已耗時間
  if [ ! -z "$start_time" ]; then
    elapsed_seconds=$(( $(date +%s) - $(date -d "$start_time" +%s) ))
    elapsed_hours=$(( elapsed_seconds / 3600 ))
    elapsed_minutes=$(( (elapsed_seconds % 3600) / 60 ))

    echo "⏱️ 已耗時間: ${elapsed_hours}小時${elapsed_minutes}分鐘"

    # 計算開發速度
    if [ $completed_tasks -gt 0 ] && [ $elapsed_hours -gt 0 ]; then
      tasks_per_hour=$(echo "scale=2; $completed_tasks / $elapsed_hours" | bc)
      echo "📈 開發速度: ${tasks_per_hour} 任務/小時"
    fi
  fi
fi
```

### 瓶頸分析
```bash
# 分析潛在瓶頸
analyze_bottlenecks() {
  echo "🔍 瓶頸分析"

  # 檢查長時間運行的任務
  for progress_file in .claude/features/$ARGUMENTS/progress/*.md; do
    if test -f "$progress_file" && grep -q "status: in_progress" "$progress_file"; then
      task_id=$(basename "$progress_file" .md)
      start_time=$(grep "started:" "$progress_file" | cut -d: -f2- | tr -d ' ')

      if [ ! -z "$start_time" ]; then
        task_elapsed=$(( $(date +%s) - $(date -d "$start_time" +%s) ))
        task_hours=$(( task_elapsed / 3600 ))

        if [ $task_hours -gt 4 ]; then  # 超過4小時的任務
          echo "  ⏰ Task-$task_id 執行時間較長: ${task_hours}小時"
        fi
      fi
    fi
  done
}

analyze_bottlenecks
```

## 錯誤處理 (Error Handling)

```bash
# 處理各種錯誤情況
if [ $total_tasks -eq 0 ]; then
  echo "ℹ️ 尚未進行任務分解分析"
  echo "💡 運行: /feature:analyze $feature_name"
elif [ ! -d .claude/features/$ARGUMENTS/progress ]; then
  echo "ℹ️ 尚未開始執行"
  echo "💡 運行: /feature:execute $feature_name"
fi
```

## 重要筆記 (Important Notes)

- 狀態資訊即時從檔案系統讀取
- 支援多種視圖：總覽、詳細、性能分析
- 自動檢測問題和瓶頸
- 提供可操作的建議和下一步指導
- 所有時間計算基於 UTC 時間