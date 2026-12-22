# arXiv 原始响应 provenance｜2026-12-23 日采

- 真实请求起止SGT：2026-12-23T05:11:01.127+08:00 至 2026-12-23T05:12:33.509+08:00；run_id 2026-12-23T051100+0800。
- 基线data main：0d1deb6dbe01b45fff00202cefe4ab37d91578d0。
- arxiv/*.xml 为HTTP响应body直接落盘的 copied-file，未重编码/改写。
- 每类50条，含跨分类重复；作者摘要非独立验证结果。
- 请求间隔：前一响应结束→下一请求开始，下限16秒；实测间隔(秒)：[16.004, 16.004, 16.008, 16.01, 16.007]。
- arxiv/robots-export-arxiv-org.txt 为每次运行留存的 robots 快照（证据，非许可依据）。
- 不下载全文；各篇许可未核。API若给license则原样列于candidates.json。
- X见 capture-failures.md。
