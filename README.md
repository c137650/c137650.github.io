# gh-home

我的 GitHub 主页。整页是一张从 ink-studio 逐帧渲染出来的像素桌面，鼠标移到桌面的东西上会亮起来，点下去有反应。

## 结构

```
site/
  index.html          页面本体
  assets/
    frames/f000.png   桌面画面，单帧，摄像机不动
    hit.png           同机位的色块遮罩，用来判断点到了什么
    meta.json         画布尺寸、帧数、色块对应物件
    data.json         分组 → topic 的映射，以及只有名字的兜底列表
    repos.json        仓库快照，接口拿不到数据时面板用这份
```

页面不依赖任何框架，也不需要构建。画面是一张静止的图，动的东西只有页面自己那层 canvas 粒子：按 `hit.png` 的色块区域撒点，颜色跟物件走，往上飘。鼠标坐标先换算回 900×540 的图，再查 `hit.png` 的颜色得到物件名。

点物件不是换页，是推镜：按物件包围盒算出缩放和位移，画布在 0.44 秒内平移过去，物件停在面板左边的空位里，点空白或 Esc 退回全景。地址栏同步成 `?g=role-play` 这样的分组名，刷新和分享都能直达同一个物件。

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
| 牛皮纸信封 | `letter` | 简历（不在 GitHub 上，内容写在 index.html 的 RESUME 里） |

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
# 单帧。MOTES=0 必须带：颗粒是页面里那层 canvas 做的，
# 帧里再烤一层就变成两层颗粒叠在一起
SCENE=scene/desk2.js OUT=site/assets/frames/f000.png DETAIL=150 RW=900 RH=540 PX=1 RAW=1 MOTES=0 T=0 node tools/quick.cjs

# 热区（改了物件位置就要重出）
SCENE=scene/desk-hit.js OUT=site/assets/hit.png DETAIL=160 RW=900 RH=540 PX=1 RAW=1 HIT_PAD=0 node tools/quick.cjs

# 没有浏览器时的自测：热区、点选、推镜落点、面板条目
node tools/page-test.cjs
```

`desk2.js` 里那段 `EMIT` 是烤进画面的颗粒，默认开着。页面上已经有 canvas 粒子层，两边同时开就是双份，所以出图一律 `MOTES=0`。
