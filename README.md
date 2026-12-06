# Lookbook 穿搭审美技能与风格库

这是一份个人整理的资料，用来判断穿搭图是否好看、是否匹配场景，并据此写生图提示词。内容包括一份「Lookbook 审美判断」技能，以及从公开穿搭图文中提炼出的风格库（小醒、池塬、雅八）。配合 Grok 或图像模型使用，不是官方产品，也不声称经过模型训练或保证生成效果。

源帖版权仍归原博主。本仓库只收录我们自己写的规则、逐帧分析和提示词，不含原图或截图。风格库正文里若提到 `shots/`、`cropped/` 等本地路径，对应的配图已因版权原因从本公开仓库中省略。

尚未选定开源许可证。

## 有什么用

这套资料解决穿搭生图里最容易走偏的两步：给一套衣服找到匹配的场景，以及判断生成出来的图像不像真人出门拍的。它不是自动生图软件，而是给 Grok、图像模型或协助你的 Agent 用的规则和参考库。

具体做三件事：

1. **选场景**：先判断这套衣服属于哪种视觉语言，再筛选光、色、场合都匹配的场景组。
2. **写提示词**：按姿态、构图和服景搭配，写出可直接用的中文生图提示词。
3. **验收成图**：检查换人或换装后的照片，看比例、面料、光线和松弛感是否成立，能不能发。

## 用在什么地方

用在日常的 AI 穿搭出图流程里，尤其是这些环节：

- 有了白底模特图之后，要搭配场景、写提示词，再交给 Google Flow、反重力（Antigravity）、Gemini 等图像模型生成
- 把人换进街景、胡同、咖啡馆、古建等场景后，验收成图是否自然、有质感、适合发布
- 在 Grok Bot 或其他 Agent 里加载 Lookbook 技能，用同一套标准筛场景和验收成图

风格库用来学习构图和衣服与场景的搭配方式，不是为了生成原博主的脸，也不是原样复制她们的照片。

## 目录

```
skills/lookbook/SKILL.md                 审美判断技能：筛场景、验收成图
prompts/xiaoxing-prompt-template.md      中文生图提示词模板（含雅八、池塬扩展）
style-libraries/xiaoxing/style_library.md  小醒风格库（约 30 条图文）
style-libraries/chiyuan/style_library.md   池塬风格库（约 15 条图文）
style-libraries/yaba/style_library.md      雅八风格库（约 15 条图文）
style-libraries/shared/                    三库共用索引与合并规则
```

## 怎么用 Lookbook 技能

`skills/lookbook/SKILL.md` 做两件事：筛选与锁定穿搭相匹配的场景，以及验收把人换进那些场景后的成图。

使用顺序：

1. 先根据白底图或整套穿搭，写清这套衣服的视觉语言、正式度、廓形、材质颜色、适合出现的场合，以及拒绝清单。
2. 再按「三秒印象 → 眯眼 → 明度 → 留白 → 裁切 → 语言和光」看图，不要一上来用「高级感」代替判断。
3. 筛场景时，先过缩略图，再看底座组是否同一次出门、同一套衣服、光色与语言一致。
4. 验收成图时，人脸、衣服、比例、光线同源和身体松弛是硬性条件；过了再看质感。

## 怎么用风格库写提示词

先读 `prompts/xiaoxing-prompt-template.md`（主模板、硬规则、用词禁区，以及雅八、池塬的选景扩展），再按服装色调和轮廓在三个风格库里选**一个**主场景：

- **小醒**：基础站坐、雨景撑伞、水边石栏、灰砖胡同、白门框绿植、水泥台阶。
- **雅八**：中式古建（月洞门、石桥、宫墙）、湖岸木栈、石建拱廊；全黑层叠、极阔裤。
- **池塬**：都市咖啡馆、小店、面包店、花店、欧式花园或联排立面；针织开衫、短夹克、皮衣与阔腿牛仔。需要同一场景多种构图时优先看这一库。

共享增量规则在 `style-libraries/shared/`。`style-libraries/shared/README.md` 和提示词模板里仍保留当初工作目录的绝对路径（如 `/workspace/xiaoxing/...`），在本仓库中请改看上面的相对路径。风格库是对公开帖的文字分析，不是原图下载，也不是拍摄元数据。

---

# Lookbook skill and style libraries

A personal collection for matching outfit scenes and writing image prompts: an aesthetic-judgment skill plus style libraries distilled from public posts by Xiaoxing (小醒), Chiyuan (池塬), and Yaba (雅八). For use with Grok or image models. Not an official product, and not a trained model.

**What it's for.** It helps with the two steps that most often go wrong in AI outfit photography: finding a scene that matches the clothes, and judging whether a generated image looks like a real person photographed outdoors. It is a set of rules and references, not an image generator.

**Where to use it.** After you have a white-background model photo, use it to pick scenes and write Chinese prompts for tools such as Google Flow, Antigravity, or Gemini; then use the same criteria to review the finished images. It can also be loaded as a skill in Grok Bot or other agents. The libraries teach composition and outfit-scene pairing; they are not for reproducing a blogger's face or copying their photos.

Source posts remain the bloggers' copyright. This repo contains only our written rules, analysis, and prompts—not original photos. Accompanying screenshots referenced in the libraries are omitted from this public repo for copyright reasons.

No license has been chosen yet.
