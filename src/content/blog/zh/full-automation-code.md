---
title: "全自动挂机代码 — 编程农场 1.0 多无人机全作物调度指南"
description: "《The Farmer Was Replaced》1.0+ 可复制全自动脚本：按库存权重自动轮换干草、木头、胡萝卜、向日葵 Power、南瓜、仙人掌与迷宫金币，零旧版报错且不清空存档。"
date: 2026-12-15
---

在《编程农场》（*The Farmer Was Replaced* 1.0+）里，大家搜 **全自动代码（Full Automation Code）** 通常指两件事：

1. **全作物 AFK 轮换总控脚本**：不用手动切窗口，按当前库存自动在干草、木头、胡萝卜、向日葵（`Power` 2× 加速）、南瓜、仙人掌、迷宫金币之间切换。
2. **「Full Automation（完全自动化）」成就（`Fastest_Reset` 排行榜）**：解锁 `Unlocks.Leaderboard` 后用 `leaderboard_run()` 跑独立模拟，从零自动买完所有解锁项——**不会清空你的主存档**。

本文提供一套按 1.0+ 合法 API 重写的**单文件全自动优先级调度模板**，并附上 Steam 社区验证过的依赖解锁顺序与各作物模块化接入方式。

## 为什么「同一块地混种所有作物」会拖垮效率

在 1.0 版本把树、南瓜、向日葵、仙人掌塞进同一次随机巡田里，几乎会同时破坏所有乘法加成：

- **向日葵（`Power`）**：田间必须**至少同时有 10 朵**且只收**当前最高瓣数**（`measure()` 返回 `7–15`）才有 **8× Power**；混种或乱收会断档，导致无人机失去 2× 速度加成。
- **南瓜**：必须一整片成熟才会合并出 `n³` / `6 × n²` 超大南瓜；混种其他作物等于主动打断合并，还必须补种 `Entities.Dead_Pumpkin`。
- **仙人掌**：要求全田按北/东递增完成排序（`swap()`）后再收割才触发 `n²` 产量。
- **胡萝卜**：1.0 已取消 `trade()` 与种子物品，直接 `plant(Entities.Carrot)` 扣干草与木头；木草归零时硬种只会空转。

因此成熟社区脚本全部采用**「分阶段全局单作物轮换 + 按权重库存挑下一步」**：每次选最缺的资源，用多无人机扫完全场再重新评估。

## 1.0 依赖链与解锁顺序

参考 Steam 社区 *Fastest_Reset* 与全自动 AFK 跑图模板，资源与模块按以下依赖递进：

| 阶段 / 资源 | 核心前置解锁 | 消耗前置 | 对应模块页 |
| --- | --- | --- | --- |
| **1. 干草与木头** | 循环、树木 | 草地 / 树间隔 `(x + y) % 2 == 0` | [树木代码](/zh/codes/tree-code/)、[混种代码](/zh/blog/polyculture-code/) |
| **2. 胡萝卜** | `Grounds.Soil`、胡萝卜 | 每次 `plant()` 消耗干草+木头 | [胡萝卜代码](/zh/codes/carrot-code/) |
| **3. Power（2× 加速）** | 向日葵、`measure()` | 种花消耗胡萝卜；≥10 朵享 8× | [向日葵代码](/zh/codes/sunflower-code/) |
| **4. 南瓜** | 南瓜、浇水 | 补种 `Entities.Dead_Pumpkin` | [南瓜代码](/zh/codes/pumpkin-code/) |
| **5. 金币（迷宫）** | 迷宫、肥料 | 灌木 + `Items.Weird_Substance` | [迷宫代码](/zh/codes/maze-code/) |
| **6. 仙人掌与恐龙骨** | 仙人掌排序、恐龙 | 排序收 `n²`；戴帽吃苹果变长 | [仙人掌代码](/zh/codes/cactus-code/)、[恐龙代码](/zh/codes/dinosaur-code/) |

## 可直接复制的 1.0+ 全自动总控模板

下面这份脚本会自动优先维持 `Items.Power >= 500` 保证全速运行，再按库存比值自动调度干草/木头、胡萝卜和巨型南瓜；只要你解锁了 **Megafarm（`max_drones() > 1`）**，会自动沿列生成多台无人机并行作业：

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
	# 第一遍种满，保证场上有 ≥10 朵向日葵触发 8x 奖励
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
	# 从 15 瓣递减收到 7 瓣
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
	for x in range(size):
		for y in range(size):
			ensure_ground(Grounds.Soil)
			if get_entity_type() != Entities.Pumpkin:
				plant(Entities.Pumpkin)
			water_tile(0.7)
			move(North)
		move(East)
	# 只补种死南瓜 Entities.Dead_Pumpkin 直到整块全活全熟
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
	if num_items(Items.Power) < 500 and num_items(Items.Carrot) >= get_world_size() * get_world_size():
		return "power"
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

## 常见踩坑排查

- **误用已删除的旧 API**：`trade()`、`Items.Carrot_Seed`、`Items.Water_Tank`、`Items.Bones`（现为 `Items.Bone`）以及 `Grounds.Turf`（现为 `Grounds.Grassland`）在 1.0 均已移除，贴旧网文代码会直接报错。
- **生成无人机忘记移动或错加括号**：必须写 `spawn_drone(worker_fn)` 而非 `spawn_drone(worker_fn())`，且每次生成后向东走一格，否则所有子机堆在同一格空转。
- **把迷宫/刷金/仙人掌/恐龙加进总控**：直接把 [多无人机最强刷金攻略](/zh/blog/best-gold-farm-code/)（或基础 [迷宫代码](/zh/codes/maze-code/)）、[仙人掌代码](/zh/codes/cactus-code/) 与 [恐龙代码](/zh/codes/dinosaur-code/) 做成独立函数，按需挂进 `pick_next_job()` 即可。更多多机同步细节见 [多无人机代码指南](/zh/blog/multiple-drones/)。

## FAQ

**跑 `leaderboard_run` 会清空我的主存档吗？**  
不会。解锁 `Unlocks.Leaderboard` 后调用 `leaderboard_run` 会启动一个独立隔离的模拟农场专门测全自动通关速度，不影响你自己的主进度。

**为什么胡萝卜经常半途停住？**  
因为 1.0 种胡萝卜直接消耗 `Items.Hay` 与 `Items.Wood`。只要干草或木头降为 0，上方的 `pick_next_job()` 就会优先跳回 `hay_wood` 补库存后再继续。
