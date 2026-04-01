---
name: build-resume
description: 从中断点继续构建。读取当前状态，跳过已完成阶段，继续执行 Ralph Loop。
---

# /build-resume

```bash
if [ ! -f ".web-app-builder/build-state.json" ]; then
  echo "❌ 未找到构建状态，请先运行 /build-app <需求>"
  exit 1
fi

PHASE=$(python3 -c "import json; print(json.load(open('.web-app-builder/build-state.json'))['current_phase'])")
echo "当前阶段：$PHASE"

case $PHASE in
  "INIT"|"PLANNING")
    echo "⚠️ 规划阶段未完成，请重新运行 /build-app"
    ;;
  "ARCHITECTURE")
    echo "▶ 从架构设计阶段继续..."
    claude -p "$(cat ${CLAUDE_PLUGIN_ROOT}/agents/02-architect.md)
---
## 产品规格
$(cat .web-app-builder/product-spec.md)"
    ;;
  "DECOMPOSE")
    echo "▶ 从任务拆解阶段继续..."
    claude -p "$(cat ${CLAUDE_PLUGIN_ROOT}/agents/03-decomposer.md)
---
## 产品规格
$(cat .web-app-builder/product-spec.md)
## 架构方案
$(cat .web-app-builder/architecture.md)"
    ;;
  "DEVELOPING"|"DONE")
    echo "▶ 继续 Ralph Loop..."
    # 复用 build-app 中的 Ralph Loop 逻辑
    # 读取所有 PENDING Sprint，继续执行
    PENDING=$(python3 -c "
import json
tasks = json.load(open('.web-app-builder/task-list.json'))
pending = [s['sprint_id'] for s in tasks['sprints'] if s['status'] == 'PENDING']
print(len(pending))
")
    echo "待处理 Sprint 数量：$PENDING"
    echo "运行 /build-app 以继续（系统会自动跳过已完成的 Sprint）"
    ;;
  *)
    echo "未知阶段：$PHASE，请运行 /build-status 查看详情"
    ;;
esac
```
