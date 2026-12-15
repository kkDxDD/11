# Clash Meta 订阅聚合

基于 [free-vpn-clash-aggregator](https://github.com/1000ttank/free-vpn-clash-aggregator)，定时抓取公开节点源、去重并生成 Clash Meta 配置。

## Clash Verge Rev 导入

在订阅管理中添加以下远程订阅：

```text
https://raw.githubusercontent.com/kkDxDD/11/main/output/clash.yaml
```

上游抓取状态见 [`output/source-status.json`](output/source-status.json)。

## 更新

GitHub Actions 每 15 分钟运行一次，也可以在仓库的 **Actions** 标签页手动运行 **Update Clash subscription**。工作流成功后会提交更新后的 `output/` 文件。

## 安全提示

节点来自未知第三方公开服务，不应视为可信 VPN。请勿通过这些节点登录银行、邮箱、代码仓库或传输敏感信息，并遵守所在地法律法规。
