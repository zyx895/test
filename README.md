# zyx895/test 仓库说明

> 本仓库是 **github-helper（GitHub 镜像加速代理）** 项目的**镜像可用性探测探针仓库**。
> 它不承载业务代码，只提供几个用于「检测上游加速镜像是否可用」的固定测试文件，同时承载本项目的帮助文档。

---

## 一、这个仓库是干什么的

`github-helper` 启动后，会按配置 `config/config.yaml` 里的 `manual_mirrors` 列表，
对每一个候选加速镜像站发起探测（HEAD/GET 请求），判断该镜像当前能否使用。

探测用的「靶子文件」就放在**本仓库**里：

| 配置项 | 探测内容 | 指向本仓库的文件 |
| --- | --- | --- |
| `probe_url` | 验证镜像能否「**打开/代理图片**」（图片能力） | `github.png` |
| `probe_download_url` | 验证镜像能否「**加速下载**」（下载能力） | `README.md` |

每个镜像会被标记为两种能力之一或兼具：
- **可打开图片**：用于网页浏览 / 图片预览场景（走 `BestImage()` 择优）
- **可下载**：用于 Release / Archive / 文件下载加速（走 `AllDownload()` 择优，是超集）

这样设计后，像 `ghproxy.homeboyc.cn` 这种「屏蔽 raw 图片、但下载正常」的镜像，
也能被正确识别为「仅可下载」镜像并纳入下载链路，不再被误杀。

---

## 二、文件清单与用途

| 文件 | 大小 | 用途 |
| --- | --- | --- |
| `github.png` | 约 5.4 KB | **图片能力探测样本**。`probe_url` 指向 `https://raw.githubusercontent.com/zyx895/test/main/github.png`，要求为真实 PNG 图片（`image/png`），供镜像图片能力探测使用。 |
| `README.md` | — | **双重用途**：① **下载能力探测样本**，`probe_download_url` 指向 `https://github.com/zyx895/test/raw/main/README.md`（要求非 `text/html`，即放行）；② **本项目的帮助 / 说明文档**，由维护者维护。 |
| `github.zip` | 约 5.4 KB | 备用测试样本（可选，当前未接入探测）。 |

---

## 三、运维注意事项（非常重要）

本仓库作为探测探针依赖，**请勿随意改动**，否则会导致所有镜像被误判为「不可用」：

1. **不可删除本仓库**：删除后 `probe_url` / `probe_download_url` 全部 404，所有镜像会被同时判为图片、下载均不可用。
2. **不可设为私有仓库**：`raw.githubusercontent.com` 对私有库需要鉴权，探针不带 token 会直接失败。
3. **文件不可改名、不可移动到其他分支**：探测地址硬编码为 `main` 分支 + 固定文件名（`github.png`、`README.md`）。如需改名，务必同步修改 `github-helper` 的 `config/config.yaml` 中对应地址。
4. **`github.png` 必须是真实图片**：需为非 0 字节的 `image/png`，否则图片能力探测会失败（探测逻辑按 `image/*` 前缀或 JPEG 魔术字节判定）。
5. **GitHub 偶发不可达属预期现象**：你提到「有时打不开网站」，这是 GitHub 从你的网络侧偶发不可连。
