# Pawn 和 Character

## 核心理解
> **Pawn = 能被控制的 Actor**
> **Character = 自带移动功能的 Pawn（人形角色用）**

---

## 继承链

```
Actor (能放进关卡)
  └── Pawn (+ 能被控制)
        └── Character (+ 自带移动组件)
```

每层加能力，子类继承父类所有能力（包括能挂 Component）。

---

## Character 自带什么

```
Character
  ├── CapsuleComponent (碰撞)
  ├── CharacterMovementComponent (走、跳、蹲、跑)
  └── SkeletalMeshComponent (骨骼模型)
```

---

## FPS 里用哪个

| 类 | 场景 |
|----|------|
| Character | 玩家、敌人（人形） |
| Pawn | 载具、无人机、炮台 |
| Actor | 枪、道具、墙 |
