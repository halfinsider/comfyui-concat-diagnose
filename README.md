# ComfyUI 长视频连续分段排错 · 免费双语诊断页

> **半个内行 / Half Insider** · 专测 AI 工具、Agent 与音视频自动化工作流，过程与数字全公开，失败也发。
> - 在线免费双语诊断页：https://halfinsider.github.io/comfyui-concat-diagnose/
> - 面包多创作者主页（ID: `halflab`）：https://mbd.pub/o/halflab
> - B 站：[半个内行](https://space.bilibili.com/1531477427) ｜ 微博：[半个内行HalfInsider](https://weibo.com/u/9048339182)

---

## 为什么三段视频都能播，拼起来偏偏卡一帧？

在 ComfyUI 长视频分段导出与 FFmpeg 拼接过程中，最常见的 3 类文件层故障如下（基于 Windows 11 build 26200、Node.js 24.19.0、FFmpeg / ffprobe 9.1 full、ComfyUI 0.46.0 CPU 合成 320×180 @ 30fps 对照样本实测）：

| 故障现象 | 常见根因 | 单点修复改动 | 修复结果 |
|---|---|---|---|
| `concat` 报错退出 | 中段 B 尺寸被缩为 `160×90`，与 A/C (`320×180`) 不一致 | 从同一原帧按 `320×180` 重导 B | 正常合并，共 90 帧 |
| 导出成功，但接缝顿一帧 | A 含 0–29 帧，B 误从第 29 帧起导，成片多出 1 帧（91 帧） | 将 B 起点改为 30 | **91 → 90 帧**，90/90 逐帧像素一致 |
| 中断续跑合片失败 | 清单缺少末段 `C-return.mkv`，半成品混入目录 | 保留已核验的 A/B，只补回 C 重封装 | 90/90 逐帧像素一致，免整条重跑 |

---

## 3 条免费快速排查命令

### 1. 检查每段尺寸、帧率与真实帧数

```powershell
ffprobe -v error -select_streams v:0 -count_frames -show_entries stream=width,height,r_frame_rate,nb_read_frames -of json B.mkv
```

### 2. 检查接缝处是否存在重复帧（查看像素摘要）

```powershell
ffmpeg -v error -i merged.mkv -map 0:v:0 -f framemd5 - | Where-Object { $_ -match '^0,' } | Select-Object -Skip 28 -First 4
```

### 3. 在线阅读完整双语诊断说明

直接打开 [index.html](./index.html) 或访问 GitHub Pages：https://halfinsider.github.io/comfyui-concat-diagnose/

---

## 完整实验手册与离线复现脚本

本仓库仅收录公开免费的诊断命令与双语说明页。如需完整中文实验讲义、自动生成 3 类故障样本与对照日志的离线脚本 `lab.mjs` 及可复制实验台账，请关注面包多创作者主页：https://mbd.pub/o/halflab 。
