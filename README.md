# 奶蛙逛河地大 · 增强版（非官方）

基于前辈作品《奶蛙逛河地大》改编的 3D 校园云漫游：一只背着书包、端着咖啡的奶蛙，在河北地质大学新校区／老校区里散步、打卡、合影、坐导览车、进图书馆。

- 原站：<https://mayliang1007-oss.github.io/may1007/hgu-walk/>
- 本仓库：纯静态站点，无需构建，上传即可用 GitHub Pages 托管。

## 在线游玩

启用 GitHub Pages 后：`https://<你的用户名>.github.io/<仓库名>/`

## 操作

- `W A S D` / 方向键：移动；`Shift` 跑；`空格` 跳
- 拖动画面转视角，滚轮 / 双指缩放；点地面自动走过去
- `M` 地图（含卫星对照）｜`P` 合影｜`R` 回校门｜`L` 图书馆步道
- `E` 上/下导览车；在车上：`W` 油门、`S` 刹车/倒车、`A D` 转向、`空格` 手刹停车、`T` 自动导览、`V` 切换第一/第三人称
- 走近图书馆正门：门自动打开，按 `E` 或点按钮，经过场动画进入图书馆室内
- 手机：左下摇杆移动，右下按钮跑/跳；车上用触屏方向键和油门刹车

## 增强内容

- 自动导览、20 条打卡彩蛋知识卡、语音朗读、相册与九宫格分享海报
- 可驾驶导览车（手动驾驶 / 自动环线讲解 / 第一人称 / 倒车 / 下车）
- 推门进图书馆 + 书库式室内（分类书架、真实书名书脊、阅览桌摊开的书、借还台、OPAC 等）
- 导览路线小地图描线（雷达 + 大地图）
- 昼夜三档、晴雨雪、四季、中英双语、字号三档、减弱动效、位置续玩、吉祥物换装
- 画质三档、PWA 离线缓存（sw.js，仅 https/localhost 生效）

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 单文件整站（约 1.6MB，内联 Three.js 与全部资源，零外部请求） |
| `sw.js` | Service Worker 离线缓存（相对路径，缓存名 `naiwa-site-v15`） |
| `manifest.webmanifest` | PWA 清单（`start_url: ./index.html`，相对路径） |
| `icon.svg` | 图标 |
| `.nojekyll` | 告诉 GitHub Pages 不要跑 Jekyll，原样输出静态文件 |

## 部署到 GitHub Pages

1. 在 GitHub 新建公开仓库，例如 `hgu-walk-v2`（不要勾选 README / .gitignore / license）。
2. 进入仓库 → **Add file → Upload files** → 把本文件夹里的 `index.html`、`sw.js`、`manifest.webmanifest`、`icon.svg`、`.nojekyll`、`README.md` 全部拖进去 → **Commit changes**。
3. 仓库 **Settings → Pages** → Build and deployment → Source: **Deploy from a branch**；Branch 选 `main`、目录选 `/(root)` → **Save**。
4. 等 1–3 分钟刷新 Pages 页面，顶部出现链接即可访问：`https://<你的用户名>.github.io/<仓库名>/`。

更新版本时：重新上传新的 `index.html` 并同步改 `sw.js` 里的缓存名（`naiwa-site-v15` → 新版本号），避免老访客读到旧缓存。

## 说明

- 非官方学生作品，与学校官方无关；建筑为艺术化低模重建，不代表真实尺寸。
- 致敬并基于前辈原作改编，原站版权/署名归原作者；本增强版为其上的二次创作。
- 全部贴图/纹理/模型由代码生成或内嵌在 `index.html` 内，除系统字体外无外部依赖。
