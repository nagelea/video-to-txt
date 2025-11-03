# 系统架构概览

本文档展示 Video-Analyzer 的系统架构，帮助理解前端交互、后端服务与各分析模块之间的数据流。

## 总体架构

```mermaid
graph TD
    subgraph Client[用户侧]
        UI[Gradio Web UI]
    end

    subgraph Server[后端应用]
        subgraph SessionLayer[会话与任务管理]
            Settings[设置加载/保存]
            JobQueue[任务触发与状态]
        end

        subgraph Processing[媒体处理管线]
            VideoPre[视频预处理\n(OpenCV/MoviePy)]
            AudioPre[音频提取\n(FFmpeg)]
            Keyframes[关键帧提取\n(video_processor)]
            Quality[画质指标\n(quality_metrics)]
            SummaryMedia[摘要媒体生成\n(moviepy/ffmpeg)]
        end

        subgraph AIEngines[AI 推理引擎]
            VisionLLM[视觉大模型\n(Ollama/OpenAI)]
            Whisper[Faster-Whisper\n语音转录]
        end

        subgraph Output[结果汇总]
            Report[多模态分析报告]
            Charts[质量图表]
            Media[摘要视频/GIF]
        end
    end

    Storage[(本地文件系统)]

    UI -->|上传视频| VideoPre
    UI -->|参数/设置| Settings
    Settings --> UI
    UI -->|启动分析| JobQueue
    JobQueue --> VideoPre
    VideoPre --> Keyframes
    VideoPre --> AudioPre
    AudioPre --> Whisper
    Whisper --> Report
    Keyframes --> VisionLLM
    Keyframes --> SummaryMedia
    SummaryMedia --> Media
    VisionLLM --> Report
    Quality --> Report
    VideoPre --> Quality
    Report --> UI
    Charts --> UI
    Media --> UI

    Report --> Storage
    Charts --> Storage
    Media --> Storage
    Settings --> Storage
```

## 关键模块说明

- **Gradio Web UI**：负责文件上传、参数配置、进度显示与结果展示，所有交互均在浏览器中完成。
- **设置管理**：通过 `ui_settings.json` 保存用户选项，在任务开始时读取，完成后写回，实现个性化配置持久化。
- **任务管理**：`app.py` 协调媒体处理与 AI 推理，串联异步执行流程，并将阶段性结果推送给前端。
- **媒体处理管线**：
  - `video_analyzer/video_processor.py` 负责视频预处理、关键帧候选采样与筛选。
  - `video_analyzer/audio_processor.py` 负责音频流提取、格式转换，为语音转录提供输入。
  - `video_analyzer/quality_metrics/` 下的模块计算亮度、对比度、清晰度等图像质量指标并生成图表。
  - `video_analyzer/summary/media.py`（及其依赖）负责根据关键帧与时间轴裁剪摘要视频/GIF。
- **AI 推理引擎**：
  - `video_analyzer/ai/vision_client.py` 封装 Ollama/OpenAI 等多模态模型的调用，生成视觉描述、事件理解。
  - `video_analyzer/ai/transcription.py` 使用 Faster-Whisper 完成语音转录与时间戳对齐。
- **结果汇总**：`video_analyzer/analyzer.py` 将视觉、音频和画质结果融合，生成最终的分析文本、图表与媒体资源。
- **存储**：所有中间产物与最终输出（关键帧图像、报告、图表、摘要媒体、设置文件）均保存于项目目录下的工作区，供用户下载或复用。

## 数据流与交互

1. 用户在 Gradio 页面上传视频并提交任务，界面会记录当前配置并调用后端分析流程。
2. 视频预处理阶段抽取帧序列、音频轨道，并将关键帧候选传递给视觉模型，同时把音频传递给 Faster-Whisper。
3. 视觉模型生成的描述、音频转录文本以及画质指标共同输入分析汇总模块，构建结构化报告、摘要与图表。
4. 所有结果写入本地目录，并实时返回前端，供用户预览和下载。

通过上述架构，系统实现了从视频输入到多模态分析结果输出的全流程自动化处理。
