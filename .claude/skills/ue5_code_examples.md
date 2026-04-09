# Skill: UE5 代码示例生成器

## 功能描述
为 UE5 学习提供准确、规范的代码示例。

## 支持的代码类型

### 1. C++ 代码
```cpp
// 遵循 UE5 编码规范
// 使用 UCLASS, UPROPERTY, UFUNCTION 宏
// 包含必要的头文件说明
```

### 2. 蓝图伪代码
```
[Event BeginPlay]
    ↓
[Get Player Character] → [Cast to BP_Player]
    ↓
[Branch: Is Valid?]
    ├─ True → [Set Variable]
    └─ False → [Print String: "Error"]
```

### 3. 材质节点描述
```
[Texture Sample] → [Multiply] → [Base Color]
                      ↑
              [Constant: 0.5]
```

## 代码规范
- 变量命名：PascalCase（UE 风格）
- 添加中文注释说明
- 标注 UE5 版本兼容性（如适用）
- 提供常见错误提示
