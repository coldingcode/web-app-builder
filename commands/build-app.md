---
name: build-app
description: Harness 主控命令。以 claude -p 独立进程调度各智能体，自己只负责流程控制，不参与具体实现。技术栈：Spring Boot 3 后端 + React 前端 + SQLite（无外部依赖）。
---

# /build-app 命令

## 用法

```
/build-app <需求描述>
```

## 你的角色

你是 **Harness 主控**，不写任何业务代码，只负责：
1. 初始化工作目录
2. 以 `claude -p` 独立子进程顺序/并行调度智能体
3. 等待每个进程退出，读取其产出文件，决定下一步
4. 管理 Ralph Loop（失败重试、revert、人工介入）

---

## 第一步：初始化工作目录

检查 `.web-app-builder/` 是否存在。若不存在，执行：

```bash
mkdir -p .web-app-builder/{handoffs,sprints,logs,tests}

cat > .web-app-builder/build-state.json << 'EOF'
{
  "project_name": "待规划",
  "current_phase": "INIT",
  "current_sprint": 0,
  "total_sprints": 0,
  "started_at": "",
  "updated_at": "",
  "needs_human_intervention": false,
  "sprints": [],
  "logs": []
}
EOF

echo "✅ 工作目录初始化完成"
```

将用户需求写入交接文件：

```bash
cat > .web-app-builder/handoffs/to-planner.md << EOF
# 用户原始需求

$ARGUMENTS
EOF
```

---

## 第二步：调度智能体流水线

以下每个阶段，用 `claude -p` 启动独立子进程，等待退出后再读取产出文件判断是否继续。

### 阶段 1：需求规划

```bash
echo "🧠 [阶段1] 启动需求规划师..."

claude -p "$(cat ${CLAUDE_PLUGIN_ROOT}/agents/01-planner.md)

---
## 当前工作目录内容
$(cat .web-app-builder/handoffs/to-planner.md)"

# 验证产出
if [ ! -f ".web-app-builder/product-spec.md" ]; then
  echo "❌ 需求规划失败：未生成 product-spec.md"
  exit 1
fi
echo "✅ 需求规划完成"
```

### 阶段 2：架构设计

```bash
echo "🏗️  [阶段2] 启动架构师..."

claude -p "$(cat ${CLAUDE_PLUGIN_ROOT}/agents/02-architect.md)

---
## 产品规格
$(cat .web-app-builder/product-spec.md)"

if [ ! -f ".web-app-builder/architecture.md" ]; then
  echo "❌ 架构设计失败：未生成 architecture.md"
  exit 1
fi
echo "✅ 架构设计完成"
```

### 阶段 3：任务拆解

```bash
echo "📋 [阶段3] 启动任务拆解师..."

claude -p "$(cat ${CLAUDE_PLUGIN_ROOT}/agents/03-decomposer.md)

---
## 产品规格
$(cat .web-app-builder/product-spec.md)

## 架构方案
$(cat .web-app-builder/architecture.md)"

if [ ! -f ".web-app-builder/feature_list.json" ] || [ ! -f ".web-app-builder/task-list.json" ]; then
  echo "❌ 任务拆解失败"
  exit 1
fi

# 读取总 Sprint 数，更新 build-state.json
TOTAL_SPRINTS=$(python3 -c "import json; d=json.load(open('.web-app-builder/task-list.json')); print(len(d['sprints']))")
python3 -c "
import json
from datetime import datetime, timezone
s = json.load(open('.web-app-builder/build-state.json'))
s['current_phase'] = 'DEVELOPING'
s['current_sprint'] = 1
s['total_sprints'] = $TOTAL_SPRINTS
s['started_at'] = datetime.now(timezone.utc).isoformat()
s['updated_at'] = datetime.now(timezone.utc).isoformat()
json.dump(s, open('.web-app-builder/build-state.json','w'), ensure_ascii=False, indent=2)
"
echo "✅ 任务拆解完成，共 $TOTAL_SPRINTS 个 Sprint"
```

### 阶段 4：Ralph Loop

```bash
echo "🔄 [阶段4] 进入 Ralph Loop..."

# 循环处理每个 PENDING Sprint
while true; do
  # 找到下一个 PENDING Sprint
  SPRINT_ID=$(python3 -c "
import json
tasks = json.load(open('.web-app-builder/task-list.json'))
pending = [s for s in tasks['sprints'] if s['status'] == 'PENDING']
print(pending[0]['sprint_id'] if pending else -1)
")

  if [ "$SPRINT_ID" = "-1" ]; then
    echo "🎉 所有 Sprint 已完成！"
    break
  fi

  SPRINT_NAME=$(python3 -c "
import json
tasks = json.load(open('.web-app-builder/task-list.json'))
sprint = [s for s in tasks['sprints'] if s['sprint_id'] == $SPRINT_ID][0]
print(sprint['name'])
")

  REVERT_COUNT=$(python3 -c "
import json
tasks = json.load(open('.web-app-builder/task-list.json'))
sprint = [s for s in tasks['sprints'] if s['sprint_id'] == $SPRINT_ID][0]
print(sprint.get('revert_count', 0))
")

  # 连续失败超限，请求人工介入
  if [ "$REVERT_COUNT" -ge 3 ]; then
    echo "⚠️  Sprint $SPRINT_ID 已连续失败 $REVERT_COUNT 次，请求人工介入"
    python3 -c "
import json
from datetime import datetime, timezone
s = json.load(open('.web-app-builder/build-state.json'))
s['needs_human_intervention'] = True
s['logs'].append(f'$(date -u +%Y-%m-%dT%H:%M:%SZ) [主控] Sprint $SPRINT_ID 连续失败 $REVERT_COUNT 次，已暂停')
json.dump(s, open('.web-app-builder/build-state.json','w'), ensure_ascii=False, indent=2)
"
    echo "请检查 .web-app-builder/sprints/$SPRINT_ID/ 中的报告，修复后运行 /build-resume 继续"
    exit 1
  fi

  echo ""
  echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
  echo "▶  Sprint $SPRINT_ID「$SPRINT_NAME」（第 $((REVERT_COUNT+1)) 次尝试）"
  echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

  # 准备拒绝反馈（如有上一轮的）
  REJECTION_FEEDBACK=""
  if [ -f ".web-app-builder/sprints/$SPRINT_ID/rejection-feedback.md" ]; then
    REJECTION_FEEDBACK=$(cat .web-app-builder/sprints/$SPRINT_ID/rejection-feedback.md)
  fi

  mkdir -p .web-app-builder/sprints/$SPRINT_ID

  # ── 开发阶段 ──────────────────────────────
  echo "💻 [Sprint $SPRINT_ID] 启动开发者..."
  python3 -c "
import json
tasks = json.load(open('.web-app-builder/task-list.json'))
for s in tasks['sprints']:
    if s['sprint_id'] == $SPRINT_ID:
        s['status'] = 'IN_PROGRESS'
        break
json.dump(tasks, open('.web-app-builder/task-list.json','w'), ensure_ascii=False, indent=2)
"

  claude -p "$(cat ${CLAUDE_PLUGIN_ROOT}/agents/04-developer.md)

---
## 当前 Sprint
$(python3 -c "import json; tasks=json.load(open('.web-app-builder/task-list.json')); sprint=[s for s in tasks['sprints'] if s['sprint_id']==$SPRINT_ID][0]; print(json.dumps(sprint, ensure_ascii=False, indent=2))")

## 架构方案（必须遵守）
$(cat .web-app-builder/architecture.md)

## 接口契约
$(cat .web-app-builder/api-contract.md)

## 上一轮验收失败反馈（如有）
$REJECTION_FEEDBACK"

  # 验证开发产出
  if [ ! -f ".web-app-builder/sprints/$SPRINT_ID/dev-complete.json" ]; then
    echo "❌ 开发阶段未正常完成"
    continue
  fi
  echo "✅ 开发完成"

  # ── 代码审查 ──────────────────────────────
  echo "🔍 [Sprint $SPRINT_ID] 启动代码审查员..."

  claude -p "$(cat ${CLAUDE_PLUGIN_ROOT}/agents/05-reviewer.md)

---
## 当前 Sprint
$(python3 -c "import json; tasks=json.load(open('.web-app-builder/task-list.json')); sprint=[s for s in tasks['sprints'] if s['sprint_id']==$SPRINT_ID][0]; print(json.dumps(sprint, ensure_ascii=False, indent=2))")

## 架构方案
$(cat .web-app-builder/architecture.md)

## 接口契约
$(cat .web-app-builder/api-contract.md)

## 开发产出摘要
$(cat .web-app-builder/sprints/$SPRINT_ID/dev-complete.json)"

  REVIEW_VERDICT=$(python3 -c "
import json, sys
try:
    r = json.load(open('.web-app-builder/sprints/$SPRINT_ID/review-result.json'))
    print(r.get('verdict', 'UNKNOWN'))
except:
    print('UNKNOWN')
")

  if [ "$REVIEW_VERDICT" != "APPROVED" ]; then
    echo "❌ 代码审查不通过，重新开发..."
    python3 -c "
import json
tasks = json.load(open('.web-app-builder/task-list.json'))
for s in tasks['sprints']:
    if s['sprint_id'] == $SPRINT_ID:
        s['status'] = 'PENDING'
        s['revert_count'] = s.get('revert_count', 0) + 1
        break
json.dump(tasks, open('.web-app-builder/task-list.json','w'), ensure_ascii=False, indent=2)
"
    continue
  fi
  echo "✅ 代码审查通过"

  # ── Playwright 测试 ──────────────────────────────
  echo "🧪 [Sprint $SPRINT_ID] 执行 Playwright 端到端测试..."

  # 确保应用正在运行
  if ! curl -sf http://localhost:3000 > /dev/null 2>&1; then
    echo "⚠️  前端未就绪，尝试启动..."
    bash .web-app-builder/start-dev.sh &
    sleep 5
  fi

  # 执行开发者编写的测试文件
  TEST_FILE=".web-app-builder/tests/sprint-${SPRINT_ID}.spec.ts"
  if [ ! -f "$TEST_FILE" ]; then
    echo "❌ 测试文件不存在：$TEST_FILE"
    # 标记为需要开发者补写测试
    python3 -c "
import json
tasks = json.load(open('.web-app-builder/task-list.json'))
for s in tasks['sprints']:
    if s['sprint_id'] == $SPRINT_ID:
        s['status'] = 'PENDING'
        s['revert_count'] = s.get('revert_count', 0) + 1
        break
json.dump(tasks, open('.web-app-builder/task-list.json','w'), ensure_ascii=False, indent=2)
cat > .web-app-builder/sprints/$SPRINT_ID/rejection-feedback.md << FBEOF
## 上一轮失败原因
Playwright 测试文件缺失：$TEST_FILE
开发者必须在 .web-app-builder/tests/ 目录下创建 sprint-${SPRINT_ID}.spec.ts
FBEOF
"
    continue
  fi

  # 运行测试，输出 JSON 报告
  cd .web-app-builder && \
    npx playwright test tests/sprint-${SPRINT_ID}.spec.ts \
      --reporter=json \
      --output=sprints/${SPRINT_ID}/test-results \
      2>&1 | tee sprints/${SPRINT_ID}/playwright-output.txt
  PW_EXIT=$?
  cd ..

  # 解析测试结果
  python3 << PYEOF
import json, re, sys

output = open('.web-app-builder/sprints/$SPRINT_ID/playwright-output.txt').read()

# 尝试从输出末尾解析 JSON 报告
try:
    lines = output.strip().split('\n')
    for line in reversed(lines):
        try:
            report = json.loads(line)
            if 'stats' in report:
                stats = report['stats']
                result = {
                    'sprint_id': $SPRINT_ID,
                    'passed': stats.get('expected', 0),
                    'failed': stats.get('unexpected', 0),
                    'total': stats.get('total', 0),
                    'verdict': 'PASSED' if stats.get('unexpected', 0) == 0 else 'FAILED',
                    'failures': []
                }
                # 收集失败详情
                for suite in report.get('suites', []):
                    for spec in suite.get('specs', []):
                        for test in spec.get('tests', []):
                            if test.get('status') != 'expected':
                                result['failures'].append({
                                    'title': spec.get('title'),
                                    'error': test.get('results', [{}])[0].get('error', {}).get('message', '')
                                })
                json.dump(result, open('.web-app-builder/sprints/$SPRINT_ID/test-report.json', 'w'), ensure_ascii=False, indent=2)
                print(f"测试结果：{result['passed']} 通过，{result['failed']} 失败")
                sys.exit(0)
        except:
            continue
except Exception as e:
    pass

# 回退：根据退出码判断
result = {
    'sprint_id': $SPRINT_ID,
    'verdict': 'PASSED' if $PW_EXIT == 0 else 'FAILED',
    'passed': 0, 'failed': 0 if $PW_EXIT == 0 else 1,
    'failures': [] if $PW_EXIT == 0 else [{'title': '测试执行失败', 'error': '请查看 playwright-output.txt'}]
}
json.dump(result, open('.web-app-builder/sprints/$SPRINT_ID/test-report.json', 'w'), ensure_ascii=False, indent=2)
PYEOF

  TEST_VERDICT=$(python3 -c "import json; print(json.load(open('.web-app-builder/sprints/$SPRINT_ID/test-report.json'))['verdict'])")

  if [ "$TEST_VERDICT" != "PASSED" ]; then
    echo "❌ Playwright 测试失败，重新开发..."
    # 将失败信息写入反馈文件
    python3 << FBEOF
import json
report = json.load(open('.web-app-builder/sprints/$SPRINT_ID/test-report.json'))
failures = report.get('failures', [])
feedback = "## 上一轮 Playwright 测试失败详情\n\n"
for f in failures:
    feedback += f"### ❌ {f.get('title', '未知测试')}\n"
    feedback += f"错误：{f.get('error', '')}\n\n"
open('.web-app-builder/sprints/$SPRINT_ID/rejection-feedback.md', 'w').write(feedback)

# 重置 Sprint 状态
tasks = json.load(open('.web-app-builder/task-list.json'))
for s in tasks['sprints']:
    if s['sprint_id'] == $SPRINT_ID:
        s['status'] = 'PENDING'
        s['revert_count'] = s.get('revert_count', 0) + 1
        break
json.dump(tasks, open('.web-app-builder/task-list.json', 'w'), ensure_ascii=False, indent=2)
FBEOF
    continue
  fi
  echo "✅ Playwright 测试全部通过"

  # ── 产品验收 ──────────────────────────────
  echo "🎯 [Sprint $SPRINT_ID] 启动产品验收官..."

  claude -p "$(cat ${CLAUDE_PLUGIN_ROOT}/agents/06-acceptor.md)

---
## 当前 Sprint
$(python3 -c "import json; tasks=json.load(open('.web-app-builder/task-list.json')); sprint=[s for s in tasks['sprints'] if s['sprint_id']==$SPRINT_ID][0]; print(json.dumps(sprint, ensure_ascii=False, indent=2))")

## 产品规格
$(cat .web-app-builder/product-spec.md)

## Playwright 测试报告
$(cat .web-app-builder/sprints/$SPRINT_ID/test-report.json)"

  ACCEPT_VERDICT=$(python3 -c "
import json, sys
try:
    r = json.load(open('.web-app-builder/sprints/$SPRINT_ID/acceptance-result.json'))
    print(r.get('verdict', 'UNKNOWN'))
except:
    print('UNKNOWN')
")

  if [ "$ACCEPT_VERDICT" = "ACCEPTED" ]; then
    echo "✅ Sprint $SPRINT_ID 验收通过！"
    python3 -c "
import json
from datetime import datetime, timezone
tasks = json.load(open('.web-app-builder/task-list.json'))
for s in tasks['sprints']:
    if s['sprint_id'] == $SPRINT_ID:
        s['status'] = 'ACCEPTED'
        s['accepted_at'] = datetime.now(timezone.utc).isoformat()
        break
json.dump(tasks, open('.web-app-builder/task-list.json','w'), ensure_ascii=False, indent=2)

# 更新 feature_list passes
features = json.load(open('.web-app-builder/feature_list.json'))
for f in features:
    if f.get('sprint') == $SPRINT_ID:
        f['passes'] = True
json.dump(features, open('.web-app-builder/feature_list.json','w'), ensure_ascii=False, indent=2)
"
  else
    echo "❌ Sprint $SPRINT_ID 验收不通过，重新开发..."
    # 读取验收失败原因，写入反馈
    python3 << FBEOF
import json
try:
    r = json.load(open('.web-app-builder/sprints/$SPRINT_ID/acceptance-result.json'))
    issues = r.get('blocking_issues', [])
    feedback = "## 上一轮产品验收失败详情\n\n"
    for issue in issues:
        feedback += f"- {issue}\n"
    open('.web-app-builder/sprints/$SPRINT_ID/rejection-feedback.md', 'w').write(feedback)
except:
    open('.web-app-builder/sprints/$SPRINT_ID/rejection-feedback.md', 'w').write("## 上一轮验收失败，原因未知")

tasks = json.load(open('.web-app-builder/task-list.json'))
for s in tasks['sprints']:
    if s['sprint_id'] == $SPRINT_ID:
        s['status'] = 'PENDING'
        s['revert_count'] = s.get('revert_count', 0) + 1
        break
json.dump(tasks, open('.web-app-builder/task-list.json','w'), ensure_ascii=False, indent=2)
FBEOF
  fi

done  # Ralph Loop 结束
```

### 阶段 5：生成最终报告

```bash
echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "🎉  构建完成！"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

python3 << 'EOF'
import json

features = json.load(open('.web-app-builder/feature_list.json'))
tasks = json.load(open('.web-app-builder/task-list.json'))

total = len(features)
passed = sum(1 for f in features if f['passes'])

print(f"📊 功能完成率：{passed}/{total} ({passed/total*100:.0f}%)")
print()
for sprint in tasks['sprints']:
    sprint_features = [f for f in features if f.get('sprint') == sprint['sprint_id']]
    sprint_passed = sum(1 for f in sprint_features if f['passes'])
    icon = "✅" if sprint['status'] == 'ACCEPTED' else "❌"
    print(f"  {icon} Sprint {sprint['sprint_id']}「{sprint['name']}」"
          f" {sprint_passed}/{len(sprint_features)} 功能通过")
EOF

python3 -c "
import json
from datetime import datetime, timezone
s = json.load(open('.web-app-builder/build-state.json'))
s['current_phase'] = 'DONE'
s['updated_at'] = datetime.now(timezone.utc).isoformat()
s['logs'].append(f'$(date -u +%Y-%m-%dT%H:%M:%SZ) [主控] 构建完成')
json.dump(s, open('.web-app-builder/build-state.json','w'), ensure_ascii=False, indent=2)
"

echo ""
echo "🚀 应用正在运行："
echo "   前端：http://localhost:3000"
echo "   后端：http://localhost:8080"
```
