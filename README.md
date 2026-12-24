# Emilia's PLAYROOM 语音站

在线收听：https://ytpdre.github.io/emilia-audio/

## 数据来源
- 原始资产：Emilia's PLAYROOM (UE5.1) SoundWave，导出为 `ABEU`(Epic UEBA / RAD Bink Audio) 与少量 RIFF WAV
- 解码：vgmstream（UEBA meta）
- 转码：ffmpeg -> MP3 64kbps
- 规模：218 段，约 61 分钟

## 结构
- `index.html` 页面模板
- `.github/workflows/deploy-audio.yml` 从 Release 取 `emilia-audio-N.tar.gz`（index.json + audio/*.mp3）→ 发布 Pages

## 重新部署
Release 上传新包后手动触发 `deploy-audio`，传入 `tag` / `asset`。
