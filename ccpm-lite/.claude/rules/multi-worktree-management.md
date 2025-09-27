# 多 Worktree 並發管理規則 (Multi-Worktree Parallel Management)

## 核心概念

### 🚀 **大規模並發開發**
每個功能使用獨立的 worktree，實現真正的並發開發：

```bash
# 多功能同時開發的理想狀態
main-repo/                    # 主倉庫
├── ../feature-auth/          # Worktree 1: 用戶認證
├── ../feature-payment/       # Worktree 2: 支付系統
├── ../feature-notification/  # Worktree 3: 通知系統
├── ../feature-analytics/     # Worktree 4: 分析報表
└── ../feature-admin/         # Worktree 5: 管理後台
```

### 🎯 **並發優勢**
- **完全隔離** - 每個功能在獨立的檔案系統空間
- **無衝突** - 不同功能的代理永不會碰撞
- **真正並行** - 10+ 功能同時開發成為可能
- **獨立測試** - 每個 worktree 可以獨立運行測試

## Worktree 生命週期管理

### 1. 動態 Worktree 創建
```bash
# 每個功能自動創建專屬 worktree
create_feature_worktree() {
    local feature_name=$1
    local worktree_path="../feature-${feature_name}"

    # 檢查是否已存在
    if git worktree list | grep -q "$worktree_path"; then
        echo "✅ Worktree 已存在: $worktree_path"
        return 0
    fi

    # 從乾淨的 main 創建新 worktree
    git worktree add "$worktree_path" -b "feature/${feature_name}"

    echo "🚀 已創建 Worktree: $worktree_path"
    echo "🌿 分支: feature/${feature_name}"

    # 複製必要的 .claude 配置到 worktree
    cp -r .claude "$worktree_path/"

    return 0
}
```

### 2. Worktree 狀態追蹤
```yaml
# .claude/worktrees/registry.yaml
active_worktrees:
  feature-auth:
    path: "../feature-auth"
    branch: "feature/auth"
    created: "2025-01-15T10:00:00Z"
    status: "active"
    agents: 3
    completion: 45%

  feature-payment:
    path: "../feature-payment"
    branch: "feature/payment"
    created: "2025-01-15T10:15:00Z"
    status: "active"
    agents: 5
    completion: 78%

  feature-notification:
    path: "../feature-notification"
    branch: "feature/notification"
    created: "2025-01-15T11:00:00Z"
    status: "completed"
    agents: 0
    completion: 100%
```

### 3. 自動清理機制
```bash
# 自動清理已合併的 worktree
cleanup_completed_worktrees() {
    echo "🧹 清理已完成的 Worktrees..."

    git worktree list --porcelain | while read -r line; do
        if [[ $line == worktree* ]]; then
            worktree_path=$(echo $line | cut -d' ' -f2)
            branch_name=$(basename "$worktree_path")

            # 檢查分支是否已合併到 main
            if git branch --merged main | grep -q "feature/${branch_name#feature-}"; then
                echo "🗑️ 清理已合併的 worktree: $worktree_path"
                git worktree remove "$worktree_path"
                git branch -d "feature/${branch_name#feature-}"
            fi
        fi
    done
}
```

## 多 Worktree 協調策略

### 1. 資源分配管理
```yaml
# .claude/config/resource-allocation.yaml
resource_limits:
  max_concurrent_features: 8
  max_agents_per_feature: 6
  max_total_agents: 32

allocation_strategy:
  priority_features:     # 高優先級功能獲得更多資源
    - "feature-auth"     # 4-6 agents
    - "feature-payment"  # 4-6 agents

  standard_features:     # 標準功能
    - "feature-notification"  # 2-4 agents
    - "feature-analytics"     # 2-4 agents

  background_features:   # 背景功能
    - "feature-admin"    # 1-2 agents
```

### 2. 智能負載平衡
```python
# 偽代碼：Worktree 負載平衡
def allocate_worktree_resources():
    """智能分配 worktree 資源"""

    active_worktrees = get_active_worktrees()
    available_agents = MAX_TOTAL_AGENTS

    # 優先級排序
    priority_queue = sort_by_priority(active_worktrees)

    for worktree in priority_queue:
        # 基於複雜度和優先級分配代理數量
        allocated_agents = calculate_agent_allocation(
            complexity=worktree.complexity,
            priority=worktree.priority,
            available=available_agents
        )

        worktree.allocated_agents = allocated_agents
        available_agents -= allocated_agents

        if available_agents <= 0:
            break

    return allocation_plan
```

### 3. Worktree 間通信協議
```yaml
# 跨 worktree 協調機制
coordination_channels:
  shared_dependencies:
    # 共享 submodule 更新協調
    channel: ".claude/coordination/submodule-updates.json"
    protocol: "first-come-first-serve"

  resource_conflicts:
    # 外部資源衝突協調 (DB, API endpoints)
    channel: ".claude/coordination/resource-locks.json"
    protocol: "lease-based"

  integration_planning:
    # 功能整合順序協調
    channel: ".claude/coordination/merge-queue.json"
    protocol: "dependency-based"
```

## 高級並發模式

### 1. 功能流水線 (Feature Pipeline)
```yaml
# 流水線式功能開發
pipeline_stages:
  stage_1_design:      # 設計階段 (1-2 worktrees)
    - feature-search
    - feature-profile

  stage_2_development: # 開發階段 (3-4 worktrees)
    - feature-auth     # 從設計階段畢業
    - feature-payment
    - feature-notification

  stage_3_integration: # 整合階段 (1-2 worktrees)
    - feature-admin    # 從開發階段畢業

  stage_4_deployment:  # 部署階段
    - feature-analytics # 從整合階段畢業
```

### 2. 動態擴展機制
```bash
# 動態增加並發能力
scale_concurrent_development() {
    local current_load=$(get_system_load)
    local available_memory=$(get_available_memory)

    if [ "$current_load" -lt 70 ] && [ "$available_memory" -gt 4000 ]; then
        # 系統資源充足，可以啟動更多功能
        echo "📈 系統資源充足，擴展並發開發"

        # 從待辦清單選擇下一個功能
        next_feature=$(get_next_priority_feature)
        if [ ! -z "$next_feature" ]; then
            /feature:design "$next_feature"
            echo "🚀 已啟動新功能開發: $next_feature"
        fi
    fi
}
```

### 3. 智能合併排程
```yaml
# 智能合併佇列管理
merge_queue:
  ready_for_merge:
    - feature: "feature-notification"
      completion: 100%
      tests_passed: true
      conflicts: none
      estimated_merge_time: "5 minutes"

  pending_dependencies:
    - feature: "feature-auth"
      completion: 85%
      blocking: ["feature-profile", "feature-admin"]
      estimated_completion: "2 hours"

  merge_strategy:
    batch_size: 3           # 一次最多合併 3 個功能
    conflict_tolerance: low # 低衝突容忍度
    auto_merge: true        # 自動合併無衝突功能
```

## 實際使用場景

### 🚀 **大型專案並發開發**
```bash
# 同時開發 8 個功能的實際範例
# 主倉庫啟動協調中心
cd main-repo

# 並發啟動多個功能
/feature:design user-authentication &
/feature:design payment-processing &
/feature:design notification-system &
/feature:design analytics-dashboard &
/feature:design admin-panel &
/feature:design search-engine &
/feature:design file-upload &
/feature:design report-generator &

wait  # 等待所有設計完成

# 並發執行所有功能
/feature:execute user-authentication &
/feature:execute payment-processing &
/feature:execute notification-system &
/feature:execute analytics-dashboard &
/feature:execute admin-panel &
/feature:execute search-engine &
/feature:execute file-upload &
/feature:execute report-generator &

# 監控全域狀態
/worktree:status-all
```

### 📊 **效能指標**
```yaml
# 多 worktree 並發開發效能
traditional_development:
  features_per_sprint: 2-3
  development_time: 2 weeks
  team_size: 5 developers

multi_worktree_ccpm:
  features_per_sprint: 8-12
  development_time: 3-5 days
  team_size: 1 developer + AI agents

efficiency_gain:
  speed_improvement: 4-6x
  resource_utilization: 300%+
  context_switching: 90% reduction
```

## 監控和可觀測性

### 1. 全域狀態儀表板
```bash
# /worktree:dashboard 命令輸出
╭─────────────────────────────────────────────────────────╮
│                 🚀 Multi-Worktree Dashboard              │
├─────────────────────────────────────────────────────────┤
│ Active Worktrees: 6/8          Total Agents: 24/32     │
│ System Load: 68%               Memory Usage: 75%        │
├─────────────────────────────────────────────────────────┤
│ 🟢 feature-auth         [██████████] 100% (3 agents)   │
│ 🟡 feature-payment      [████████▒▒] 80%  (5 agents)   │
│ 🟡 feature-notification [██████▒▒▒▒] 60%  (4 agents)   │
│ 🔴 feature-analytics    [████▒▒▒▒▒▒] 40%  (6 agents)   │
│ 🟡 feature-admin        [██▒▒▒▒▒▒▒▒] 20%  (3 agents)   │
│ 🔵 feature-search       [▒▒▒▒▒▒▒▒▒▒] 5%   (3 agents)   │
├─────────────────────────────────────────────────────────┤
│ Ready for Merge: feature-auth                           │
│ Next in Queue: feature-payment (Est. 2h)               │
│ Blocked: none                                           │
╰─────────────────────────────────────────────────────────╯
```

### 2. 自動化健康檢查
```bash
# 定期健康檢查
worktree_health_check() {
    echo "🏥 Worktree 健康檢查..."

    git worktree list | while read -r worktree; do
        worktree_path=$(echo $worktree | awk '{print $1}')

        if [ -d "$worktree_path" ]; then
            cd "$worktree_path"

            # 檢查 Git 狀態
            if git status --porcelain | grep -q "^UU"; then
                echo "⚠️ $worktree_path: 發現合併衝突"
            fi

            # 檢查代理活動
            if [ -d ".claude/features" ]; then
                active_agents=$(ps aux | grep "claude.*$worktree_path" | wc -l)
                echo "📊 $worktree_path: $active_agents 個活躍代理"
            fi

            cd - > /dev/null
        fi
    done
}
```

<function_calls>
<invoke name="TodoWrite">
<parameter name="todos">[{"content": "\u8a2d\u8a08\u591a worktree \u4e26\u767c\u958b\u767c\u67b6\u69cb", "status": "completed", "activeForm": "\u8a2d\u8a08\u591a worktree \u4e26\u767c\u958b\u767c\u67b6\u69cb"}, {"content": "\u5275\u5efa worktree \u7ba1\u7406\u898f\u5247", "status": "completed", "activeForm": "\u5275\u5efa worktree \u7ba1\u7406\u898f\u5247"}, {"content": "\u66f4\u65b0\u57f7\u884c\u547d\u4ee4\u652f\u63f4\u591a worktree", "status": "in_progress", "activeForm": "\u66f4\u65b0\u57f7\u884c\u547d\u4ee4\u652f\u63f4\u591a worktree"}, {"content": "\u8a2d\u8a08 worktree \u9593\u5354\u8abf\u6a5f\u5236", "status": "pending", "activeForm": "\u8a2d\u8a08 worktree \u9593\u5354\u8abf\u6a5f\u5236"}]