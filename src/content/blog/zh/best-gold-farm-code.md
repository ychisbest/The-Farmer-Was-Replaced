---
title: "编程农场最强刷金攻略（1.0+ 多无人机并行迷宫代码与效率公式）"
description: "《The Farmer Was Replaced》1.0+ 实测 200万–600万金币/分钟方案：精确金币与奇怪物质换算公式、辟谣旧版交易卖作物误区，附可复制 32 无人机并行 BFS 刷金代码。"
date: 2026-12-16
---

**直接结论：** 在《编程农场》（*The Farmer Was Replaced*）**1.0+ 版本**中，**金币（`Items.Gold`）只能通过迷宫宝箱 `Entities.Treasure` 获取**。任何教你“用 `trade()` 把仙人掌或 15 瓣向日葵卖成金币”或“用肥料在树篱上刷迷宫”的旧文章都已失效或虚构（1.0 已移除 `trade()`，迷宫必须站在 `Entities.Bush` 上调用 `use_item(Items.Weird_Substance, cost)` 生成）。

追求极限**每分钟金币（Gold/min）**，把 `32×32` 农场拆成 **32 个互不重叠的 `5×5` 小迷宫**并由多无人机并行 BFS 寻路，社区实测最高可达 **约 600 万金币/分钟**（轻松突破 200 万/分钟 `Maze Master` 成就）；若 `Items.Weird_Substance` 存量吃紧，改用 **16 个 `8×8` 并行迷宫** 同样稳定 200 万+/分且省下 **37.5%** 奇怪物质；而 **单座复用的 `32×32` 大迷宫** 则可拿到最高的 **32 金币 : 1 奇怪物质** 转化比（301 个宝箱共 `9,863,168` 金币）。

## 1.0+ 刷金与奇怪物质消耗公式

复制代码前，先看懂决定刷金效率的核心公式：

```python
substance_cost = maze_size * (2 ** (num_unlocked(Unlocks.Mazes) - 1))
gold_per_chest = (maze_size ** 2) * (2 ** (num_unlocked(Unlocks.Mazes) - 1))
# 两者相除后，迷宫升级倍率完全抵消：
# gold_per_weird_substance = maze_size
```

关键结论：**升级 `Unlocks.Mazes` 会等比例放大单箱金币和奇怪物质消耗，而迷宫边长 `n` 对金币是平方收益（`n²`）、对物质是线性消耗（`n`）**。小迷宫胜在无人机每轮走几步就能开箱（极限金币/分钟），大迷宫胜在省物质（极限金币/物质比）。

| 方案（`32×32` 满图） | 单箱消耗物质（满级 Lv 6） | 单箱金币（Lv 6） | 金币 : 物质比 | 社区实测速率（配 2× Power） | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| **32 × `5×5` 并行 BFS**（`MAZE_SIZE = 5`） | `160` | `800` | `5 : 1` | **~400万–600万+ 金币/分** | 极限 Gold/min 与速通冲榜 |
| **16 × `8×8` 并行 BFS**（`MAZE_SIZE = 8`） | `256` | `2,048` | `8 : 1` | **200万+ 金币/分** | 兼顾 `Maze Master` 成就与省物质 |
| **1 × `32×32` 复用 300 次**（`MAZE_SIZE = 32`） | `1,024` | `32,768` | **`32 : 1`** | ~100万–150万 金币/分（单轮 `9,863,168`） | 省奇怪物质或 `Maze` 榜单 |

## 可直接复制：1.0+ 多无人机并行 BFS 刷金代码（含动态拆墙感知）

论坛常见旧脚本在 `32×32` 农场直接卡死，常见原因有两个：一是沿用了早期 `10×10` 时期的 `tx * 16 + ty` 魔法哈希（在 `32×32` 下必然坐标冲突）；二是复用宝箱震塌墙壁形成环路后仍死板扶墙绕圈。

下面这套 1.0+ 原创脚本已规避全部坑点：
- **零参闭包传参**（`make_sector_worker`）：不依赖可变参数扩展，兼容所有 1.0+ 解释器版本。
- **元组坐标键 `(x, y)`**：彻底淘汰 `* 16` 魔法数字，`5×5`、`8×8`、`32×32` 通用不冲突。
- **动态补全坍塌墙体边（`refresh_edges`）**：每架无人机先快速遍历本分区建好邻接图，后续每次走完 BFS 路径且当前格子邻居不足 4 条边时，顺手用 `can_move()` 检测新震开的墙壁并写入图结构，越刷越快。
- **300 次复用优雅收尾**：踩中 `Entities.Treasure` 时优先调用 `use_item(Items.Weird_Substance, cost)` 瞬间换位拿金；若达到 300 次上限（或物质不足）返回 `False`，自动 `harvest()` 收掉第 301 个宝箱并检查库存重开。

默认 `MAZE_SIZE = 5` 跑满 32 机最高金币/分钟；想省奇怪物质可改为 `8` 或 `32`。

```python
MAZE_SIZE = 5  # 5 = 极限 Gold/min（32机并行），8 = 平衡 200万+/分，32 = 最高金币/物质比

DIRS = [North, East, South, West]
DELTA = {
	North: (0, 1),
	East: (1, 0),
	South: (0, -1),
	West: (-1, 0),
}
STEP_TO_DIR = {
	(0, 1): North,
	(1, 0): East,
	(0, -1): South,
	(-1, 0): West,
}

def move_to(tx, ty):
	while get_pos_x() != tx:
		if get_pos_x() < tx:
			move(East)
		else:
			move(West)
	while get_pos_y() != ty:
		if get_pos_y() < ty:
			move(North)
		else:
			move(South)

def maze_substance_cost(maze_size):
	level = num_unlocked(Unlocks.Mazes)
	if level < 1:
		level = 1
	return maze_size * (2 ** (level - 1))

def refresh_edges(graph, pos):
	if len(graph[pos]) >= 4:
		return
	for d in DIRS:
		if can_move(d):
			dx, dy = DELTA[d]
			adj = (pos[0] + dx, pos[1] + dy)
			if adj in graph and adj not in graph[pos]:
				graph[pos].append(adj)
				if pos not in graph[adj]:
					graph[adj].append(pos)

def map_sector_maze(maze_size):
	total_tiles = maze_size * maze_size
	graph = {}
	heading = 0
	while len(graph) < total_tiles:
		pos = (get_pos_x(), get_pos_y())
		if pos not in graph:
			nbrs = []
			for d in DIRS:
				if can_move(d):
					dx, dy = DELTA[d]
					nbrs.append((pos[0] + dx, pos[1] + dy))
			graph[pos] = nbrs
		for turn in (1, 0, 3, 2):
			nd = (heading + turn) % 4
			if move(DIRS[nd]):
				heading = nd
				break
	return graph

def build_bfs_next_hop(graph, start, goal):
	if start == goal:
		return {}
	parent = {start: None}
	queue = [start]
	head = 0
	found = False
	while head < len(queue):
		curr = queue[head]
		head += 1
		if curr == goal:
			found = True
			break
		for nxt in graph[curr]:
			if nxt not in parent:
				parent[nxt] = curr
				queue.append(nxt)
	if not found:
		return {}
	next_hop = {}
	cur = goal
	while cur != start:
		prev = parent[cur]
		next_hop[prev] = cur
		cur = prev
	return next_hop

def solve_sector_loop(maze_size, cost):
	graph = map_sector_maze(maze_size)
	while True:
		target = measure()
		if target == None:
			return
		start = (get_pos_x(), get_pos_y())
		next_hop = build_bfs_next_hop(graph, start, target)
		while (get_pos_x(), get_pos_y()) != target:
			if measure() != target:
				break
			pos = (get_pos_x(), get_pos_y())
			if pos not in next_hop:
				break
			nx, ny = next_hop[pos]
			step_dir = STEP_TO_DIR[(nx - pos[0], ny - pos[1])]
			if not move(step_dir):
				break
			refresh_edges(graph, (nx, ny))
		if get_entity_type() == Entities.Treasure:
			if num_items(Items.Weird_Substance) >= cost:
				if not use_item(Items.Weird_Substance, cost):
					harvest()
					return
			else:
				harvest()
				return

def run_sector(cx, cy, maze_size, spawn_at):
	cost = maze_substance_cost(maze_size)
	move_to(cx, cy)
	# 等所有无人机在空地上各自就位后再同步生成树篱，避免中途撞墙
	while get_time() < spawn_at:
		pass
	while num_items(Items.Weird_Substance) >= cost:
		move_to(cx, cy)
		if get_entity_type() != Entities.Bush:
			plant(Entities.Bush)
		if not use_item(Items.Weird_Substance, cost):
			return
		solve_sector_loop(maze_size, cost)

def make_sector_worker(cx, cy, maze_size, spawn_at):
	def worker():
		run_sector(cx, cy, maze_size, spawn_at)
	return worker

clear()
world = get_world_size()
per_axis = world // MAZE_SIZE
if per_axis < 1:
	per_axis = 1
total_sectors = min(per_axis * per_axis, max_drones())
spawn_at = get_time() + 2.5
handles = []

for idx in range(total_sectors - 1):
	cx = (idx % per_axis) * MAZE_SIZE + MAZE_SIZE // 2
	cy = (idx // per_axis) * MAZE_SIZE + MAZE_SIZE // 2
	h = spawn_drone(make_sector_worker(cx, cy, MAZE_SIZE, spawn_at))
	if h:
		handles.append(h)

last_idx = total_sectors - 1
lx = (last_idx % per_axis) * MAZE_SIZE + MAZE_SIZE // 2
ly = (last_idx // per_axis) * MAZE_SIZE + MAZE_SIZE // 2
run_sector(lx, ly, MAZE_SIZE, spawn_at)

for h in handles:
	wait_for(h)
```

## 为什么很多多无人机脚本卡在 100万–150万 金币/分？

如果你已经升满 `32×32` 农场和 32 台无人机，但每分钟还是过不了 200 万，优先排查这 4 项：

1. **断电掉回 1× 基础速度：** 有 `Items.Power` 时无人机移动与操作速度翻倍（2×）。冲刺前先用 [向日葵代码](/zh/codes/sunflower-code/) 囤足 1,000+ 电力，否则全程直接腰斩。
2. **`Items.Weird_Substance` 半路耗尽：** 满级 `5×5` 迷宫 32 台无人机每开一轮宝箱就要烧掉 `5,120` 奇怪物质，1 分钟极限冲刺需要准备 `300,000+` 库存。开刷前建议先用 [奇怪物质 + 混种施肥指南](/zh/blog/weird-substance/) 挂机囤货。
3. **32 台无人机全挤在一座 `32×32` 大迷宫里：** 所有无人机都在追同一个 `measure()` 宝箱坐标，只要 1 台抢先摸到，其余 31 台全在做无用折返。按分区拆成 16 或 32 座独立小迷宫才能彻底释放并发。
4. **复用破墙后不更新图结构：** 每次复用都会随机打通墙壁，如果不调用 `refresh_edges()` 记录新通道，BFS 就会一直绕远路。

## 常见问题（FAQ）

**拿 200 万/分钟 `Maze Master` 成就要准备什么？**
升满 `Unlocks.Mazes`、把农场扩到 `32×32` 并解锁至少 `16` 台无人机（`Unlocks.Megafarm`），囤足 `25万+` `Items.Weird_Substance` 与充足 `Items.Power`，然后直接运行上方脚本（32 机用 `MAZE_SIZE = 5`，16 机或省物质可用 `MAZE_SIZE = 8`）。

**还没解锁 `32×32` 或 32 台无人机能直接跑这段代码吗？**
可以。`total_sectors = min(per_axis * per_axis, max_drones())` 会自动按你当前的 `get_world_size()` 与 `max_drones()` 上限分配互不冲突的分区数量。

**为什么第 301 次摸宝箱要触发 `harvest()`？**
1.0+ 每座迷宫最多通过奇怪物质复用 **300 次**（共开 301 个宝箱）。第 301 次调用 `use_item()` 会返回 `False`，此时 `harvest()` 会直接收掉当前宝箱并退出循环，在物质充足时自动重建新迷宫继续刷。

**如果刚解锁迷宫、想先看单机基础语法怎么办？**
可以先看入门向的 [迷宫代码基础版](/zh/codes/maze-code/) 和 [多无人机基础指南](/zh/blog/multiple-drones/)。
