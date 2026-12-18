# Survey Toàn cảnh Surgical Video Understanding (2016 – 12/2026): Taxonomy 4 Tầng & SOTA vs. Ngưỡng Lâm sàng

Tài liệu này hệ thống hóa bức tranh kỹ thuật của **Surgical Video Understanding (SVU)** qua các bài tổng quan trụ cột giai đoạn 2024–2026, hệ thống thử thách EndoVis 2025–2026, và phân tích **SOTA hiện tại đối chiếu với ngưỡng sử dụng lâm sàng thực tế** trên 4 tầng bài toán. Các nhánh Agentic Video-LLM/Tool-Use/Memory chi tiết được liên kết chéo sang [surgical_agentic_ai/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/00_overview_and_taxonomy.md).

---

## 1. Các Bài Tổng quan (Surveys) Trọng điểm (2024 – 12/2026)

| # | Công trình & Tác giả | Venue & Thời gian | Trọng tâm Khảo sát | Kết luận & Hạn chế Chính (`browser-verified`) | Nguồn Chuẩn |
|---|---|---|---|---|---|
| 1 | **Surgical Scene Understanding in the Era of Foundation AI Models: A Comprehensive Review**<br>*Ufaq Khan et al.* | arXiv (v1: Feb 2025; v2: Nov 2025) | Foundation models cho hiểu cảnh phẫu thuật (spatial, temporal, seg, VLM). | Phụ thuộc nặng benchmark hồi cứu đơn trung tâm; thiếu kiểm định tiến cứu & OOD stress test. | [arXiv:2502.14886](https://arxiv.org/abs/2502.14886) (`browser-verified`) |
| 2 | **A Survey of Artificial Intelligence in Endoscopic Surgery Workflow: From Perception to Surgical Support**<br>*Juyan Ba, Hao Chen, Xiaohan Xing, Yi Wang* | **IJCAI 2026**, pp. 7758–7767 | Pipeline 4 giai đoạn, 18 datasets, 57 tài liệu từ nhận thức thị giác tới hỗ trợ mổ. | Taxonomy nhãn phân mảnh giữa các bệnh viện; hố sâu giữa đánh giá offline và online trong phòng mổ. | [IJCAI 2026/862](https://ijcai.org/proceedings/2026/862) (`browser-verified`) |
| 3 | **Decoding the surgical scene: A scoping review of scene graphs in surgery**<br>*A. Henriques, K. Hoxha, N. Navab, M. A. Nasseri et al.* | **Medical Image Analysis** (Vol. 112:104083, Jul 2026) | Scoping review **52 nghiên cứu** surgical scene graphs; đề xuất "Validation Trinity". | **0/52 nghiên cứu** có kiểm chứng lâm sàng tiến cứu; lệ thuộc nhãn đồ thị tĩnh/bán tự động. | [PubMed 42066424](https://pubmed.ncbi.nlm.nih.gov/42066424/) · [arXiv:2509.20941](https://arxiv.org/abs/2509.20941) (`browser-verified`) |
| 4 | **Surgical Video Generation From Diffusion to World Models: A Survey**<br>*Fuxiang Huang, Chenxu Zhang, Liang Han, Lei Zhang* | **IPPR 2026 (Oral)** / arXiv (Aug 2026) | Tiến hóa từ diffusion sinh video mổ sang *Surgical World Models* điều kiện hóa theo hành động. | Khan hiếm quỹ đạo cặp video–hành động; độ trung thực vật lý/giải phẫu khi dụng cụ chạm mô còn yếu. | [arXiv:2608.26214](https://arxiv.org/abs/2608.26214) (`browser-verified`) |
| 5 | **How Far Are Surgeons from Surgical World Models? (`SurgVeo` & SPP)**<br>*Chen, Xu, Wu, Navab, Luo et al.* | arXiv (Nov 2025) | Thử nghiệm Veo-3 (zero-shot 8s) trên 50 clip qua 4 tầng *Surgical Plausibility Pyramid*. | Visual mimicry cao (`3.41–3.56/5`) nhưng phản hồi môi trường sụp đổ **~46%** (`1.53–1.64`) & ý định phẫu thuật tụt còn `1.13`. | [arXiv:2511.01775](https://arxiv.org/abs/2511.01775) (`browser-verified`) |
| 6 | **Các Survey Chuyên sâu Bổ sung (2024–2025)** | arXiv (2024–2025) | Surgical Digital Twin (`2512.00019`), Video Seg/Det (`2502.16459`), Instrument Rec/Seg (`2410.07269`), Organ Deformation for AR (`2408.02713`), Multitask MIS (`2401.08256`). | Cùng nút thắt chung: domain shift đa thiết bị/bệnh viện, biến dạng mô phi tuyến dưới khói/che khuất, và độ trễ biên. | [2512.00019](https://arxiv.org/abs/2512.00019) · [2408.02713](https://arxiv.org/abs/2408.02713) (`browser-verified`) |

---

## 2. Hệ thống Thử thách EndoVis @ MICCAI (2025 – 2026)

| Năm | Thử thách | Bài toán & Kết quả Nổi bật (`browser-verified`) | Tín hiệu Khoảng trống | Nguồn |
|---|---|---|---|---|
| **2025** | **SurgVU25** | Cat 1: định vị dụng cụ + keypoint nhãn yếu. Cat 2: Surgical VideoQA. | Suy luận VideoQA & nhãn yếu vẫn khó mở rộng. | [SurgVU25](https://surgvu25.grand-challenge.org/) |
| **2025–26** | **RARE25 / RARE26** | Phát hiện loạn sản/ung thư thực quản Barrett sớm (<1% prevalence). AUC > **0.91**. | AUROC cao nhưng PPV & calibration kém dưới tỷ lệ mắc hiếm thực tế. | [RARE25](https://rare25.grand-challenge.org/) · [RARE26](https://rare26.grand-challenge.org/) |
| **2025–26** | **STIR (`STIRC2025` / `STIR2026`)** | Tracking điểm mô mềm 2D/3D. 2025 Best 2D: **82.99–83.50%** (4px: **47.01–48.29%**); 3D: **68.46%** (**33.04% @2mm**, 51.54% @4mm). | Độ chính xác dưới 2–4 mm khi mô biến dạng lớn/che khuất còn rất thấp. | [EndoVis 2025](https://opencas.dkfz.de/endovis/challenges/2025/) · [arXiv:2607.12939](https://arxiv.org/abs/2607.12939) |
| **2026** | **SurgVU2026** | Cat 1 có 3 đội thắng (`PUMCH-UFH-Hikimaging`, `Capybara`, `EidosLab`). **Cat 2 (VideoQA): Không đội nào vượt được đội thắng 2025**, không trao giải chung cuộc. | Tín hiệu chững lại rõ rệt của Surgical VideoQA zero/few-shot trên clip mổ thật. | [SurgVU26](https://surgvu26.grand-challenge.org/) |
| **2026** | **TIGER-SQ-AI2026** | Đánh giá chất lượng nạo vét hạch thực quản ít xâm lấn (MIE): Seg 16/31 lớp + phân loại hiển thị 14 nhóm hạch. Đa trung tâm nâng w=3 Dice **0.3733 → 0.7372**; macro-F1 hạch mới đạt **0.4995**. | Domain shift đa viện nặng; bất đối xứng giải phẫu trái/phải (cấm flip ngang làm đảo dây thần kinh thanh quản quặt ngược). | [EndoVis 2026](https://opencas.dkfz.de/endovis/challenges/2026/) · [GitHub tiger-aims](https://github.com/omariosc/tiger-aims) |
| **2026** | **MultiBypassTriplets2026 (`MultiSAT`)** | Nhận diện *action triplets* đa trung tâm trên `MultiBypass-4C-T40` (4 bệnh viện, 40 video, 85 lớp) bằng Docker test trên bệnh viện ẩn. | SOTA `SPIRIT-TS` tụt từ **51.5%** (4-center CV) xuống **42.3%** test ẩn (**36.4%** ở Center 4). | [Starter Kit](https://github.com/CAMMA-public/multibypasstriplets2026_starter_kit) · [arXiv:2608.02188](https://arxiv.org/abs/2608.02188) |
| **2026** | **iMED2026** | Task 1: Ước lượng pose camera nội soi (ATE); Task 2: Novel view synthesis (PSNR/SSIM). | Niêm mạc ít đặc trưng bề mặt, phản xạ sáng và biến dạng động. | [iMED2026](https://imed-challenge.github.io/) |

---

## 3. Phân tầng Kỹ thuật SVU (4 Tầng) & SOTA Hiện tại

### 3.1. Tầng 1 — Spatial, Visual Robustness & 3D/4D Geometric Understanding
* **Phân đoạn Dụng cụ & Giải phẫu (`SAM2/SAM3`, `ATLAS`):**
  - *Surgical SAM 2 (`SurgSAM2`, NeurIPS'24 AIM-FM, [arXiv:2408.07931](https://arxiv.org/abs/2408.07931)):* Đạt **92.3 Dice / 89.4 J&F @ 86.03 FPS** trên `EndoVis17` và **85.3 Dice @ 86.11 FPS** trên `EndoVis18` khi có prompt đa điểm/oracle, nhưng 1-point thưa tụt còn **72.6 CIoU**.
  - *SAM 3 Surgical Adaptations (`ReMeDI-SAM3` [MICCAI'26 Paper5016](https://papers.miccai.org/miccai-2026/0876-Paper5016.html), `VigilSAM3` [MICCAI'26 Paper1296](https://papers.miccai.org/miccai-2026/1131-Paper1296.html), `HoughSAM` [MICCAI'26 Paper2588](https://papers.miccai.org/miccai-2026/0475-Paper2588.html)):* SAM3 zero-shot gốc suy giảm trên dụng cụ mảnh và ranh giới mô ít tương phản; `ReMeDI-SAM3` cải thiện +5.8% (`EndoVis17`), +8.0% (`EndoVis18`), +2.0% (`CholecSeg8k`) mcIoU.
  - *`ATLAS-120k` (Nov 2026, [arXiv:2611.10182](https://arxiv.org/abs/2611.10182)):* 121,018 frames, 14 thủ thuật, **41 lớp giải phẫu** — ViT-L mới đạt **0.70 Dice @ 76.2 FPS**, cho thấy phân đoạn giải phẫu chi tiết còn cách xa mức bão hòa của phân đoạn dụng cụ.
* **Theo dõi Dụng cụ Đa góc nhìn & Pose 6DoF (`CholecTrack20`, `SurgiTrack`, `SurgRIPE`, `SurgPose`):**
  - `CholecTrack20` (CVPR'25, [arXiv:2312.07352](https://arxiv.org/abs/2312.07352)) & `SurgiTrack` (*MedIA*'25, [arXiv:2405.20333](https://arxiv.org/abs/2405.20333)): Bot-SORT đạt **69.6 MOTA** nhưng Intraoperative IDF1 sụp đổ còn **10.2** (**3,907 ID switches**) do dụng cụ ra/vào khung hình; `SurgiTrack` nâng lên **67.3 HOTA / 81.7 IDF1** (nhưng vẫn **1,891 IDSW** ở 15.3 FPS).
  - `SurgRIPE` (*MedIA*'25, [arXiv:2501.02990](https://arxiv.org/abs/2501.02990)) & `SurgPose` (ICRA'25, [arXiv:2505.11439](https://arxiv.org/abs/2505.11439)): Dưới che khuất, `FoundationPose` tụt từ **48.29% xuống 6.02% ADD@5mm** (`μ = 84.9 mm`), còn `SurgRIPE` (IGTUM) tăng gấp đôi sai số lên **5.40 mm / 10.71°** — vượt xa ngưỡng dung sai vi phẫu (<1–2 mm).
* **Tái dựng 3D/4D Phi tuyến & Tracking Mô (`EndoGaussian`, `FE-4DGS`, `G-SHARP`, `TETHER`, `STIR`):**
  - `EndoGaussian` ([arXiv:2401.12561](https://arxiv.org/abs/2401.12561)) đạt 195 FPS / 37.85 PSNR; `FE-4DGS` ([arXiv:2503.06161](https://arxiv.org/abs/2503.06161)) đạt 61 FPS / 39.1 PSNR (EndoNeRF); `G-SHARP` ([arXiv:2512.02482](https://arxiv.org/abs/2512.02482)) chạy >60 FPS trên IGX Orin/Thor. Tuy nhiên chúng đều tối ưu theo từng cảnh tĩnh/lặp lại (per-scene overfit) và gãy giả định không gian chuẩn (canonical space) khi có cắt/đốt mô làm đổi topo; `STIRC2025` chỉ đạt **33.04% @2mm** cho tracking mô 3D.
* **Suy giảm Quang học (`SegSTRONG-C`, `SurgVisAgent`, `SurgClean`, `ROBUST-MIS`):**
  - `SegSTRONG-C` ([arXiv:2407.11906](https://arxiv.org/abs/2407.11906), [arXiv:2408.04098](https://arxiv.org/abs/2408.04098)): UNet tụt **-36.2 điểm DSC** khi thiếu sáng, zero-shot SAM-2 tụt từ **0.9096 xuống 0.4373 DSC**. `SurgClean` (CVPR'26, [CVF Open Access](https://openaccess.thecvf.com/content/CVPR2026/html/Pei_Benchmarking_Endoscopic_Surgical_Image_Restoration_and_Beyond_CVPR_2026_paper.html)) đánh giá 22 mô hình phục hồi ảnh trên 3,113 ảnh thực tế kết luận vẫn còn *"khoảng cách lớn so với yêu cầu lâm sàng"*.

### 3.2. Tầng 2 — Temporal, Procedural, Action Triplets & Scene Graphs
* **Phase & Step Recognition (`Cholec80`, `AutoLaparo`, `MultiBypass140`):**
  - `Cholec80` đã **gần bão hòa** ở chế độ relaxed (`SurgicalMamba` [arXiv:2605.14889](https://arxiv.org/abs/2605.14889): **96.0 ± 3.6% Acc / 88.5 ± 8.1% Jaccard**; strict `Surgformer` [arXiv:2408.03867](https://arxiv.org/abs/2408.03867): **92.4% / 79.9%**).
  - Ngược lại, trên thủ thuật phức tạp nhiều bước như `AutoLaparo`, strict Jaccard chỉ đạt tối đa **68.9%** (`SurgicalMamba`; `EndoMamba` **57.6%**). Trên `MultiBypass140` ([arXiv:2312.11250](https://arxiv.org/abs/2312.11250)), chuyển sang bệnh viện khác làm Phase F1 sụp đổ từ **79.87% xuống 33.10%** và Step F1 xuống **23.2–23.8%**. Ở chế độ **causal online**, các backbone không có cơ chế gate vẫn rung giật nặng (`TFI = 6.42` trên Cholec80, `18.80` trên AutoLaparo trước khi `StableSPR` [arXiv:2605.16387](https://arxiv.org/abs/2605.16387) giảm xuống `0.26–1.16`).
* **Action Triplets `<I, V, T>` (`CholecT50`, `MultiBypass-4C-T40`):**
  - Dù đã phát triển từ `RDV` tới `MEJO` ([arXiv:2509.12893](https://arxiv.org/abs/2509.12893)) và `MoeCo` ([arXiv:2608.22972](https://arxiv.org/abs/2608.22972)), trần `AP_IVT` trên `CholecT50` mới dừng ở **40.5%** (lớp đuôi `Omentum 0.9%`, `Gut 7.7%`). Trên `MultiBypass-4C-T40` ([arXiv:2608.02188](https://arxiv.org/abs/2608.02188)), `SPIRIT-TS` đạt **51.5%** nội bộ nhưng rớt còn **36.4%** trên bệnh viện Center 4 chưa từng thấy.
* **Dynamic Scene Graphs (`SSG-QA`, `CAT-SG`) & Anticipation (`SurgTTE`, `STABench`, `V-JEPA`):**
  - `CAT-SG` (MICCAI'25, [arXiv:2506.21813](https://arxiv.org/abs/2506.21813)) cho thấy **92.6% (1.68M/1.81M)** quan hệ thực chất chỉ là proxy 2D `"Close to"` do thiếu chiều sâu/lực 3D, khiến `CatSGG+` chỉ đạt **43.11 Macro-F1** (`Pushing 0.00`, `Holding 8.60`).
  - Trong bài toán **dự báo tương lai (Anticipation)**, hai nghiên cứu tháng 12/2026 (`V-JEPA vs Priors` [arXiv:2612.23371](https://arxiv.org/abs/2612.23371) và `STABench` [arXiv:2612.24762](https://arxiv.org/abs/2612.24762)) chỉ ra một sự thật đáng chú ý: **không mô hình video hay VLM nào vượt qua được quy tắc lịch sử quy trình (workflow priors) thuần nhãn** ở các mốc 30s–2m (`V-JEPA` thua ≥26 điểm @30s)!

### 3.3. Tầng 3 — Safety, Adverse Events, Skill & Surgical Quality
* **Critical View of Safety (`Endoscapes2023`, `SAGES CVS`, `CVS Copilot`):**
  - `Endoscapes2023` ([arXiv:2312.12429](https://arxiv.org/abs/2312.12429)): Các cấu trúc mạch/ống nhỏ như `Cystic Plate` (9.3 mAP), `Cystic Artery` (14.9 mAP), `Cystic Duct` (19.0 mAP) vẫn quá yếu so với `Gallbladder` (69.6 mAP). `LG-CVS` đạt ~63.3 mAP / 74.9 Bacc.
  - `SAGES CVS Challenge` (*MedIA* 2026/2027, [arXiv:2509.17100](https://arxiv.org/abs/2509.17100), 1,000 clips từ 54 viện): Top đội (`Farm`, `theator`, `SDS-HD`) đạt **68.8–69.1 mAP**, nhưng Domain Robustness Score tụt xuống **57.7–59.1**, đặc biệt tiêu chí C1 (56.7 mAP) và bất đồng chuyên gia (`Endoscapes` κ = **0.38**).
* **Intraoperative Adverse Events (IAE), Skill & Quality (`MultiBypass140`, `SAIS`, `CoRe-DA`, `TIGER-SQ`):**
  - `MultiBypass140` (*Surg Endosc* 2025, [PMID 39890612](https://pubmed.ncbi.nlm.nih.gov/39890612/)): 797 biến cố IAE (`SEVERE` score), **77%** tập trung ở tạo túi dạ dày và nối ruột, nhưng `BetaMixer` ([arXiv:2504.16749](https://arxiv.org/abs/2504.16749)) vẫn kẹt ở biến cố hiếm độ nặng (tổn thương nhiệt độ 5: `MSE 0.57`).
  - `SAIS` ([PMID 36997642](https://pubmed.ncbi.nlm.nih.gov/36997642/)) bộc lộ thiên kiến theo bệnh viện/thể tích cơ quan; `CoRe-DA` ([MICCAI'26 Paper3901](https://papers.miccai.org/miccai-2026/0206-Paper3901.html)) thích nghi miền chéo chỉ đạt **0.41 Spearman** lâm sàng; và các model hồi quy OSATS/GEARS vẫn là hộp đen thiếu phản hồi sửa thao tác cụ thể (`GES-Net` [MICCAI'26 Paper3881](https://papers.miccai.org/miccai-2026/0425-Paper3881.html)).

### 3.4. Tầng 4 — Foundation Models, Video-LLMs, Streaming, Agentic AI & World Models (2024–2026)
* **Vision & VLP Foundation Models:** Từ `Endo-FM` (5M frames, [arXiv:2306.16741](https://arxiv.org/abs/2306.16741)) đến `SurgeNetXL` (>4.7M frames, [arXiv:2501.09436](https://arxiv.org/abs/2501.09436)), `EndoMamba` (11.3M frames, [arXiv:2502.19090](https://arxiv.org/abs/2502.19090)), `REVEAL` (5M frames, [arXiv:2608.07176](https://arxiv.org/abs/2608.07176)), và `LEMON / LemonFM` (CVPR'26, **85M frames / 938 giờ**, [arXiv:2503.19740](https://arxiv.org/abs/2503.19740)). Nhánh VLP từ `SurgVLP` → `HecVL` → `PeskaVLP` → `HyperVLP` ([MICCAI'26 Paper5295](https://papers.miccai.org/miccai-2026/0482-Paper5295.html)) đẩy zero-shot phase `AutoLaparo` từ 26.5% lên **42.9%** — vẫn thấp hơn rất xa mức supervised (~89.5%).
* **Video-LLMs, Streaming, RL Reasoning & Surgical Agents:**
  - *Chi tiết 78 công trình đã được lập chỉ mục đầy đủ trong* [surgical_agentic_ai/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/00_overview_and_taxonomy.md).
  - Các mốc mới nhất khẳng định nút thắt nằm ở **tool-grounding & faithfulness**: `SURGENT` ([arXiv:2612.06609](https://arxiv.org/abs/2612.06609)) cho thấy Agent mạnh nhất mới đạt **46.0% E2E** (pooled grounding **25.0%**), trong khi `SurgCoT` (CVPR'26) phơi bày sự đứt gãy giữa trả lời câu hỏi chính (**76.62%**) và suy luận từng bước Q3 (**47.60%**).
* **Surgical World Models (`SWoMo`, `SAW`, `SurgVista`, `PhysVerse`, `SAFE/SurgVerse`, `Cosmos-H-Dreams`):**
  - Dù đạt tốc độ cao (`Cosmos-H-Dreams` ~160 FPS [arXiv:2608.24199](https://arxiv.org/abs/2608.24199)) và `FVD 55.09` (`PhysVerse` [arXiv:2612.04049](https://arxiv.org/abs/2612.04049)), các mô hình thế giới vẫn đối mặt **Faithfulness Gap**: `SAFE/SurgVerse` ([arXiv:2612.25474](https://arxiv.org/abs/2612.25474)) chứng minh mô hình **bỏ qua 50–98% lệnh `STOP`** để tiếp tục chuyển động theo quán tính video, còn `SurgVista` ([arXiv:2606.19889](https://arxiv.org/abs/2606.19889)) suy giảm mạnh từ ngắn hạn sang dài hạn (`Inst AJ 45.76 → 27.13`).

---

## 4. Bản đồ Tổng kết: Bài toán Đã Bão hòa vs. Bài toán Kẹt Trần

| Mức độ | Nhóm Bài toán SVU | Chỉ số SOTA Hiện tại | Lý do Thực chất Chưa Dùng Được / Đã Bão hòa |
|---|---|---|---|
| **Tiệm cận Bão hòa** *(Ít dư địa học thuật mới)* | Offline Phase Recognition trên `Cholec80` | **96.0% Acc** (relaxed) / **92.5%** (strict) | Video cắt túi mật chuẩn, đơn viện, nhìn trước tương lai; dễ lạm dụng để báo cáo cải tiến +0.5%. |
| **Tiệm cận Bão hòa** *(Trên điều kiện sạch + prompt đa điểm)* | Instrument Binary/Instance Seg (`EndoVis17/18`) | **92.3% Dice @ 86 FPS** (`SurgSAM2`) | Dụng cụ kim loại tương phản cao, cần multi-point prompt; tụt mạnh khi có khói/tối sáng hoặc 1-point. |
| **Kẹt Trần Trung bình** | Online Phase/Step đa trung tâm (`AutoLaparo`, `MultiBypass140`) | **68.9% Jaccard** (`AutoLaparo`); **33.1% F1** cross-center | Khác biệt quy trình giữa các bệnh viện và nhiễu ranh giới chuyển pha. |
| **Kẹt Trần Nghiêm trọng** | Action Triplets (`CholecT50`, `MultiBypass-4C-T40`) | **40.5% `AP_IVT`** (`CholecT50`); **36.4%** Center 4 | Lệch đuôi dài (3:13:84), tương tác mô–dụng cụ tinh vi không nhìn rõ từ 2D. |
| **Kẹt Trần Nghiêm trọng** | Giải phẫu chi tiết 3D/4D, 6DoF Pose bị che & Tissue Tracking | **0.70 Dice** (41 lớp `ATLAS`); **6.02% ADD@5mm** (`FoundationPose` occluded); **33.04% @2mm** (`STIR` 3D) | Che khuất, mô biến dạng phi tuyến, cắt đốt đổi topo — cách xa ngưỡng an toàn <1–2 mm. |
| **Kẹt Trần Nghiêm trọng** | Reasoning/Tool-Use Agentic, VideoQA & World Model Causality | **46.0% E2E** (`SURGENT`); **47.6%** Q3 (`SurgCoT`); **50–98%** phớt lờ lệnh `STOP` (`SAFE`) | Ảo giác bằng chứng, shortcut quy trình (`STABench`), thiếu nhân quả vật lý & kiểm toán. |
| **Trống Hoàn toàn (Loại A)** | Video dài → Outcome nhân quả; Fusion 5 lớp OR; Op-Note/CPT kiểm chứng; Near-Miss Benchmark; Hậu kiểm IDEAL 3+; Adaptive HAT | **0 hệ hoàn chỉnh / 0 benchmark chuẩn** | Rào cản liên kết dữ liệu BV–EHR–hậu phẫu, bảo mật, thiết kế nhân trắc học & quy chuẩn pháp lý. |
