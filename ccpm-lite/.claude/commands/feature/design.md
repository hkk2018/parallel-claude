---
allowed-tools: Bash, Read, Write, LS, Task
---

# 智能功能設計 (Intelligent Feature Design)

此命令啟動智能架構設計流程，協助規劃後端功能的整體方案。

## 用法 (Usage)
```
/feature:design <feature_name>
```

## 飛行前檢查 (Pre-flight Check)

### 1. 目錄準備
```bash
# 創建功能工作目錄
mkdir -p .claude/features/$ARGUMENTS
mkdir -p .claude/features/$ARGUMENTS/progress

# 檢查是否已存在設計
if test -f .claude/features/$ARGUMENTS/design.md; then
  echo "⚠️ 設計文檔已存在。是否覆蓋？(是/否)"
  # 等待使用者確認
fi
```

### 2. 程式碼庫分析
```bash
# 分析現有架構模式
echo "🔍 分析現有程式碼結構..."

# 檢測技術棧
if test -f package.json; then
  echo "📦 檢測到 Node.js 專案"
  tech_stack="nodejs"
elif test -f requirements.txt; then
  echo "🐍 檢測到 Python 專案"
  tech_stack="python"
elif test -f pom.xml; then
  echo "☕ 檢測到 Java 專案"
  tech_stack="java"
elif test -f go.mod; then
  echo "🔷 檢測到 Go 專案"
  tech_stack="golang"
fi

# 分析目錄結構
find . -type d -name "src" -o -name "api" -o -name "models" -o -name "services" | head -10
```

## 指示 (Instructions)

### 1. 需求收集對話

首先與使用者進行深入對話，了解：

**功能需求**:
- 這個功能要解決什麼問題？
- 預期的使用場景是什麼？
- 有哪些核心功能點？
- 性能和規模要求如何？

**技術約束**:
- 必須使用哪些技術？
- 有哪些現有系統需要整合？
- 安全和合規要求是什麼？
- 部署環境的限制？

**業務約束**:
- 開發時程要求？
- 團隊技能分布？
- 預算和資源限制？

### 2. 啟動架構設計師

```yaml
Task:
  description: "架構設計師"
  subagent_type: "general-purpose"
  prompt: |
    你是資深的後端架構師，負責設計功能: {feature_name}

    專案背景：
    - 技術棧: {detected_tech_stack}
    - 現有結構: {codebase_structure}

    功能需求：
    {需求收集結果}

    請完成以下設計任務：

    ## 1. 總體架構設計
    分析功能在整體系統中的定位，設計：
    - 模組劃分和責任邊界
    - 資料流和控制流
    - 介面定義和整合點
    - 錯誤處理和恢復機制

    ## 2. 技術選型建議
    基於需求和現有技術棧，推薦：
    - 資料庫設計方案 (關聯式/NoSQL)
    - API 設計風格 (REST/GraphQL)
    - 快取策略 (Redis/Memcached)
    - 訊息佇列 (如需要)
    - 第三方服務整合

    ## 3. 實現策略分析
    - 開發優先順序建議
    - 風險點和緩解措施
    - 性能考量和優化點
    - 測試策略規劃

    ## 4. 部署和維運考量
    - Docker 容器化方案
    - Kubernetes 部署策略
    - 監控和日誌設計
    - 擴展性規劃

    輸出格式：

    請將設計結果寫入以下檔案：

    ### .claude/features/{feature_name}/design.md
    ```markdown
    ---
    feature: {feature_name}
    architect: Claude Architecture Specialist
    created: {current_datetime}
    tech_stack: {detected_tech_stack}
    complexity: {low|medium|high}
    estimated_dev_days: {estimate}
    ---

    # {feature_name} 架構設計

    ## 功能概述
    {功能描述和核心價值}

    ## 架構設計
    ### 模組架構
    {模組劃分圖和說明}

    ### 資料架構
    {資料表設計和關係}

    ### API 架構
    {端點設計和規格}

    ## 技術決策
    ### 資料庫選型
    {選擇理由和配置}

    ### 快取策略
    {快取層設計}

    ### 第三方整合
    {外部服務整合方案}

    ## 實現路徑
    ### 開發階段
    1. 階段一: {描述}
    2. 階段二: {描述}
    3. 階段三: {描述}

    ### 風險評估
    - 技術風險: {識別和應對}
    - 整合風險: {識別和應對}
    - 性能風險: {識別和應對}

    ## 非功能需求
    ### 性能指標
    - 響應時間: {target}
    - 吞吐量: {target}
    - 並發用戶: {target}

    ### 可靠性要求
    - 可用性: {target}
    - 錯誤率: {target}
    - 恢復時間: {target}
    ```

    ### .claude/features/{feature_name}/tech-decisions.md
    ```markdown
    ---
    feature: {feature_name}
    created: {current_datetime}
    ---

    # 技術決策記錄

    ## 資料庫決策
    **決策**: {選擇的資料庫}
    **理由**: {詳細說明}
    **替代方案**: {考慮過的其他選項}

    ## API 設計決策
    **決策**: {REST/GraphQL/其他}
    **理由**: {詳細說明}
    **設計規範**: {具體約定}

    ## 部署決策
    **決策**: {部署方案}
    **理由**: {詳細說明}
    **配置要求**: {具體需求}

    ## 測試策略決策
    **決策**: {測試方法}
    **理由**: {詳細說明}
    **覆蓋率目標**: {具體指標}

    ## 監控決策
    **決策**: {監控方案}
    **理由**: {詳細說明}
    **關鍵指標**: {監控項目}
    ```
```

### 3. 設計驗證

```bash
# 驗證設計輸出
echo "✅ 驗證設計文檔..."

# 檢查必要檔案
required_files=(
  ".claude/features/$ARGUMENTS/design.md"
  ".claude/features/$ARGUMENTS/tech-decisions.md"
)

for file in "${required_files[@]}"; do
  if test -f "$file"; then
    echo "✅ $file 已生成"
  else
    echo "❌ $file 缺失"
  fi
done

# 檢查文檔完整性
if grep -q "complexity:" ".claude/features/$ARGUMENTS/design.md"; then
  echo "✅ 複雜度評估完成"
fi

if grep -q "estimated_dev_days:" ".claude/features/$ARGUMENTS/design.md"; then
  echo "✅ 開發工時估算完成"
fi
```

## 輸出格式 (Output Format)

```
🏗️ 智能架構設計完成: $ARGUMENTS

📋 設計摘要:
  - 複雜度: {complexity}
  - 預估開發時間: {dev_days} 天
  - 主要技術棧: {tech_decisions}

📁 生成的設計文檔:
  ✅ .claude/features/$ARGUMENTS/design.md
  ✅ .claude/features/$ARGUMENTS/tech-decisions.md

🔄 下一步驟:
  運行: /feature:analyze $ARGUMENTS
  開始智能任務切割分析

💡 設計要點:
  {關鍵設計決策摘要}
```

## 錯誤處理 (Error Handling)

- **技術棧檢測失敗**: 提示使用者手動指定技術棧
- **設計師代理失敗**: 提供回退的簡化設計模板
- **檔案寫入失敗**: 檢查權限並提供解決建議
- **需求不明確**: 引導使用者提供更多詳細資訊

## 重要筆記 (Important Notes)

- 設計階段不進行任何程式碼實作
- 專注於架構層面的決策和規劃
- 為後續的智能切割提供充分的上下文
- 確保設計與現有系統架構的兼容性