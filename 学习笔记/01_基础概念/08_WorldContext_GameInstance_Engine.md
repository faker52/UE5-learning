# WorldContext / GameInstance / Engine

## 层级关系

```
Engine (引擎，最顶层，不用管)
  └── GameInstance (游戏总管，跨关卡存在)
        └── WorldContext (指向当前 World 的引用)
              └── World (当前世界)
                    └── Level(s) (关卡，装着 Actor)
```

---

## GameInstance

**跨关卡的"记忆"，切换地图不会消失。**

存什么：存档、设置、登录信息

---

## WorldContext

**当前 World 的引用，支持多 World 场景。**

比如 CF 服务器：
```
服务器
├── 房间1 (World 1)
├── 房间2 (World 2)
└── 房间3 (World 3)
```

每个房间是独立的 World，WorldContext 标识当前操作哪个。

99% 情况不用管，引擎自动处理。
