# cloudsail-products · CloudSail 核心产品发布

云帆出海核心产品的静态发布仓库，托管于 GitHub Pages。

**站点地址**：https://sinyu1998-eng.github.io/cloudsail-products/

## 已上架产品

| SKU | 产品 | 直达链接 |
|---|---|---|
| SP-003 | SellerPilot OS · 工作台原型 | https://sinyu1998-eng.github.io/cloudsail-products/products/sellerpilot-os-workbench.html |
| SP-004 | SellerPilot OS · 多智能体 Demo | https://sinyu1998-eng.github.io/cloudsail-products/products/sellerpilot-multiagent-demo.html |
| SP-005 | SellerPilot · 商户端 Demo | https://sinyu1998-eng.github.io/cloudsail-products/products/sellerpilot-merchant-demo.html |
| SP-006 | FactoryBridge · 工厂跨国接单系统 | https://sinyu1998-eng.github.io/cloudsail-products/products/factorybridge.html |
| SP-007 | AI STEAM · 智能体分发与结算台 | https://sinyu1998-eng.github.io/cloudsail-products/products/ai-steam-exchange.html |
| SP-008 | 产品全景 · CloudSail × Fideight | https://sinyu1998-eng.github.io/cloudsail-products/products/product-overview.html |
| SP-009 | 云帆 RD-07 · 机器狗巡检控制台 | https://sinyu1998-eng.github.io/cloudsail-products/products/rd07-console.html |
| SP-010 | 云帆眼镜端 · APP 原型 | https://sinyu1998-eng.github.io/cloudsail-products/products/glasses-app.html |

## 说明

- 所有页面为独立静态 HTML，无构建步骤、无依赖，公开访问无需登录。
- 产品页源自已公开的项目原型，仅移除了托管平台注入脚本。
- `.nojekyll` 用于让 GitHub Pages 原样输出文件。
- 统一产品货架（40 个 SKU）：https://workbuddy.link/p/WhsHTHHEAgLWW1ZgMypvry
- 线上运行系统：http://43.132.153.248/ （SellerPilot OS）、http://43.132.153.248:8080/ （M&A）

## 本地更新

```bash
git clone https://github.com/sinyu1998-eng/cloudsail-products.git
# 修改 index.html 或 products/ 下文件
git add -A && git commit -m "update products" && git push
```

推送到 `main` 后 GitHub Pages 自动重新构建，约 1 分钟内生效。

构建校验：2026-12-14 01:52:02
