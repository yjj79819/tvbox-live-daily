# 地址可用性验证

生成时间：2026-12-02 15:27:36　仓库：`yjj79819/tvbox-live-daily`　分支：`main`

## 结论

- **最快可用通道：ghfast.top**，平均 0.25s
- 可用通道 4 / 5

## 通道排名

| 通道 | 可用文件 | 平均耗时 | 覆盖率 |
|---|---|---|---|
| ghfast.top | 4/4 | 0.25s | 100% |
| gh-proxy.com | 4/4 | 0.25s | 100% |
| 直连 | 4/4 | 0.26s | 100% |
| jsDelivr | 4/4 | 0.41s | 100% |
| ghproxy.net | 0/4 | 0.0s | 0% |

## live.txt

本地文件：29273 字节，sha256 前 12 位 `ed2f91516b39`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.22s | 29273B | 一致 |  |
| ghproxy.net | 不可达 | 0 | 15.39s | 0B | - | 连接超时/被重置 |
| ghfast.top | 可用 | 200 | 0.26s | 29273B | 一致 |  |
| gh-proxy.com | 可用 | 200 | 0.21s | 29273B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.5s | 29273B | 一致 |  |

## tvbox_live.json

本地文件：1046 字节，sha256 前 12 位 `0b5f11c4c1ab`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.3s | 1046B | 一致 |  |
| ghproxy.net | 不可达 | 0 | 15.35s | 0B | - | 连接超时/被重置 |
| ghfast.top | 可用 | 200 | 0.28s | 1046B | 一致 |  |
| gh-proxy.com | 可用 | 200 | 0.2s | 1046B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.32s | 1046B | 一致 |  |

## live_ipv6.txt

本地文件：90535 字节，sha256 前 12 位 `6b376ed02d40`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.38s | 90535B | 一致 |  |
| ghproxy.net | 不可达 | 0 | 15.33s | 0B | - | 连接超时/被重置 |
| ghfast.top | 可用 | 200 | 0.31s | 90535B | 一致 |  |
| gh-proxy.com | 可用 | 200 | 0.4s | 90535B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.48s | 90535B | 一致 |  |

## live.m3u

本地文件：31592 字节，sha256 前 12 位 `2b85abb87f88`

| 通道 | 结论 | 状态码 | 耗时 | 大小 | 内容与本地 | 备注 |
|---|---|---|---|---|---|---|
| 直连 | 可用 | 200 | 0.13s | 31592B | 一致 |  |
| ghproxy.net | 不可达 | 0 | 15.36s | 0B | - | 连接超时/被重置 |
| ghfast.top | 可用 | 200 | 0.15s | 31592B | 一致 |  |
| gh-proxy.com | 可用 | 200 | 0.18s | 31592B | 一致 |  |
| jsDelivr | 可用 | 200 | 0.35s | 31592B | 一致 |  |

## TVBox 该填哪个地址

- live.txt：`https://ghfast.top/https://raw.githubusercontent.com/yjj79819/tvbox-live-daily/main/output/live.txt`
- tvbox_live.json：`https://ghfast.top/https://raw.githubusercontent.com/yjj79819/tvbox-live-daily/main/output/tvbox_live.json`

> 「假可用」指返回 200 但内容不对（拿到了 HTML 错误页），不能算能用。
