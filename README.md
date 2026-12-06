# gh-home

我的 GitHub 主页。整页是一张从 ink-studio 逐帧渲染出来的像素桌面，鼠标移到桌面的东西上会亮起来，点下去有反应。

## 结构

```
site/
  index.html          页面本体
  assets/
    frames/f000.png…  24 帧循环（粒子在下落）
    hit.png           同机位的色块遮罩，用来判断点到了什么
    meta.json         画布尺寸、帧数、每个色块对应的物件名
    data.json         仓库列表、分组、分组标题
```

页面不依赖任何框架，也不需要构建。帧序列按 `meta.json` 的 `fps` 循环播放，鼠标坐标先换算回 900×540 的图，再查 `hit.png` 的颜色得到物件名。

## 点击去哪

| 桌面上的东西 | 名字 | 去向 |
| --- | --- | --- |
| 像素头像 / 用户名 | `plate` | 仓库列表页 |
| 我的头像全息屏 | `holo` | 角色扮演相关（人格、设定、记忆） |
| 桌面机器人 | `robot` | AI / agent 相关的其余仓库 |
| 游戏机 | `switch` | 游戏 |
| 书堆 | `books` | 没归类的 |
| 我的化身 / 银狼 | `me` `wolf` | 打了 `eidos` 标签的仓库（现在为空） |
| 开发板 | `board` | dku-robomaster/infantry1 |

## 改分组

只改 `assets/data.json` 的 `groups` 就行，页面不用动。

## 放上 GitHub Pages

1. 建仓库（比如 `c137650.github.io`，或者任意仓库再加 `docs/`）。
2. 把 `site/` 里的东西全部拷贝到仓库根目录（或 `docs/`）。
3. Settings → Pages → Source 选分支和目录，保存。
4. 等一两分钟，访问 `https://c137650.github.io/`。

命令行做法：

```bash
cd site
git init
git add .
git commit -m "desk scene"
git branch -M main
git remote add origin https://github.com/c137650/c137650.github.io.git
git push -u origin main
```

## 重新渲染

```bash
# 单帧
SCENE=scene/desk2.js OUT=out/x.png DETAIL=190 RW=1400 RH=860 PX=1 RAW=1 T=0.5 node tools/quick.cjs

# 帧序列
node tools/frames.cjs

# 遮罩（改了物件位置就要重出，并把新图覆盖到 site/assets/hit.png）
SCENE=scene/desk-hit.js OUT=site/assets/hit.png DETAIL=200 RW=900 RH=540 PX=1 RAW=1 node tools/quick.cjs
```
