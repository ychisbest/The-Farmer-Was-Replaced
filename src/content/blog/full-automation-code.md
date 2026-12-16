---
title: "Full Automation Code – The Farmer Was Replaced (1.0 Multi-Drone Loop Guide)"
description: "Copy-paste The Farmer Was Replaced full automation code for 1.0+: balance Hay, Wood, Carrots, Power, Pumpkins, Cacti, Maze Gold, and Bones with Megafarm drones without wiping your save."
date: 2026-12-15
---

In *The Farmer Was Replaced* (1.0+), players mean one of two things when they search for **full automation code**:

1. **An AFK Resource Scheduler** that keeps your stockpile balanced across Hay, Wood, Carrots, Sunflowers (`Power`), Pumpkins, Cacti, Weird Substance, Maze Gold, and Dinosaur Bones without manually swapping scripts.
2. **The `Full Automation` Achievement (`Fastest_Reset`)** — booting an isolated simulation with `leaderboard_run()` that buys every unlock up to `Unlocks.Leaderboard` automatically (without touching your main save).

This guide gives you a verified 1.0+ **single-file AFK priority dispatcher**, explains the **exact dependency order** used in community *Fastest Reset* runs, and connects every crop subroutine to our tested module pages.

## Why naive "do everything every tile" loops stall out

Putting Trees, Pumpkins, Sunflowers, and Cacti inside the same random sweep breaks almost every multiplier in 1.0:

- **Sunflowers (`Power`)** only award the **8× Power bonus** when **at least 10 sunflowers** sit on the grid and you harvest the **current maximum petal flower** (`measure()` returns `7–15`). Mixing random crops stops the bonus and cuts drone speed in half when Power runs out.
- **Pumpkins** need an unbroken square of live pumpkins (`n³` yield up to `6 × n²` when `n >= 6`) — every `Entities.Dead_Pumpkin` must be replanted before harvesting.
- **Cacti** pay `n²` only when every tile is sorted ascending North and East (`measure()`) before harvest.
- **Carrots** spend Hay and Wood directly inside `plant(Entities.Carrot)` (no `trade()` in 1.0), so running carrots at zero Wood/Hay silently fails.

Instead of mixing crops on the grid at the same time, high-efficiency 1.0 automation scripts **pick one crop per cycle based on stockpile ratios**, sweep the entire grid for that crop, harvest cleanly, and re-evaluate.

## Community resource priority ratios & unlock chain

Across Steam Community 1.0 full-automation packs (such as *Fastest_Reset* achievement bootstraps and multi-drone AFK loops), reliable runs keep dependencies flowing in this order:

| Stage / Target | Key Unlock Prerequisites | Input Dependencies | Dedicated Script Guide |
| --- | --- | --- | --- |
| **1. Hay & Wood** | Loops, Trees | Grassland / Tree spacing (`(x + y) % 2 == 0`) | [Tree Code](/codes/tree-code/) & [Polyculture](/blog/polyculture-code/) |
| **2. Carrots** | `Grounds.Soil`, Carrots | Costs Hay + Wood per `plant()` | [Carrot Code](/codes/carrot-code/) |
| **3. Power (2× Speed)** | Sunflowers, `measure()` | Costs Carrots; needs `>= 10` flowers for 8× | [Sunflower Code](/codes/sunflower-code/) |
| **4. Pumpkins** | Pumpkins, Water | Replant `Entities.Dead_Pumpkin` before sweep | [Pumpkin Code](/codes/pumpkin-code/) |
| **5. Gold (`Maze`)** | Mazes, Fertilizers | Shrub + `Items.Weird_Substance` | [Maze Code](/codes/maze-code/) |
| **6. Cactus & Bones** | Cactus Sorting, Dinosaurs | Sorted ascending N/E; Hat + apples | [Cactus Code](/codes/cactus-code/) & [Dinosaur Code](/codes/dinosaur-code/) |

> **Achievement tip (`Full Automation`):** Unlocking `Unlocks.Leaderboard` in your main farm lets you run `leaderboard_run(...)` on an isolated fresh save without losing your real farm upgrades. Always farm Power early so drones operate at **2× speed** across later crops.

## Copy-paste 1.0+ Full Automation Starter Script

Drop this dispatcher into your main window. It automatically prioritizes whichever resource has the lowest weighted stockpile (always refilling `Items.Power` first when low), handles `Grounds.Soil` / `Grounds.Grassland` transitions, tops up `Items.Water`, and uses `spawn_drone()` across columns whenever **Megafarm** (`max_drones() > 1`) is unlocked:

```python
def go_to(tx, ty):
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

def water_tile(threshold):
	if get_water() < threshold and num_items(Items.Water) > 0:
		use_item(Items.Water)

def ensure_ground(target):
	if get_ground_type() != target:
		till()

def hay_wood_column():
	size = get_world_size()
	for i in range(size):
		if can_harvest():
			harvest()
		x = get_pos_x()
		y = get_pos_y()
		if (x + y) % 2 == 0:
			ensure_ground(Grounds.Grassland)
			plant(Entities.Tree)
			water_tile(0.5)
		else:
			ensure_ground(Grounds.Grassland)
		move(North)

def carrot_column():
	size = get_world_size()
	for i in range(size):
		if can_harvest():
			harvest()
		ensure_ground(Grounds.Soil)
		if num_items(Items.Hay) > 0 and num_items(Items.Wood) > 0:
			plant(Entities.Carrot)
			water_tile(0.6)
		move(North)

def run_columns(worker_fn):
	size = get_world_size()
	go_to(0, 0)
	handles = []
	for x in range(size - 1):
		h = spawn_drone(worker_fn)
		if h:
			handles.append(h)
		else:
			worker_fn()
		move(East)
	worker_fn()
	for h in handles:
		wait_for(h)

def farm_sunflowers():
	size = get_world_size()
	go_to(0, 0)
	# Step 1: plant full grid so >= 10 flowers exist for the 8x Power bonus
	for x in range(size):
		for y in range(size):
			if can_harvest():
				harvest()
			ensure_ground(Grounds.Soil)
			if get_entity_type() != Entities.Sunflower:
				plant(Entities.Sunflower)
			water_tile(0.75)
			move(North)
		move(East)
	# Step 2: harvest in descending petal order (15 down to 7)
	for target_petals in range(15, 6, -1):
		go_to(0, 0)
		for x in range(size):
			for y in range(size):
				if get_entity_type() == Entities.Sunflower and can_harvest():
					if measure() >= target_petals:
						harvest()
				move(North)
			move(East)

def farm_pumpkin_round():
	size = get_world_size()
	go_to(0, 0)
	# Initial full plant
	for x in range(size):
		for y in range(size):
			ensure_ground(Grounds.Soil)
			if get_entity_type() != Entities.Pumpkin:
				plant(Entities.Pumpkin)
			water_tile(0.7)
			move(North)
		move(East)
	# Patch Entities.Dead_Pumpkin tiles until the whole square is ripe
	ready = False
	while not ready:
		ready = True
		go_to(0, 0)
		for x in range(size):
			for y in range(size):
				ent = get_entity_type()
				if ent == Entities.Dead_Pumpkin or ent != Entities.Pumpkin:
					plant(Entities.Pumpkin)
					water_tile(0.7)
					ready = False
				elif not can_harvest():
					ready = False
				move(North)
			move(East)
	harvest()

def pick_next_job():
	# Keep Power buffer alive for permanent 2x speed
	if num_items(Items.Power) < 500 and num_items(Items.Carrot) >= get_world_size() * get_world_size():
		return "power"
	# Weighted targets balance late-game unlock & seed needs
	targets = [
		("hay_wood", min(num_items(Items.Hay), num_items(Items.Wood))),
		("carrot", num_items(Items.Carrot) * 2),
		("pumpkin", num_items(Items.Pumpkin) * 2),
	]
	best_job = "hay_wood"
	best_score = targets[0][1]
	for name, score in targets:
		if score < best_score:
			best_score = score
			best_job = name
	return best_job

clear()
while True:
	job = pick_next_job()
	if job == "power":
		farm_sunflowers()
	elif job == "carrot":
		run_columns(carrot_column)
	elif job == "pumpkin":
		farm_pumpkin_round()
	else:
		run_columns(hay_wood_column)
```

## Scaling to Gold (Mazes), Cactus, and Dinosaur Bones

Once your core Hay/Wood/Carrot/Power/Pumpkin loop runs smoothly, plug your unlocked endgame generators into `pick_next_job()`:

1. **Add Maze Gold (`Items.Gold`)**: Trigger our [multi-drone best gold farm runner](/blog/best-gold-farm-code/) (or start with the [basic maze solver](/codes/maze-code/)) whenever `num_items(Items.Weird_Substance) > 200` and `num_items(Items.Gold)` falls behind your unlock target.
2. **Add Cactus (`Items.Cactus`)**: Plug the two-pass row/column `swap()` sort from our [cactus sorting guide](/codes/cactus-code/) into a `cactus` branch — remember Cactus unlocks and fuels Dinosaur apple farming.
3. **Add Dinosaur Bones (`Items.Bone`)**: Equip `Hats.Dinosaur_Hat`, run a Hamiltonian tail-safe sweep, then `change_hat(Hats.Straw_Hat)` to cash out `n²` bones cleanly ([full Dinosaur guide](/codes/dinosaur-code/)).
4. **Add Multiple Drones Everywhere**: If you already unlocked Megafarm upgrades, check [Multiple Drones Code](/blog/multiple-drones/) so Pumpkin patching and Sunflower scanning split columns per drone using independent per-drone bad-tile lists.

## Common Full-Automation Traps in 1.0+

- **Using removed pre-1.0 APIs**: `trade()`, `Items.Carrot_Seed`, `Items.Water_Tank`, `Items.Bones` (now `Items.Bone`), and `Grounds.Turf` (now `Grounds.Grassland`) throw errors or silently break old scripts copied from 2024 guides.
- **Stacking `spawn_drone()` on `(0, 0)`**: Always `move(East)` between spawns, and pass the function object (`spawn_drone(worker)`), never a call (`spawn_drone(worker())`).
- **Sharing a single global list across Pumpkin drones**: Each drone executes with its own state; return results via `wait_for(handle)` or give each drone its own local column list.
- **Ignoring Carrot reserves before Sunflowers**: Planting Sunflowers consumes Carrots; always guard `farm_sunflowers()` with a carrot check (or fall back to Hay/Wood/Carrot) so your scheduler never deadlocks on empty inventory.

## FAQ

**Does `leaderboard_run` wipe my main farm?**  
No. After unlocking `Unlocks.Leaderboard`, `leaderboard_run` launches a separate simulated reset to test your full-automation script cleanly without deleting your main save.

**Why did my Carrots stop planting mid-loop?**  
Each `plant(Entities.Carrot)` in 1.0 spends Hay and Wood directly instead of calling `trade()`. Lower the Carrot ratio weight or farm Hay/Wood before running a Carrot pass.

**How much `Items.Power` should my loop keep in reserve?**  
Keeping `>= 500` Power on a 10×10+ farm ensures your drones stay at the permanent **2× speed** boost without dipping to 1× between Pumpkin or Maze cycles. See the dedicated [Sunflower Code](/codes/sunflower-code/) page for multi-drone max-petal sweeps.
