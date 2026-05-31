# 龙虾平台 · 人机协同 AIGC 视频生产流程图

```mermaid
flowchart TD
    INPUT([故事剧本]) --> S1

    S1["Step 1 编剧：LLM 生成编剧文档"]
    S1 --> S2
    S2["Step 2 分镜：LLM 生成结构化分镜\n每个 shot 含 i2vPrompt、首尾帧描述、时长、台词"]

    S2 --> BP1

    subgraph BP1["🦞 龙虾断点一：分镜审核 Agent"]
        BP1_SHOW["Agent 展示分镜时间线\n逐 shot 呈现构图、运镜、台词、时长"]
        BP1_SHOW --> BP1_LOOP
        BP1_LOOP["人 ↔ Agent 对话\n调整节奏 / 拆合镜头 / 改台词 / 加减 shot"]
        BP1_LOOP --> BP1_OK(["✅ 分镜确认"])
    end

    BP1_OK --> S3

    S3["Step 3 首尾帧：Gemini 生成每个 shot 的首帧、尾帧参考图"]
    S3 --> S4
    S4["Step 4 视频生成：Vidu/Doubao 根据参考帧生成视频片段"]

    S4 --> BP2

    subgraph BP2["🦞 龙虾断点二：抽卡审核 Agent"]
        BP2_SHOW["Agent 按 shot 展示素材\n首帧 / 尾帧 / 视频片段 并排呈现"]
        BP2_SHOW --> BP2_LOOP
        BP2_LOOP["人 ↔ Agent 对话\n挑选满意素材 / 标记问题重新生成 / 调整 prompt"]
        BP2_LOOP --> BP2_OK(["✅ 素材确认"])
    end

    BP2_OK --> S5

    S5["Step 5 合并：ffmpeg 按顺序拼接所有视频片段"]
    S5 --> S6
    S6["Step 6 字幕：生成 .ass 字幕并烧录到视频"]

    S6 --> BP3

    subgraph BP3["🦞 龙虾断点三：剪辑审核 Agent"]
        BP3_SHOW["Agent 展示成片 + 时间线\n自动标注可能的跳切、不连贯处"]
        BP3_SHOW --> BP3_LOOP
        BP3_LOOP["人 ↔ Agent 对话\n加转场 / 调节奏 / 改字幕时间 / 补镜头 / 裁剪"]
        BP3_LOOP --> BP3_OK(["✅ 成片确认"])
    end

    BP3_OK --> S7

    S7["Step 7 上传：压缩 → OSS"]
    S7 --> OUTPUT([终版视频 + OSS 链接])

    %% ==================== 各 Agent 独立学习 ====================
    BP1_LOOP -.->|"记住人怎么改分镜\n下次自动改好"| S1
    BP2_LOOP -.->|"记住人怎么选素材\n下次自动生成更准"| S3
    BP3_LOOP -.->|"记住人怎么剪片\n下次自动剪得更顺"| S5
```
