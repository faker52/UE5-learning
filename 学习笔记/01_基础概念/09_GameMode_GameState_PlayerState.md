# GameMode / GameState / PlayerState

## 一句话理解
> **GameMode = 规则裁判**
> **GameState = 公共数据（比分、时间）**
> **PlayerState = 个人数据（每人一个）**

---

## 对比

| | GameMode | GameState | PlayerState |
|---|----------|-----------|-------------|
| 是什么 | 规则逻辑 | 公共数据 | 个人数据 |
| 数量 | 1 个 | 1 个 | 每玩家 1 个 |
| 谁能看 | 只有服务器 | 所有人 | 所有人 |
| 例子 | "30分获胜" | "比分15:12" | "我击杀12" |

---

## FPS 计分板例子

```
按 Tab：

玩家名      击杀  死亡  ← 各自的 PlayerState
─────────────────────
Player_A    12    5
Player_B     8    7

总比分: 20:12  ← GameState
```

---

## GameMode 只在服务器的原因

防作弊，客户端不能改规则。
