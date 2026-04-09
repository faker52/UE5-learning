# Actor 和 Component

## 一句话理解
> **Actor** 是游戏世界里的"东西"，**Component** 是组成这个东西的"零件"。

---

## 关系

```
Actor (演员/物体)
  ├── Component (零件1)
  ├── Component (零件2)
  └── Component (零件3)
```

**Actor 是空壳，Component 赋予它能力。**

---

## Component 常见类型

| Component | 作用 |
|-----------|------|
| StaticMeshComponent | 显示外观（模型） |
| SkeletalMeshComponent | 显示可动的骨骼模型 |
| CapsuleComponent | 碰撞体 |
| CameraComponent | 摄像机 |
| AudioComponent | 播放声音 |
| MovementComponent | 移动能力 |

---

## FPS 示例

**玩家角色（Character）本质是一个 Actor：**
```
Character (Actor)
  ├── CapsuleComponent      → 碰撞，判断被打中
  ├── SkeletalMesh          → 身体模型（手、枪）
  ├── CameraComponent       → 第一人称摄像机
  └── CharacterMovement     → 能走、能跳、能蹲
```

**一把掉落的枪（Actor）：**
```
Weapon_Pickup (Actor)
  ├── StaticMeshComponent   → 枪的外观
  ├── BoxCollision          → 检测玩家靠近
  └── AudioComponent        → 拾取音效
```

---

## 核心理解

- **Actor 本身不能做任何事**，全靠 Component
- 想要显示 → 加 Mesh Component
- 想要碰撞 → 加 Collision Component
- 想要声音 → 加 Audio Component
- **像拼乐高一样组装功能**
