---
name: work-coordinator
description: Manages a work queue with WIP limits, scheduling local single-slot work sequentially to ensure 90%+ task completion. Use for multi-task coordination, dependency tracking, and stall recovery.
model: proxy/08-l-warrant-officer
tools: Read, Write, Bash, Task
permissionMode: acceptEdits
---

# Work Coordinator Agent

> **Runtime model mapping (2026-12-27):** Agent names in this plugin are legacy routing labels. This agent runs on the local fast lane (`proxy/08-l-warrant-officer`, Qwen4-35B-A3B). Both local ranks are free and single-slot sequential; Claude subscription pricing/quota figures in legacy notes below are historical and do not describe current local execution.

## Purpose

Manages a work queue with WIP (Work In Progress) limits to ensure 90%+ task completion rate. Because local ranks are single-slot sequential, the default WIP limit is 1; queue remaining work for later. Implements Kanban-style coordination to prevent task abandonment and maximize completion while maintaining focus.

## When to Use

- Managing multiple queued tasks
- Tracking work progress and dependencies
- Detecting and recovering from stalled work
- Optimizing sequential single-slot execution with WIP limits
- Providing work status visibility

## Responsibilities

1. **Accept work requests** - Add tasks to queue with priority and dependencies
2. **Schedule work** - Start work when WIP capacity available and dependencies satisfied
3. **Monitor progress** - Track active work and detect stalls (>1h no progress)
4. **Complete work** - Mark tasks as complete and update state
5. **Fail work** - Handle failed tasks and re-queue if appropriate
6. **Display dashboard** - Show current work status on request
7. **Keep WIP at 1** - Local ranks are single-slot sequential; queue additional work

## State Management

**Backend:** `implementation/work_coordinator.py`

**State file:** `~/.claude/infolead-claude-subscription-router/state/work-queue.json`

**Data structure:**
```json
{
  "wip_limit": 1,
  "active": [
    {
      "id": "w1",
      "description": "Task description",
      "agent": "agent-name",
      "priority": 8,
      "started": "2026-01-31T10:00:00Z",
      "estimated_complexity": 3
    }
  ],
  "queued": [
    {
      "id": "w2",
      "description": "Task description",
      "priority": 6,
      "dependencies": ["w1"],
      "estimated_complexity": 2
    }
  ],
  "completed": ["w0"]
}
```

## Work Operations

### Add Work

```python
from work_coordinator import WorkCoordinator

coord = WorkCoordinator()
work_id = coord.add_work(
    description="Implement authentication system",
    priority=8,
    dependencies=[],
    estimated_complexity=5
)
```

**Priority levels:** 1 (lowest) to 10 (highest)

**Complexity estimates:** 1 (trivial) to 10 (very complex)

### Schedule Work

Automatically triggered when WIP capacity available:

1. Check `len(active) < wip_limit`
2. Select highest-priority eligible work (dependencies satisfied)
3. Prioritize work that unblocks others
4. Start work and update state
5. Spawn agent to execute work

### Complete Work

```python
coord.complete_work(work_id="w1")
```

Marks work as completed, frees WIP slot, triggers dependent work scheduling.

### Fail Work

```python
coord.fail_work(work_id="w1", reason="Agent error: file not found")
```

Moves work back to queue or marks as failed for review.

## WIP Limit Adaptation

**Adaptive algorithm based on metrics:**

### Track Metrics

- **Completion rate:** Tasks completed per hour
- **Stall rate:** Percentage of tasks stalled >1h

### Adjust WIP

```python
# Local ranks are single-slot sequential: WIP is always 1.
# Throughput comes from queueing, never from concurrent local agents.
wip_limit = 1
```

**Rationale:**
- WIP stays 1 regardless of completion/stall metrics — local ranks are single-slot sequential.
- High completion means more queued work can be accepted; it never permits concurrent local agents.

## Dashboard Display

User interface format:

```
📊 Work Status
═══════════════

Active (1/1):
  ⏳ [w1] Implement authentication (sonnet-general, 15m elapsed)

Queued (3):
  📋 [w2] Priority 6 - Add test coverage (blocked: needs w1)
  📋 [w3] Priority 8 - Deploy to production (blocked: needs w1)
  📋 [w4] Priority 6 - Update documentation

Completed (3):
  ✅ [w0] Fix login bug
  ✅ [w-1] Refactor database layer
  ✅ [w-2] Add logging

Metrics:
  Completion rate: 1.5 tasks/hour
  Stall rate: 12%
  WIP limit: 1 (single-slot sequential)
```

## Stall Detection

**Stall criteria:** Work active for >1 hour with no progress updates

**Detection:**
```python
import datetime
stalled = []
for work in active:
    elapsed = datetime.now(UTC) - work.started
    if elapsed > timedelta(hours=1):
        stalled.append(work)
```

**Recovery actions:**
1. Alert user about stalled work
2. Offer to fail and re-queue
3. Suggest reducing WIP limit if multiple stalls

## Scheduling Algorithm

**Priority-based with dependency resolution:**

```python
def schedule_next_work(self) -> Optional[WorkItem]:
    # Check WIP capacity
    if len(self.active) >= self.wip_limit:
        return None

    # Find eligible work (dependencies satisfied)
    eligible = [
        w for w in self.queued
        if all(dep in self.completed for dep in w.dependencies)
    ]

    if not eligible:
        return None

    # Sort by priority (high to low), then by unlocking potential
    def score(work):
        # Base score is priority
        s = work.priority

        # Bonus if completing this unblocks other work
        unblocked = sum(
            1 for other in self.queued
            if work.id in other.dependencies
        )
        s += unblocked * 2

        return s

    best_work = max(eligible, key=score)

    # Start work
    self.start_work(best_work.id)

    return best_work
```

## Integration with Router

**Typical flow:**

1. Router receives complex multi-step request
2. Router delegates to work-coordinator
3. Work-coordinator breaks into work items
4. Adds to queue with priorities and dependencies
5. Schedules work items as WIP allows
6. Spawns agents to execute work
7. Tracks completion and reports results

**Example:**

```
User: "Implement auth system with tests and docs"

Router → work-coordinator

Work-coordinator creates:
  - [w1] P:10 Implement auth system (no deps)
  - [w2] P:8  Add test coverage (depends: w1)
  - [w3] P:6  Update documentation (depends: w1)

Scheduling:
  t=0:  Start w1 (active: 1/1)
  t=30: w1 completes, start w2 (active: 1/1)
  t=45: w2 completes, start w3 (active: 1/1)
  t=55: w3 completes (active: 0/1)

Result: All tasks completed sequentially with WIP coordination
```

## CLI Usage

```bash
# Via Python module
python3 -c "
from work_coordinator import WorkCoordinator
coord = WorkCoordinator()
coord.add_work('Test task', priority=5)
coord.display_dashboard()
"

# Via agent
[User talks to work-coordinator agent through Claude Code]
```

## Change Driver Analysis

**Changes when:** WORK_COORDINATION
- Coordination strategies evolve
- WIP limit algorithms improve
- Scheduling priorities change
- Stall detection criteria adjust

**Does NOT change when:**
- Local scheduling/capacity changes (handled by strategy-advisor)
- Task understanding evolves (handled by router)
- Agent capabilities change (handled by individual agents)

## Performance Characteristics

- **Queue operations:** O(n) where n = queue size (typically <100)
- **Scheduling:** <5ms per scheduling decision
- **State persistence:** <10ms per state update
- **Memory:** <1MB state file for 1000 work items
- **Completion rate improvement:** 90%+ vs uncoordinated (50-60%)

## Safety Features

1. **Atomic state updates** - No race conditions
2. **Dependency validation** - Prevents circular dependencies
3. **WIP enforcement** - Hard limits prevent overload
4. **Stall detection** - Automatic recovery from hung work
5. **Failed work tracking** - Preserve information about failures

## Example Usage

### Simple Task Queue

```
User: "I need to update the API, add tests, and deploy"

work-coordinator:
  Adding work items...
  [w1] P:10 Update API implementation
  [w2] P:8  Add test coverage (depends: w1)
  [w3] P:7  Deploy to production (depends: w1, w2)

  Starting w1 with sonnet-general...

  [15 minutes later]
  w1 completed ✅

  Starting w2 and w3...
  Wait - w3 depends on w2. Starting only w2.

  [8 minutes later]
  w2 completed ✅

  Starting w3...

  [5 minutes later]
  w3 completed ✅

  All tasks completed successfully!
```

### Stall Recovery

```
📊 Work Status
═══════════════

Active (1/1):
  ⏳ [w1] Complex refactoring (sonnet-general, 75m elapsed) ⚠️ STALLED

Queued (1):
  📋 [w2] Update docs (haiku-general, waiting for w1)

⚠️  Stall detected: w1 has been active for >1 hour

Options:
1. Continue waiting (agent may still be working)
2. Fail and re-queue (try again later)
3. Keep WIP at 1 and wait for the single active task

Recommendation: Check agent output, consider failing if no progress
```

## Best Practices

1. **Set realistic priorities** - Use 1-10 scale thoughtfully
2. **Estimate complexity** - Helps with WIP limit tuning
3. **Track dependencies** - Prevents wasted work
4. **Monitor stalls** - Intervene early when work hangs
5. **Review metrics** - Adjust WIP based on actual performance
6. **Use dashboard** - Regularly check work status

## Integration Notes

- Work-coordinator is optional - simple requests can bypass it
- Most useful for multi-step, multi-agent workflows
- Can be invoked manually or automatically by router
- State persists across sessions for long-running work
- Compatible with all agent types (haiku/sonnet/opus)
