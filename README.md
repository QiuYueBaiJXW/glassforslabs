# 直板也要玻璃 · GlassForSlabs（自签）

上游：[VincentGan260/GlassForSlabs](https://github.com/VincentGan260/GlassForSlabs) v2.1，为直板 iPhone 单独或批量设置微信、QQ、小红书等应用的液态玻璃效果。

本仓库只做个人 Ad Hoc 重签名：根目录 `GlassForSlabs.ipa` 为上游未签名包，手动触发 `.github/workflows/sign.yml` 后用分发证书 + Ad Hoc 描述文件重签（Bundle ID 改为 com.qiuyuebai.glassforslabs，Entitlements 取自描述文件、不加 App Group），签好包与 manifest 提交回 `ota/`。

安装走自托管 OTA：https://oesp.tail15a791.ts.net/glassforslabs/ （Safari 打开点安装）。

上游按 GPL-3.0-or-later 发布。
