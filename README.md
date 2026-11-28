## 杨宝山｜大模型应用开发工程师（RAG / Agent）

求职意向：广州 / 深圳　·　yangbaoshan202504@163.com

近 1.5 年政企私有化大模型应用研发经验：LangGraph Agent 工作流、混合检索与引用溯源、MCP 工具治理、人工审批与幂等、长任务断点恢复、x86_64 / ARM64 内网离线交付。我负责把识别、检索和模型能力接入可运行的业务流程，并保留输入、配置、结果与失败记录，让工程结论能够核查。

**Python · FastAPI · LangGraph · MCP · PostgreSQL (pgvector / pg_trgm) · SQLite FTS5 · Redis / arq · SSE · PaddleOCR · OpenCV · PyMuPDF · Docker · Qwen**

## 项目展示

| 项目 | 解决的问题 | 公开证据 |
|---|---|---|
| [文档 Agent 与 RAG](https://github.com/YSADF/agent-rag-showcase) | 带引用的问答、跨文档核对、审批与调用去重 | 18 份虚构文档、24 道题，真实本地 Qwen 模型；JSON 约束补齐后任务完成 19/24 → 24/24；仍记录来源归属问题。`python -m unittest` 三分钟可验证 |
| [OCR 与文档结构化](https://github.com/YSADF/ocr-document-showcase) | PDF / 扫描页解析、工程字符复核、表格与版式交付 | 20 张开发图纸、238 区域；第三轮两个 VLM 各 397 个唯一任务。固定机械裁剪：Paddle 79/118、Qwen 84/118，与整页成绩分开；默认 OCR 仍为 83/118，公开候选保留、坐标校验与逐项失败 |

两个仓库只公开精选可运行片段、公开样本、评测客户端和实测产物。模型与框架来自开源项目；我的贡献集中在文档链路、业务编排、状态管理、异常处理与部署验证。代码主要借助 Cursor、Claude、Codex 等 AI 编程工具完成，我负责需求拆解、技术决策与测试验证。公司内部 OCR 底座基于 PaddleOCR 自建（ONNX 适配，支持 x86_64 / ARM64 / GPU，缅甸语识别模型自训），公开仓库只展示精选片段。

数字都附有测量范围与证据说明。真实图纸标注由助手目视核对，尚待独立人工复核；选定区域转写和小规模合成测试都不等于生产准确率，待复核不计为验收正确，字段检查通过也不等于逐句语义完全正确。

[OCR 第三轮实测](https://github.com/YSADF/ocr-document-showcase/blob/main/cases/engineering-vlm-round3.md) · [Agent 实测方法](https://github.com/YSADF/agent-rag-showcase/blob/main/EVALUATION.md)
