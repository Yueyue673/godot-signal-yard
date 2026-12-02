# 信号场

一个很小的 Godot 4 三维场景：先捡起两个琥珀色信号，再在倒计时结束前走到绿色交付台。

![场景画面](evidence/preview.png)

## 怎么玩

用 Godot 4.7.2 打开 `project.godot`。打开 `main.tscn` 后按 **F6**，或按 **F5** 运行项目。

**WASD** 按镜头方向移动，**空格** 跳跃，**R** 重开。第一次捡到信号后开始 30 秒倒计时。两个信号都要拿到才能完成。

除了 Godot 本身，不需要插件、外部素材、账号或额外下载。场景里的模型都是用基本几何体在脚本里搭的。

## 里面有什么

- `CharacterBody3D` 的移动、重力、跳跃和固体碰撞
- 信号的拾取区域用 `Area3D` 实现。只有玩家能触发，同一个信号只计一次
- 用 `Timer` 控制交付时限，以及完成 / 超时两种结果
- 等距视角的场地有实体围墙，屏幕上能看到已收集的信号数和剩余时间

## 复现检查

在项目目录下，确认 Godot 已加入 PATH：

```sh
godot --headless --path . --script res://tests/integration.gd
godot --path . -- --capture
```

第一条命令启动场景，运行引擎的物理和计时器检查，再把结果写入 `evidence/integration-results.json`。任一项失败都会返回非零退出码。第二条在图形窗口中渲染场景，保存为 `evidence/preview.png`。

仓库里的[运行记录](evidence/integration-results.json)来自 Windows 上的 Godot 4.7.2，10 项全部通过。脚本让角色落地、跳跃、撞向围墙，再检查拾取和交付：少拿一个信号能否交付、同一个能否重复计数、超时后再到终点会怎样。

浏览器、手机和其他系统还没测过。按 **R** 会从头开始，没有中途存档点。

MIT 许可。

<details>
<summary>English</summary>

A small Godot 4 3D scene: collect two amber signals, then reach the green delivery pad before the timer expires.

Open `project.godot` in Godot 4.7.2. Press F6 with `main.tscn` open, or F5 to run the project. WASD moves relative to the camera, Space jumps, R restarts. The 30-second timer starts at the first pickup. Both signals are required to finish.

From the project folder:

```sh
godot --headless --path . --script res://tests/integration.gd
godot --path . -- --capture
```

Recorded result: 10 checks passed, 0 failed on Windows with Godot 4.7.2. See the [recorded checks](evidence/integration-results.json). The second command needs a graphical session to write `evidence/preview.png`.

</details>
