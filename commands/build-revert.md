---
name: build-revert
description: 手动回滚指定 Sprint，重置为 PENDING，清理产出文件。
---

# /build-revert

## 用法

```
/build-revert <sprint-id> [--reason "原因"]
```

## 执行

```bash
SPRINT_ID=$(echo "$ARGUMENTS" | awk '{print $1}')
REASON=$(echo "$ARGUMENTS" | sed 's/^[0-9]* //')

if [ -z "$SPRINT_ID" ]; then
  echo "用法：/build-revert <sprint-id>"
  exit 1
fi

python3 << EOF
import json, shutil, os
from datetime import datetime, timezone

# 重置 task-list.json 中的状态
tasks = json.load(open('.web-app-builder/task-list.json'))
for s in tasks['sprints']:
    if s['sprint_id'] == int('$SPRINT_ID'):
        s['status'] = 'PENDING'
        s['revert_count'] = s.get('revert_count', 0) + 1
        break
json.dump(tasks, open('.web-app-builder/task-list.json','w'), ensure_ascii=False, indent=2)

# 重置 feature_list.json
features = json.load(open('.web-app-builder/feature_list.json'))
for f in features:
    if f.get('sprint') == int('$SPRINT_ID'):
        f['passes'] = False
json.dump(features, open('.web-app-builder/feature_list.json','w'), ensure_ascii=False, indent=2)

# 清理产出文件（保留目录）
sprint_dir = f'.web-app-builder/sprints/$SPRINT_ID'
for fname in ['dev-complete.json', 'review-result.json', 'test-report.json', 'acceptance-result.json']:
    fpath = os.path.join(sprint_dir, fname)
    if os.path.exists(fpath):
        os.remove(fpath)

# 写入 revert 记录
os.makedirs(sprint_dir, exist_ok=True)
with open(f'{sprint_dir}/revert-log.md', 'a') as f:
    f.write(f"\n## {datetime.now(timezone.utc).isoformat()}\n原因：$REASON\n")

# 写入反馈文件
if '$REASON' and '$REASON' != '$SPRINT_ID':
    with open(f'{sprint_dir}/rejection-feedback.md', 'w') as f:
        f.write(f"## 手动 Revert 原因\n\n$REASON\n")

print(f"✅ Sprint $SPRINT_ID 已回滚到 PENDING 状态")
print(f"运行 /build-app 继续构建")
EOF
```
