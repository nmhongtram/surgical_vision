# Survey & Research Gaps trong Surgical Video Understanding (2022 – 12/2026)

- **Ngày hoàn thiện & xác minh:** `2026-12-18`
- **Phạm vi khảo sát:** Toàn cảnh **Surgical Video Understanding (SVU)** qua 4 tầng bài toán (không gian/3D-4D, chuỗi thời gian/quy trình, an toàn/kỹ năng/chất lượng, mô hình nền tảng/tác tử/world models) cùng kiểm toán dữ liệu, phương pháp luận đánh giá và thực tiễn triển khai lâm sàng tại phòng mổ (OR).
- **Phương pháp kiểm chứng:** Kết hợp **xác minh trực tiếp qua trình duyệt (`browser-verified`)** trên `arxiv.org`, `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `europepmc.org`, `papers.miccai.org` (2024–2026), `openaccess.thecvf.com` (CVPR 2025–2026), `aclanthology.org` (EMNLP 2026), `ijcai.org` (2026), `opencas.dkfz.de/endovis/` (2025–2026) và `grand-challenge.org`, kết hợp **đối chiếu định lượng nội bộ (`local-crossref`)** với:
  - Kho **189 datasets** tại [datasets_overview.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md) (trong đó 121 mục giới hạn quyền truy cập tại [datasets_private_request_access.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_private_request_access.md))
  - Kho **78 công trình/nguồn** về tác tử video phẫu thuật tại [surgical_agentic_ai/00_overview_and_taxonomy.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/00_overview_and_taxonomy.md)
  - Bài báo cục bộ [Wang_SurgCoT_Advancing_Spatiotemporal_Reasoning_in_Surgical_Videos_through_a_Chain-of-Thought_CVPR_2026_paper.pdf](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/papers/Wang_SurgCoT_Advancing_Spatiotemporal_Reasoning_in_Surgical_Videos_through_a_Chain-of-Thought_CVPR_2026_paper.pdf)

---

## 1. Định nghĩa Ranh giới & Kiến trúc Bộ Tài liệu

**Surgical Video Understanding (SVU)** là bài toán biến luồng video phẫu thuật (nội soi ổ bụng, robot, nội soi tiêu hóa, vi phẫu nhãn khoa, phẫu thuật mở và toàn cảnh phòng mổ) thành biểu diễn có cấu trúc về giải phẫu–dụng cụ–hành động–vật lý–lâm sàng để hỗ trợ ra quyết định trong mổ, kiểm toán an toàn, đào tạo kỹ năng và dự báo kết cục bệnh nhân.

Bộ tài liệu này **không viết trùng lặp** với hai thư mục đã có trong workspace mà đóng vai trò **tầng tổng hợp chiến lược & bản đồ khoảng trống nghiên cứu**:
- [datasets_overview/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md): Đóng góp danh mục **189 dataset** (được kiểm toán định lượng độ lệch chuyên khoa, rào cản truy cập và thiếu hụt nhãn trong File `02` và tái sử dụng trực tiếp cho đề xuất đề tài trong File `05`).
- [surgical_agentic_ai/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/00_overview_and_taxonomy.md): Đóng góp khảo sát sâu nhánh Agentic AI/Video-LLM/VLA (được đặt đúng vị trí trong **Tầng 4** ở File `01` và đối chiếu nút thắt tool-use/grounding/streaming ở File `04`).

```mermaid
flowchart LR
    T1["Tầng 1: Spatial & 3D/4D<br/>Seg, Multi-Tool Tracking,<br/>6DoF Pose, 4DGS, Desmoke"] --> T2["Tầng 2: Temporal & Procedural<br/>Phase/Step, Action Triplets,<br/>Scene Graphs, Anticipation"]
    T2 --> T3["Tầng 3: Safety, Skill & Quality<br/>CVS, Go/No-Go, IAE,<br/>OSATS/GEARS, Oncological Quality"]
    T3 --> T4["Tầng 4: 2024–2026 Frontier<br/>Vision/VLP FMs, Video-LLMs,<br/>Causal Streaming, Agents, World Models"]

    T4 --> GAP{"Phân loại Research Gaps<br/>(Negative Check 2022–2026)"}
    GAP -->|"Chưa có benchmark/hệ chuẩn<br/>(0 đến rất ít paper sơ khai)"| GA["Loại A: Cái chưa ai làm<br/>6 White-Space Gaps (File 03)"]
    GAP -->|"Nhiều paper nhưng kẹt trần<br/>(offline, overfit, mất an toàn)"| GB["Loại B: Chưa tới nơi tới chốn<br/>10 Bottleneck Gaps (File 04)"]

    GA --> PROP["File 05: Ma trận ưu tiên &<br/>8 Hướng đề tài 2026–2027"]
    GB --> PROP
```

---

## 2. Kết quả Chính: Chuyển dịch Thực tế từ Kiểm định Ngược (2025–2026)

Quá trình kiểm định trực tiếp tài liệu 2024–12/2026 trên arXiv, PubMed, MICCAI và CVPR cho thấy **3 kết luận then chốt** làm thay đổi cách nhìn về khoảng trống nghiên cứu SVU:

1. **Nhiều hướng tưởng "chưa ai làm" thực chất đã bùng nổ trong 2025–2026 nhưng vẫn "chưa tới nơi tới chốn" (Loại B):**
   - *Counterfactual World Models*, *Conformal Risk Control*, *Continual/Federated Hospital Adaptation*, *Open Surgery Video Understanding* và *Pre-event Forecasting* đều đã có từ **2 đến 15+ công trình** giai đoạn 2025–2026 (`PhysVerse`, `SAFE/SurgVerse`, `TCSR-Monitor`, `Hi-FL`, `AVOS`, `OpenSurgery`, `SurgFUTR`). Tuy nhiên, chúng đều kẹt ở những thất bại nghiêm trọng (ví dụ: world model bỏ qua **50–98%** lệnh `STOP`, conformal risk control đẩy tỷ lệ báo động giả tới **40%** hoặc kéo sensitivity từ **35% xuống 10%**, `CholecT50` kẹt ở **~40.5% `AP_IVT`**).
2. **Các "hố sâu" thực sự bị bỏ trống (Loại A) nằm ở tầng nhân quả lâm sàng, kiểm chứng hậu mổ và triển khai hậu kiểm:**
   - **0/189 datasets** trong `datasets_overview/` có nhãn kết cục hậu phẫu (*30-day complications / Clavien-Dindo / recurrence*).
   - **0/52 nghiên cứu** surgical scene graph có kiểm chứng lâm sàng tiến cứu (*MedIA* 2026); **0/20 nghiên cứu** triển khai thực tế trên người thật đạt **IDEAL Stage 3** (*BJS Open* 2026, lọc từ 5,323 bài báo); **95.2%** thiết bị phẫu thuật AI được FDA thông qua đi theo đường 510(k) thụ động với **37.5%** có nguy cơ *predicate creep* (*Ann Surg* 2026).
3. **Khủng hoảng Phương pháp luận Đánh giá đang che mờ tiến bộ thật:**
   - Kiểm toán **188 nghiên cứu** trên *npj Digital Medicine* (12/2025) cho thấy **97.9% bỏ qua khoảng tin cậy (CI)**, **29.8% chia tập ở mức frame gây rò rỉ dữ liệu**, và chỉ **10.1% kiểm thử ngoại viện**. Kiểm toán MICCAI 2023 → 2025 (`arXiv:2511.03769`) chỉ ra tỷ lệ bài không nêu rõ tập test nguyên vẹn tăng từ **37% lên 74%**.

---

## 3. Bảng Tổng hợp Top 16 Research Gaps (Loại A + Loại B)

*Thang điểm định tính tham chiếu cho năm 2026–2027 (chấm điểm chi tiết 5 chiều ở [05_actionable_research_directions_and_matrix.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_video_understanding/05_actionable_research_directions_and_matrix.md)): `Cao` / `Rất cao` / `Trung bình` / `Thấp`.*

### 3.1. Nhóm Loại A — "Cái chưa ai làm" (True White-Space Gaps — Chi tiết tại File `03`)

| Mã | Tên Khoảng trống (Gap Loại A) | Bằng chứng Cốt lõi (`browser-verified` / `local-crossref`) | Giá trị Lâm sàng | Hợp thời 2026+ | Khả thi Lab | Track ưu tiên |
|---|---|---|---|---|---|---|
| **A1** | **Full-Length Video → Post-Op Outcomes & Deconfounded Causal Credit Assignment** | **0/189** dataset có nhãn hậu phẫu; **0** bài hoàn chỉnh làm quy gán nhân quả từ video nhiều giờ (chỉ có 5 bài tương quan ngắn hạn + 1 protocol `PMID 41769985`) | Rất cao | Rất cao | Trung bình | Cả hai (Cần hợp tác BV) |
| **A2** | **Full 5-Layer Holistic Sociotechnical & Physiological OR Fusion** | **0** hệ đồng bộ đủ 5 lớp (*Endo Video + Ambient Audio + Vitals/Gây mê + 3D CT/MRI + EHR*); `MM-OR` thiếu nội soi/vitals/CT/EHR; EHR-video lệch pha nghiêm trọng (`DESIRE`, `Khanna 2025`) | Rất cao | Rất cao | Trung bình–Thấp | Hospital / Industry |
| **A3** | **Verifiable Evidence-Linked Operative Notes, CPT Coding & Safety Checklist Auditing** | **0** benchmark gắn claim tường trình/CPT/WHO checklist vào timestamp–frame kiểm chứng được, dù **53.2%** op-note bác sĩ viết tay sai lệch so với video (`PMID 39918224`) | Rất cao | Rất cao | Cao | Academic + Product |
| **A4** | **Open Multi-Procedure Pre-Injury / 3–10s "Near-Miss" Anticipation Benchmark** | Mới có 2 bài dự báo sớm sơ khai (`MICCAI'26 Paper2613`, `SurgFUTR`); **0** benchmark công khai định nghĩa và đo lường *near-miss* trước khi chạm vùng cấm/gây tổn thương | Rất cao | Cao | Cao | Academic Lab |
| **A5** | **Continuous Post-Deployment Drift, Independent Benchmarking & Live Safety Auditing (IDEAL 3+)** | **0/20** triển khai thật đạt IDEAL Stage 3 (`PMC13851224`); **1/3** bệnh viện phải gỡ bỏ OR Black Box do tụt hiệu năng & trễ xử lý (`PMC12805492`); **0** framework hậu kiểm độc lập | Rất cao | Rất cao | Trung bình | Hospital / Regulator |
| **A6** | **Closed-Loop Human-Autonomy Teaming (HAT) & Cognitive-Load-Aware Alert Suppression** | **89.0% (130/146)** nghiên cứu chỉ thi đấu AI vs bác sĩ (`PMID 41786868`); **0** hệ thống tối ưu hóa *lúc nào nên hiện vs ẩn cảnh báo* theo tải nhận thức & hành vi override | Cao | Rất cao | Cao | Academic + HMI |

### 3.2. Nhóm Loại B — "Cái chưa ai làm đến nơi đến chốn" (Under-Solved Bottlenecks — Chi tiết tại File `04`)

| Mã | Tên Khoảng trống (Gap Loại B) | Ngưỡng Trần SOTA & Failure Mode (`browser-verified`) | Giá trị Lâm sàng | Hợp thời 2026+ | Khả thi Lab | Track ưu tiên |
|---|---|---|---|---|---|---|
| **B1** | **True Causal Long-Horizon Streaming trên Edge Compute (1–6h)** | `SurgLQA` thực chất chỉ dài ~34s; `SurgMind-R1` mất 88.5–166 ms với phase 70.88%; `StableSPR` triệt nhiễu nhưng AutoLaparo Acc ~86%; Holoscan OR gặp 25% lỗi boot | Rất cao | Rất cao | Cao | Academic + Edge |
| **B2** | **Long-Tail Action Triplets & 3D/4D Physical Scene Graphs** | `CholecT50` lệch **3:13:84**, SOTA `MoeCo` kẹt ở **40.5% `AP_IVT`** (`Omentum 0.9%`); `CAT-SG` có **92.6%** quan hệ là `"Close to"` 2D không có lực/tiếp xúc 3D | Cao | Cao | Rất cao | Academic Lab |
| **B3** | **Occluded 6DoF Tool Pose, Re-entry Tracking & Non-Rigid 4D Tissue** | `SurgPose` FoundationPose tụt **48.29% → 6.02% ADD@5mm** khi che khuất; `STIRC2025` 3D @2mm mới đạt **33.04%**; 4DGS hỏng khi cắt/đốt đổi topo mô | Rất cao | Cao | Cao | Academic Lab |
| **B4** | **Severe Optical Degradation & Adverse-Condition Robustness** | `SegSTRONG-C`: UNet tụt **-36.2 pts**, SAM-2 tụt **0.9096 → 0.4373 DSC** khi tối sáng; `SurgVisAgent` phân loại độ khói chỉ đạt **52%**; `SurgClean` chưa đạt chuẩn lâm sàng | Rất cao | Cao | Rất cao | Academic Lab |
| **B5** | **Cross-Hospital, Cross-Device & Longitudinal Surgeon Adaptation** | `MultiBypass140` rớt **79.87% → 33.10% F1** cross-center; `MultiBypass-4C-T40` tụt còn **36.4%** trên Center 4; `SurgMind-R1` OOD còn **20.31%**; thiếu thích nghi theo bác sĩ theo thời gian | Rất cao | Rất cao | Cao | Academic + Product |
| **B6** | **Physics- & Action-Faithful Counterfactual Surgical World Models** | `SurgVeo` Veo-3 đẹp mắt (3.5/5) nhưng feedback môi trường rớt **~46%**; `SAFE/SurgVerse` bỏ qua **50–98%** lệnh `STOP` và đoán sai **18/24** pha gắp nhanh hỏng | Cao | Rất cao | Trung bình | Academic Lab |
| **B7** | **Reliable Agentic Tool-Use, Verifiable Evidence & CoT Faithfulness** | `SURGENT` max E2E **46.0%** (mở 31.4%), tool-grounding **25.0%**, 72.4% ca sai bịa đầu ra trước khi tìm bằng chứng (oracle tăng **+48 pts**); `SurgCoT` Q3 rớt **47.60%**; `SurgVU26` Cat 2 không ai vượt 2025 | Rất cao | Rất cao | Rất cao | Academic Lab |
| **B8** | **Actionable Skill Coaching, Cohort Bias & Oncological Quality** | `SAIS` lệch theo bệnh viện/thể tích tuyến tiền liệt; `CoRe-DA` cross-domain lâm sàng kẹt **0.41 Spearman**; `TIGER-SQ-AI26` macro-F1 **0.4995**; RCT (`Giglio 2025`) cho thấy AI tutor đơn độc thua người+AI | Cao | Cao | Cao | Academic + Edu |
| **B9** | **Inter-Rater Ambiguity, Non-Exchangeable Conformal Risk & Abstention** | `Endoscapes2023` CVS κ = **0.38**; `SAGES CVS` 27% ca train gây tranh cãi, conformal cứu lỗi nhưng kéo sensitivity **35% → 10%**; `TCSR-Monitor` báo giả **40%** khi shift | Rất cao | Rất cao | Rất cao | Academic Lab |
| **B10** | **Trauma/LMIC Open Surgery & Surgeon-Centered OR HMI** | `AVOS`/`OpenSurgery` thiên về clip YouTube/mổ phiên, thiếu chấn thương/LMIC; **92.9%** bác sĩ chính (`CVS Copilot`) bác bỏ overlay liên tục, **58.8%** bác bỏ âm thanh thường trực | Cao | Cao | Trung bình | Academic + HMI |

---

## 4. Chỉ mục Bộ Tài liệu trong `surgical_video_understanding/`

| File | Vai trò & Nội dung chính | Liên kết |
|---|---|---|
| **00** | Tổng quan điều hành, bản đồ kiến trúc 4 tầng & Top 16 Research Gaps | [00_executive_summary_and_roadmap.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_video_understanding/00_executive_summary_and_roadmap.md) |
| **01** | Survey toàn cảnh SVU (2016–12/2026): Surveys mới, SOTA 4 tầng vs ngưỡng lâm sàng | [01_svu_taxonomy_and_sota_landscape.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_video_understanding/01_svu_taxonomy_and_sota_landscape.md) |
| **02** | Kiểm toán 189 datasets, Evaluation Pitfalls (*npj Digital Medicine*, Delphi) & Thực tế thương mại/FDA | [02_data_benchmarks_and_evaluation_gaps.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_video_understanding/02_data_benchmarks_and_evaluation_gaps.md) |
| **03** | Phân tích chuyên sâu **6 Gap Loại A** (*"Cái chưa ai làm"*) sau kiểm định ngược | [03_gaps_type_a_unexplored.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_video_understanding/03_gaps_type_a_unexplored.md) |
| **04** | Phân tích chuyên sâu **10 Gap Loại B** (*"Cái chưa ai làm đến nơi đến chốn"*) kèm failure modes | [04_gaps_type_b_undersolved.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_video_understanding/04_gaps_type_b_undersolved.md) |
| **05** | Ma trận ưu tiên 5 chiều & **8 Đề xuất Hướng đề tài 2026–2027** gắn dataset cụ thể | [05_actionable_research_directions_and_matrix.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_video_understanding/05_actionable_research_directions_and_matrix.md) |
