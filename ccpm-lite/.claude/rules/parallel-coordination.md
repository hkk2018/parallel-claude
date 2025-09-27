# 並行協調規則 (Parallel Coordination Rules)

此規則定義了多個代理在同一功能開發中並行工作時的協調機制和衝突解決策略。

## 核心協調原則 (Core Coordination Principles)

### 1. 明確責任邊界 (Clear Responsibility Boundaries)
```yaml
邊界定義:
  檔案層級:
    - 每個代理只修改指定檔案模式
    - 嚴禁越界修改其他代理負責的檔案
    - 共享檔案需要明確的協調協議

  功能層級:
    - 每個代理負責特定的技術層面
    - 介面定義需要提前約定
    - 資料流向和格式需要統一

  時間層級:
    - 明確定義依賴關係和執行順序
    - 設定明確的里程碑和檢查點
    - 建立協調窗口時間
```

### 2. 通信協議 (Communication Protocol)
```yaml
通信方式:
  檔案系統通信:
    - 進度檔案: .claude/features/{feature}/progress/{task_id}.md
    - 協調檔案: .claude/features/{feature}/coordination/{topic}.md
    - 狀態同步: 通過檔案修改時間和內容

  Git 提交通信:
    - 提交訊息格式: "{task_id}: {具體變更描述}"
    - 提交頻率: 每完成一個邏輯單元就提交
    - 提交範圍: 只提交自己負責的檔案

  協調請求:
    - 需要協調時在進度檔案中標記
    - 使用標準化的協調請求格式
    - 設定協調響應時間要求
```

## 協調機制 (Coordination Mechanisms)

### 1. 檔案存取協調 (File Access Coordination)

#### A. 獨佔存取模式 (Exclusive Access Pattern)
```yaml
適用場景: 無法並行修改的檔案
協調流程:
  1. 代理在進度檔案中聲明需要修改特定檔案
  2. 其他代理檢查並避免衝突
  3. 完成修改後在進度檔案中釋放聲明
  4. 其他代理可以繼續修改

範例:
  Agent-A 需要修改 config/database.yaml:
    - 在 progress/task-A.md 中添加: "文件鎖定: config/database.yaml"
    - Agent-B 看到後等待或協調
    - Agent-A 完成後更新: "文件鎖定: 已釋放 config/database.yaml"
```

#### B. 協作修改模式 (Collaborative Modification Pattern)
```yaml
適用場景: 大型檔案的不同部分修改
協調流程:
  1. 將大檔案邏輯分割為不同區域
  2. 每個代理負責特定區域
  3. 使用註釋標記責任區域
  4. 定期同步和整合變更

範例:
  shared/types.ts 檔案協作:
    - Agent-A: // === User Types (Agent-A) ===
    - Agent-B: // === Product Types (Agent-B) ===
    - Agent-C: // === Order Types (Agent-C) ===
```

### 2. 依賴關係協調 (Dependency Coordination)

#### A. 前置依賴處理 (Prerequisite Dependencies)
```yaml
協調模式:
  依賴聲明:
    - 在任務分解時明確標記依賴關係
    - 被依賴方承諾完成時間
    - 依賴方準備開始工作的條件

  完成通知:
    - 被依賴任務完成時立即通知
    - 在協調檔案中更新狀態
    - 觸發依賴任務的自動檢查

  狀態檢查:
    check_dependency_status() {
      for dep in ${dependencies[@]}; do
        if ! grep -q "status: completed" "progress/${dep}.md"; then
          return 1  # 依賴未完成
        fi
      done
      return 0  # 所有依賴已完成
    }
```

#### B. 介面依賴協調 (Interface Dependencies)
```yaml
協調策略:
  介面優先設計:
    - 在實作前約定 API 介面
    - 定義資料格式和錯誤處理
    - 建立模擬實作供測試使用

  版本控制:
    - 介面變更需要所有相關方確認
    - 使用語意化版本控制
    - 向後兼容性要求

  測試協調:
    - 提供介面測試套件
    - 確保實作符合介面約定
    - 端到端測試驗證整合
```

### 3. 資源衝突解決 (Resource Conflict Resolution)

#### A. 衝突檢測機制 (Conflict Detection)
```bash
detect_file_conflicts() {
    local task_id=$1
    local files_to_modify=$2

    for file in $files_to_modify; do
        # 檢查是否有其他代理正在修改此檔案
        for other_progress in progress/*.md; do
            if [[ "$other_progress" != "progress/${task_id}.md" ]]; then
                if grep -q "正在修改: $file" "$other_progress"; then
                    echo "衝突檢測: $file 正被其他代理修改"
                    return 1
                fi
            fi
        done
    done
    return 0
}
```

#### B. 衝突解決策略 (Conflict Resolution Strategies)

##### 策略一：時間序列化 (Time Serialization)
```yaml
適用: 必須修改同一檔案的情況
流程:
  1. 建立修改佇列
  2. 按優先級或先來先服務排序
  3. 每次只允許一個代理修改
  4. 完成後通知下一個代理

實作:
  create_modification_queue() {
    echo "$(date): ${task_id} 請求修改 ${file}" >> coordination/file_queue.md
  }

  process_queue() {
    while IFS= read -r request; do
      task_id=$(echo "$request" | cut -d: -f2 | cut -d' ' -f2)
      file=$(echo "$request" | cut -d' ' -f4-)

      # 通知代理可以開始修改
      echo "授權修改: $file" >> "progress/${task_id}.md"
    done < coordination/file_queue.md
  }
```

##### 策略二：空間分割 (Space Partitioning)
```yaml
適用: 大型檔案或目錄的不同部分
流程:
  1. 將檔案或目錄邏輯分割
  2. 為每個代理分配獨立區域
  3. 使用命名約定避免衝突
  4. 最後整合所有部分

實作:
  # 資料庫遷移檔案分割
  Agent-A: migrations/001_users_tables.sql
  Agent-B: migrations/002_products_tables.sql
  Agent-C: migrations/003_orders_tables.sql

  # API 路由檔案分割
  Agent-A: routes/users.js
  Agent-B: routes/products.js
  Agent-C: routes/orders.js
```

##### 策略三：版本合併 (Version Merging)
```yaml
適用: 複雜衝突需要人工介入
流程:
  1. 各代理在分支上完成工作
  2. 自動嘗試合併
  3. 衝突標記給人工解決
  4. 合併完成後繼續執行

實作:
  merge_parallel_work() {
    for task_branch in task-*; do
      git merge "$task_branch" || {
        echo "合併衝突: $task_branch"
        echo "需要人工解決衝突"
        return 1
      }
    done
  }
```

## 進度同步機制 (Progress Synchronization)

### 1. 標準化進度報告 (Standardized Progress Reporting)
```yaml
進度檔案格式:
  檔案位置: .claude/features/{feature}/progress/{task_id}.md
  必要欄位:
    - task_id: 任務識別符
    - status: pending|in_progress|blocked|completed
    - progress_percentage: 0-100 完成百分比
    - last_updated: 最後更新時間
    - agent_type: 代理類型
    - estimated_completion: 預計完成時間

  選用欄位:
    - current_activity: 當前正在進行的活動
    - blockers: 遇到的阻礙
    - coordination_needs: 需要協調的事項
    - completed_items: 已完成的具體項目
    - next_items: 下一步計劃
```

### 2. 協調檢查點 (Coordination Checkpoints)
```yaml
檢查點類型:
  每日同步:
    - 所有代理更新進度狀態
    - 檢查依賴關係變化
    - 識別新的協調需求

  里程碑檢查:
    - 關鍵任務完成後的同步
    - 驗證介面約定的履行
    - 評估整體進度和計劃調整

  緊急協調:
    - 遇到阻礙時的即時協調
    - 技術問題的快速決策
    - 計劃變更的影響評估
```

### 3. 自動化協調觸發器 (Automated Coordination Triggers)
```bash
# 監控進度變更並觸發協調
monitor_progress_changes() {
    while true; do
        for progress_file in progress/*.md; do
            if [[ "$progress_file" -nt "coordination/last_check.timestamp" ]]; then
                check_coordination_needs "$progress_file"
            fi
        done

        touch coordination/last_check.timestamp
        sleep 30
    done
}

check_coordination_needs() {
    local progress_file=$1

    # 檢查是否有協調請求
    if grep -q "需要協調" "$progress_file"; then
        trigger_coordination "$progress_file"
    fi

    # 檢查依賴關係
    if grep -q "依賴完成" "$progress_file"; then
        notify_dependent_tasks "$progress_file"
    fi
}
```

## 品質保證協調 (Quality Assurance Coordination)

### 1. 代碼風格協調 (Code Style Coordination)
```yaml
風格統一機制:
  配置共享:
    - .editorconfig 檔案統一縮排和換行
    - linting 規則檔案統一代碼風格
    - formatting 配置統一格式化標準

  自動檢查:
    - 提交前自動運行 linter
    - 格式化檢查在 CI 中執行
    - 風格違規自動標記和通知

  協調約定:
    - 變數命名約定
    - 檔案結構約定
    - 註釋和文檔約定
```

### 2. 測試協調 (Testing Coordination)
```yaml
測試策略協調:
  單元測試:
    - 每個代理負責自己模組的單元測試
    - 測試覆蓋率要求統一標準
    - 測試檔案命名和結構約定

  整合測試:
    - 介面整合測試由雙方共同維護
    - 端到端測試指定專門代理負責
    - 測試環境配置統一管理

  測試資料:
    - 測試資料集中管理避免衝突
    - 資料庫狀態重置協調
    - 模擬服務配置統一
```

### 3. 文檔協調 (Documentation Coordination)
```yaml
文檔分工:
  API 文檔:
    - 介面設計者負責初版
    - 實作者更新實際細節
    - 使用者負責範例和說明

  代碼註釋:
    - 每個代理負責自己代碼的註釋
    - 公共函數需要詳細文檔
    - 複雜邏輯需要解釋說明

  部署文檔:
    - DevOps 代理負責基礎設施文檔
    - 應用代理負責配置說明
    - 測試代理負責驗證步驟
```

## 錯誤處理和恢復 (Error Handling and Recovery)

### 1. 代理失效處理 (Agent Failure Handling)
```yaml
失效檢測:
  超時檢測:
    - 代理長時間無回應
    - 任務進度長期停滯
    - 預期完成時間大幅延遲

  品質檢測:
    - 提交的代碼無法編譯
    - 測試失敗率過高
    - 不符合設計要求

恢復策略:
  重啟代理:
    - 保留已完成的工作
    - 重新載入上下文和要求
    - 從最後一個有效狀態繼續

  任務重分配:
    - 將任務分配給其他代理
    - 調整依賴關係和時程
    - 通知相關代理計劃變更
```

### 2. 衝突升級處理 (Conflict Escalation)
```yaml
升級觸發條件:
  - 自動解決機制失效
  - 代理間協調超時
  - 技術決策分歧
  - 品質標準爭議

升級處理流程:
  1. 記錄衝突詳情和嘗試的解決方案
  2. 暫停相關代理的工作
  3. 標記需要人工介入
  4. 提供解決建議和選項
  5. 等待人工決策和指導
  6. 根據決策調整協調策略
```

這套並行協調規則確保了多個代理能夠高效、安全地並行工作，同時維持代碼品質和專案進度的可控性。