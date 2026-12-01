# xiuxian-assets

修仙机器人（[QQbot-xiuxian-game](https://github.com/joezjm/QQbot-xiuxian-game)）运行所需的字体与图片资源包。本仓库只存放资源，不含代码。

## 内容

资源包 `xiuxian.zip` 发布在 Release `v0` 下，共 153 个文件，解压后约 56 MB：

| 目录 | 文件数 | 用途 |
|:---|---:|:---|
| `font/` | 3 | 字体：`SarasaMonoSC-Bold.ttf`、`SourceHanSerifCN-Heavy.otf` |
| `卡图/` | 117 | 卡牌图片 |
| `boss_img/` | 33 | Boss 图片 |

## 下载

```text
https://github.com/joezjm/xiuxian-assets/releases/download/v0/xiuxian.zip
```

校验（`SHA256SUMS` 与仓库同目录）：

```bash
curl -fLO https://github.com/joezjm/xiuxian-assets/releases/download/v0/xiuxian.zip
echo "e6c019c8de757264c376671954cb365c337b4ad25ac2f4d5f8235015b47e3393  xiuxian.zip" | sha256sum -c -
```

## 使用

机器人首次启动时若缺少 `data/xiuxian/font/SarasaMonoSC-Bold.ttf`，会自动下载并解压本资源包。也可以手动放置：

```bash
unzip -o xiuxian.zip -d <安装目录>/data/xiuxian/
ls <安装目录>/data/xiuxian/font/
```

解压后应出现 `font/`、`卡图/`、`boss_img/` 三个目录。资源包不含任何数据库文件，不会覆盖玩家数据。

## 来源与版权

见 [NOTICE.md](NOTICE.md)。
