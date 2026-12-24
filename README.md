# 3D-photo-aurora-Christmas-tree

星尘极光 3D 粒子圣诞树 · 照片相册 · 手势交互 · 真实开源录音棚音乐电台 · 一键导出 360p~4K MP4 / 纯净分享版 HTML

## 在线体验
- **GitHub Pages**：https://triton09.github.io/3D-photo-aurora-Christmas-tree/
- **纯净分享模式示例**：?name=圣诞快乐&theme=rose&music=christmas_back_home&share=1

## 核心功能
- **35 层冰蓝星尘粒子圣诞树**（WebGL2 + 多级 HDR Bloom + ACES 电影级色调映射，支持 14 秒粒子建树入场动画与 4 套极光主题配色）
- **自定义回忆相册**：支持上传、替换、删除本地照片，照片仅在浏览器本地处理，不上传服务器
- **6 首真实录音棚开源/公版圣诞曲目（默认开启 + 柔和同步歌词）**：
  - Jingle Bells（圣诞铃铛版） — Kevin MacLeod（CC BY 3.0，默认曲目，附同步歌词）
  - Christmas Back Home（真人演唱） — U.S. Air Force Band / Wild Blue Country（Public Domain，现代真人男声演唱 + 逐句同步歌词）
  - Silent Night（天使人声合唱） — U.S. Air Force Band / Singing Sergeants（Public Domain，空灵合唱 + 逐句同步歌词）
  - The First Noel（电影钢琴） — U.S. Air Force Band / Starlifter & Roots in Blue（Public Domain）
  - Jingle Bells（2020 原声吉他） — U.S. Air Force Band / Starlifter & Roots in Blue（Public Domain）
  - We Wish You a Merry Christmas — U.S. Air Force Band / Starlifter & Roots in Blue（Public Domain）
  - 同时支持随时开关音乐、开关同步歌词，以及导入用户本地 MP3
- **摄像头 AI 手势控制（模型同域自托管 + 安卓 Edge 专项优化）+ 手机触屏优化**：张开手掌展开星海、握紧拳头聚拢圣诞树、捏合手指聚焦放大照片
- **三合一导出与分享**：
  - **导出 27 秒纯净 MP4 视频**：14s 入场 + 13s 360° 完整展示，自由组合 **画面比例（9:16 / 16:9 / 3:4 / 1:1）** 与 **清晰度（360p / 480p / 720p / 1080p / 2K / 4K）**，同步录进真实音乐、柔和同步歌词与底部文字，无任何按钮
  - **生成专属纯净分享链接**（带祝福语、配色与选曲参数）
  - **导出离线纯净分享版 HTML**（打包自定义照片与音乐，打开后仅留右上角 🎵 音乐与 ✋ 手势两个小图标）

## 仓库文件说明
| 文件 | 说明 |
| --- | --- |
| index.html | 电脑/手机自适应在线主入口（GitHub Pages 主页） |
| udio/ | 6 首经核验的 Public Domain / CC BY 3.0 真实录音棚圣诞 MP3 |
| mediapipe/ | 同域自托管 MediaPipe Hands AI 手势识别模型 |
| _headers / avicon.svg / obots.txt | 静态部署响应头与图标配置 |
| 极光圣诞树_手机版-20261224.html | 独立离线单文件（手机版，已同步最新音轨、歌词、360p~4K 导出与默认开启音乐） |
| 极光圣诞树_电脑版-20261224.html | 独立离线单文件（电脑版，已同步最新音轨、歌词、360p~4K 导出与默认开启音乐） |

## 音乐授权声明（Music Credits）
- *Jingle Bells* by Kevin MacLeod (https://incompetech.com), licensed under **Creative Commons Attribution 3.0 (CC BY 3.0)**.
- *Christmas Back Home*, *Silent Night*, *The First Noel (2020)*, *Jingle Bells (2020)*, and *We Wish You a Merry Christmas (2020)* performed by the United States Air Force Band (Wild Blue Country, Singing Sergeants, Starlifter & Roots in Blue), via Wikimedia Commons (**Public Domain**, U.S. Federal Government works).