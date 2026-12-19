# photocraft-retouch

用 AI 操作 PhotoCraft（Craft 版 Photoshop）精修人像的 Agent Skill，Windows 优先。

把人像精修全流程（诊断 → 调色 → 皮肤 → 形体 → 光影 → 分层输出）和 PhotoCraft 操作方式（CLI / 界面 / 脚本批处理三级降级）合二为一。

## 特点

- **背景不动**：只纯调色，不 AI 重画背景
- **不换脸、不改站姿**：只去临时瑕疵，保留身份特征
- **先试片后批量**：批量修图先出一张确认，再统一色调批量跑
- **分层输出**：工程文件保留图层，可二次调整；附中文标注对比图
- **参考图匹配**：按参考图匹配肤质与色调，支持双参考

## 安装

把 `photocraft-retouch/` 目录放进你的 agent skills 目录即可。

## 说明

你可以在 `references/` 下放自己的修图偏好文件，让 agent 每次修图前先读。

由墨绘黑白 / InkMono 制作。
