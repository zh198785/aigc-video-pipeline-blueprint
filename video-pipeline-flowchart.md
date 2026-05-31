# 视频制作全流程说明

本文档描述从原始剧本输入，经过 IP/道具/场景资产生成与管理，最终完成视频生成的完整流程。

---

## 一、系统整体架构

```mermaid
flowchart TD
    INPUT([video_modules.json\n原始剧本]) --> IP_STAGE

    subgraph IP_STAGE["阶段一：IP 资产预处理"]
        IP_RESOLVE[scripts/ip_resolve.py]
        RESOLVER[ip_library/resolver.py]
        IP_RESOLVE --> RESOLVER
    end

    RESOLVER --> FORMATTED([video_modules_formatted.json\n含所有资产 URL 的格式化剧本])

    FORMATTED --> VIDEO_STAGE

    subgraph VIDEO_STAGE["阶段二：视频生成 Pipeline"]
        RUN[scripts/run_single_module.py\nWave 调度器]
        PIPELINE[pipeline/0_full_pipeline.py\nInteractiveVideoPipelineV2]
        RUN --> PIPELINE
    end

    PIPELINE --> OUTPUT([merged_video_subtitled.mp4\n+ OSS 链接])
```

---

## 二、阶段一：IP 资产预处理

### 2.1 主流程

```mermaid
flowchart TD
    INPUT([video_modules.json]) --> CLI

    CLI["scripts/ip_resolve.py\n（--dry-run / --series / --background）"]
    CLI --> A

    subgraph RESOLVER["ip_library/resolver.py"]
        A["Step A：角色收集与别名消解\n收集所有称呼\nLLM 别名消解（刘皇叔 → 刘备）\nLLM 外貌提炼（去动作/表情，保留纯外貌）"]
        B["Step B：IP 资产并发生成"]
        C["Step C：子形象匹配\nip_library/matcher.py"]
        D["Step D：格式化剧本输出\n注入 avatar / scene / prop / voice URLs"]

        A --> B --> C --> D
    end

    subgraph BUILDERS["ip_library/builders/"]
        CB["character_builder.py\n角色主 IP\nGemini 生图 → rembg 抠图 → OSS"]
        SB["scene_builder.py\n场景 IP\nGemini 全景图 → OSS"]
        PB["prop_builder.py\n道具 IP\nGemini 白底特写 → OSS"]
        VB["voice_builder.py\n音色克隆\n音色描述 → TTS → voice_id"]
    end

    B --> CB & SB & PB & VB

    DB[("MySQL\nIP 资产库")]
    CB & SB & PB & VB --> DB

    D --> OUTPUT([video_modules_formatted.json])
```

### 2.2 子形象匹配流程（matcher.py）

```mermaid
flowchart TD
    START(["每个 场景 × 角色"]) --> CHECK_CONT

    CHECK_CONT{"时空连续性？\n（与上一场景连续\n且无换装关键词）"}
    CHECK_CONT -->|是| REUSE["复用上一形象 avatar_url"]
    CHECK_CONT -->|否| CHECK_KW

    CHECK_KW["检测换装关键词\n换上 / 穿上 / 战甲..."]
    CHECK_KW --> CLASSIFY

    CLASSIFY["LLM 服饰分类\n便装 / 战甲 / 官服...（outfit_category）"]
    CLASSIFY --> QUERY_DB

    QUERY_DB{"查库：相同 category\n的子 IP 是否已存在？"}
    QUERY_DB -->|命中| RETURN_EXIST["返回已有 avatar_url\n（按 chapter_seq 选最近章节）"]
    QUERY_DB -->|未命中| GEN_SUB

    GEN_SUB["Gemini 图像编辑\n基于主 IP 修改服饰"]
    GEN_SUB --> REMBG["rembg 抠图"]
    REMBG --> OSS_UP["OSS 上传"]
    OSS_UP --> WRITE_DB["写入 ip_character_sub 表"]
    WRITE_DB --> CHECK_ANOMALY

    CHECK_ANOMALY["LLM 异常检测\n（战甲是否出现在和平场景？）"]
    CHECK_ANOMALY --> RETURN_NEW["返回 avatar_url\n+ needs_review 标记"]
```

### 2.3 IP 资产数据库结构

```mermaid
erDiagram
    ip_series {
        int id PK
        string name
        string art_style
    }
    ip_characters {
        int id PK
        int series_id FK
        string character_name
        string character_visual
        string avatar_url
        string status
        string outfit_category
    }
    ip_character_sub {
        int id PK
        int character_id FK
        string sub_key
        string outfit_category
        string appearance_desc
        string avatar_url
        int chapter_seq
        string status
    }
    ip_scenes {
        int id PK
        int series_id FK
        string scene_name
        string description
        string spatial_layout
        string image_url
        string status
    }
    ip_props {
        int id PK
        int series_id FK
        string prop_name
        string description
        string image_url
        string status
    }

    ip_series ||--o{ ip_characters : "包含"
    ip_series ||--o{ ip_scenes : "包含"
    ip_series ||--o{ ip_props : "包含"
    ip_characters ||--o{ ip_character_sub : "拥有"
```

---

## 三、阶段二：视频生成 Pipeline

### 3.1 Wave 调度与并发策略

```mermaid
flowchart TD
    FORMATTED([video_modules_formatted.json]) --> SCHEDULER

    SCHEDULER["scripts/run_single_module.py\n分析模块间依赖关系"]

    SCHEDULER --> W1 & W2_WAIT

    subgraph W1["Wave 1：独立模块（并发执行）"]
        M1["模块 A"] & M2["模块 B"] & M3["模块 C"]
    end

    W1 --> COLLECT["收集各模块 last_frame_url\n→ cross_module_first_frame_url"]

    W2_WAIT["Wave 2 等待 Wave 1 完成"]
    COLLECT --> W2_WAIT

    W2_WAIT --> W2

    subgraph W2["Wave 2：依赖前驱尾帧的模块（并发执行）"]
        M4["模块 D\n注入 cross_module_first_frame_url\n作为首镜头首帧"] & M5["模块 E"]
    end

    W1 & W2 --> DONE(["所有模块完成"])
```

> **Wave 2 触发条件**：模块的 `preceding_module_type == "dialog"` 时，需要等待前驱模块的尾帧 URL 以保证视觉连续性。

### 3.2 单模块 Pipeline 七步流程

```mermaid
flowchart TD
    IN(["模块数据\ncharacters / scene_images / prop_images"]) --> S1

    S1["Step 1：编剧生成\npipeline/1_script_writer.py\n\nLLM 生成 Markdown 编剧文档\n包含：画面风格、场景列表、分镜描述"]
    S1 -->|script_document.md| S2

    S2["Step 2：分镜设计\npipeline/2_storyboard_designer.py\n\nLLM 生成结构化分镜 JSON\n每个 shot 含：i2vPrompt（八维）、\nframe_start/end_prompt、时长、台词"]
    S2 -->|storyboard_design.json| S3

    S3["Step 3：首尾参考帧生成\npipeline/3_gen_ref_frames.py\n\n首帧：角色图鉴 + 场景图 + 上一尾帧 → Gemini 生图\n尾帧：首帧锚点 + 角色图鉴 + 场景图 → Gemini 生图\n上传 OSS → 更新 shot.firstFrameUrl / lastFrameUrl"]
    S3 -->|更新 storyboard_design.json| S4

    S4["Step 4：视频生成\npipeline/4_gen_videos.py（Vidu Q3）\npipeline/4_gen_videos_doubao.py（Doubao Seedance 2.0）\n\n并发 5 个 shot：\nimages=[角色头像×N, 首帧, 尾帧, 场景图]（≤7张）\nreference2video API → 轮询 → 失败自动重试（3次）"]
    S4 -->|video_generation_results.json| S5

    S5["Step 5：视频合并\npipeline/6_merge_videos.py\n\n下载所有片段\nffmpeg concat（按 shotNumber 排序）\n提取首尾帧截图"]
    S5 -->|merged_video.mp4| S6

    S6["Step 6：字幕添加\npipeline/7_add_subtitles.py\n\n智能拆分台词（≤22字/行）\n生成 .ass 字幕（LXGW WenKai GB）\nffmpeg -vf subtitles 烧录"]
    S6 -->|merged_video_subtitled.mp4| S7

    S7["Step 7：结果上传\npipeline/8_upload_results.py\n\n压缩视频（CRF 28）→ OSS 上传：\nmerged_video.mp4 / merged_video_subtitled.mp4\nfirst_frame.png / last_frame.png\nstoryboard_design.json"]
    S7 --> OUT(["输出\nvideo_urls_{ts}.json\nbatch_results_{ts}.json"])
```

---

## 四、API 服务模式

```mermaid
sequenceDiagram
    participant C as 客户端
    participant API as api/router.py (FastAPI)
    participant Redis as Redis
    participant BG as 后台 Pipeline

    C->>API: POST /generate\n{module_id, character, story, content, art_style}
    API->>Redis: 写入初始状态 (status=2, 处理中)
    API->>BG: BackgroundTasks.add_task(run_pipeline)
    API-->>C: {task_id}

    loop 轮询
        C->>API: GET /status?task_id=xxx
        API->>Redis: 读取任务状态
        Redis-->>API: status + progress
        API-->>C: {status, data, message}
    end

    BG->>Redis: progress_callback 更新进度
    BG->>Redis: 完成 → status=1, video_url
    Note over C,BG: status=1 完成 / status=2 处理中 / status=0 失败
```

---

## 五、完整端到端流程总览

```mermaid
flowchart TD
    INPUT([video_modules.json]) --> DRY_RUN

    DRY_RUN{"--dry-run\n检查缺失资产？"}
    DRY_RUN -->|dry-run| REPORT(["输出缺失资产报告"])
    DRY_RUN -->|正式运行| ALIAS

    ALIAS["A. 别名消解 LLM\n曹孟德/曹丞相 → 曹操"]
    ALIAS --> EXTRACT["B. 外貌提炼 LLM\n去动作/表情，保留纯外貌"]
    EXTRACT --> GEN_ASSET

    subgraph GEN_ASSET["C. 资产并发生成"]
        GA1["角色主 IP\nGemini + rembg"]
        GA2["场景 IP\nGemini 全景"]
        GA3["道具 IP\nGemini 白底"]
        GA4["音色克隆\nTTS API"]
    end

    GEN_ASSET --> MATCH["D. 子形象匹配\n时空连续性 + 换装检测\n→ 服饰分类 → 查库/新建子 IP"]
    MATCH --> MYSQL[("MySQL\nIP 库持久化")]
    MATCH --> FORMATTED([video_modules_formatted.json])

    FORMATTED --> WAVE["Wave 调度器\nrun_single_module.py"]

    WAVE --> W1["Wave 1\n独立模块并发"]
    W1 --> CROSS["收集跨模块尾帧 URL"]
    CROSS --> W2["Wave 2\n依赖前驱的模块并发"]

    W1 & W2 --> PL

    subgraph PL["pipeline/0_full_pipeline.py（每模块）"]
        P1["Step 1 编剧\nLLM → script_document.md"]
        P2["Step 2 分镜\nLLM → storyboard_design.json"]
        P3["Step 3 首尾帧\nGemini → firstFrameUrl / lastFrameUrl"]
        P4["Step 4 视频生成\nVidu Q3 / Doubao Seedance"]
        P5["Step 5 合并\nffmpeg concat"]
        P6["Step 6 字幕\nffmpeg + .ass"]
        P7["Step 7 上传\nOSS"]
        P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7
    end

    P7 --> FINAL(["merged_video_subtitled.mp4\n+ OSS 链接 JSON"])
```

---

## 六、外部依赖概览

```mermaid
graph LR
    SYS["interactive-video-maker"]

    SYS -->|编剧/分镜/别名消解/外貌提炼| LLM["LLM\nOpenAI 兼容接口"]
    SYS -->|角色图/场景图/道具图/首尾帧| GEMINI["Gemini API\n图像生成/编辑"]
    SYS -->|视频生成| VIDU["Vidu Q3\nreference2video"]
    SYS -->|视频生成（备选）| DOUBAO["Doubao Seedance 2.0"]
    SYS -->|音色生成与克隆| TTS["TTS / 音色克隆 API"]
    SYS -->|资产和结果存储| OSS["OSS\nS3 兼容对象存储"]
    SYS -->|IP 资产持久化| MYSQL["MySQL 8.0+"]
    SYS -->|API 任务状态| REDIS["Redis"]
    SYS -->|视频合并/字幕烧录| FFMPEG["ffmpeg / ffprobe"]
    SYS -->|角色图抠图| REMBG["rembg\nPython 包"]
```
