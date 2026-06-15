# 平台文档注册表

R8轮使用本文件确定搜索关键词和文档抓取策略。
**优先使用 WebSearch 搜索关键词获取最新文档，而非硬编码URL（URL会过期）。**

---

## 抓取策略

1. **搜索优先**：用下方搜索关键词通过 WebSearch 找到最新文档入口
2. **URL辅助**：如果搜索结果不理想，再用已知URL通过 WebFetch 直接抓取
3. **踩坑补充**：额外搜索"[平台] 常见错误/踩坑"获取实战经验
4. **按需裁剪**：只抓取与用户项目功能相关的文档，不全抓

---

## 平台搜索索引

### 微信小程序

**搜索关键词**（按优先级）：
1. `微信小程序 开发文档 官方`
2. `微信小程序 WXML语法限制`
3. `微信小程序 常见开发错误 踩坑`
4. `微信小程序 审核拒绝原因 2025`
5. `微信小程序 包体大小限制`

**已知稳定URL**（搜索结果不理想时使用）：
- 框架概述：`https://developers.weixin.qq.com/miniprogram/dev/framework/`
- 审核规范：`https://developers.weixin.qq.com/miniprogram/product/reject.html`

**必查约束**：主包2MB/总包20MB、WXML非HTML、无DOM/BOM、隐私指引

---

### Web / Next.js

**搜索关键词**：
1. `Next.js documentation official`
2. `Next.js App Router best practices`
3. `Next.js common mistakes`
4. `Next.js deployment guide`

**已知稳定URL**：
- 文档首页：`https://nextjs.org/docs`

**必查约束**：SSR/CSR区别、API Route规范、环境变量用法

---

### Web / Vue + Nuxt

**搜索关键词**：
1. `Nuxt documentation official`
2. `Vue 3 composition API guide`
3. `Nuxt common mistakes`

**已知稳定URL**：
- Nuxt文档：`https://nuxt.com/docs`
- Vue文档：`https://vuejs.org/guide/`

---

### Web / React (Vite)

**搜索关键词**：
1. `React documentation official`
2. `Vite documentation`
3. `React common mistakes hooks`

**已知稳定URL**：
- React文档：`https://react.dev`
- Vite文档：`https://vitejs.dev`

---

### Web / uni-app

**搜索关键词**：
1. `uni-app 官方文档`
2. `uni-app 平台差异 条件编译`
3. `uni-app 微信小程序 限制`
4. `uni-app 常见错误`

**已知稳定URL**：
- 文档首页：`https://uniapp.dcloud.net.cn`
- 条件编译：`https://uniapp.dcloud.net.cn/tutorial/platform.html`

**必查约束**：跨端条件编译、各端API差异、小程序端限制

---

### iOS / SwiftUI

**搜索关键词**：
1. `SwiftUI documentation Apple`
2. `iOS Human Interface Guidelines`
3. `App Store review guidelines`
4. `SwiftUI common mistakes`

**已知稳定URL**：
- SwiftUI：`https://developer.apple.com/documentation/swiftui`
- 审核指南：`https://developer.apple.com/app-store/review/guidelines/`

**必查约束**：HIG设计规范、隐私权限声明、App Store审核红线

---

### Android

**搜索关键词**：
1. `Android development documentation`
2. `Material Design 3 guidelines`
3. `Android common development mistakes`

**已知稳定URL**：
- 文档首页：`https://developer.android.com/docs`
- Material Design：`https://m3.material.io`

---

### HarmonyOS / ArkTS

**搜索关键词**：
1. `HarmonyOS 开发文档 官方`
2. `ArkTS 严格模式 限制`
3. `HarmonyOS Stage模型`
4. `ArkTS 编译错误 常见`

**已知稳定URL**：
- 开发文档：`https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5`

**必查约束**：ArkTS严格模式（禁用any/模板字符串等）、Stage模型、资源引用规范

---

## 规则提取模板

从抓取到的文档中提取以下4类规则，写入 [templates/platform-rules-template.md](../templates/platform-rules-template.md)：

```
🚫 红线规则（绝对不能违反）
  - 编译会报错的语法限制
  - 审核会被拒的合规要求
  - 会导致功能异常的错误写法

⚠️ 约束规则（有条件限制）
  - 包体大小限制、API调用频率/权限限制、文件/目录结构要求

✅ 最佳实践（推荐遵循）
  - 官方推荐的代码模式、性能优化建议、用户体验指南

📐 结构规范（项目骨架约束）
  - 必须的配置文件、目录组织规范、命名约定
```
