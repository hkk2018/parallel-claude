# Submodule 協調規則 (Submodule Coordination Rules)

## 核心原則

### 1. Submodule 優先提交
所有 submodule 的變更必須先於主倉庫提交：

```bash
# 正確的提交順序
1. 提交 submodule 變更
2. 更新主倉庫中的 submodule 指標
3. 提交主倉庫變更
```

### 2. 分層工作流程
將 submodule 工作與主倉庫工作分離：

```yaml
# 任務切割時的 submodule 處理
task_breakdown:
  phase_1_submodules:  # 第一階段：submodule 工作
    - task: "更新 shared-utils submodule"
      scope: "libs/shared-utils/"
      commit_target: "submodule"

  phase_2_integration: # 第二階段：主倉庫整合
    - task: "更新 submodule 指標"
      scope: "主倉庫 .gitmodules"
      depends_on: ["phase_1_submodules"]
```

## 檢測和分析

### 1. Submodule 檢測
在任務切割前自動檢測 submodule：

```bash
# 檢測 submodule 的腳本邏輯
detect_submodules() {
    # 檢查是否有 .gitmodules
    if test -f .gitmodules; then
        echo "🔍 檢測到 Git Submodules:"
        git config --file .gitmodules --get-regexp path | while read -r key value; do
            echo "  📁 $value"
        done

        # 檢查 submodule 狀態
        git submodule status
    fi
}
```

### 2. 影響範圍分析
分析任務是否會影響 submodule：

```python
# 偽代碼：submodule 影響分析
def analyze_submodule_impact(task_files, submodule_paths):
    """分析任務是否會影響 submodule"""

    impacted_submodules = []

    for file_pattern in task_files:
        for submodule_path in submodule_paths:
            if file_pattern.startswith(submodule_path):
                impacted_submodules.append(submodule_path)

    return impacted_submodules
```

## 任務切割策略

### 1. Submodule 隔離
每個 submodule 作為獨立的工作單元：

```yaml
# 正確的切割方式
tasks:
  # Submodule 任務 - 獨立執行
  - id: "shared-utils-update"
    description: "更新共享工具庫"
    files: ["libs/shared-utils/**/*"]
    workspace: "libs/shared-utils/"
    commit_scope: "submodule"
    branch_strategy: "feature/new-feature"

  # 主倉庫任務 - 依賴 submodule 完成
  - id: "main-app-integration"
    description: "整合主應用程式"
    files: ["src/main-app/**/*", "libs/shared-utils"]  # 注意：包含 submodule 指標
    workspace: "."
    commit_scope: "main"
    depends_on: ["shared-utils-update"]
```

### 2. 避免跨 Submodule 任務
不要創建跨越多個 submodule 的任務：

```yaml
# ❌ 錯誤：跨 submodule 任務
- task: "更新所有 UI 相關組件"
  files: ["src/ui/", "components/ui-kit/", "libs/shared-styles/"]

# ✅ 正確：分別處理每個 submodule
- task: "更新主應用 UI"
  files: ["src/ui/"]

- task: "更新 UI 組件庫"
  files: ["components/ui-kit/"]

- task: "更新共享樣式"
  files: ["libs/shared-styles/"]
```

## 代理執行模式

### 1. Submodule 代理配置
為 submodule 工作配置特殊的代理行為：

```yaml
Task:
  description: "Submodule 更新任務"
  subagent_type: "general-purpose"
  prompt: |
    你正在 Git Submodule 中工作: {submodule_path}

    特殊注意事項：
    1. 工作目錄：{submodule_path}
    2. 這是一個獨立的 Git 倉庫
    3. 你的提交只影響此 submodule
    4. 完成後創建新的分支並推送

    執行步驟：
    1. cd {submodule_path}
    2. git checkout -b feature/{feature_name}
    3. 進行你的變更...
    4. git add . && git commit -m "feat: {change_description}"
    5. git push origin feature/{feature_name}
    6. 記錄新的 commit hash

    請在完成時報告：
    - 新分支名稱: feature/{feature_name}
    - 最新 commit hash: {hash}
    - 修改的檔案列表
```

### 2. 主倉庫整合代理
處理 submodule 指標更新：

```yaml
Task:
  description: "Submodule 指標更新"
  subagent_type: "general-purpose"
  prompt: |
    你負責更新主倉庫中的 submodule 指標。

    前置條件：
    - Submodule 任務已完成
    - 新的 commit hash: {submodule_new_hash}
    - Submodule 路徑: {submodule_path}

    執行步驟：
    1. cd {submodule_path}
    2. git fetch origin
    3. git checkout {submodule_new_hash}
    4. cd ..  # 回到主倉庫
    5. git add {submodule_path}
    6. git commit -m "chore: update {submodule_name} to {short_hash}"

    確保：
    - submodule 指向正確的 commit
    - 主倉庫狀態乾淨
    - 所有變更都已提交
```

## 提交協調策略

### 1. 階段性提交
```bash
# Phase 1: Submodule 提交
for submodule in affected_submodules:
    cd $submodule
    git checkout -b feature/{feature_name}
    # ... 進行變更 ...
    git commit -m "feat: {description}"
    git push origin feature/{feature_name}

    # 記錄新的 commit hash
    new_hash=$(git rev-parse HEAD)
    echo "$submodule:$new_hash" >> ../submodule_updates.txt
    cd ..

# Phase 2: 主倉庫整合
while read -r line; do
    submodule_path=$(echo $line | cut -d: -f1)
    new_hash=$(echo $line | cut -d: -f2)

    cd $submodule_path
    git fetch origin
    git checkout $new_hash
    cd ..

    git add $submodule_path
done < submodule_updates.txt

git commit -m "chore: update submodules for feature {feature_name}"
```

### 2. 原子性整合
確保 submodule 更新的原子性：

```bash
# 使用 git submodule update 確保一致性
git submodule update --init --recursive
git submodule foreach git checkout feature/{feature_name}

# 驗證所有 submodule 狀態
git submodule status

# 一次性提交所有 submodule 指標更新
git add .gitmodules $(git submodule foreach --quiet pwd)
git commit -m "feat: {feature_name} - update all submodules"
```

## 衝突處理

### 1. Submodule 指標衝突
```bash
# 當多個代理同時更新不同 submodule 時
handle_submodule_conflicts() {
    # 檢查是否有 submodule 指標衝突
    if git status --porcelain | grep -q "^AA.*"; then
        echo "⚠️ 檢測到 submodule 指標衝突"

        # 列出衝突的 submodule
        git status --porcelain | grep "^AA" | cut -c4-

        # 自動解決：使用最新的 commit
        git submodule foreach git pull origin feature/{feature_name}
        git add $(git submodule foreach --quiet pwd)
        git commit -m "resolve: submodule pointer conflicts"
    fi
}
```

### 2. 序列化敏感操作
對於容易衝突的操作進行序列化：

```yaml
# 在任務分解中標記序列化需求
sequential_operations:
  - type: "submodule_pointer_update"
    reason: "避免 .gitmodules 衝突"
    tasks: ["task-1", "task-2", "task-3"]

coordination_strategy:
  - phase: "submodule_work"
    parallel: true
  - phase: "pointer_integration"
    parallel: false  # 序列化執行
```

## 狀態追蹤增強

### 1. Submodule 狀態監控
```bash
# 增強的狀態檢查
check_submodule_status() {
    echo "📊 Submodule 狀態:"

    git submodule foreach --quiet '
        echo "  🔸 $(basename $PWD):"
        echo "    分支: $(git branch --show-current)"
        echo "    Hash: $(git rev-parse --short HEAD)"
        echo "    狀態: $(git status --porcelain | wc -l) 個變更"
    '
}
```

### 2. 進度報告格式
```yaml
# 包含 submodule 資訊的進度報告
progress_report:
  main_repository:
    status: "in_progress"
    modified_files: ["src/main.js", "config/app.json"]

  submodules:
    libs/shared-utils:
      branch: "feature/new-validators"
      commit: "abc123f"
      status: "completed"
      modified_files: ["utils/validator.js", "utils/helpers.js"]

    components/ui-kit:
      branch: "feature/new-components"
      commit: "def456a"
      status: "in_progress"
      modified_files: ["Button.jsx", "Modal.jsx"]
```

## 最佳實踐

### ✅ 推薦做法
1. **Submodule 優先** - 總是先完成 submodule 工作
2. **分支一致性** - 所有相關 submodule 使用相同的功能分支名稱
3. **原子性更新** - 一次性更新所有相關的 submodule 指標
4. **狀態驗證** - 定期檢查 submodule 狀態一致性

### ❌ 避免問題
1. **跨 submodule 任務** - 不要讓單一任務跨越多個 submodule
2. **忘記推送 submodule** - submodule 變更必須推送到遠程倉庫
3. **指標不一致** - 確保主倉庫指向正確的 submodule commit
4. **並行指標更新** - 避免多個代理同時更新 submodule 指標

這套規則確保了在複雜的 submodule 環境中，並行代理能夠安全、有序地進行協作開發。