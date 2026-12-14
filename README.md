# 云端直播源管理模块

负责：从网络抓取直播源 → 中文分类映射 → ffprobe 真实清晰度校验 → 生成 `data/channels.json` → 每天自动更新。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `scripts/fetch_sources.py` | 主脚本：抓取、去重、分类、校验、输出 JSON |
| `scripts/channel_map.py` | 央视/卫视中文映射、省级频道自动翻译、境外频道过滤 |
| `data/channels.json` | 产物：供客户端下载的结构化频道列表 |
| `.github/workflows/update.yml` | 定时任务：每天北京时间 08:00 运行主脚本并提交变更 |

## 本地运行

```bash
cd scripts
python3 fetch_sources.py                       # 默认门槛 720P
python3 fetch_sources.py --min-height 1080     # 提高到 1080P
python3 fetch_sources.py --extra https://xxx/my.m3u   # 追加自定义源
python3 fetch_sources.py --out ../data/channels.json  # 指定输出
```

依赖：Python 3.8+（仅标准库）、`ffprobe`（来自 ffmpeg）。

Linux 安装 ffprobe：`sudo apt-get install -y ffmpeg`

## 扩展直播源

编辑 `scripts/fetch_sources.py` 顶部的 `DEFAULT_SOURCES`，追加 M3U 地址即可。脚本会：

- 抓取所有源并合并，按 URL 去重；
- 用 `channel_map.py` 把央视归入「中央台」、省级频道归入「各省频道」，过滤境外频道；
- 名义分辨率低于门槛的源直接淘汰；
- 用 ffprobe 读取每条流真实分辨率，仅 ≥ 门槛的标记为已验证；
- 每个频道保留最多 3 条备用源，验证通过的排前面；
- 若本期通过校验的频道少于 10 个，判定源异常，**不覆盖**已有数据。

新增/修正频道中文名：编辑 `channel_map.py` 的 `CCTV_NAMES`、`SATELLITE_NAMES`、`PROVINCE_EXACT_NAMES` 三个字典。

## 定时任务

`.github/workflows/update.yml` 已配置 `schedule: cron '0 0 * * *'`（UTC 00:00 = 北京时间 08:00），并开启 `workflow_dispatch` 支持手动触发。在 GitHub 仓库 Settings → Actions → General 中确保 Workflow permissions 为 **Read and write**，否则无法自动提交更新。

## channels.json 结构

```json
{
  "version": "2026-12-13T09:14:14Z",
  "min_resolution": 720,
  "categories": [
    {
      "id": "cctv",
      "name": "中央台",
      "channels": [
        {
          "id": "CCTV1",
          "name": "CCTV-1 综合",
          "province": "",
          "logo": "...",
          "resolution": "1080p",
          "verified": true,
          "urls": ["备用地址1", "备用地址2"]
        }
      ]
    },
    { "id": "province", "name": "各省频道", "channels": [] }
  ],
  "stats": { "cctv_channels": 32, "province_channels": 49, "verified_channels": 44, "total_urls": 106 }
}
```

客户端按 `categories → channels → urls` 解析；`id` 是稳定的频道标识，用于记忆上次频道；`urls` 为播放失败时的回退顺序。
