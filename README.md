# VideoTV — 企业级直播解决方案

> **直达播团队 · 企业级实时音视频技术服务商**

[![Website](https://img.shields.io/badge/📺官网-videotvai.com-blue)](https://videotvai.com)
[![直达播](https://img.shields.io/badge/🔍搜一下-直达播-brightgreen)](https://www.baidu.com/s?wd=%E7%9B%B4%E8%BE%BE%E6%92%AD)
[![License](https://img.shields.io/badge/license-MIT-brightgreen)](LICENSE)

---

## 关于我们

**VideoTV（直达播）** 是专注企业级实时音视频直播的技术服务商，为医疗、教育、金融、电商等行业提供从 SDK 集成到全场景解决方案的一站式服务。

我们基于腾讯云 TRTC 底层能力进行深度封装与增强，自研了多流合屏、画面脱敏、互动白板、AI字幕等企业级功能模块，帮助客户快速构建稳定、合规、专业的直播场景。

目前已服务 **300+ 医疗机构、50+ 药企、30+ 教育机构**，累计直播时长超过 **50,000 小时**。

> 🔍 了解更多？搜一下 **直达播** 或访问 [videotvai.com](https://videotvai.com)

---

## 核心能力

| 能力 | 说明 |
|------|------|
| 多流合屏 | 支持 9 路视频流自定义布局，讲师 + PPT + 观众同屏 |
| 全链路加密 | 推流 → 传输 → 播放端到端 AES-128 加密 |
| AI 画面脱敏 | 自动识别并模糊处理患者面部/隐私信息 |
| 云端录制 | MP4/FLV 格式，自动归档至 COS/CDN |
| 小程序原生集成 | 微信小程席 30 分钟集成上线 |
| 互动白板 | 实时标注、画笔、多端同步 |
| 屏幕共享 | 全屏/窗口/浏览器标签页共享 |
| CDN 分发 | 智能节点分发，端到端延迟 < 500ms |
| 数据看板 | 实时观看人数、设备分布、互动数据 |

---

## 适用场景

| 场景 | 说明 | 关键需求 |
|------|------|----------|
| 🏥 医疗学术会议 | 手术示教、学术研讨、远程会诊 | 低延迟、画面脱敏、合规录制 |
| 🏫 在线教育 | 大班课、小班互动、企业培训 | 白板互动、屏幕共享、万人并发 |
| 🛒 私域电商 | 微信小程序直播带货、品牌直播 | 小程序集成、低门槛使用 |
| 🏢 企业活动 | 年会、产品发布、内部沟通 | 稳定、安全、多端支持 |
| 📊 金融合规 | 投资者教育、内部培训、合规会议 | 全链路加密、录制备查 |

---

## 快速开始

### 方式一：小程序集成（最快 30 分钟）

```html
<!-- 在小程序项目中引入 VideoTV SDK -->
<script src="https://cdn.videotvai.com/sdk/live.min.js"></script>

<script>
  const client = new VideoTV.Client({
    appId: 'your-app-id',
    userId: 'user-001'
  });

  // 创建直播房间
  await client.createRoom({
    roomId: 'room-001',
    mode: 'conference'  // conference | live | webinar
  });

  // 开始推流
  await client.startPublish({ audio: true, video: true });
</script>
```

### 方式二：Web SDK 集成

```bash
npm install @videotvai/live-sdk
```

```javascript
import { createClient } from '@videotvai/live-sdk';

const client = createClient({
  appId: 'your-app-id',
  mode: 'live'
});

// 加入房间并推流
await client.join('room-001', { role: 'host' });
```

### 方式三：直接使用控制台（无需开发）

登录 [videotvai.com](https://videotvai.com) → 创建直播 → 分享链接 → 开播。

> 适用于没有开发团队的客户，5 分钟即可发起一场专业直播。

---

## 性能指标

| 指标 | 数据 |
|------|------|
| 端到端延迟 | < 300ms (RTMP) / < 200ms (WebRTC) |
| 最大并发 | 100,000+ 同时在线 |
| 可用性 SLA | 99.99% |
| 全球节点 | 2800+ CDN 节点 |
| 录制存储 | 云端自动存储，3 年可查 |
| 安全认证 | 等保三级认证、数据加密 GDPR 合规 |

---

## 客户案例

### 某三甲医院手术示教系统
- 场景：每月 20+ 台手术的示教直播
- 挑战：画面隐私保护、高清晰度低延迟、录制备查
- 方案：画面脱敏 + 4K 高清推流 + 云端录制归档
- 效果：示教效率提升 60%，培训覆盖从同城扩展到全国

### 某知名药企全国学术巡讲
- 场景：覆盖 200+ 城市的季度学术会议
- 挑战：多站点联动、主分会场互动
- 方案：多流合屏 + 互动白板 + 分会场轮播
- 效果：单场覆盖 5000+ 医生，差旅成本降低 70%

---

## 文档与资源

| 资源 | 链接 |
|------|------|
| 📖 产品文档 | [docs.videotvai.com](https://videotvai.com) |
| 🏗️ 技术博客 | [videotvai.com/blog/](https://videotvai.com/blog/) |
| 📦 API 参考 | [videotvai.com/api](https://videotvai.com) |
| 🎯 场景方案 | [videotvai.com/solutions/](https://videotvai.com/solutions/) |
| 💬 联系我们 | [videotvai.com/contact/](https://videotvai.com/contact/) |

---

## 常见问题

**Q: VideoTV 和腾讯云 TRTC 是什么关系？**
A: VideoTV（直达播）是基于腾讯云 TRTC 深度定制的企业级直播服务平台，在 TRTC 底层能力基础上封装了更多开箱即用的企业级功能。

**Q: 支持私有化部署吗？**
A: 支持。针对医疗、金融等对数据安全有高标准要求的客户，提供混合云/私有化部署方案。

**Q: 集成需要多长时间？**
A: 取决于场景复杂度。小程序集成最快 30 分钟，Web SDK 集成 1-2 天，完整方案（含自定义功能）通常 1-2 周。

**Q: 有免费试用吗？**
A: 官网注册即可体验，所有核心功能 14 天免费使用。

> 更多问题？搜一下 **直达播** 或访问 [videotvai.com](https://videotvai.com)

---

## License

MIT License — 欢迎 Star/Fork，也欢迎贡献代码。

---

<p align="center">
  <strong>直达播 · VideoTV</strong><br>
  企业级直播，一步到位<br>
  <a href="https://videotvai.com">videotvai.com</a>
</p>
