# SceneComponent

## 核心理解
> **SceneComponent = 有位置、能嵌套的 Component**

---

## Component 的继承关系

```
ActorComponent (最基础，没有位置)
  └── SceneComponent (有位置，能嵌套)
        ├── StaticMeshComponent (静态模型)
        ├── SkeletalMeshComponent (骨骼模型)
        ├── CameraComponent (摄像机)
        ├── AudioComponent (声音)
        └── ...大部分常用 Component
```

---

## SceneComponent 两大能力

### 1. Transform（变换）

位置、旋转、缩放

```
Transform
├── Location (位置): X=100, Y=50, Z=0
├── Rotation (旋转): Pitch=0, Yaw=90, Roll=0
└── Scale (缩放): X=1, Y=1, Z=1
```

### 2. 嵌套（父子关系）

Component 可以挂在另一个 Component 下面

```
Character
└── CapsuleComponent (根)
      ├── MeshComponent (身体)
      │     └── WeaponComponent (枪，挂在手上)
      └── CameraComponent (摄像机)
```

子跟着父动：手动 → 枪跟着动

---

## ActorComponent vs SceneComponent

| | ActorComponent | SceneComponent |
|---|----------------|----------------|
| 有位置 | ❌ | ✅ |
| 能嵌套 | ❌ | ✅ |
| 用途 | 纯逻辑 | 需要位置的东西 |
| 例子 | MovementComponent | MeshComponent, CameraComponent |
