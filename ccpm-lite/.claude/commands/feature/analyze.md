---
allowed-tools: Bash, Read, Write, LS, Task
---

# 智能任務切割分析 (Intelligent Task Breakdown Analysis)

此命令啟動智能任務分析師，基於設計文檔自動切割功能為可並行執行的任務。

## 用法 (Usage)
```
/feature:analyze <feature_name>
```

## 飛行前檢查 (Pre-flight Check)

### 1. 設計文檔驗證
```bash
# 檢查設計文檔是否存在
if ! test -f .claude/features/$ARGUMENTS/design.md; then
  echo "❌ 設計文檔不存在。請先運行: /feature:design $ARGUMENTS"
  exit 1
fi

if ! test -f .claude/features/$ARGUMENTS/tech-decisions.md; then
  echo "❌ 技術決策文檔不存在。請先運行: /feature:design $ARGUMENTS"
  exit 1
fi

echo "✅ 設計文檔已就緒"
```

### 2. 程式碼結構分析
```bash
# 分析現有程式碼結構以推斷檔案模式
echo "🔍 分析程式碼結構..."

# 檢測 Git Submodules
submodules=""
if test -f .gitmodules; then
  echo "🔗 檢測到 Git Submodules:"
  submodules=$(git config --file .gitmodules --get-regexp path | awk '{print $2}')
  for submodule in $submodules; do
    echo "  📁 $submodule"
  done

  # 檢查 submodule 狀態
  git submodule status
else
  echo "📁 無 Git Submodules"
fi

# 檢測現有目錄模式
api_patterns=$(find . -type d -name "*api*" -o -name "*routes*" -o -name "*controllers*" 2>/dev/null | head -5)
db_patterns=$(find . -type d -name "*models*" -o -name "*migrations*" -o -name "*schemas*" 2>/dev/null | head -5)
k8s_patterns=$(find . -type d -name "*k8s*" -o -name "*charts*" -o -name "*deploy*" 2>/dev/null | head -5)
test_patterns=$(find . -type d -name "*test*" -o -name "*spec*" 2>/dev/null | head -5)

echo "📁 檢測到的模式:"
echo "  API: $api_patterns"
echo "  Database: $db_patterns"
echo "  K8s: $k8s_patterns"
echo "  Tests: $test_patterns"
echo "  Submodules: $submodules"
```

## 指示 (Instructions)

### 1. 啟動智能任務分析師

```yaml
Task:
  description: "智能任務切割分析師"
  subagent_type: "general-purpose"
  prompt: |
    你是專業的任務分析師，負責將複雜功能智能切割為可並行執行的開發任務。

    ## 輸入材料
    請仔細閱讀以下設計文檔：
    - 功能設計: .claude/features/{feature_name}/design.md
    - 技術決策: .claude/features/{feature_name}/tech-decisions.md

    現有程式碼結構模式：
    - API 模式: {api_patterns}
    - 資料庫模式: {db_patterns}
    - K8s 模式: {k8s_patterns}
    - 測試模式: {test_patterns}
    - Submodules: {submodules}

    ## 重要：Submodule 處理規則
    參考 `.claude/rules/submodule-coordination.md` 的協調規則：

    如果檢測到 Git Submodules，必須特別處理：
    1. **分層執行** - Submodule 工作必須先於主倉庫
    2. **避免跨 Submodule 任務** - 每個 submodule 獨立處理
    3. **指標更新協調** - 主倉庫的 submodule 指標更新需要序列化

    ## 分析任務

    ### 1. 技術層面識別
    基於設計文檔，識別以下技術層面的工作：

    **資料層 (Data Layer)**:
    - 資料表設計和 DDL
    - 資料遷移腳本
    - 資料模型定義
    - 索引和約束設計

    **服務層 (Service Layer)**:
    - 業務邏輯實作
    - 資料存取層
    - 快取邏輯
    - 第三方服務整合

    **API 層 (API Layer)**:
    - RESTful 端點實作
    - 請求驗證和中介軟體
    - 回應格式化
    - API 文檔生成

    **基礎設施層 (Infrastructure Layer)**:
    - Docker 容器配置
    - Kubernetes 部署清單
    - 服務發現配置
    - 監控和日誌配置

    **測試層 (Testing Layer)**:
    - 單元測試
    - 整合測試
    - API 測試
    - 性能測試

    ### 2. 並行性分析
    分析每個技術層面：
    - 哪些可以完全並行執行？
    - 哪些有先後依賴關係？
    - 哪些會操作相同檔案？
    - 預估每個任務的複雜度和時間

    ### 3. 檔案範圍推斷
    基於現有程式碼結構，為每個任務推斷：
    - 需要創建的新檔案
    - 需要修改的現有檔案
    - 檔案命名約定
    - 目錄結構規劃

    ### 4. 依賴關係建模
    建立任務間的依賴關係：
    - 技術依賴（API 依賴於 DB 模型）
    - 資源依賴（共享檔案衝突）
    - 邏輯依賴（測試依賴於實作完成）

    ## 輸出要求

    請將分析結果寫入 `.claude/features/{feature_name}/task-breakdown.md`：

    ```yaml
    ---
    feature: {feature_name}
    analyzed_by: Claude Task Analysis Specialist
    created: {current_datetime}
    total_tasks: {count}
    parallelization_factor: {1.0-5.0}
    estimated_total_hours: {sum}
    ---

    # {feature_name} 任務切割分析

    ## 分析摘要
    - 識別的技術層面: {count}
    - 可並行任務組: {groups}
    - 預估加速比: {factor}x
    - 總開發工時: {hours} 小時

    ## 並行任務組

    ### Group 1: 基礎設施準備 (可立即開始)
    #### Task 1.1: 資料庫設計
    - **描述**: 設計資料表結構和遷移
    - **檔案模式**:
      - `migrations/001_create_{feature}_tables.sql`
      - `models/{feature}/*.py` (或對應語言)
      - `schemas/{feature}.schema.json`
    - **預估工時**: 4 小時
    - **複雜度**: Medium
    - **依賴項**: []
    - **代理類型**: backend-specialist

    #### Task 1.2: Kubernetes 配置
    - **描述**: 建立部署和服務配置
    - **檔案模式**:
      - `k8s/{feature}/deployment.yaml`
      - `k8s/{feature}/service.yaml`
      - `k8s/{feature}/configmap.yaml`
    - **預估工時**: 3 小時
    - **複雜度**: Low
    - **依賴項**: []
    - **代理類型**: devops-specialist

    ### Group 2: 核心開發 (依賴 Group 1)
    #### Task 2.1: 服務層實作
    - **描述**: 實作業務邏輯和資料存取
    - **檔案模式**:
      - `services/{feature}/*.py`
      - `repositories/{feature}/*.py`
      - `utils/{feature}/*.py`
    - **預估工時**: 6 小時
    - **複雜度**: High
    - **依賴項**: ["Task 1.1"]
    - **代理類型**: backend-specialist

    #### Task 2.2: API 端點實作
    - **描述**: 實作 RESTful API 端點
    - **檔案模式**:
      - `api/{feature}/routes.py`
      - `api/{feature}/validators.py`
      - `api/{feature}/middleware.py`
    - **預估工時**: 5 小時
    - **複雜度**: Medium
    - **依賴項**: ["Task 1.1"]
    - **代理類型**: backend-specialist

    ### Group 3: 驗證和優化 (依賴 Group 2)
    #### Task 3.1: 測試實作
    - **描述**: 實作完整測試套件
    - **檔案模式**:
      - `tests/unit/{feature}/*.py`
      - `tests/integration/{feature}/*.py`
      - `tests/api/{feature}/*.py`
    - **預估工時**: 4 小時
    - **複雜度**: Medium
    - **依賴項**: ["Task 2.1", "Task 2.2"]
    - **代理類型**: test-specialist

    ## 協調要點

    ### 共享檔案管理
    - `requirements.txt` / `package.json`: 依賴項添加需要協調
    - `config/settings.py`: 配置變更需要序列化
    - `docs/api.md`: API 文檔需要統一更新

    ### 序列化需求
    1. 資料庫遷移必須在服務層實作前完成
    2. 模型定義必須在 API 實作前確定
    3. API 端點必須在測試實作前完成

    ### 風險評估
    - **低風險**: 獨立模組開發，無檔案衝突
    - **中風險**: 共享配置檔案，需要協調更新
    - **高風險**: 核心模型變更，影響多個任務

    ## 執行建議

    ### 並行執行策略
    1. **階段 1** (立即開始): 同時執行 Group 1 中的所有任務
    2. **階段 2** (Group 1 完成後): 同時執行 Group 2 中的任務
    3. **階段 3** (Group 2 完成後): 執行測試和優化任務

    ### 監控要點
    - 每個任務的進度追蹤檔案
    - 依賴項完成狀態檢查
    - 檔案衝突早期檢測
    - 整合點驗證機制

    ### 預期效果
    - 串行執行時間: {total_sequential_hours} 小時
    - 並行執行時間: {max_parallel_hours} 小時
    - 效率提升: {improvement_percentage}%
    ```

    ## 特別注意事項

    1. **檔案模式推斷**: 基於現有程式碼結構推斷最適合的檔案命名和組織方式
    2. **技術棧適配**: 確保任務切割符合檢測到的技術棧特點
    3. **複雜度評估**: 合理評估每個任務的複雜度和所需時間
    4. **依賴關係**: 清晰識別技術依賴，避免循環依賴
    5. **並行最大化**: 在保證正確性的前提下，最大化並行執行的機會
```

### 2. 分析結果驗證

```bash
# 驗證分析輸出
echo "✅ 驗證任務切割分析..."

# 檢查輸出檔案
if test -f .claude/features/$ARGUMENTS/task-breakdown.md; then
  echo "✅ 任務切割分析已完成"

  # 統計任務數量
  task_count=$(grep -c "#### Task" .claude/features/$ARGUMENTS/task-breakdown.md)
  echo "📊 識別任務數量: $task_count"

  # 檢查並行組數量
  group_count=$(grep -c "### Group" .claude/features/$ARGUMENTS/task-breakdown.md)
  echo "🔄 並行執行組: $group_count"

  # 檢查是否有並行化因子
  if grep -q "parallelization_factor:" .claude/features/$ARGUMENTS/task-breakdown.md; then
    factor=$(grep "parallelization_factor:" .claude/features/$ARGUMENTS/task-breakdown.md | cut -d: -f2 | tr -d ' ')
    echo "⚡ 並行化因子: ${factor}x"
  fi
else
  echo "❌ 任務切割分析失敗"
  exit 1
fi
```

## 輸出格式 (Output Format)

```
🧠 智能任務切割完成: $ARGUMENTS

📊 分析結果:
  - 識別任務: {task_count} 個
  - 並行執行組: {group_count} 組
  - 並行化因子: {factor}x
  - 預估總工時: {total_hours} 小時
  - 並行執行時間: {parallel_hours} 小時

🔄 並行執行策略:
  Group 1: {group1_tasks} (立即開始)
  Group 2: {group2_tasks} (依賴 Group 1)
  Group 3: {group3_tasks} (依賴 Group 2)

📁 生成的分析文檔:
  ✅ .claude/features/$ARGUMENTS/task-breakdown.md

⚡ 效率提升:
  串行執行: {sequential_time}
  並行執行: {parallel_time}
  時間節省: {savings}%

🚀 下一步驟:
  運行: /feature:execute $ARGUMENTS
  開始並行開發執行

💡 關鍵發現:
  {重要的分析洞察}
```

## 錯誤處理 (Error Handling)

- **設計文檔不完整**: 提示需要補充的設計要素
- **程式碼結構檢測失敗**: 使用預設模式並警告使用者
- **任務分析師失敗**: 提供簡化的手動切割模板
- **依賴關係循環**: 檢測並提示修正建議

## 重要筆記 (Important Notes)

- 分析結果將作為並行執行的基礎
- 檔案模式推斷基於現有程式碼結構
- 並行化策略優先考慮安全性而非速度
- 所有分析都可以在執行前手動調整