# Component 组件详解

## 一句话理解
> **Component 是赋予 Actor 能力的零件**，想要什么功能就加什么组件。

---

## 组件继承体系

```
ActorComponent（基类 - 无位置）
  └── SceneComponent（有位置 - 能嵌套）
        ├── StaticMeshComponent
        ├── SkeletalMeshComponent
        ├── CameraComponent
        └── ...大部分可见组件
```

---

## ActorComponent vs SceneComponent

| | ActorComponent | SceneComponent |
|---|----------------|----------------|
| **有 Transform** | ❌ | ✅ |
| **能嵌套** | ❌ | ✅ |
| **职责** | 纯逻辑功能 | 场景中的存在 |
| **例子** | MovementComponent | MeshComponent |

### 为什么 ActorComponent 不能嵌套？

**因为它没有 Transform（位置信息）！**

嵌套的本质是：父移动 → 子跟着移动。没有位置信息就无法计算相对变换。

```
✅ SceneComponent 可以嵌套：
Actor
  └── SceneComponent (根)
        └── MeshComponent
              └── LightComponent  ← 灯光跟着模型走

❌ ActorComponent 不能嵌套：
Actor
  └── MovementComponent
        └── ???  ← 没位置，没法嵌套
```

---

## 常用组件分类

### 1. 渲染组件

| 组件 | 用途 |
|------|------|
| **StaticMeshComponent** | 静态模型（桌子、墙壁） |
| **SkeletalMeshComponent** | 骨骼模型（角色、动物） |
| **SplineComponent** | 样条曲线（路径、轨道） |
| **InstancedStaticMeshComponent** | 批量实例化（草、树木） |
| **TextRenderComponent** | 3D 文字 |
| **DecalComponent** | 贴花（弹孔、血迹） |

### 2. 灯光组件

| 组件 | 用途 |
|------|------|
| **PointLightComponent** | 点光源 |
| **SpotLightComponent** | 聚光灯 |
| **DirectionalLightComponent** | 平行光（太阳） |
| **RectLightComponent** | 矩形面光源 |
| **SkyLightComponent** | 天空光 |

### 3. 摄像机组件

| 组件 | 用途 |
|------|------|
| **CameraComponent** | 摄像机 |
| **SpringArmComponent** | 弹簧臂（第三人称相机跟随） |

### 4. 碰撞组件

| 组件 | 用途 |
|------|------|
| **BoxComponent** | 盒体碰撞 |
| **SphereComponent** | 球体碰撞 |
| **CapsuleComponent** | 胶囊体碰撞（角色常用） |
| **PhysicsConstraintComponent** | 物理约束（门铰链） |

### 5. 移动组件

| 组件 | 用途 |
|------|------|
| **CharacterMovementComponent** | 角色移动（走、跑、跳、游泳） |
| **FloatingPawnMovement** | 简单浮动移动 |
| **ProjectileMovementComponent** | 抛射物（子弹、炮弹） |
| **RotatingMovementComponent** | 旋转运动 |
| **InterpToMovementComponent** | 插值移动（电梯、平台） |

### 6. 音频组件

| 组件 | 用途 |
|------|------|
| **AudioComponent** | 播放音效 |

### 7. 特效组件

| 组件 | 用途 |
|------|------|
| **ParticleSystemComponent** | Cascade 粒子（旧版） |
| **NiagaraComponent** | Niagara 粒子（新版） |

### 8. AI 组件

| 组件 | 用途 |
|------|------|
| **AIPerceptionComponent** | AI 感知（视觉、听觉） |
| **PawnSensingComponent** | 简单感知 |

### 9. UI 组件

| 组件 | 用途 |
|------|------|
| **WidgetComponent** | 在 3D 世界显示 UI |

---

## 常见组合示例

### 第三人称角色
```
Character
  ├── CapsuleComponent（碰撞）
  ├── SkeletalMeshComponent（模型）
  ├── SpringArmComponent（弹簧臂）
  │     └── CameraComponent（相机）
  └── CharacterMovementComponent（移动）
```

### 可拾取道具
```
Actor
  ├── StaticMeshComponent（外观）
  ├── SphereComponent（拾取触发范围）
  └── PointLightComponent（发光效果）
```

### 子弹
```
Actor
  ├── SphereComponent（碰撞）
  ├── StaticMeshComponent（外观）
  ├── ProjectileMovementComponent（飞行）
  └── ParticleSystemComponent（拖尾特效）
```

---

## 核心理解

- **ActorComponent** = 功能模块（做什么）
- **SceneComponent** = 空间实体（在哪里 + 做什么）
- 选择组件时思考：**这个功能需要位置信息吗？**
