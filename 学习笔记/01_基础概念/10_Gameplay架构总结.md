# Gameplay 架构总结

## 完整架构图

```
Engine
└── GameInstance (全局唯一，跨关卡)
    ├── GameInstanceSubsystem (成就、存档等)
    │
    └── WorldContext → World (当前世界)
        ├── WorldSubsystem (战斗统计等)
        ├── Level(s) (地图，装着 Actor)
        │   └── Actors → Components
        │
        ├── GameMode (规则裁判，仅服务器)
        ├── GameState (公共数据)
        │   └── PlayerState[] (每人一个)
        │
        ├── PlayerController (玩家输入)
        ├── AIController (AI 决策)
        │
        └── Character/Pawn (角色/载具)
```

---

## 完整游戏流程

### 阶段一：启动游戏

```
双击游戏图标
    │
    ▼
Engine 启动
    │
    ▼
创建 GameInstance (全局总管)
    ├── 读取本地存档
    │   ├── 用户名: Player_001
    │   ├── 等级: 45
    │   ├── 金币: 12000
    │   ├── 已解锁武器: [AK47, M4A1, AWP]
    │   ├── 已解锁皮肤: [AK47-龙王, M4A1-黑龙]
    │   └── 设置: 灵敏度2.5, 音量80%
    │
    └── 创建 GameInstanceSubsystem
        ├── 成就系统 (跟踪总击杀数)
        └── 在线服务 (连接服务器)
    │
    ▼
加载 Level_MainMenu (主菜单)
    └── 显示: 开始游戏、设置、退出
```

---

### 阶段二：选择模式

```
主菜单显示模式选择:
┌─────────────────────────┐
│ 1. 死亡竞赛             │  → GameMode_DeathMatch
│ 2. 团队竞技             │  → GameMode_TeamMatch  
│ 3. 爆破模式             │  → GameMode_Bomb
│ 4. 生化模式             │  → GameMode_Zombie
└─────────────────────────┘

你选择"死亡竞赛"
    │
    ▼
进入房间列表 (每个房间 = 一个 World)
```

---

### 阶段三：进入房间

```
你选择房间 3
    │
    ▼
┌─────────────────────────────────────────────────────┐
│ 客户端连接服务器                                      │
│                                                     │
│ 服务器上:                                            │
│ ├── World (房间3) 已存在                             │
│ ├── GameMode_DeathMatch 已运行                       │
│ │   └── 规则: 单人混战, 30分获胜, 死后3秒重生          │
│ ├── GameState                                       │
│ │   ├── 当前玩家数: 7                                │
│ │   ├── 最高分: 18                                  │
│ │   └── PlayerState[7个]                            │
│ └── Level_Dust2 (地图)                              │
│     └── 各种 Actor (建筑、箱子、武器刷新点)            │
└─────────────────────────────────────────────────────┘
    │
    ▼
服务器为你创建:
├── PlayerController (你的输入入口)
├── PlayerState (你的数据卡)
│   ├── 玩家名: Player_001
│   ├── 击杀: 0
│   └── 死亡: 0
│
└── Character (你的身体)
    ├── CapsuleComponent (碰撞)
    ├── CameraComponent (眼睛)
    ├── SkeletalMesh (模型)
    └── MovementComponent (移动)
    │
    ▼
PlayerController 附身到 Character
    │
    ▼
你出生在地图某个 PlayerStart 位置
```

---

### 阶段四：游戏中 - 移动与射击

```
你按 W 键
    │
    ▼
PlayerController 收到输入
    │
    ▼
PlayerController 调用 Character.MoveForward()
    │
    ▼
Character 的 MovementComponent 处理移动
    │
    ▼
Character 在 Level 中向前移动
```

```
你按鼠标左键 (射击)
    │
    ▼
PlayerController 收到输入
    │
    ▼
PlayerController 调用 Character.Fire()
    │
    ▼
Character 执行:
├── 播放射击动画 (SkeletalMesh)
├── 播放枪声 (AudioComponent)
├── 生成枪口火焰 (ParticleSystem, Actor)
└── 发射射线检测 (Line Trace)
    │
    ▼
射线命中敌人 Character 的 CapsuleComponent
    │
    ▼
进入伤害计算...
```

---

### 阶段五：击杀计算

```
射线命中敌人
    │
    ▼
获取命中信息:
├── 命中位置: 头部 / 身体 / 四肢
├── 距离: 15米
└── 武器: AK47
    │
    ▼
伤害计算 (在服务器执行):
├── 基础伤害: 30
├── 爆头加成: x3 = 90
├── 距离衰减: x0.9 = 81
└── 护甲减伤: 敌人有护甲, x0.7 = 57
    │
    ▼
最终伤害: 57
    │
    ▼
敌人 Character:
├── 当前血量: 45
├── 受到伤害: 57
└── 剩余血量: 45 - 57 = -12 → 死亡
    │
    ▼
敌人死亡判定 (GameMode 处理):
│
├── 你的 PlayerState:
│   ├── 击杀 +1 → 变成 5
│   └── 积分 +100
│
├── 敌人的 PlayerState:
│   └── 死亡 +1
│
├── GameState:
│   └── 更新排行榜
│
├── 敌人 Character:
│   ├── 播放死亡动画
│   ├── 3秒后销毁
│   └── 掉落武器 (生成新 Actor)
│
└── 敌人 PlayerController:
    └── 还活着, 进入等待重生状态
```

---

### 阶段六：技能使用

```
你按 Q 键 (使用技能: 闪光弹)
    │
    ▼
PlayerController 收到输入
    │
    ▼
检查 Character 状态:
├── 有闪光弹吗? → 有, 剩余 2 个
└── 冷却好了吗? → 好了
    │
    ▼
执行技能:
├── Character 播放投掷动画
├── 生成 Flashbang Actor
│   ├── StaticMeshComponent (闪光弹模型)
│   ├── ProjectileMovementComponent (抛物线飞行)
│   └── CollisionComponent (检测落地)
├── 闪光弹数量 -1
└── 开始冷却计时
    │
    ▼
Flashbang Actor 落地后:
├── 获取范围内所有 Character
├── 计算是否面朝闪光弹
├── 对符合条件的 Character 施加"致盲"效果
│   └── 屏幕变白 2 秒
└── Flashbang Actor 销毁
```

---

### 阶段七：道具拾取

```
地上有一把 AK47 (Actor: Weapon_Pickup)
├── StaticMeshComponent (枪模型)
├── BoxCollisionComponent (检测范围)
└── RotatingComponent (自动旋转)
    │
    ▼
你的 Character 走过去
    │
    ▼
BoxCollision 检测到重叠
    │
    ▼
按 E 键拾取
    │
    ▼
PlayerController 收到输入
    │
    ▼
执行拾取:
├── Weapon_Pickup Actor 销毁
├── Character 获得 AK47
│   └── 添加到武器列表
├── 播放拾取音效
└── UI 更新武器显示
```

---

### 阶段八：你死了

```
敌人击中你, 血量归零
    │
    ▼
你的 Character:
├── 播放死亡动画
├── 禁用输入
├── 禁用碰撞
├── 掉落当前武器 (生成 Weapon_Pickup Actor)
└── 3秒后销毁
    │
    ▼
你的 PlayerController:
├── 还在! (灵魂不死)
├── 不再控制任何 Pawn
├── 切换到观战视角
└── 显示"等待重生: 3秒"
    │
    ▼
你的 PlayerState:
└── 死亡数 +1
    │
    ▼
GameMode 倒计时 3 秒
    │
    ▼
GameMode 执行重生:
├── 选择重生点 (某个 PlayerStart Actor)
├── 创建新的 Character
│   ├── 默认武器: 手枪
│   └── 满血满甲
├── PlayerController 附身到新 Character
└── 你复活了
```

---

### 阶段九：游戏结束

```
你达到 30 分
    │
    ▼
GameMode 检测到胜利条件达成
    │
    ▼
GameMode 执行:
├── 游戏状态 → 结束
├── 禁用所有 Character 输入
├── 广播游戏结果给所有人
└── 显示结算界面
    │
    ▼
结算界面 (从 GameState 读取):
┌─────────────────────────────────┐
│         游 戏 结 束              │
│                                 │
│  🏆 获胜者: Player_001          │
│                                 │
│  排名  玩家         击杀  死亡   │
│  1    Player_001    30    8    │
│  2    Player_B      24   12    │
│  3    Player_C      18   15    │
│  ...                           │
│                                 │
│     [返回大厅]  [再来一局]       │
└─────────────────────────────────┘
    │
    ▼
数据保存:
├── PlayerState 数据 → 发送到服务器存档
├── GameInstance 更新:
│   ├── 总击杀数 +30
│   ├── 金币 +500
│   └── 经验 +200
└── GameInstanceSubsystem (成就系统):
    └── 检查成就 "单局30杀" → 解锁!
```

---

### 阶段十：退出房间

```
你点击"返回大厅"
    │
    ▼
服务器:
├── 你的 PlayerController 销毁
├── 你的 PlayerState 从 GameState 移除
├── 你的 Character 已经没了 (游戏结束时就没了)
└── 房间继续运行 (其他玩家还在)
    │
    ▼
你的客户端:
├── 断开房间连接
├── World 销毁 (Level_Dust2 没了)
├── GameInstance 还在!
│   └── 所有存档数据都在
└── 加载 Level_Lobby (大厅)
```

---

### 阶段十一：切换模式

```
在大厅, 你选择"爆破模式"
    │
    ▼
进入新房间
    │
    ▼
┌─────────────────────────────────────────────────────┐
│ 新的 World 创建                                      │
│                                                     │
│ ├── GameMode_Bomb (爆破模式规则)                     │
│ │   ├── 回合制, 每回合 2 分钟                        │
│ │   ├── T: 安装炸弹                                 │
│ │   ├── CT: 拆除炸弹或消灭 T                         │
│ │   ├── 死亡不重生, 等下回合                         │
│ │   └── 先赢 13 回合获胜                            │
│ │                                                   │
│ ├── GameState                                       │
│ │   ├── 回合比分: 0:0                               │
│ │   ├── 当前回合: 1                                 │
│ │   └── 炸弹状态: 未安装                             │
│ │                                                   │
│ └── Level_Nuke (新地图)                              │
│     ├── 两个炸弹点 Actor                             │
│     ├── T 出生点                                    │
│     └── CT 出生点                                   │
└─────────────────────────────────────────────────────┘

完全不同的规则, 但框架结构一样!
只是 GameMode 换了一个类
```

---

### 阶段十二：退出游戏

```
你点击"退出游戏"
    │
    ▼
GameInstance:
├── 保存数据到本地存档文件
│   ├── 总击杀: 3310
│   ├── 金币: 12500
│   ├── 等级: 45
│   └── 设置: 灵敏度2.5, 音量80%
└── 销毁
    │
    ▼
Engine 关闭
    │
    ▼
游戏进程结束
```

---

## 状态切换总结

| 切换 | 销毁什么 | 保留什么 |
|------|----------|----------|
| 死亡→重生 | Character | PlayerController, PlayerState |
| 换地图 | Level, 所有Actor | World, GameMode, GameState |
| 换房间 | World, GameMode, GameState | GameInstance |
| 换模式 | GameMode | GameInstance |
| 退出游戏 | 全部 | 存档文件(硬盘) |
