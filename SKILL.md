---
name: "business-sequence-diagram"
description: "绘制业务时序图。使用 Mermaid 语法，支持分阶段展示业务流程。适用于用户要求画业务流程图、时序图或交互图时。"
---

# 业务时序图绘制规范

## 使用要求

1. **必须使用 Mermaid 语法**
2. **业务过程如果有阶段则添加阶段**
3. **参与者使用 `as` 别名标注中文名称**

## 标准格式

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant API as API Gateway
    participant DB as 数据库
    participant Storage as 存储服务
    
    title <流程标题>
    
    rect rgb(<阶段背景色>)
        Note over <参与者范围>: <阶段说明>
        <参与者A>->><参与者B>: <步骤编号> <操作描述>
        <参与者B>-->><参与者A>: <响应描述>
    end
```

## 阶段划分规范

| 阶段类型 | 背景色建议 | 说明 |
|---------|-----------|------|
| 初始化阶段 | rgb(200, 220, 240) | 资源准备、参数校验 |
| 核心处理阶段 | rgb(220, 240, 200) | 主要业务逻辑 |
| 数据处理阶段 | rgb(240, 220, 200) | 存储、计算相关 |
| 完成阶段 | rgb(240, 200, 240) | 结果返回、状态更新 |

## 示例模板

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant API as API Gateway
    participant Storage as 存储服务
    
    title 示例：文件上传流程
    
    rect rgb(200, 220, 240)
        Note over Client,Storage: 阶段一：初始化
        Client->>API: 1. 发起上传请求
        API-->>Client: 2. 返回上传参数
    end
    
    rect rgb(220, 240, 200)
        Note over Client,Storage: 阶段二：数据上传
        Client->>API: 3. 上传数据
        API->>Storage: 4. 透传数据
        Storage-->>API: 5. 返回结果
        API-->>Client: 6. 返回上传成功
    end
    
    rect rgb(240, 200, 240)
        Note over Client,Storage: 阶段三：完成
        Client->>API: 7. 请求下载
        API-->>Client: 8. 返回文件
    end
```

## 常见参与者命名

| 英文名 | 中文含义 |
|-------|---------|
| Client | 客户端 |
| API / Gateway | API 网关 |
| DB / Database | 数据库 |
| Storage | 存储服务 |
| Auth | 认证服务 |
| Queue | 消息队列 |
| Cache | 缓存服务 |

## 消息类型

| 语法 | 含义 |
|-----|------|
| `->>` | 同步消息 |
| `-->>` | 同步响应 |
| `-)` | 异步消息 |
| `--)` | 异步响应 |

## 输出规范

1. 每个步骤前添加编号（如 `1.`, `2.`）
2. 箭头指向清晰，发送方 → 接收方
3. 响应消息使用虚线（`-->>`）
4. 关键操作添加说明注释
5. 循环操作使用 `loop` 关键字标注
6. 条件分支使用 `alt` / `else` 关键字
