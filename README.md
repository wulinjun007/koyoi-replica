# Koyoi · 今宵（1:1 复刻）

> 对 <https://koyoi.fun/> 的 1:1 复刻，用于个人网站合集展示，已获原作者授权。
> 原作：[ashstarry/echoing-green](https://github.com/ashstarry/echoing-green)（作者 Yuanshun Dong）

**This town does whatever you say.** 一座装在音乐盒里的纸艺小镇：输入任意一句话，整座小镇都会放下手里的事，用自己的方式回应你。

**线上地址**：<https://wulinjun007.github.io/koyoi-replica/>

## 复刻说明

- 站点文件取自上游公开快照（release `koyoi2-cp74-b0b446353607`，checkpoint 74，提交 `b58b288`），页面代码、模型、贴图、影片与音乐均未改动。
- 与原站部署相关的差异只有两处：
  1. 移除了原站绑定自定义域名 `koyoi.fun` 的 `CNAME`，改为 GitHub Pages 项目子路径（`/koyoi-replica/`）部署；站点使用相对路径，子路径下全部资源可正常加载。
  2. 原站的语义心愿网关（`src/deployment-config.mjs` 中的 `API_BASE`）只允许 `https://koyoi.fun` 跨域调用，在本站域名下会被拒绝；页面会自动回退到内置的本地倾听规则（中英文关键词场景表）、快捷心愿与小镇手记动作，其余体验与原站一致。本仓库不包含、也不需要任何 API Key。
- 全部静态资源随仓库本地化，无构建步骤，不加载统计或追踪脚本，字体自托管。

## 原站特性

- 开场影片自动播放并落到实时小镇；小镇在浏览器中本地模拟（Three.js）。
- 输入一句话向小镇许愿：天气、光线、居民、电车、灯笼树、烟花、远海与小剧场都会回应，不同的话得到不同的回应。
- 为桌面与横屏 iPad 设计；默认英文，声音默认开启（浏览器可能需要一次点击或按键）。
- 存档只保存在浏览器本地。

## 本地预览

用任意静态 HTTP 服务器托管仓库根目录即可，无构建步骤：

```sh
python3 -m http.server 8765
# 打开 http://127.0.0.1:8765/
```

## 目录

```
index.html            页面结构、样式壳与入口
src/                  小镇运行时（Three.js 场景、居民、动作与心愿调度）
ui2/                  界面贴图、字体与音乐盒外观素材
assets/               小镇模型 town.glb、动作总表、音乐与支持数据
plates/               天空与场景手绘板
film/                 开场与展示影片
vendor/               Three.js 及解码库（保留自带许可）
development/          可编辑源码、网关源码与历史检查点（上游附带）
verification/         验证用例与截图（上游附带）
```

## 来源与署名

- 原作 **Koyoi · 今宵**：<https://koyoi.fun/>，源码仓库 <https://github.com/ashstarry/echoing-green>
- 复刻与部署：吴林骏（[wulinjun007](https://github.com/wulinjun007)），已获原作者授权复刻并展示；素材版权归原作者所有。
- Koyoi 是日语「今宵」：<https://kotobank.jp/word/今宵-505038>
- Three.js 及其解码库保留 `vendor/` 内自带的许可声明。
- 背景音乐：作者提供的 **灯火未眠 B — game loop**，按原始速度与音高播放。
- 小镇模型、音乐盒、开场影片、场景设计与行为逻辑均为原项目资产。

## License

原仓库源码（JavaScript、HTML、CSS、脚本、测试与网关）以 [MIT License](LICENSE) 发布（Copyright (c) 2026 Yuanshun Dong），本复刻保留同一许可与版权声明。

原仓库同时说明：MIT License 不覆盖创作素材——小镇与角色模型、贴图与手绘板、音乐盒、开场与展示影片、音乐与音效、图片以及 Koyoi 名称与 Logo；这些素材在本复刻中的使用已获原作者授权，版权仍归原作者所有。`vendor/` 下的第三方库保留各自的许可。
