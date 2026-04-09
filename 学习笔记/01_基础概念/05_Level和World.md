# Level 和 World

## 核心理解
> **Level = 地图文件，World = 运行时的世界容器**

---

## 关系

```
World (世界，运行时唯一)
  ├── Persistent Level (主关卡)
  └── Streaming Level (子关卡，可动态加载卸载)
```

---

## 为什么分开？

大地图优化：拆成多个 Level，走到哪加载哪。

FPS 地图小，通常 1 World = 1 Level 就够。
