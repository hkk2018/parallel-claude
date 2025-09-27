---
allowed-tools: Bash, Read, Write, LS, Task
---

# 智能並行執行 (Intelligent Parallel Execution)

此命令基於任務切割分析，動態啟動專業代理並行執行功能開發任務。

## 用法 (Usage)
```
/feature:execute <feature_name>
```

## 飛行前檢查 (Pre-flight Check)

### 1. 任務分析驗證
```bash
# 檢查任務切割分析是否完成
if ! test -f .claude/features/$ARGUMENTS/task-breakdown.md; then
  echo "❌ 任務切割分析不存在。請先運行: /feature:analyze $ARGUMENTS"
  exit 1
fi

echo "✅ 任務切割分析已就緒"

# 解析任務數量和並行組
task_count=$(grep -c "#### Task" .claude/features/$ARGUMENTS/task-breakdown.md)
group_count=$(grep -c "### Group" .claude/features/$ARGUMENTS/task-breakdown.md)

echo "📊 執行計劃:"
echo "  總任務數: $task_count"
echo "  並行執行組: $group_count"
```

### 2. 執行環境準備
```bash
# 創建執行追蹤目錄
mkdir -p .claude/features/$ARGUMENTS/execution
mkdir -p .claude/features/$ARGUMENTS/progress

# 初始化執行狀態檔案
cat > .claude/features/$ARGUMENTS/execution/status.md << EOF
---
feature: $ARGUMENTS
started: $(date -u +"%Y-%m-%dT%H:%M:%SZ")
status: initializing
active_agents: 0
completed_tasks: 0
total_tasks: $task_count
---

# 執行狀態追蹤

## 當前狀態
- 狀態: 初始化中
- 活躍代理: 0
- 已完成任務: 0/$task_count

## 執行日誌
- $(date -u +"%Y-%m-%dT%H:%M:%SZ"): 開始執行準備
EOF

echo "✅ 執行環境已準備完成"
```

## 指示 (Instructions)

### 1. 解析任務分解結果

```bash
# 讀取並解析任務分解文檔
echo "🔍 解析任務分解結果..."

# 提取 Group 1 (立即可執行的任務)
group1_tasks=$(awk '/### Group 1:/,/### Group 2:/' .claude/features/$ARGUMENTS/task-breakdown.md | grep "#### Task" | wc -l)

echo "⚡ 發現 $group1_tasks 個立即可執行的任務"
```

### 2. 啟動第一批並行代理

對於 Group 1 中的每個任務，動態生成並啟動專業代理：

```yaml
# 對於每個 Group 1 任務執行以下模式

Task:
  description: "任務 {task_id}: {task_name}"
  subagent_type: "general-purpose"
  prompt: |
    你是 {agent_type} 專家，負責執行功能 {feature_name} 的特定任務。

    ## 任務上下文
    請首先閱讀以下設計文檔了解整體架構：
    - 功能設計: .claude/features/{feature_name}/design.md
    - 技術決策: .claude/features/{feature_name}/tech-decisions.md
    - 任務分解: .claude/features/{feature_name}/task-breakdown.md

    ## 您的具體任務
    **任務 ID**: {task_id}
    **任務描述**: {task_description}
    **複雜度**: {task_complexity}
    **預估工時**: {estimated_hours} 小時

    ## 工作範圍
    **允許修改的檔案模式**:
    {file_patterns}

    **禁止修改的檔案**:
    - 其他任務負責的檔案
    - 共享配置檔案 (需要協調)

    ## 技術要求
    基於技術決策文檔，您需要遵循：
    - 程式碼風格: {coding_standards}
    - 命名約定: {naming_conventions}
    - 架構模式: {architectural_patterns}
    - 測試要求: {testing_requirements}

    ## 執行要求

    ### 1. 開始前準備
    - 閱讀所有上下文文檔
    - 了解您的檔案權限範圍
    - 檢查是否有依賴項未完成 (應該沒有，因為這是 Group 1)

    ### 2. 開發過程
    - 嚴格在指定檔案模式內工作
    - 遵循設計文檔中的架構決策
    - 實作時考慮錯誤處理和邊界條件
    - 添加適當的文檔註釋

    ### 3. 提交規範
    - 使用原子性提交，每次只提交一個邏輯變更
    - 提交訊息格式: "{task_id}: {具體變更描述}"
    - 例如: "Task-1.1: 創建用戶認證資料表結構"

    ### 4. 進度追蹤
    定期更新您的進度檔案: `.claude/features/{feature_name}/progress/{task_id}.md`

    格式如下:
    ```markdown
    ---
    task_id: {task_id}
    agent_type: {agent_type}
    started: {start_time}
    status: in_progress
    progress_percentage: {0-100}
    ---

    # 任務進度: {task_description}

    ## 已完成
    - [x] {completed_item_1}
    - [x] {completed_item_2}

    ## 進行中
    - [ ] {current_item}

    ## 待完成
    - [ ] {pending_item_1}
    - [ ] {pending_item_2}

    ## 遇到的問題
    - {issue_description} (如有)

    ## 協調需求
    - {coordination_needs} (如有)

    ## 預計完成時間
    {estimated_completion}
    ```

    ### 5. 完成標準
    任務完成時，請確保：
    - 所有程式碼都已測試並正常運行
    - 符合設計文檔的要求
    - 遵循了技術決策的約定
    - 更新進度檔案狀態為 "completed"
    - 提交所有變更

    ### 6. 協調指導
    如果遇到以下情況，請在進度檔案中記錄：
    - 需要修改共享檔案
    - 發現設計文檔中的問題
    - 需要其他任務先完成某些工作
    - 遇到技術難題需要討論

    ## 專業指導

    根據您的代理類型，特別注意：

    ### 如果您是 backend-specialist:
    - 專注於服務邏輯的健壯性和性能
    - 確保資料庫操作的效率和安全性
    - 實作適當的錯誤處理和日誌記錄
    - 考慮併發安全和事務管理

    ### 如果您是 devops-specialist:
    - 專注於部署配置的可靠性和可維護性
    - 確保 Kubernetes 配置的最佳實踐
    - 考慮監控、日誌和健康檢查
    - 優化資源使用和擴展性

    ### 如果您是 test-specialist:
    - 專注於測試的全面性和質量
    - 確保邊界條件和錯誤情況的覆蓋
    - 實作有意義的斷言和驗證
    - 考慮測試的可維護性和執行效率

    開始執行您的任務，並定期更新進度。記住，您是團隊的一員，您的工作將與其他代理的工作整合在一起！
```

### 3. 監控和動態調度

```bash
# 建立監控循環
monitor_and_schedule() {
    echo "🔄 開始監控執行狀態..."

    while true; do
        # 檢查已完成的任務
        completed_count=0
        for progress_file in .claude/features/$ARGUMENTS/progress/*.md; do
            if [ -f "$progress_file" ] && grep -q "status: completed" "$progress_file"; then
                ((completed_count++))
            fi
        done

        # 更新執行狀態
        sed -i "s/completed_tasks: .*/completed_tasks: $completed_count/" .claude/features/$ARGUMENTS/execution/status.md

        # 檢查是否可以啟動下一組任務
        if [ "$completed_count" -gt 0 ]; then
            check_and_start_next_group
        fi

        # 每30秒檢查一次
        sleep 30
    done
}

check_and_start_next_group() {
    # 分析依賴關係，啟動就緒的任務
    echo "🔍 檢查依賴關係，尋找可啟動的新任務..."

    # 這裡會基於任務分解文檔中的依賴關係
    # 動態判斷哪些任務現在可以開始了
}
```

### 4. 進度報告生成

```bash
# 生成實時進度報告
generate_progress_report() {
    cat > .claude/features/$ARGUMENTS/execution/current-status.md << EOF
# $ARGUMENTS 功能開發進度報告

## 總體狀態
- 開始時間: $(grep "started:" .claude/features/$ARGUMENTS/execution/status.md | cut -d: -f2-)
- 總任務數: $task_count
- 已完成: $completed_count
- 進行中: $active_count
- 等待中: $pending_count

## 活躍代理
$(list_active_agents)

## 已完成任務
$(list_completed_tasks)

## 等待啟動任務
$(list_pending_tasks)

## 預計完成時間
$(calculate_eta)
EOF
}
```

## 輸出格式 (Output Format)

```
🚀 開始並行執行: $ARGUMENTS

📊 執行計劃:
  總任務數: {task_count}
  立即啟動: {group1_count} 個任務
  後續階段: {remaining_groups} 組

⚡ 啟動的代理:
  Agent-1: {task_1_description} ({agent_type})
  Agent-2: {task_2_description} ({agent_type})
  Agent-3: {task_3_description} ({agent_type})

📁 追蹤檔案:
  執行狀態: .claude/features/$ARGUMENTS/execution/status.md
  進度詳情: .claude/features/$ARGUMENTS/progress/

🔄 監控命令:
  即時狀態: /feature:status $ARGUMENTS
  詳細進度: cat .claude/features/$ARGUMENTS/execution/current-status.md

⏰ 預估時間:
  並行執行: {parallel_hours} 小時
  串行執行: {sequential_hours} 小時
  效率提升: {improvement}%

💡 執行特點:
  - 智能依賴管理
  - 動態代理調度
  - 實時進度追蹤
  - 自動化協調處理
```

## 動態調度邏輯

### 依賴檢查函數
```bash
check_task_dependencies() {
    local task_id=$1
    local deps=$(grep -A5 "#### Task $task_id" .claude/features/$ARGUMENTS/task-breakdown.md | grep "依賴項" | cut -d: -f2)

    for dep in $deps; do
        if ! task_completed "$dep"; then
            return 1  # 依賴項未完成
        fi
    done
    return 0  # 所有依賴項已完成
}

task_completed() {
    local task_id=$1
    local progress_file=".claude/features/$ARGUMENTS/progress/$task_id.md"

    if [ -f "$progress_file" ] && grep -q "status: completed" "$progress_file"; then
        return 0  # 已完成
    fi
    return 1  # 未完成
}
```

### 動態啟動邏輯
```bash
start_ready_tasks() {
    # 掃描所有任務，找出依賴項已滿足但尚未啟動的任務
    for task_group in $(seq 2 $group_count); do
        while read -r task_line; do
            task_id=$(echo "$task_line" | grep -o "Task [0-9.]*" | head -1)

            if check_task_dependencies "$task_id" && ! task_started "$task_id"; then
                echo "🚀 啟動新任務: $task_id"
                start_task "$task_id"
            fi
        done < <(grep "#### Task" .claude/features/$ARGUMENTS/task-breakdown.md)
    done
}
```

## 錯誤處理和恢復

```bash
handle_agent_failure() {
    local failed_task=$1
    echo "❌ 代理失敗: $failed_task"

    # 記錄失敗
    echo "$(date): Agent failed for $failed_task" >> .claude/features/$ARGUMENTS/execution/errors.log

    # 選項：重啟代理或標記為需要人工介入
    echo "🔄 選擇恢復策略:"
    echo "1. 重新啟動代理"
    echo "2. 標記為手動處理"
    echo "3. 跳過此任務"
}
```

## 重要筆記 (Important Notes)

- 執行過程完全基於任務分解結果
- 動態調度確保最優的並行執行
- 所有代理行為都有完整的進度追蹤
- 支援執行過程中的人工介入和調整
- 失敗恢復機制確保系統健壯性