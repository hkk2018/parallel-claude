# 智能任務切割規則 (Intelligent Task Breakdown Rules)

## 核心原則

### 1. 基於工作內容，非技術領域
切割任務時關注**做什麼**，而非**誰來做**：

```yaml
# ✅ 正確：基於工作內容
- task: "實作用戶註冊 API 端點"
- task: "設計用戶資料表結構"
- task: "編寫註冊表單驗證"

# ❌ 錯誤：基於技術領域
- task: "後端開發工作"
- task: "前端專家任務"
- task: "資料庫專家工作"
```

### 2. 檔案級切割，確保隔離
每個任務必須有明確的檔案範圍：

```yaml
task_a:
  files: ["src/api/auth.js", "tests/api/auth.test.js"]

task_b:
  files: ["src/models/user.js", "migrations/001_users.sql"]

task_c:
  files: ["src/components/LoginForm.jsx", "src/styles/auth.css"]
```

### 3. 最小依賴關係
優先創造可立即開始的任務：

```yaml
# ✅ 好的切割：多數任務可並行
parallel_group_1:  # 可立即開始
  - api_endpoints
  - database_schema
  - ui_components

parallel_group_2:  # 依賴 group_1
  - integration_tests
```

## 遵循 Claude Code 代理原則

### 避免創造專業代理
參考 `.claude/AGENTS.md` 的原則：

```yaml
# ❌ 錯誤：創造專業領域代理
agents:
  - database-expert
  - api-expert
  - frontend-expert

# ✅ 正確：使用通用代理執行具體任務
Task:
  subagent_type: "general-purpose"
  prompt: |
    實作用戶註冊 API 端點...
    檔案範圍: src/api/auth/register.js
    具體要求: {...}
```

### 上下文縮減原則
每個任務都應該大幅縮減主對話的上下文：

```yaml
# 代理處理大量工作，只返回簡潔摘要
Input:  複雜的功能需求 + 程式碼分析
Agent:  執行完整實作
Output: "API 端點已完成，3個檔案已修改，測試通過"
```

## 切割維度 (Breakdown Dimensions)

### 1. 按功能模組切割
```yaml
# 用戶認證功能 → 切割為：
- 註冊流程實作
- 登入流程實作
- 密碼重設流程實作
- 權限驗證實作
```

### 2. 按實作層次切割
```yaml
# 資料處理功能 → 切割為：
- 資料模型定義
- API 介面實作
- 使用者介面實作
- 測試案例編寫
```

### 3. 按檔案類型切割
```yaml
# 新功能 → 切割為：
- 程式邏輯檔案 (*.js, *.py)
- 配置檔案 (*.yaml, *.json)
- 測試檔案 (*.test.js, *_test.py)
- 文檔檔案 (*.md, *.txt)
```

## 依賴關係識別

### 技術依賴
```yaml
# 明確的技術依賴
api_implementation:
  depends_on: [database_schema, data_models]
  reason: "API 需要資料模型和資料表結構"

ui_components:
  depends_on: [api_implementation]
  reason: "UI 需要 API 端點來獲取資料"
```

### 檔案衝突依賴
```yaml
# 避免檔案衝突
config_updates:
  files: ["package.json", "requirements.txt"]
  note: "配置檔案更新需要序列化執行"

shared_types:
  files: ["src/types/index.ts"]
  note: "共享類型定義需要協調"
```

## 智能推斷規則

### 1. 檔案模式推斷
基於現有程式碼結構推斷新檔案位置：

```python
# 偽代碼：檔案模式推斷邏輯
def infer_file_patterns(task_type, existing_structure):
    if task_type == "api_endpoint":
        if exists("src/routes/"):
            return ["src/routes/{feature}.js"]
        elif exists("api/"):
            return ["api/{feature}.py"]

    if task_type == "database_model":
        if exists("models/"):
            return ["models/{feature}.js"]
        elif exists("src/models/"):
            return ["src/models/{feature}.py"]
```

### 2. 依賴關係推斷
基於任務內容自動推斷依賴：

```python
# 偽代碼：依賴推斷邏輯
def infer_dependencies(tasks):
    dependencies = []

    for task in tasks:
        if "api" in task.description and any("model" in t.description for t in tasks):
            dependencies.append((task, find_model_task(tasks)))

        if "test" in task.description:
            implementation_task = find_implementation_task(task, tasks)
            if implementation_task:
                dependencies.append((task, implementation_task))

    return dependencies
```

### 3. 並行度評估
評估任務的並行執行潛力：

```yaml
# 並行度評估指標
parallelization_score:
  file_isolation: 0.8      # 檔案隔離程度 (0-1)
  dependency_ratio: 0.3    # 依賴關係比例 (0-1)
  conflict_risk: 0.1       # 衝突風險 (0-1)

final_score: 0.7  # 綜合評分 (0-1)
estimated_speedup: 2.5x   # 預估加速比
```

## 常見反模式

### ❌ 避免的切割方式

1. **按技能分割**
```yaml
# 錯誤：創造專業代理
- task: "資料庫專家工作"
- task: "前端專家工作"
```

2. **過度細分**
```yaml
# 錯誤：任務太小，失去上下文縮減效益
- task: "寫一個函數"
- task: "加一個註釋"
```

3. **依賴過多**
```yaml
# 錯誤：線性依賴鏈，無法並行
task_a → task_b → task_c → task_d → task_e
```

4. **檔案範圍模糊**
```yaml
# 錯誤：範圍不明確，容易衝突
files: ["src/*", "可能需要修改的檔案"]
```

### ✅ 推薦的切割方式

1. **按具體工作切割**
```yaml
# 正確：明確的工作內容
- task: "實作用戶註冊功能"
- task: "實作密碼驗證邏輯"
```

2. **適中粒度**
```yaml
# 正確：合理的任務大小，值得使用代理
- task: "完整實作用戶認證 API 端點"
  estimated_hours: 4-6
```

3. **最小依賴**
```yaml
# 正確：最大化並行機會
parallel_tasks: [task_a, task_b, task_c]
sequential_tasks: [task_d → task_e]
```

4. **明確檔案範圍**
```yaml
# 正確：精確的檔案清單，避免衝突
files:
  - "src/api/auth/register.js"
  - "tests/api/auth/register.test.js"
```