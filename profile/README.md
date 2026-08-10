<div align="center">

# 橙子简历

### 不只改简历，陪你把找工作这件事做对。

[![访问官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-chengzicv.com-F47B20?style=flat-square&logo=googlechrome&logoColor=white)](https://chengzicv.com)
[![Career Skills](https://img.shields.io/badge/ChengziCV-Career%20Skills-F47B20?style=flat-square&logo=github&logoColor=white)](https://github.com/chengzicv/chengzicv-career-skills)
[![License](https://img.shields.io/github/license/chengzicv/chengzicv-career-skills?style=flat-square&label=License)](https://github.com/chengzicv/chengzicv-career-skills/blob/main/LICENSE)

[免费优化简历（无广告、无水印）→](https://chengzicv.com) · [查看开源修改方法论 →](https://github.com/chengzicv/chengzicv-career-skills)

<sub>20+ 次迭代 · 500+ 份简历修改 · 100+ Offer</sub>

</div>

## 很多求职工具拿到简历就开始润色

句子是好看了，但里面哪些是你真做过的、数字怎么算的、面试官继续追问时怎么解释，往往没人管。

橙子简历先看真实做过什么，再看目标岗位会关心什么。简历能先改就先改，缺信息时一次只问一件事；面试先让你自己答，答完再追问、讲解和复测；复盘时尽量回到你的原话，不凭感觉下结论。

不知道可以说不知道，记不清可以跳过。没有把参考案例里的数字塞进你的简历，也不会因为某项能力没问到，就直接说你不行。

## 它是怎么做的？

```mermaid
graph LR
    classDef input fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000;
    classDef process fill:#fff9c4,stroke:#f9a825,stroke-width:2px,color:#000;
    classDef output fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000;

    Material["拿出背景、材料、JD 或面试记录"]:::input --> Fact["①：分清做过什么、哪里没说清"]:::process
    Fact --> Target["②：找到最值得改或追问的地方"]:::process
    Target --> Action["③：一次只处理一件事"]:::process
    Action --> Result["④：改写、讲解或复盘"]:::output
    Result --> Retest["⑤：换个问法再试一次"]:::output
    Retest -.->|"有了新信息"| Fact
```

不是套一遍固定话术就结束。哪里没说清，就继续问哪里；学过的内容，再换个问法看看是不是真的会了。

## 这套 Skills 能帮你完成什么？

总入口负责判断先做什么，六个执行入口各做一件事：

| 你的任务 | 使用的 Skill | 你会得到 |
| --- | --- | --- |
| 不知道该从哪一步开始，或希望按完整链路推进 | [`$chengzicv`](https://github.com/chengzicv/chengzicv-career-skills/tree/main/chengzicv) | 根据材料和期限选择当前入口，并直接开始 |
| 没有简历、材料零散，想先把背景和经历建档 | [`$chengzicv-profile`](https://github.com/chengzicv/chengzicv-career-skills/tree/main/chengzicv-profile) | 可持续补充的档案快照、材料索引、待确认项和下一步 |
| 处理职业方向、岗位取舍、转行与现实入口 | [`$chengzicv-career`](https://github.com/chengzicv/chengzicv-career-skills/tree/main/chengzicv-career) | 当前决定、少量方向假设和第一轮现实验证 |
| 整理或改写简历与配套材料 | [`$chengzicv-resume`](https://github.com/chengzicv/chengzicv-career-skills/tree/main/chengzicv-resume) | 一版能投的简历；经历证据不够时，再一题题补齐 |
| 针对项目、岗位知识或业务 Case 连续深挖 | [`$chengzicv-interview-practice`](https://github.com/chengzicv/chengzicv-career-skills/tree/main/chengzicv-interview-practice) | 连续追问；问清后再反馈、讲解和复测 |
| 完成一场五题左右的企业初筛模拟 | [`$chengzicv-interview-mock`](https://github.com/chengzicv/chengzicv-career-skills/tree/main/chengzicv-interview-mock) | 一场短模拟、企业视角复盘和针对性复练 |
| 复盘已经发生的真实面试 | [`$chengzicv-interview-review`](https://github.com/chengzicv/chengzicv-career-skills/tree/main/chengzicv-interview-review) | 逐题还原、表现诊断和下一次可以怎么答 |

## 我现在该选哪个入口？

```mermaid
graph LR
    classDef material fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000;
    classDef decision fill:#fff,stroke:#757575,stroke-width:2px,color:#000;
    classDef skill fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000;

    Start["你手里有什么？"]:::material -->|"什么都没有 / 零散背景材料"| Profile["零材料求职建档"]:::skill
    Start -->|"简历 / JD / 项目材料"| Goal{"现在最想解决什么？"}:::decision
    Goal -->|"先把材料改到能投"| Resume["简历优化"]:::skill
    Goal -->|"围绕项目或岗位能力深挖"| Practice["专项面试"]:::skill
    Goal -->|"模拟 HR / 综合初筛"| Mock["初筛模拟"]:::skill
    Start -->|"面试录音 / 逐字稿"| Review["真实面试复盘"]:::skill
    Profile -->|"方向未定"| Career["职业规划"]:::skill
    Profile -->|"目标明确"| Resume
```

推荐主线是“零材料建档（可选）→ 职业方向（方向不清时）→ 简历与作品集 → 初筛或专项训练 → 真实面试复盘 → 按反馈回补”。不用按固定顺序走，眼下需要什么就从哪个入口开始。

## 不替你编经历

经历、数字、结果和个人贡献，只能来自你提供的材料或现场回答。简历里的待确认信息和教学案例，不会被当成真实经历；面试诊断尽量回到你的原话，不凭表达印象下结论。

## 从这里开始

- [免费优化我的简历](https://chengzicv.com)
- [浏览 ChengziCV Career Skills](https://github.com/chengzicv/chengzicv-career-skills)

---

橙子简历 · [chengzicv.com](https://chengzicv.com)
