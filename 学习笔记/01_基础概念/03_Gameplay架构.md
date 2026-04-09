# UE5 Gameplay 架构

## 一句话理解
> Gameplay 架构是 UE5 规定的"谁管谁"的组织关系图。

---

## 核心类关系图

```
Game Instance (全局，跨关卡存在)
       │
       ▼
Game Mode (关卡规则裁判)
       │
       ├── Game State (公共数据：比分、时间)
       │
       └── Player State (玩家数据：击杀数)
                │
                ▼
       Player Controller (接收输入)
                │
                ▼
       Character / Pawn (游戏中的身体)
```

---

## 各类职责

| 类 | 一句话职责 | FPS 示例 |
|----|-----------|----------|
| **Game Instance** | 全局管家，跨关卡保存数据 | 存档、设置 |
| **Game Mode** | 规则裁判，管生死胜负 | 死亡竞赛规则 |
| **Game State** | 公共记分板 | 比分 8:7 |
| **Player State** | 个人数据卡 | 我的击杀数 |
| **Player Controller** | 接收玩家输入 | 按W→前进 |
| **Character** | 场景中的身体 | 能跑能跳能挨打 |

---

## 关键理解

**Controller vs Character 为什么分开？**
- Character 是"身体"，死了就没了
- Controller 是"灵魂"，死了还在（可以重生、观战）
