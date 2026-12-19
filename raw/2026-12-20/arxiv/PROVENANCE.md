# arXiv 原始响应 provenance｜2026-12-20 日采

- 真实请求起止SGT：2026-12-20T05:10:33.061+08:00 至 2026-12-20T05:12:02.378+08:00；run_id 2026-12-20T051032+0800。
- 基线data main：e2887fc00aa9b6b0cdee6f5692efbf60e1bae90b。
- arxiv/*.xml 为HTTP响应body直接落盘的 copied-file，未重编码/改写。
- 每类50条，含跨分类重复；作者摘要非独立验证结果。
- 请求间隔：前一响应结束→下一请求开始，下限16秒；实测间隔(秒)：[16.01, 16.01, 16.01, 16.008, 16.01]。
- arxiv/robots-export-arxiv-org.txt 为每次运行留存的 robots 快照（证据，非许可依据）。
- 不下载全文；各篇许可未核。API若给license则原样列于candidates.json。
- X见 capture-failures.md。
