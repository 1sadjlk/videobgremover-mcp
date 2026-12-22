# VideoBGRemover 远程 MCP 与 Agent Skill

[VideoBGRemover](https://videobgremover.pro/) 官方远程 Streamable HTTP MCP 服务与多端 Agent Skill 插件包，免安装、免密钥即可在 AI 助手中规划视频去背景、透明通道导出与隐私打码方案。

## 核心在线工具

- [video background remover](https://videobgremover.pro/) — 无需绿幕的云端 AI 视频去背景与换背景（按秒计费、3 秒预览先行、7 天 0 积分免费换背景、无月费订阅）。
- [green screen remover](https://videobgremover.pro/green-screen-video) — 100% 免费浏览器本地绿幕与蓝幕色键抠像（0 上传、免登录，导出透明 WebM / 无损 MOV / PNG 序列 ZIP）。
- [blur video online](https://videobgremover.pro/blur-video) — AI 视频隐私模糊打码，支持人脸、车牌、屏幕、背景与自定义物体追踪模糊，未检出目标 100% 自动退积分。

## 远程 MCP 接入配置

```json
{
  "mcpServers": {
    "videobgremover": {
      "type": "http",
      "url": "https://videobgremover.pro/mcp"
    }
  }
}
```

## 内置只读工具

1. `estimate_video_credits` — 根据时长与模式精确计算 3 秒预览与全片积分报价，并提示是否可走免费本地绿幕工具。
2. `diagnose_transparent_video_workflow` — 根据网页或剪辑软件目标推荐透明 WebM (VP9 Alpha) / PNG 序列 ZIP / 无损 MOV，输出可直接复制的 HTML5 `<video>` 代码。
3. `plan_video_privacy_redaction` — 针对行车记录仪、街拍、访谈与录屏场景推荐隐私模糊预设链接、高斯/方框参数与报价。

## 联系与许可

- 官网：https://videobgremover.pro
- 邮箱：support@videobgremover.pro
- 协议：MIT
