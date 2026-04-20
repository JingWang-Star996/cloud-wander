# "云游"赛博旅行青蛙 — 技术架构设计

> 版本: v1.0 | 日期: 2026-04-17 | 架构师: 后端架构子代理

---

## 1. 系统概览

### 1.1 核心定位

一个基于 OpenClaw Agent 生态的赛博旅行明信片系统：
- **定时触发**：每日 1 次自动旅行（默认 10:00 AM CST）
- **手动触发**：群内 @机器人 即时出发
- **输出内容**：即梦 AI 生成的旅行照片 + 明信片文案 → 发送到飞书群

### 1.2 系统边界

```
┌─────────────────────────────────────────────┐
│              OpenClaw 平台                    │
│                                             │
│  ┌─────────┐    ┌──────────┐   ┌─────────┐  │
│  │ Cron    │    │ Agent    │   │ Dreamina│  │
│  │ 调度    │───▶│ 旅行引擎 │──▶│ CLI/    │  │
│  │         │    │          │   │ API     │  │
│  └─────────┘    └────┬─────┘   └─────────┘  │
│                      │                       │
│               ┌──────▼──────┐                │
│               │  飞书 IM     │                │
│               │  (消息发送)  │                │
│               └─────────────┘                │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │        数据层 (workspace/files)      │    │
│  │  config / archive / cache / logs    │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

### 1.3 技术选型原则

| 决策 | 选择 | 理由 |
|------|------|------|
| 运行时 | OpenClaw Agent (Node.js) | 已有飞书集成 + cron + dreamina CLI |
| 图片生成 | 即梦 5.0 | 9:16 比例支持，角色一致性最佳 |
| 数据持久化 | JSON 文件 (workspace) | 轻量、可版本控制、无需额外依赖 |
| 调度 | OpenClaw cron + @消息触发 | 原生支持，无需外部 cron |
| 角色一致性 | 固定参考图 + seed + 描述词锚定 | 纯 text2image 最稳方案 |

---

## 2. 模块划分与数据流

### 2.1 模块架构

```
┌──────────────────────────────────────────────────────────────┐
│                        入口层 (Entry)                          │
│  ┌────────────────┐  ┌──────────────────┐                     │
│  │ cron: daily    │  │ @mention 触发     │                     │
│  │ 每日 10:00     │  │ "出发"/"去旅行"   │                     │
│  └───────┬────────┘  └────────┬─────────┘                     │
│          └────────────┬───────┘                                │
│                       ▼                                        │
├──────────────────────────────────────────────────────────────┤
│                      旅行引擎 (Travel Engine)                   │
│                                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ 旅行者   │  │ 目的地   │  │ 行李     │  │ 旅行叙事     │  │
│  │ 选择器   │  │ 选择器   │  │ 系统     │  │ 生成器       │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘  │
│       └──────────────┴─────────────┴───────────────┘          │
│                          ▼                                    │
│              TravelContext (旅行上下文)                        │
│              { traveler, destination, luggage, narrative }    │
├──────────────────────────────────────────────────────────────┤
│                      内容生成层 (Content Gen)                  │
│                                                               │
│  ┌────────────────────────┐  ┌──────────────────────────┐    │
│  │  图片生成模块           │  │  文案生成模块             │    │
│  │  (Image Generator)     │  │  (Copywriter)            │    │
│  │                        │  │                          │    │
│  │  · Dreamina text2image │  │  · 明信片文案             │    │
│  │  · 角色一致性锚定      │  │  · 照片描述               │    │
│  │  · 重试 & 降级         │  │  · 群消息文案             │    │
│  └────────┬───────────────┘  └──────────┬───────────────┘    │
│           │                              │                    │
│           ▼                              ▼                    │
│     [图片文件]                      [文案文本]                 │
├──────────────────────────────────────────────────────────────┤
│                      消息发送层 (Dispatcher)                   │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  飞书群消息发送                                       │    │
│  │  · 照片卡片 (image)                                   │    │
│  │  · 明信片文案 (text/post)                             │    │
│  │  · 失败通知 (alert)                                   │    │
│  └──────────────────────────────────────────────────────┘    │
├──────────────────────────────────────────────────────────────┤
│                      数据管理层 (Data Manager)                 │
│                                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ 配置管理 │  │ 旅行档案 │  │ 明信片库 │  │ 投票/行李    │  │
│  │ Config   │  │ Archive  │  │ Postcards│  │ Vote/Luggage │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### 2.2 数据流 (单次旅行完整链路)

```
[触发]
  │
  ▼
1. 旅行引擎读取配置 → 选择旅行者 + 目的地 + 随机行李
  │  输入: travel-frog-config.json, travelers.json, destinations.json
  │  输出: TravelContext
  │
  ▼
2. 文案生成器基于 TravelContext 生成明信片文案
  │  输入: TravelContext
  │  输出: { postcard_text, photo_caption, group_message }
  │
  ▼
3. 图片生成器基于 TravelContext + 参考图 生成照片
  │  输入: TravelContext + 角色参考图路径
  │  输出: 本地图片文件路径
  │  流程: 构建 prompt → dreamina text2image → 异步轮询 → 保存图片
  │
  ▼
4. 消息发送层将照片 + 文案发送到飞书群
  │  输入: 图片文件 + 文案
  │  输出: 消息已发送确认
  │
  ▼
5. 数据管理器记录本次旅行
  │  输入: 本次旅行全部数据
  │  输出: travel-log.json 新增记录, postcards/ 新增归档
```

### 2.3 TravelContext 数据结构

```typescript
interface TravelContext {
  // 基础信息
  id: string;                    // UUID v4
  triggeredAt: string;           // ISO 8601
  triggerType: "cron" | "mention";

  // 旅行者
  traveler: {
    name: string;                // "小樱"
    type: "美少女" | "帅哥" | "小动物";
    style: string;               // "日系"
    desc: string;                // "粉色短发，水手服，帆布鞋"
    personality: string;         // "文艺青年"
    refImagePath: string;        // 角色参考图路径 (角色一致性关键)
  };

  // 目的地
  destination: {
    name: string;                // "京都·伏见稻荷大社"
    type: "现实城市" | "自然景观" | "历史场景" | "科幻场景" | "幻想世界";
    scenePrompt: string;         // 场景描述 (用于 prompt 构建)
  };

  // 行李 (可选)
  luggage: LuggageItem[];

  // 照片风格 (随机或指定)
  photoStyle: "写实" | "插画风" | "水彩" | "胶片" | "像素";

  // 生成结果 (执行后填充)
  image?: {
    localPath: string;           // 本地保存路径
    dreaminaSubmitId: string;    // 即梦提交 ID
    seed?: number;               // 生成种子 (可复现)
  };

  copy?: {
    postcardText: string;        // 明信片正文
    photoCaption: string;        // 照片配文
    groupMessage: string;        // 群消息正文
  };
}
```

---

## 3. Cron 调度设计

### 3.1 定时配置

**OpenClaw Cron 配置**（建议写入 openclaw.json 或通过 `/cron` 命令设置）：

```json
{
  "name": "travel-frog-daily",
  "schedule": "0 10 * * *",
  "timezone": "Asia/Shanghai",
  "command": "openclaw agent --label travel-daily --prompt '执行每日旅行任务'",
  "enabled": true,
  "timeout_seconds": 300
}
```

**调度策略：**

| 配置项 | 值 | 说明 |
|--------|-----|------|
| 频率 | 每日 1 次 | 0 10 * * *（上午10点） |
| 时区 | Asia/Shanghai | 用户所在时区 |
| 超时 | 300s | 5 分钟完成一次旅行全流程 |
| 并发 | 1（串行） | 不允许并行旅行 |

### 3.2 手动触发

通过群内 @机器人 + 关键词触发：

```
触发关键词: ["出发", "去旅行", "旅行", "travel", "寄明信片"]
匹配逻辑: 群消息中包含任意关键词 + @机器人
```

**实现方式**：主 Agent 的会话逻辑中拦截匹配消息 → 调用旅行子代理。

### 3.3 并发控制

```
┌─────────────────────┐
│   并发控制锁         │
│   (文件锁机制)       │
└──────────┬──────────┘
           │
     加锁？──是──▶ 跳过本次 / 排队等待
           │
          否
           │
     写入 lock 文件
           │
     执行旅行任务
           │
     删除 lock 文件
```

**文件锁实现：**

```
锁文件: .lock/travel-frog.lock
锁内容: { "acquiredAt": "2026-04-17T10:00:00+08:00", "triggerType": "cron" }
过期策略: 超过 5 分钟自动视为过期（防止僵尸锁）
```

**并发规则：**
- Cron 触发时，若锁存在 → 跳过（记录日志），不发重复旅行
- @触发时，若锁存在 → 回复"旅行者还在路上，等它到了再出发~"
- 锁文件不存在或已过期 → 正常执行

### 3.4 防重机制

```
记录最近一次成功旅行的时间戳 (lastTravelAt)
│
├── Cron 触发: 距上次 < 20 小时 → 跳过
├── @触发: 距上次 < 2 小时 → "旅行者刚回来，歇会儿~"
└── @触发: 距上次 >= 2 小时 → 正常执行
```

---

## 4. 数据持久化方案

### 4.1 目录结构

```
projects/cyber-travel-frog/
├── tech-architecture.md          # 本文档
├── config/
│   ├── travelers.json            # 旅行者档案
│   ├── destinations.json         # 目的地库
│   ├── postcard-templates.json   # 明信片文案模板
│   ├── prompt-templates.json     # 图片 prompt 模板
│   └── settings.json             # 运行配置
├── data/
│   ├── travel-log.json           # 旅行记录（主日志）
│   ├── vote-state.json           # 投票状态
│   └── luggage-pool.json         # 行李池
├── archive/
│   ├── postcards/                # 明信片归档
│   │   ├── 2026-04-17_小樱_京都.md
│   │   └── ...
│   └── images/                   # 生成图片缓存（可选持久化）
│       ├── 小樱_ref.png          # 角色参考图
│       └── ...
├── .lock/
│   └── travel-frog.lock          # 并发锁
└── scripts/
    ├── travel-engine.js          # 旅行引擎核心
    ├── image-generator.js        # 图片生成封装
    ├── copywriter.js             # 文案生成
    └── dispatcher.js             # 消息发送
```

### 4.2 旅行者档案 (travelers.json)

```json
{
  "version": "2.0",
  "travelers": [
    {
      "id": "xiaoying",
      "name": "小樱",
      "type": "美少女",
      "style": "日系",
      "description": "粉色短发，水手服，帆布鞋",
      "personality": "文艺青年",
      "refImage": "archive/images/小樱_ref.png",
      "appearancePrompt": "a Japanese girl with short pink hair, wearing a sailor suit and canvas shoes",
      "travelCount": 0,
      "lastVisited": null,
      "cooldownHours": 48
    }
  ],
  "activeTravelerId": null
}
```

**关键字段说明：**
- `refImage`: 角色参考图路径，用于 image2image 提升一致性
- `appearancePrompt`: 英文版外观描述，直接拼入 prompt
- `travelCount`: 旅行次数统计
- `cooldownHours`: 冷却时间，避免同一个人连续出现

### 4.3 旅行记录 (travel-log.json)

```json
{
  "version": "2.0",
  "totalTrips": 0,
  "trips": [
    {
      "id": "trip-20260417-001",
      "timestamp": "2026-04-17T10:00:00+08:00",
      "triggerType": "cron",
      "travelerId": "xiaoying",
      "travelerName": "小樱",
      "destination": "京都·伏见稻荷大社",
      "destinationType": "现实城市",
      "photoStyle": "写实",
      "luggage": ["相机", "笔记本"],
      "imagePath": "archive/images/2026-04-17_小樱_京都.png",
      "postcardText": "千本鸟居的红色在阳光下...（明信片内容）",
      "status": "success",
      "dreaminaSubmitId": "sub_xxxxx",
      "errorMessage": null
    }
  ]
}
```

### 4.4 明信片归档 (archive/postcards/)

每次旅行生成一个独立的 Markdown 文件：

```markdown
# 🗾 小樱的明信片 — 京都·伏见稻荷大社

**日期**: 2026-04-17
**旅行者**: 小樱
**风格**: 写实

---

[图片: 2026-04-17_小樱_京都.png]

## 明信片

千本鸟居的红色在阳光下层层叠叠，像是通往另一个世界的阶梯。
这里的风带着线香的味道，让人忍不住放慢脚步。

—— 小樱，写于伏见稻荷大社的台阶上

---
_#云游赛博旅行 #小樱 #京都_
```

---

## 5. 即梦图片生成流程

### 5.1 整体流程

```
┌──────────────────────────────────────────────────────────┐
│                    图片生成 Pipeline                        │
│                                                          │
│  1. 构建 Prompt                                          │
│     └─ 角色锚定 + 场景描述 + 风格修饰 + 技术参数           │
│                          │                               │
│  2. 选择参考图 (可选)                                     │
│     └─ 使用 traveler.refImage 提升一致性                  │
│                          │                               │
│  3. 提交 Dreamina 任务                                    │
│     └─ text2image --prompt=xxx --ratio=9:16              │
│        --resolution_type=4k --model_version=5.0           │
│        --poll=180                                          │
│                          │                               │
│  4. 轮询结果 (最多 180s)                                   │
│     ├─ success → 保存图片 → 返回路径                      │
│     ├─ querying (超时) → 记录 submitId → 异步回调补发     │
│     └─ fail → 重试 (最多 2 次) → 降级方案                 │
└──────────────────────────────────────────────────────────┘
```

### 5.2 Prompt 模板

**模板结构：**

```
[角色锚定] + [场景描述] + [动作/状态] + [风格修饰] + [技术参数]
```

**模板 JSON 定义 (prompt-templates.json)：**

```json
{
  "version": "1.0",
  "templates": {
    "base": {
      "character": "{appearancePrompt}",
      "scene": "{scenePrompt}",
      "action": "{randomAction}",
      "style": "{photoStyleModifier}",
      "techParams": "9:16 aspect ratio, high quality, detailed"
    },
    "scenePrompts": {
      "京都·伏见稻荷大社": "thousands of red torii gates on a mountainside, traditional Japanese shrine, sunlight filtering through gates",
      "冰岛·雷克雅未克极光": "northern lights dancing over Reykjavik, snow-covered landscape, colorful aurora in the night sky",
      "挪威·峡湾": "dramatic Norwegian fjord, steep cliffs, deep blue water, misty atmosphere",
      "盛唐·长安": "ancient Chinese capital Changshan in Tang dynasty, traditional architecture, lanterns, bustling market streets"
    },
    "actionPool": [
      "standing and looking at the view",
      "taking a photo with a camera",
      "sitting on a bench writing a postcard",
      "walking along the path",
      "pointing at something exciting"
    ],
    "styleModifiers": {
      "写实": "photorealistic style, DSLR photography, natural lighting",
      "插画风": "digital illustration style, soft colors, anime-inspired",
      "水彩": "watercolor painting style, soft brush strokes, artistic",
      "胶片": "film photography style, grainy texture, warm tones, analog camera",
      "像素": "pixel art style, retro game aesthetic, 16-bit"
    }
  }
}
```

**Prompt 构建示例：**

```
Prompt:
a Japanese girl with short pink hair, wearing a sailor suit and canvas shoes,
thousands of red torii gates on a mountainside, traditional Japanese shrine,
sunlight filtering through gates,
sitting on a bench writing a postcard,
photorealistic style, DSLR photography, natural lighting,
9:16 aspect ratio, high quality, detailed
```

### 5.3 角色一致性方案

这是最核心的技术挑战。采用 **三层保障**：

#### 方案 A：描述词锚定 (主方案)

```
在每个 prompt 中固定使用相同的英文角色描述：
"a Japanese girl with short pink hair, wearing a sailor suit and canvas shoes"

关键要素：
- 发型 + 发色（固定）
- 服装（固定）
- 体型描述（固定）
- 使用英文（即梦英文 prompt 效果更好）
```

#### 方案 B：Seed 固定 (辅助)

```
同一旅行者的连续旅行使用相近 seed 值：
小樱 seed = 42001, 42002, 42003...
云锦 seed = 51001, 51002, 51003...

在 prompt 中加入 --seed 参数（如 Dreamina 支持）
或 prompt 末尾加入 "seed: 42001"
```

#### 方案 C：参考图 + 图生图 (降级/增强)

```
当 text2image 一致性不足时：
1. 先用 text2image 生成一张满意的角色图
2. 保存为 refImage
3. 后续使用 image2image (如有) 或 prompt 中加入 "similar to [描述]"

注意：当前 Dreamina CLI text2image 不支持传入参考图，
此方案作为未来升级路径。
```

**一致性评分标准（人工审核参考）：**

| 等级 | 标准 | 处理 |
|------|------|------|
| S | 角色特征完全一致 | 保存为最佳参考 |
| A | 主要特征一致，细节有差异 | 可用 |
| B | 基本可识别为同一角色 | 可接受 |
| C | 角色差异明显 | 重试或降级 |

### 5.4 错误处理与重试

```
提交 Dreamina 任务
      │
      ▼
  ┌───────┐
  │ 成功?  │
  └───┬───┘
      │
  ┌───┼───────────────┐
  │   │               │
 YES NO(失败)      TIMEOUT
  │   │               │
  │   ▼               ▼
  │  ┌─────────┐   ┌──────────┐
  │  │ 重试 ≤2 │   │ 记录     │
  │  │ 次      │   │ submitId │
  │  └────┬────┘   │ 异步补发 │
  │       │        └──────────┘
  │   ┌───┼────┐
  │   │   │    │
  │  YES NO(3次)
  │   │   │
  │   │   ▼
  │   │  ┌────────────┐
  │   │  │ 降级方案:  │
  │   │  │ 使用模型4.5 │
  │   │  │ 重新生成   │
  │   │  └─────┬──────┘
  │   │        │
  ▼   ▼        ▼
 保存图片 → 继续流程
```

**具体重试策略：**

| 阶段 | 错误类型 | 处理 |
|------|----------|------|
| 提交失败 | API 错误/额度不足 | 立即降级到 4.5 模型重试 |
| 生成失败 | fail_reason 返回 | 最多重试 2 次，每次间隔 30s |
| 超时 (180s) | gen_status=querying | 记录 submitId，cron 轮询任务补查 |
| 3 次全失败 | 无法生成 | 发送文字明信片 + "照片生成中..." |

### 5.5 降级方案

```
主方案: 模型 5.0 + 4k + 描述词锚定
  ↓ 失败
降级 1: 模型 5.0 + 2k (降低分辨率，提高成功率)
  ↓ 失败
降级 2: 模型 4.5 + 4k (4.5 更稳定)
  ↓ 失败
降级 3: 模型 4.5 + 2k
  ↓ 失败
最终: 纯文字明信片 + "照片在路上"
```

---

## 6. 行李系统

### 6.1 数据结构 (luggage-pool.json)

```json
{
  "version": "1.0",
  "items": [
    {
      "id": "camera",
      "name": "相机",
      "nameEn": "vintage camera",
      "type": "工具",
      "rarity": "common",
      "effect": "拍照姿势",
      "description": "一台复古胶片相机"
    },
    {
      "id": "notebook",
      "name": "旅行笔记本",
      "nameEn": "leather travel notebook",
      "type": "文具",
      "rarity": "common",
      "effect": "写信姿势",
      "description": "一本皮质封面的笔记本"
    },
    {
      "id": "hat",
      "name": "草帽",
      "nameEn": "wide-brim straw hat",
      "type": "服饰",
      "rarity": "uncommon",
      "effect": "外观变化",
      "description": "一顶宽边草帽"
    },
    {
      "id": "magic_ticket",
      "name": "神秘车票",
      "nameEn": "glowing mysterious train ticket",
      "type": "特殊",
      "rarity": "rare",
      "effect": "触发隐藏目的地",
      "description": "一张发着微光的神秘车票"
    }
  ]
}
```

### 6.2 行李选择逻辑

```
每次旅行随机选择 1-3 件行李：
│
├── 必选 1 件 (权重随机)
├── 可选 0-1 件 uncommon
├── 可选 0-1 件 rare
│
└── 行李影响:
    ├── 外观变化 (prompt 中加入行李描述)
    ├── 动作变化 (选择对应姿势)
    └── 文案变化 (明信片提到行李)
```

**行李对 Prompt 的影响：**

```
基础 prompt: "a Japanese girl with short pink hair, wearing a sailor suit..."
+ 行李 "相机": "...holding a vintage camera, taking photos"
+ 行李 "草帽": "...wearing a wide-brim straw hat"
+ 行李 "神秘车票": "...holding a glowing mysterious train ticket"
```

### 6.3 特殊行李效果

```json
{
  "magic_ticket": {
    "name": "神秘车票",
    "effect": "隐藏目的地",
    "logic": "当携带此行李时，从隐藏目的地池中随机选择，而非常规目的地"
  }
}
```

---

## 7. 投票系统

### 7.1 投票场景

```
旅行者回来后，群里可以投票决定：
1. 下次去哪里？（目的地投票）
2. 带什么行李？（行李投票）
3. 下次谁来旅行？（旅行者投票）
```

### 7.2 技术实现

使用 **飞书投票卡片** 或 **文字投票 + Agent 统计**：

#### 方案 A：飞书消息卡片投票（推荐）

```
发送方式: message 工具发送 interactive 卡片
卡片类型: 投票卡片
选项数: 3-5 个
投票时间: 12 小时
结果: Agent 定时读取投票结果
```

#### 方案 B：文字投票 + Agent 统计

```
触发: 群内发送 "投票: 下次去哪里？"
Agent: 发送选项列表
用户: 回复 "1" 或 "2" 或 "3"
Agent: 统计回复消息，12 小时后公布结果
```

### 7.3 投票状态 (vote-state.json)

```json
{
  "version": "1.0",
  "activeVote": null,
  "history": [
    {
      "id": "vote-20260417-001",
      "question": "下次去哪里？",
      "options": [
        { "id": 1, "text": "冰岛·极光", "votes": 3 },
        { "id": 2, "text": "盛唐·长安", "votes": 5 },
        { "id": 3, "text": "火星殖民地", "votes": 2 }
      ],
      "createdAt": "2026-04-17T10:05:00+08:00",
      "endsAt": "2026-04-17T22:05:00+08:00",
      "status": "completed",
      "winner": "盛唐·长安"
    }
  ]
}
```

### 7.4 投票影响旅行

```
投票结果写入 config:
├── nextDestination = 投票获胜项
├── 下次旅行优先使用该目的地
└── 24 小时后自动清除投票影响（恢复随机）
```

---

## 8. 文案生成

### 8.1 明信片文案模板

```json
{
  "postcardTemplates": {
    "文艺青年": [
      "{地点}的风，带着{感官描述}的味道。{内心感受}。—— {名字}，写于{具体场景}",
      "如果说{地点}有什么让人忘不掉的，大概是{细节描述}吧。{感悟}。—— {名字}"
    ],
    "佛系": [
      "{地点}挺好，{平淡描述}。{随缘感悟}。—— {名字}",
      "来了{地点}，看了{景物}，挺好。—— {名字}"
    ],
    "探险家": [
      "今天在{地点}{做了什么刺激的事}！{兴奋描述}！下次还要来！—— {名字}",
      "{地点}太酷了！{震撼描述}！这才是旅行！—— {名字}"
    ],
    "吃货": [
      "{地点}的{食物}绝了！{馋的描述}！为了吃也值了！—— {名字}",
      "来{地点}最大的收获就是吃到了{食物}！{幸福描述}！—— {名字}"
    ],
    "段子手": [
      "{地点}挺好，就是{吐槽}。{搞笑转折}。—— {名字}",
      "听说{地点}{刻板印象}，来了发现{反差描述}。—— {名字}"
    ]
  }
}
```

### 8.2 群消息文案

```
格式:
🐸 [旅行者名字] 从 [目的地] 寄来了一张明信片！

[照片]

[明信片文案]

#云游赛博旅行 #{旅行者名字} #{目的地关键词}
```

---

## 9. 风险点与应对

### 9.1 风险矩阵

| # | 风险 | 概率 | 影响 | 应对措施 |
|---|------|------|------|----------|
| R1 | 图片生成失败 | 中 | 高 | 3 次重试 + 降级模型 + 纯文字兜底 |
| R2 | 漏发 (cron 未触发) | 低 | 高 | 心跳检查 + 补发机制 |
| R3 | 角色一致性不稳定 | 中 | 中 | 三层保障 + 人工审核标记 |
| R4 | 飞书 API 限流 | 低 | 中 | 请求间隔 + 重试 + 退避 |
| R5 | 即梦额度耗尽 | 低 | 高 | 额度监控 + 告警 |
| R6 | 并发冲突 (cron + @) | 低 | 低 | 文件锁 + 防重机制 |
| R7 | Prompt 敏感词拦截 | 低 | 中 | prompt 预审 + 安全词表 |

### 9.2 详细应对方案

#### R1: 图片生成失败

```
┌──────────────────────────────────────┐
│           图片生成失败处理             │
├──────────────────────────────────────┤
│ 1. 第 1 次失败 → 等 30s → 用 5.0 重试 │
│ 2. 第 2 次失败 → 等 30s → 降 4.5 重试  │
│ 3. 第 3 次失败 → 降 4.5 + 2k 重试     │
│ 4. 全部失败 →                         │
│    a. 发送纯文字明信片                 │
│    b. 附言: "照片还在路上，马上到~"    │
│    c. 启动异步补发 cron                │
│    d. 记录错误到 error-log.json       │
└──────────────────────────────────────┘
```

**异步补发机制：**
- 生成失败时记录 `pendingImages` 到 data 文件
- 独立 cron 任务每 30 分钟检查 pendingImages
- 用 submitId 轮询结果
- 成功 → 补发照片到群里
- 超过 2 小时 → 放弃 + 通知

#### R2: 漏发 (cron 未触发)

```
心跳检查机制 (Heartbeat):
├── 每次心跳检查 lastTravelAt
├── 如果距上次 > 26 小时 (允许 2h 漂移)
├── → 触发补发旅行
└── → 记录 "missed-travel" 到日志

辅助方案:
├── 独立 cron: "check-missed-travel"
├── 每 6 小时运行一次
├── 检查最近一次旅行时间
└── 超过 26 小时 → 自动补发
```

#### R3: 角色一致性不稳定

```
三层保障体系:

Level 1 - 描述词锚定 (必须):
  固定英文角色描述 + 固定服装 + 固定发型

Level 2 - Seed 固定 (辅助):
  同一旅行者使用相近 seed

Level 3 - 参考图库 (增强):
  保存每次生成的最佳结果作为参考
  下次 prompt 中加入 "same character as before"

备选方案 (如果以上都不够):
  方案 X: 改用 image2image (等 Dreamina CLI 支持)
  方案 Y: 接受 80% 一致性，靠文案补足人设
  方案 Z: 引入"变身"设定——每次旅行造型微变
```

#### R4: 飞书 API 限流

```
发送队列:
├── 每次旅行发送 ≤ 2 条消息 (照片 + 文案)
├── 间隔 ≥ 1 秒
├── 遇到 429 → 等 Retry-After 秒后重试
└── 最大重试 3 次
```

#### R5: 即梦额度耗尽

```
监控方案:
├── 每次生成前: dreamina user_credit 检查余额
├── 余额 < 10 次 → 告警通知群主
├── 余额 = 0 → 切换到降级模式 (纯文字)
└── 记录每日消耗到 usage-log.json
```

---

## 10. OpenClaw 集成方案

### 10.1 Cron 任务列表

| 名称 | Schedule | 用途 |
|------|----------|------|
| travel-daily | `0 10 * * *` | 每日定时旅行 |
| travel-pending-check | `*/30 * * * *` | 检查待补发图片 |
| travel-missed-check | `0 */6 * * *` | 检查是否漏发 |
| travel-usage-report | `0 20 * * 5` | 每周五发送用量报告 |

### 10.2 工具调用映射

| 操作 | 工具 | 说明 |
|------|------|------|
| 生成图片 | `exec: dreamina text2image` | CLI 调用 |
| 查询生成结果 | `exec: dreamina query_result` | 异步轮询 |
| 发送照片到群 | `message` (media) | 飞书消息 |
| 发送文案到群 | `message` (text) | 飞书消息 |
| 读取/写配置文件 | `read` / `write` | workspace JSON |
| 搜索群消息 (投票) | `feishu_im_user_search_messages` | 统计投票 |

### 10.3 Agent 协作模式

```
主 Agent (指挥官):
├── 接收触发 (cron 或 @消息)
├── 回复用户确认
├── spawn 旅行子代理
└── 收集结果 → 发送到群

旅行子代理 (执行者):
├── 读取配置 → 选择旅行者 + 目的地
├── 生成文案
├── 调用 Dreamina 生成图片
├── 发送消息
└── 记录数据
```

---

## 11. 扩展性设计

### 11.1 未来可接入的能力

| 能力 | 优先级 | 说明 |
|------|--------|------|
| image2image 角色一致性 | P0 | Dreamina 支持参考图后立即接入 |
| 旅行 vlog (视频) | P1 | Dreamina text2video 生成 5 秒短片 |
| 旅行者成长系统 | P1 | 旅行次数 → 等级 → 解锁新外观 |
| 明信片收集册 | P2 | 飞书多维表格展示所有明信片 |
| 多人协作旅行 | P2 | 两个旅行者同框出现 |
| 天气感知 | P3 | 根据目的地真实天气调整 prompt |

### 11.2 插件化架构

```
旅行引擎 = 核心框架 + 可替换模块
│
├── 图片生成插件 (当前: Dreamina, 未来: Midjourney/DALL-E)
├── 文案生成插件 (当前: 模板, 未来: LLM)
├── 消息发送插件 (当前: 飞书群, 未来: Discord/Telegram)
└── 数据持久化插件 (当前: JSON, 未来: 数据库)
```

---

## 12. 运维与监控

### 12.1 日志体系

```
logs/
├── travel-engine.log       # 引擎运行日志
├── dreamina-usage.log      # 即梦调用记录
├── error-log.json          # 错误记录
│   {
│     "timestamp": "...",
│     "type": "image_generation_failed",
│     "details": "...",
│     "resolved": false
│   }
└── metrics.json            # 统计指标
    {
      "totalTrips": 42,
      "successRate": 0.95,
      "avgGenerationTime": 45,
      "totalCreditsUsed": 210,
      "lastTripAt": "..."
    }
```

### 12.2 健康检查

```
每次旅行结束后检查:
├── 图片文件是否存在?
├── 图片大小 > 10KB? (避免空白图)
├── 消息是否发送成功?
├── 日志是否记录成功?
└── 任一失败 → 写入 error-log.json
```

---

## 附录 A: 完整单次旅行调用序列

```
[10:00:00] Cron 触发 travel-daily
[10:00:01] 主 Agent 收到 → 回复 "🐸 旅行者出发了！"
[10:00:02] spawn 旅行子代理
[10:00:03] 子代理: 加锁 → 检查防重
[10:00:04] 子代理: read config/travelers.json → 选择旅行者
[10:00:05] 子代理: read config/destinations.json → 选择目的地
[10:00:06] 子代理: read data/luggage-pool.json → 随机行李
[10:00:07] 子代理: 构建 TravelContext
[10:00:08] 子代理: 生成明信片文案 (模板填充)
[10:00:09] 子代理: 构建 image prompt
[10:00:10] 子代理: exec dreamina text2image --poll=180
[10:00:40] Dreamina 返回 submit_id
[10:01:20] Dreamina 生成成功 → 图片保存到 archive/
[10:01:21] 子代理: message 发送照片到群
[10:01:22] 子代理: message 发送明信片文案到群
[10:01:23] 子代理: write travel-log.json 新增记录
[10:01:24] 子代理: write archive/postcards/ 归档
[10:01:25] 子代理: 释放锁
[10:01:26] 子代理: 完成 → 结果返回主 Agent
[10:01:27] 主 Agent: 收到结果 → 无需额外操作 (子代理已发群)
```

**总耗时：~87 秒**（大部分时间在等待 Dreamina 生成）

---

## 附录 B: 关键文件清单

| 文件 | 用途 | 创建时机 |
|------|------|----------|
| config/travelers.json | 旅行者档案 | 初始化 |
| config/destinations.json | 目的地库 | 初始化 |
| config/prompt-templates.json | Prompt 模板 | 初始化 |
| config/postcard-templates.json | 文案模板 | 初始化 |
| config/settings.json | 运行配置 | 初始化 |
| config/luggage-pool.json | 行李池 | 初始化 |
| data/travel-log.json | 旅行日志 | 初始化 |
| data/vote-state.json | 投票状态 | 首次投票 |
| archive/postcards/*.md | 明信片归档 | 每次旅行 |
| archive/images/*.png | 图片缓存 | 每次旅行 |
| archive/images/*_ref.png | 角色参考图 | 手动收集 |
| .lock/travel-frog.lock | 并发锁 | 运行时 |
| logs/error-log.json | 错误记录 | 出错时 |
| logs/metrics.json | 统计指标 | 每次旅行更新 |
