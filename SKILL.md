---
name: nodehub
description: 智能体节点令网：零凭据工作节点、身份与安全闸、基线锚定，传输层可插拔（git pull/ntfy/HTTP 轮询）。
---

# 驿传 NodeHub · 节点令网

当用户要搭建零凭据的智能体工作节点网络、或让控制器向节点广播任务时使用。传输层可注入替换。

## 用法

```bash
python3 node.py serve   # 工作节点
python3 controller.py broadcast --task task.json  # 控制器广播
```

## 输出说明

节点注册与任务执行回执；安全闸与基线锚定日志见 README。
