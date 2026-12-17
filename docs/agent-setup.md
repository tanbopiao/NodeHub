# Agent 自装手册（agent-setup）

给智能体/Agent 看的接入手册：按顺序执行以下步骤，即可完成 驿传 NodeHub 的安装、接入与验证，无需人工干预。

## 第 0 步 · 确认环境

- Python ≥ 3.8
- 可选：`pip` 可用（用于安装）

```bash
python3 --version
```

## 第 1 步 · 安装

```bash
pip install nodehub
```

或从源码运行（克隆本仓后进入目录即可）。

## 第 2 步 · 验证安装

按 `README.md` 的「快速开始」节运行演示；能正常输出即为接入成功。

## 第 3 步 · 接入使用

## 最小用法

```python
from nodehub import CommandBus, SlotWorker, BaselineVerifier

# 1. A worker node — transport is injectable (git pull / ntfy / HTTP poll)
bus = CommandBus("ZR-NODE-01",
                 fetch=lambda: git_slot_pull(),      # read-only channel
                 publish=lambda m: report_endpoint_post(m))
worker = SlotWorker(bus, done_file=".zr/done.json")
worker.run_forever(interval=30)      # poll → safety-gate → execute → report

# 2. A controller — broadcast or target a node
bus2 = CommandBus("controller", fetch=list, publish=send)
bus2.poll()

# 3. Boot-time baseline pinning
v = BaselineVerifier("BASELINE-V41", "Lv10",
                     fetch_official=lambda: pull_manifest_from_gateway())
verdict = v.verify("./kernel_assets", critical_assets)
assert verdict["exit_code"] == 0, verdict   # else stay LOCKED
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 安装后找不到命令入口 | 确认 `python3` 在 PATH 中；或从源码运行 |
| 验证脚本报错 | 按报错信息检查依赖；组件本体零第三方依赖的仓直接重跑 |
