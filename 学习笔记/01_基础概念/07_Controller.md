# Controller

## 核心理解
> **Controller = 输入转指令的中间层**
> 
> 外部信号 → Controller → 指令 → Pawn

---

## 两种 Controller

| 类型 | 输入来源 | 控制谁 |
|------|----------|--------|
| PlayerController | 键盘鼠标/手柄 | 玩家角色 |
| AIController | AI 算法决策 | 敌人/NPC |

---

## 为什么 Controller 和 Pawn 分开？

**身体会死，灵魂不死。**

| 场景 | Controller | Pawn |
|------|------------|------|
| 你死了 | 还在，等重生 | 销毁了 |
| 上载具 | 切换控制目标 | 从人→车 |
| 观战 | 在，但不控制 | 无 |
