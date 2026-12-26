# 东丈 Joe97

感谢 **Juanxoc** 制作并开放修改使用《Char Joe KOF 97》。本原型采用其 Joe_JXC 包的角色图像、动作参考、配色、风效和部分语音。原作者在 Joe/Leeme.txt 中要求使用时致谢。

[Juanxoc 的原作主页](http://juanxocmugen.blogspot.com/) · DEF 版本日期 2013-01-25。原作另致谢 Shammalfaomega1、GodRyu、Le@n、JFCT555、KOFAB、Zaxcha 和 Basara-kun。

在选人界面选择「东丈」。现有 Joe 头像、名称和存档键保持不变。战斗加载 char/Joe97.swf，导出 roleJoe97。旧的 char/Joe.swf 是隆的占位副本，仍然保留。

当前为独立普通攻击开发版。使用 Joe01.act 橙色配色。主 MC 通过共通 role_corn.Role 与 KeyControl 接入，站立近远拳脚、蹲攻击和跳攻击按源动画的轴心和判定时点转换到 35 fps。多框取外包矩形，血量按 1000 对 600 转换。移动、受击、回合和防御仍遵循 Wing 规则。CPU 使用本角色的基本接近和攻击策略。

本批暂未开放投技、必杀和超必杀。需原版本地 stage 和 sound 资源。
