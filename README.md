# zxbio-content

Bio小菜鸟 / BioRookies 公众号文章的配图托管仓库。

## 目录说明

- `dsh-figure/` — DeepSeek Harness 系列教程截图（18 张步骤图 + 1 张封面图）

## 用途

公众号文章里通过 GitHub raw 链接引用这里的图片，避免本地换路径导致裂图：

```
https://raw.githubusercontent.com/ZXBIO/zxbio-content/main/dsh-figure/<文件名>
```

## 维护

本地仓库路径：`E:\BioRookies\content\.tmp-repo`

图片改完后：

```bash
git add dsh-figure/
git commit -m "更新配图"
git push origin main
```
