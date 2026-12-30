<h1 align="center">牛牧 · Niu Mu</h1>

<p align="center"><strong>机器人数据采集与运动控制</strong></p>

<p align="center">
  <a href="https://nusniumu.github.io/">个人主页</a>　·　
  <a href="https://nusniumu.github.io/#featured">48 秒作品短片</a>　·　
  <a href="https://nusniumu.github.io/projects/drone-swarm-planning/replay/?scene=city">无人机交互回放</a>　·　
  <a href="https://nusniumu.github.io/#projects">全部项目</a>
</p>

<p align="center">
  <a href="https://nusniumu.github.io/projects/r1-motion/#dance">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/r1-dance.webp">
      <img src="assets/r1-dance.gif" width="768" alt="同一段舞步，从左到右依次是人物参考、R1 仿真与真机录像">
    </picture>
  </a><br>
  <sub><a href="https://www.bilibili.com/zh-Hans/video/BV1YMaA6jEpK/">人物参考</a> · R1 仿真 · 真机录像　　<a href="https://nusniumu.github.io/projects/r1-motion/#dance">看完整四段舞步 ↗</a></sub>
</p>

我用相机记录人的动作，训练机器人模仿。最近也把无人机抗风控制接入集群规划，研究一架飞机避让时，其他飞机要多等多久。

- **[R1 动作模仿与视觉控制](https://nusniumu.github.io/projects/r1-motion/)**　适配 MimicNow 和 SuperVisualMimic，做了 [18 段动捕重定向](https://nusniumu.github.io/projects/r1-motion/#dance-library)、[视觉越障](https://nusniumu.github.io/projects/r1-motion/#vault)和[四向起身](https://nusniumu.github.io/projects/r1-motion/#recovery)仿真。
- **[无人机集群协同避障](https://nusniumu.github.io/projects/drone-swarm-planning/)**　一次 30 机仿真中，3 号机停了 5 秒，另外 18 架也晚到了。对比错峰、爬升和侧绕的时间代价。<br>
  [52 秒演示](https://nusniumu.github.io/projects/drone-swarm-planning/#demo) · [四组交互回放](https://nusniumu.github.io/projects/drone-swarm-planning/replay/) · [中文论文 PDF](https://nusniumu.github.io/projects/drone-swarm-planning/paper-zh.pdf) · [English PDF](https://nusniumu.github.io/projects/drone-swarm-planning/paper-en.pdf)
- **[Insight 多相机采集](https://nusniumu.github.io/projects/insight-capture/#eight-views)**　对齐头部和双腕的八路画面，用同一次搭积木操作检查手部轨迹。
- **[SO101 机械臂](https://nusniumu.github.io/projects/so101-lerobot/)**　让 Codex 控制真机叠杯、抓取红块，在仿真里试验[从人手示范到套杯](https://nusniumu.github.io/projects/so101-lerobot/#imitation)。
- **[TinyNav 双目导航](https://nusniumu.github.io/projects/tinynav/)**　适配 LeKiwi 底盘，用 [303 组彩色和红外关键帧](https://nusniumu.github.io/projects/tinynav/#keyframes)回看建图轨迹。
- **[无人机抗风悬停](https://nusniumu.github.io/projects/drone-hover-rl/)**　在同一阵风下比较 PID、LQR 与强化学习控制器，再用 [90 组城市仿真](https://nusniumu.github.io/projects/drone-hover-rl/#tracking)检查跟踪误差和障碍物间距。

[动作片段标注](https://github.com/NUSNiuMu/ego-annotation)　·　[机器人数据审核工具](https://github.com/NUSNiuMu/robot-dataset-annotator)　·　[联系我](https://nusniumu.github.io/#contact)
