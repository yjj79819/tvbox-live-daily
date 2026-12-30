# 地址可用性验证

生成时间：2026-12-30 00:03:34　仓库：`yjj79819/tvbox-live-daily`　分支：`main`

## 结论

- **最快可用通道：gh-proxy.com**，平均 0.1s
- 可用通道 4 / 5

## 通道排名

| 通道 | 可用文件 | 平均耗时 | 覆盖率 |
|---|---|---|---|
| gh-proxy.com | 4/4 | 0.1s | 100% |
| 直连 | 4/4 | 0.11s | 100% |
| ghproxy.net | 4/4 | 0.33s | 100% |
| jsDelivr | 4/4 | 0.39s | 100% |
| ghfast.top | 0/4 | 0.0s | 0% |

## live.txt

本地文件：28986 字节，sha256 前 12 位 `727a966b2cae`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.13s | 28986B | 一致 |  |
| ghproxy.net | 可用 | 200 | 0.57s | 28986B | 一致 |  |
| ghfast.top | 不可达 | 0 | 0.03s | 0B | - | 连接超时/被重置 |
| gh-proxy.com | 可用 | 200 | 0.17s | 28986B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.3s | 28986B | 一致 |  |

## tvbox_live.json

本地文件：1046 字节，sha256 前 12 位 `0b5f11c4c1ab`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.11s | 1046B | 一致 |  |
| ghproxy.net | 可用 | 200 | 0.3s | 1046B | 一致 |  |
| ghfast.top | 不可达 | 0 | 0.04s | 0B | - | 连接超时/被重置 |
| gh-proxy.com | 可用 | 200 | 0.11s | 1046B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.53s | 1046B | 一致 |  |

## live_ipv6.txt

本地文件：84801 字节，sha256 前 12 位 `44db4d1ed6ec`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.11s | 84801B | 一致 |  |
| ghproxy.net | 可用 | 200 | 0.22s | 84801B | 一致 |  |
| ghfast.top | 不可达 | 0 | 0.04s | 0B | - | 连接超时/被重置 |
| gh-proxy.com | 可用 | 200 | 0.05s | 84801B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.36s | 84801B | 一致 |  |

## live.m3u

本地文件：30131 字节，sha256 前 12 位 `8b7894b2709c`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.09s | 30131B | 一致 |  |
| ghproxy.net | 可用 | 200 | 0.22s | 30131B | 一致 |  |
| ghfast.top | 不可达 | 0 | 0.25s | 0B | - | 连接超时/被重置 |
| gh-proxy.com | 可用 | 200 | 0.08s | 30131B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.36s | 30131B | 一致 |  |

## TVBox 该填哪个地址

- live.txt：`https://gh-proxy.com/https://raw.githubusercontent.com/yjj79819/tvbox-live-daily/main/output/live.txt`
- tvbox_live.json：`https://gh-proxy.com/https://raw.githubusercontent.com/yjj79819/tvbox-live-daily/main/output/tvbox_live.json`

> 「假可用」指返回 200 但内容不对（拿到了 HTML 错误页），不能算能用。
