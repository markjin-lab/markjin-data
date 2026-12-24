# arXiv 原始响应 provenance｜2026-12-25 日采

- 真实请求起止SGT：2026-12-25T05:10:35.888+08:00 至 2026-12-25T05:12:04.421+08:00；run_id 2026-12-25T051034+0800。
- 基线data main：3cdb7ff28b54499b1b0b523f3ee9aab4571069f6。
- arxiv/*.xml 为HTTP响应body直接落盘的 copied-file，未重编码/改写。
- 每类50条，含跨分类重复；作者摘要非独立验证结果。
- 请求间隔：前一响应结束→下一请求开始，下限16秒；实测间隔(秒)：[16.009, 16.01, 16.009, 16.009, 16.003]。
- arxiv/robots-export-arxiv-org.txt 为每次运行留存的 robots 快照（证据，非许可依据）。
- 不下载全文；各篇许可未核。API若给license则原样列于candidates.json。
- X见 capture-failures.md。
