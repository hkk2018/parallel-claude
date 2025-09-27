---
allowed-tools: Bash, Read, Write, LS, Task
---

# 功能整合驗證 (Feature Integration & Validation)

此命令負責整合所有並行開發的結果，執行端到端測試，並生成完整的功能交付物。

## 用法 (Usage)
```
/feature:integrate <feature_name>
```

## 飛行前檢查 (Pre-flight Check)

### 1. 完成度驗證
```bash
# 檢查所有任務是否已完成
if ! test -f .claude/features/$ARGUMENTS/task-breakdown.md; then
  echo "❌ 功能尚未進行任務分解"
  echo "💡 請先運行: /feature:analyze $ARGUMENTS"
  exit 1
fi

total_tasks=$(grep -c "#### Task" .claude/features/$ARGUMENTS/task-breakdown.md)
completed_tasks=0

if test -d .claude/features/$ARGUMENTS/progress; then
  for progress_file in .claude/features/$ARGUMENTS/progress/*.md; do
    if test -f "$progress_file" && grep -q "status: completed" "$progress_file"; then
      ((completed_tasks++))
    fi
  done
fi

completion_percentage=$((completed_tasks * 100 / total_tasks))

if [ $completion_percentage -lt 90 ]; then
  echo "⚠️ 功能完成度不足: $completion_percentage% ($completed_tasks/$total_tasks)"
  echo "❌ 建議完成度達到 90% 以上再進行整合"
  echo "💡 運行 /feature:status $ARGUMENTS 查看詳細狀態"
  exit 1
fi

echo "✅ 功能完成度: $completion_percentage% ($completed_tasks/$total_tasks)"
```

### 2. 衝突檢測
```bash
# 檢查 Git 狀態，確認無未解決的衝突
echo "🔍 檢查代碼衝突狀態..."

if git status --porcelain | grep -q "^UU"; then
  echo "❌ 檢測到未解決的合併衝突"
  echo "📁 衝突檔案:"
  git status --porcelain | grep "^UU" | cut -c4-
  echo "💡 請解決衝突後再執行整合"
  exit 1
fi

# 檢查未提交的變更
uncommitted_files=$(git status --porcelain | wc -l)
if [ $uncommitted_files -gt 0 ]; then
  echo "⚠️ 檢測到 $uncommitted_files 個未提交的變更"
  echo "📁 未提交檔案:"
  git status --short
  echo "💡 建議提交所有變更後再進行整合"
fi
```

## 指示 (Instructions)

### 1. 啟動整合專家代理

```yaml
Task:
  description: "功能整合驗證專家"
  subagent_type: "general-purpose"
  prompt: |
    你是專業的功能整合專家，負責整合並驗證功能 {feature_name} 的所有開發成果。

    ## 整合上下文
    請閱讀以下文檔了解整體情況：
    - 功能設計: .claude/features/{feature_name}/design.md
    - 技術決策: .claude/features/{feature_name}/tech-decisions.md
    - 任務分解: .claude/features/{feature_name}/task-breakdown.md
    - 執行狀態: .claude/features/{feature_name}/execution/status.md

    ## 已完成的任務成果
    請檢查以下進度檔案了解各任務的完成情況：
    - 進度目錄: .claude/features/{feature_name}/progress/

    ## 整合任務

    ### 1. 成果檢查與驗證
    #### A. 代碼完整性檢查
    - 檢查所有計劃的檔案是否已創建
    - 驗證代碼風格是否符合技術決策
    - 確認所有 TODO 和 FIXME 已處理
    - 檢查錯誤處理和邊界條件

    #### B. 架構一致性驗證
    - 確認實作符合設計文檔的架構
    - 檢查模組間的介面一致性
    - 驗證資料流和控制流的正確性
    - 確認安全性要求的實現

    #### C. 依賴關係驗證
    - 檢查所有依賴項是否正確安裝
    - 驗證服務間的整合正確性
    - 確認配置檔案的一致性

    ### 2. 端到端測試執行
    #### A. 功能測試
    - 執行所有相關的單元測試
    - 運行整合測試套件
    - 進行 API 端到端測試
    - 驗證資料庫操作的正確性

    #### B. 性能測試
    - 基準性能測試
    - 負載測試（如適用）
    - 記憶體使用分析
    - 回應時間驗證

    #### C. 安全測試
    - 輸入驗證測試
    - 權限檢查測試
    - 資料洩露檢查

    ### 3. 部署驗證
    #### A. 本地部署測試
    - 驗證 Docker 容器構建
    - 測試本地環境運行
    - 檢查健康檢查端點

    #### B. Kubernetes 配置驗證
    - 驗證部署清單語法
    - 檢查資源配置合理性
    - 測試服務發現配置

    ### 4. 文檔完整性檢查
    - API 文檔的完整性和準確性
    - 代碼註釋的充分性
    - 部署文檔的實用性
    - 故障排除指南

    ## 輸出要求

    ### 1. 生成整合報告
    請創建 `.claude/features/{feature_name}/integration-report.md`：

    ```markdown
    ---
    feature: {feature_name}
    integration_date: {current_datetime}
    integrator: Claude Integration Specialist
    overall_status: {success|warning|failure}
    quality_score: {0-100}
    ---

    # {feature_name} 功能整合報告

    ## 整合摘要
    - 整合日期: {current_datetime}
    - 總任務數: {total_tasks}
    - 完成任務: {completed_tasks}
    - 整合狀態: {overall_status}
    - 品質評分: {quality_score}/100

    ## 成果檢查

    ### 代碼完整性 ✅/⚠️/❌
    - 計劃檔案創建: {status} - {details}
    - 代碼風格一致性: {status} - {details}
    - 錯誤處理完整性: {status} - {details}
    - 文檔註釋充分性: {status} - {details}

    ### 架構一致性 ✅/⚠️/❌
    - 設計文檔符合性: {status} - {details}
    - 介面一致性: {status} - {details}
    - 資料流正確性: {status} - {details}
    - 安全性實現: {status} - {details}

    ### 依賴關係 ✅/⚠️/❌
    - 依賴項完整性: {status} - {details}
    - 服務整合: {status} - {details}
    - 配置一致性: {status} - {details}

    ## 測試結果

    ### 功能測試
    - 單元測試: {passed}/{total} 通過
    - 整合測試: {passed}/{total} 通過
    - API 測試: {passed}/{total} 通過
    - 資料庫測試: {passed}/{total} 通過

    ### 性能測試
    - 基準性能: {result}
    - 回應時間: {avg_response_time}ms (目標: {target}ms)
    - 記憶體使用: {memory_usage}MB (峰值)
    - 吞吐量: {throughput} 請求/秒

    ### 安全測試
    - 輸入驗證: {status}
    - 權限檢查: {status}
    - 資料保護: {status}

    ## 部署驗證

    ### 本地部署
    - Docker 構建: {status}
    - 本地運行: {status}
    - 健康檢查: {status}

    ### Kubernetes 配置
    - 清單語法: {status}
    - 資源配置: {status}
    - 服務發現: {status}

    ## 發現的問題

    ### 嚴重問題 (必須修復)
    {如果有，列出需要立即修復的問題}

    ### 警告問題 (建議修復)
    {如果有，列出建議修復的問題}

    ### 改進建議
    {如果有，列出優化建議}

    ## 交付清單

    ### 代碼交付物
    - [ ] 源代碼檔案
    - [ ] 配置檔案
    - [ ] 遷移腳本
    - [ ] 測試檔案

    ### 部署交付物
    - [ ] Docker 映像
    - [ ] Kubernetes 清單
    - [ ] 部署腳本
    - [ ] 監控配置

    ### 文檔交付物
    - [ ] API 文檔
    - [ ] 部署指南
    - [ ] 運維手冊
    - [ ] 故障排除指南

    ## 後續建議

    ### 立即行動
    {需要立即採取的行動}

    ### 短期改進
    {1-2週內的改進計劃}

    ### 長期優化
    {未來的優化方向}

    ## 簽署
    整合完成，功能已準備好進行{部署/進一步測試/code review}。

    整合專家: Claude Integration Specialist
    ```

    ### 2. 生成部署就緒檢查清單
    請創建 `.claude/features/{feature_name}/deployment-checklist.md`：

    ```markdown
    # {feature_name} 部署檢查清單

    ## 預部署檢查
    - [ ] 所有測試通過
    - [ ] 代碼審查完成
    - [ ] 配置檔案已驗證
    - [ ] 資料庫遷移已準備
    - [ ] 回滾計劃已準備

    ## 部署步驟
    1. [ ] 備份現有資料（如適用）
    2. [ ] 執行資料庫遷移
    3. [ ] 部署新版本
    4. [ ] 執行健康檢查
    5. [ ] 執行冒煙測試
    6. [ ] 監控關鍵指標

    ## 部署後驗證
    - [ ] API 端點回應正常
    - [ ] 資料庫連接正常
    - [ ] 日誌輸出正常
    - [ ] 監控指標正常
    ```

    ### 3. 更新功能狀態
    將功能標記為整合完成：
    - 更新執行狀態檔案
    - 記錄整合完成時間
    - 標記整體狀態為 "integrated"

    ## 特別注意事項

    1. **品質標準**: 不要降低品質標準來通過整合
    2. **問題分類**: 明確區分嚴重問題、警告和建議
    3. **可操作性**: 所有問題都要提供具體的修復建議
    4. **追溯性**: 確保所有檢查都可以重現和驗證
    5. **完整性**: 不要遺漏任何重要的驗證步驟

    開始執行功能整合和驗證工作！
```

### 2. 整合後處理

```bash
# 等待整合專家完成工作
echo "🔄 整合專家正在工作中..."
echo "📊 整合內容:"
echo "  - 代碼完整性檢查"
echo "  - 架構一致性驗證"
echo "  - 端到端測試執行"
echo "  - 部署配置驗證"
echo "  - 文檔完整性檢查"

# 驗證整合報告生成
while ! test -f .claude/features/$ARGUMENTS/integration-report.md; do
  echo "⏳ 等待整合報告生成..."
  sleep 10
done

echo "✅ 整合報告已生成"
```

### 3. 最終狀態更新

```bash
# 更新功能狀態為已整合
current_time=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

cat >> .claude/features/$ARGUMENTS/execution/status.md << EOF

## 整合完成
- 整合時間: $current_time
- 整合狀態: completed
- 整合報告: .claude/features/$ARGUMENTS/integration-report.md
- 部署檢查清單: .claude/features/$ARGUMENTS/deployment-checklist.md
EOF

# 生成最終摘要
generate_final_summary
```

## 輸出格式 (Output Format)

```bash
# 讀取整合報告生成最終輸出
generate_final_summary() {
  if test -f .claude/features/$ARGUMENTS/integration-report.md; then
    overall_status=$(grep "overall_status:" .claude/features/$ARGUMENTS/integration-report.md | cut -d: -f2 | tr -d ' ')
    quality_score=$(grep "quality_score:" .claude/features/$ARGUMENTS/integration-report.md | cut -d: -f2 | tr -d ' ')

    cat << EOF
🎉 功能整合完成: $ARGUMENTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 整合結果
  整合狀態: $overall_status
  品質評分: $quality_score/100
  完成任務: $completed_tasks/$total_tasks

✅ 整合檢查
  代碼完整性: $(extract_status "代碼完整性")
  架構一致性: $(extract_status "架構一致性")
  測試覆蓋率: $(extract_test_results)
  部署就緒性: $(extract_status "部署驗證")

📁 交付物清單
  ✅ 整合報告: .claude/features/$ARGUMENTS/integration-report.md
  ✅ 部署檢查清單: .claude/features/$ARGUMENTS/deployment-checklist.md
  ✅ 源代碼檔案: $(count_code_files)
  ✅ 測試檔案: $(count_test_files)
  ✅ 配置檔案: $(count_config_files)

EOF

    # 基於整合狀態顯示下一步建議
    case $overall_status in
      "success")
        cat << EOF
🚀 部署建議
  功能已準備好進行生產部署

  下一步驟:
  1. 進行 Code Review (如需要)
  2. 在預生產環境測試
  3. 安排生產部署

  部署命令: kubectl apply -f k8s/$ARGUMENTS/
EOF
        ;;
      "warning")
        cat << EOF
⚠️ 注意事項
  功能基本完成，但有一些需要關注的問題

  建議:
  1. 檢查並解決警告問題
  2. 考慮性能優化
  3. 完善監控和日誌

  詳細問題: cat .claude/features/$ARGUMENTS/integration-report.md
EOF
        ;;
      "failure")
        cat << EOF
❌ 整合失敗
  發現嚴重問題，需要修復後重新整合

  必須行動:
  1. 查看並修復嚴重問題
  2. 重新執行相關測試
  3. 重新運行整合驗證

  問題詳情: cat .claude/features/$ARGUMENTS/integration-report.md
EOF
        ;;
    esac

    cat << EOF

📊 開發統計
  總開發時間: $(calculate_total_time)
  並行效率: $(calculate_efficiency)
  程式碼品質: $quality_score/100

💡 經驗總結
  $(extract_lessons_learned)
EOF
  fi
}
```

## 高級分析功能

### 品質指標分析
```bash
extract_quality_metrics() {
  if test -f .claude/features/$ARGUMENTS/integration-report.md; then
    echo "📈 品質指標詳析:"

    # 代碼覆蓋率
    test_coverage=$(grep -A5 "功能測試" .claude/features/$ARGUMENTS/integration-report.md | grep "通過" | head -1)
    echo "  測試覆蓋率: $test_coverage"

    # 性能指標
    response_time=$(grep "回應時間:" .claude/features/$ARGUMENTS/integration-report.md | cut -d: -f2)
    echo "  回應時間: $response_time"

    # 安全評分
    security_status=$(grep -A3 "安全測試" .claude/features/$ARGUMENTS/integration-report.md)
    echo "  安全檢查: $security_status"
  fi
}
```

### 改進建議提取
```bash
extract_improvement_suggestions() {
  if test -f .claude/features/$ARGUMENTS/integration-report.md; then
    echo "💡 改進建議:"

    # 提取改進建議章節
    sed -n '/## 改進建議/,/## /p' .claude/features/$ARGUMENTS/integration-report.md | head -n -1
  fi
}
```

## 錯誤處理 (Error Handling)

```bash
handle_integration_failure() {
  echo "❌ 整合過程中發生錯誤"

  # 檢查常見問題
  if ! command -v docker &> /dev/null; then
    echo "🐳 Docker 未安裝或不可用"
  fi

  if ! kubectl cluster-info &> /dev/null; then
    echo "☸️ Kubernetes 叢集不可用"
  fi

  # 提供恢復建議
  echo "🔧 恢復建議:"
  echo "1. 檢查系統依賴項"
  echo "2. 確認所有任務都已完成"
  echo "3. 解決任何代碼衝突"
  echo "4. 重新運行整合: /feature:integrate $ARGUMENTS"
}
```

## 重要筆記 (Important Notes)

- 整合不會修改任何業務代碼，只進行驗證
- 所有檢查都是非破壞性的
- 整合報告提供可操作的改進建議
- 支援不同整合策略：嚴格模式 vs. 寬鬆模式
- 整合結果影響後續的部署決策
- 所有整合活動都有完整的審計追蹤