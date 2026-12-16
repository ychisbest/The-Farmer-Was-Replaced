---
title: "Best Gold Farm in The Farmer Was Replaced (1.0+ Multi-Drone Code & Math)"
description: "Hit 2M–6M Gold/min in The Farmer Was Replaced 1.0+: exact Gold-per-Substance math, why Cacti/Sunflowers cannot be traded for Gold, and copy-paste 32-drone parallel BFS maze code."
date: 2026-12-16
---

**Direct verdict:** In *The Farmer Was Replaced* **1.0+**, **`Items.Gold` comes exclusively from Maze `Entities.Treasure`**. Ignore outdated or AI-copied guides claiming you can sell Sorted Cacti or 15-Petal Sunflowers for Gold via `trade()` (`trade()` was removed in 1.0) or spawn mazes with Fertilizer on Hedges (mazes spawn via `use_item(Items.Weird_Substance, cost)` on `Entities.Bush`).

For raw **Gold per minute**, splitting a `32×32` farm into **32 independent `5×5` mazes** with parallel BFS drones reaches **up to ~6M Gold/min** in community benchmarks — clearing the **2M Gold/min (`Maze Master`) achievement** with room to spare. If `Items.Weird_Substance` is your bottleneck, **16 parallel `8×8` mazes** still clear 2M+ Gold/min while cutting substance burn per Gold by **37.5%**, and a **single reused `32×32` maze** squeezes the maximum **32 Gold per 1 Weird Substance** (`9,863,168 Gold` across 301 chests).

## Exact 1.0+ Gold & Weird Substance Formulas

Before copying any script, look at the two formulas that control every Gold farm in 1.0+:

```python
substance_cost = maze_size * (2 ** (num_unlocked(Unlocks.Mazes) - 1))
gold_per_chest = (maze_size ** 2) * (2 ** (num_unlocked(Unlocks.Mazes) - 1))
# Dividing gold_per_chest by substance_cost cancels the upgrade multiplier:
# gold_per_weird_substance = maze_size
```

Notice the trade-off: **maze upgrade level multiplies both Gold and Weird Substance cost equally**, while **maze side length (`n`) scales Gold quadratically (`n²`) against linear Weird Substance (`n`)**. Smaller parallel mazes win **Gold/min** because drones travel only a few tiles per chest; larger mazes win **Gold/Substance**.

| Setup (`32×32` Farm) | Substance / Chest (Lv 6 `Mazes`) | Gold / Chest (Lv 6) | Gold / Substance | Measured Community Rate (w/ 2× Power) | Best For |
| --- | --- | --- | --- | --- | --- |
| **32 × `5×5` parallel BFS** (`MAZE_SIZE = 5`) | `160` | `800` | `5 : 1` | **~4M–6M+ Gold/min** | Peak Gold/min & Fastest Reset |
| **16 × `8×8` parallel BFS** (`MAZE_SIZE = 8`) | `256` | `2,048` | `8 : 1` | **2M+ Gold/min** | `Maze Master` achievement w/ lower substance burn |
| **1 × `32×32` reused 300×** (`MAZE_SIZE = 32`) | `1,024` | `32,768` | **`32 : 1`** | ~1M–1.5M Gold/min (`9,863,168` total/run) | `Maze` leaderboard & low-substance saves |

## Copy-Paste 1.0+ Multi-Drone Gold Farm (Parallel BFS + Live Wall Discovery)

Older forum scripts break on `32×32` farms for two reasons: they hash coordinates with `tx * 16 + ty` (which collides above `16×16`), or they stick to wall-following after maze reuse knocks down walls and turns the tree into a looped graph.

This clean 1.0+ script avoids every trap:
- **Zero-argument closure factory** (`make_sector_worker`) inside `spawn_drone()` so it works across all 1.0+ builds without `*args` quirks.
- **Tuple `(x, y)` dictionary keys** instead of `* 16` magic integers, so `5×5`, `8×8`, and `32×32` work identically.
- **Live wall discovery during BFS traversal**: each drone maps its sector once, then whenever a tile has fewer than 4 recorded edges (`len(graph[pos]) < 4`), it checks `can_move(d)` as it walks so newly removed reuse walls immediately become shortcuts.
- **Clean 300-reuse termination**: calls `use_item(Items.Weird_Substance, cost)` on `Entities.Treasure`; when the 300-relocation cap returns `False`, it runs `harvest()` to cash out the 301st chest cleanly and starts a new maze if substance remains.

Set `MAZE_SIZE = 5` for max Gold/min (32 drones on `32×32`), `MAZE_SIZE = 8` for balanced `2M+/min` (`16` drones), or `MAZE_SIZE = 32` for max Gold per Weird Substance.

```python
MAZE_SIZE = 5  # 5 = max Gold/min (32 drones on 32x32), 8 = balanced, 32 = max Gold/Substance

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
	# Let all drones clear neighboring sectors on open grass before any hedges appear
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

## Why Naive Multi-Drone Scripts Stall at 1–1.5M Gold/min

If your drone count and world size are already maxed (`32×32`, `32` drones) but your rate stalls around 1M–1.5M Gold/min, check these four bottlenecks first:

1. **Missing `Items.Power` (2× speed cut in half):** Maze moves and `use_item()` calls run twice as fast when you keep a buffer of Power from Sunflowers. Always build up Power (`>= 1,000+`) using our [Sunflower Code](/codes/sunflower-code/) before timing a 1-minute Gold push.
2. **Running out of `Items.Weird_Substance` mid-minute:** At `5×5` (Lv 6 Mazes), 32 drones burn `5,120` Weird Substance per full wave of 32 chests — over `300,000` substance for a full 1-minute sprint. Farm a large reserve first with our [Weird Substance fertilized Polyculture guide](/blog/weird-substance/).
3. **Dropping all 32 drones into ONE `32×32` maze:** When all drones chase the same `measure()` target inside one maze, 31 drones waste steps every time 1 drone reaches the chest first. Giving each drone its own non-overlapping `5×5` or `8×8` sector eliminates contention.
4. **Never updating the maze graph when walls disappear:** Reusing a treasure randomly knocks out hedge walls. If you never call `refresh_edges()`, your BFS still walks the long original spanning-tree detour instead of taking newly opened straight-line shortcuts.

## FAQ

**How do I unlock the 2,000,000 Gold/min (`Maze Master`) achievement easily?**
Upgrade `Unlocks.Mazes`, `Unlocks.Expand` (up to `32×32`), and `Unlocks.Megafarm` (`16+` drones), stockpile `>= 250k` `Items.Weird_Substance` plus `Items.Power` for 2× drone speed, and run the script above with `MAZE_SIZE = 5` (for 32 drones) or `MAZE_SIZE = 8` (if you have 16 drones or less substance).

**Can I use this script before unlocking `32×32` or 32 drones?**
Yes. `total_sectors = min(per_axis * per_axis, max_drones())` automatically scales down to however many sectors fit your current `get_world_size()` and `max_drones()`. Even on an `8×8` or `12×12` mid-game farm with 1–4 drones, setting `MAZE_SIZE = 5` keeps every drone busy without overlapping.

**Why does `use_item(Items.Weird_Substance, cost)` return `False` and trigger `harvest()`?**
A single maze can relocate its treasure up to **300 times** (301 chests total). On the 301st chest (or if your substance drops below `cost`), `use_item()` returns `False`, so the script harvests the chest to collect the final Gold payout and starts a fresh maze.

**Where should I go for single-drone beginner maze basics?**
If you just unlocked `Unlocks.Mazes` and want a simple single-drone left-wall solver or greedy `measure()` intro, check our [Maze Code guide](/codes/maze-code/) and [Multiple Drones setup guide](/blog/multiple-drones/).
