# 地址可用性验证

生成时间：2026-12-12 10:03:20　仓库：`yjj79819/tvbox-live-daily`　分支：`main`

## 结论

- **最快可用通道：gh-proxy.com**，平均 0.12s
- 可用通道 4 / 5

## 通道排名

| 通道 | 可用文件 | 平均耗时 | 覆盖率 |
|---|---|---|---|
| gh-proxy.com | 4/4 | 0.12s | 100% |
| 直连 | 4/4 | 0.18s | 100% |
| ghfast.top | 4/4 | 0.35s | 100% |
| jsDelivr | 4/4 | 0.73s | 100% |
| ghproxy.net | 0/4 | 0.0s | 0% |

## live.txt

本地文件：30317 字节，sha256 前 12 位 `58727bd77988`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.3s | 30317B | 一致 |  |
| ghproxy.net | 不可达 | 0 | 15.32s | 0B | - | 连接超时/被重置 |
| ghfast.top | 可用 | 200 | 0.7s | 30317B | 一致 |  |
| gh-proxy.com | 可用 | 200 | 0.12s | 30317B | 一致 |  |
| jsDelivr | 可用 | 200 | 1.6s | 30317B | 一致 |  |

## tvbox_live.json

本地文件：1046 字节，sha256 前 12 位 `0b5f11c4c1ab`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.13s | 1046B | 一致 |  |
| ghproxy.net | 不可达 | 0 | 15.3s | 0B | - | 连接超时/被重置 |
| ghfast.top | 可用 | 200 | 0.23s | 1046B | 一致 |  |
| gh-proxy.com | 可用 | 200 | 0.04s | 1046B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.34s | 1046B | 一致 |  |

## live_ipv6.txt

本地文件：90500 字节，sha256 前 12 位 `abda26e4e191`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.18s | 90500B | 一致 |  |
| ghproxy.net | 不可达 | 0 | 15.27s | 0B | - | 连接超时/被重置 |
| ghfast.top | 可用 | 200 | 0.21s | 90500B | 一致 |  |
| gh-proxy.com | 可用 | 200 | 0.16s | 90500B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.54s | 90500B | 一致 |  |

## live.m3u

本地文件：31656 字节，sha256 前 12 位 `2c69b9c1c1f3`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.1s | 31656B | 一致 |  |
| ghproxy.net | 不可达 | 0 | 15.26s | 0B | - | 连接超时/被重置 |
| ghfast.top | 可用 | 200 | 0.25s | 31656B | 一致 |  |
| gh-proxy.com | 可用 | 200 | 0.16s | 31656B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.45s | 31656B | 一致 |  |

## TVBox 该填哪个地址

- live.txt：`https://gh-proxy.com/https://raw.githubusercontent.com/yjj79819/tvbox-live-daily/main/output/live.txt`
- tvbox_live.json：`https://gh-proxy.com/https://raw.githubusercontent.com/yjj79819/tvbox-live-daily/main/output/tvbox_live.json`

> 「假可用」指返回 200 但内容不对（拿到了 HTML 错误页），不能算能用。
