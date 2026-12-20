最开始是方便我自己查看一些图片数据的，后面看着不得劲，就加入了哈希搜索和 comfyui 解析，支持大部分的绘画工具生成图片的解析，包括但不限于 novelai，webui，comfyui 等工具。

关于 comfyui 的解析：如果工作流非常的复杂，文本框过多，可能会解析错误或者干脆无法解析，推荐使用 [ComfyUI-smart_save_image-](https://github.com/LSXH571/ComfyUI-smart_save_image-) 保存节点，这个节点我在我朋友那拿到的，不知道是否有其他人建立仓库，但是我自己修改了它的保存逻辑，可以应对大部分的工作流解析而不会丢失信息，它是根据 webui 的保存逻辑方法基础上改进的，具体的您可以自己去看看。

---

# 图片元数据解析

单文件纯前端工具。拖入 AI 绘画图片，直接读出提示词、模型、LoRA、哈希值、采样参数等；**图片全程在本机解析，不上传**。

## 使用

1. 下载 `metadata-reader.html`，用 Chrome / Edge 双击打开，无需安装、构建或依赖。
2. 拖放、点击选择或 `Ctrl+V` 粘贴图片，支持一次载入多张并逐张切换。
3. 左侧「读取范围」可选 自动 / 仅完整数据 / 仅隐层数据；右上角切换白天 / 夜间模式。

四个标签页：**概览与参数分类** / **原始数据** / **隐写诊断与对比** / **GitHub 项目与仓库**。

> 若 `file://` 下 GitHub 面板被浏览器跨域策略拦截，在目录内运行 `python -m http.server`，再访问 `http://127.0.0.1:8000/metadata-reader.html`。图片解析本身不受影响。

**在线使用**：仓库开启 GitHub Pages 后访问 `xxx.github.io/仓库名/metadata-reader.html`。

## 支持格式

| 来源 | 读取内容 |
| --- | --- |
| NovelAI | PNG `tEXt` / `zTXt` / `iTXt` 的 `Comment` JSON；alpha / RGB 通道 LSB 隐写（`stealth_pngcomp` 等 4 种 magic） |
| A1111 / Forge / SD.Next | `parameters` infotext：`Model hash`、`Lora hashes`、`TI hashes`、`Model`、Steps / Sampler / CFG / Seed / Size / Version |
| ComfyUI | `prompt` / `workflow` 节点图：checkpoint、LoRA 名称与权重、KSampler、全部文本框 |
| InvokeAI / Fooocus / SwarmUI / Easy Diffusion | 各自的 JSON 与逐行 `key: value` |
| Midjourney | EXIF / XMP / `Description` 中的提示词与 `--v --ar --s --seed` 等参数 |
| JPEG / WebP | EXIF UserComment、XMP、JPEG COM、WebP RIFF 文本块 |

## 功能

- **参数分类**：基本信息、正负面提示词、模型数据信息、V4/V4.5 角色提示、采样与尺寸、图生图 / ControlNet 等；未知字段原样保留。
- **模型一行看清**：名字后直接跟哈希、权重、底模、VAE，原始字段收进折叠区。
- **ComfyUI 友好**：正负面直接展示，不被工作流掩盖；其余文本框逐个折叠，按需展开。
- **联网模型反查（自动）**：按哈希 / 模型名查 Civitai 与 Hugging Face，命中才在对应模型下方生成跳转链接。离线、404、限流静默跳过；直连不可达自动回退备用域 / 镜像（`civitai.red`、Xget、`hf-mirror.com`），完整 SHA256 另附 CivArchive 存档页。
- **其它**：生成工具与版本号识别、速览卡片、原始数据、隐写诊断、明文 vs 隐层对比、复制字段、导出 JSON、GitHub 仓库浏览与离线格式速查。

## 示例图

| 文件 | 内容 |
| --- | --- |
| `sample-novelai.png` | NovelAI 完整数据 + 隐层 `stealth_pngcomp` |
| `sample-stable-diffusion.png` | A1111 infotext，含大模型哈希、两个 LoRA 哈希与权重、TI 哈希 |
| `sample-comfyui.png` | ComfyUI 节点图，含 5 个文本框 |

## 隐私与网络

仅两处发起对外请求：GitHub 面板（公开仓库）、模型反查（Civitai / Hugging Face 公开 API 及镜像）。**图片不会上传**，断网时全部本地解析功能可用。

## 已知限制

- 隐写数据要求无损 RGBA 像素：转 JPEG、截图、社交软件重编码、扁平化为 RGB、缩放或裁剪都会破坏它。
- 建议支持 `DecompressionStream` 的现代浏览器，缺失时自动降级。
- 模型反查只覆盖站点已公开的模型，不保证命中。

---

实现依据：`NovelAI/novelai-image-metadata`、`AUTOMATIC1111/stable-diffusion-webui`、`comfyanonymous/ComfyUI`、`deepratna-awale/sd-parsers`、`padeoe/hf-mirror-site` 等；完整清单见工具内「GitHub 项目与仓库」。
