# Actor 与 GameObject 对比

## 一句话理解
> **Actor (UE5)** 是预制工具箱，**GameObject (Unity)** 是空盒子。

---

## 快速对比

| | **UE5 - Actor** | **Unity - GameObject** |
|---|---|---|
| **定义** | 可放入关卡的对象基类 | 场景中所有实体的基类 |
| **组件系统** | 有，但 Actor 本身有功能 | 纯容器，必须靠组件 |
| **继承体系** | 深度继承 | 扁平，统一都是 GameObject |
| **网络复制** | 内置支持 | 需要额外系统 |

---

## 设计哲学

### Unity - 纯组合模式

```
GameObject = 空壳容器
    ├── Transform 组件（位置）
    ├── MeshRenderer 组件（渲染）
    └── 自定义脚本组件（逻辑）
```

所有东西都是 GameObject，通过添加不同组件区分功能。

### UE5 - 继承 + 组合

```
Actor = 有基础功能的对象
    ├── 自带 Transform
    ├── 自带生命周期管理
    └── 可添加组件扩展功能
```

UE5 还有继承体系：
```
Actor（基类）
  └── Pawn（可被控制）
        └── Character（有移动能力）
```

---

## 创建玩家角色对比

| Unity | UE5 |
|-------|-----|
| 创建 GameObject | 创建 Character |
| 添加 CharacterController | 自带移动组件 |
| 添加 Animator | 自带骨骼网格体支持 |
| 写脚本控制 | 用蓝图或 C++ |

---

## 总结

- **GameObject** = 空盒子，什么都要自己装
- **Actor** = 预制工具箱，开箱即有基础功能

**Unity 更灵活，UE5 更开箱即用。**
