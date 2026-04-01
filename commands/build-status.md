---
name: build-status
description: 查看当前构建进度。
---

# /build-status

```bash
if [ ! -f ".web-app-builder/build-state.json" ]; then
  echo "项目未初始化，请先运行 /build-app <需求>"
  exit 0
fi

python3 << 'EOF'
import json, os

state = json.load(open('.web-app-builder/build-state.json'))

try:
    features = json.load(open('.web-app-builder/feature_list.json'))
    tasks = json.load(open('.web-app-builder/task-list.json'))
    total = len(features)
    passed = sum(1 for f in features if f['passes'])
    has_detail = True
except:
    has_detail = False

print(f"""
🏗️  Web App Builder v3 — 构建进度
{'='*48}
📋 项目：{state['project_name']}
📍 阶段：{state['current_phase']}
🤖 人工介入：{'⚠️ 需要' if state.get('needs_human_intervention') else '不需要'}
""")

if has_detail:
    print(f"📊 功能完成率：{passed}/{total} ({passed/total*100:.0f}%)\n")
    for sprint in tasks['sprints']:
        sf = [f for f in features if f.get('sprint') == sprint['sprint_id']]
        sp = sum(1 for f in sf if f['passes'])
        icons = {'PENDING':'⏳','IN_PROGRESS':'🔄','ACCEPTED':'✅'}
        icon = icons.get(sprint['status'], '❓')
        retries = sprint.get('revert_count', 0)
        retry_str = f" (重试{retries}次)" if retries else ""
        print(f"  {icon} Sprint {sprint['sprint_id']}「{sprint['name']}」"
              f" [{sprint['status']}] {sp}/{len(sf)} 功能{retry_str}")

print("\n最近日志：")
for log in state.get('logs', [])[-5:]:
    print(f"  {log}")
EOF
```
