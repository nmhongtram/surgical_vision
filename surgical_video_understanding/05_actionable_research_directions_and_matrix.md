# Ma trận Ưu tiên & 8 Hướng Đề tài Khả thi (2026 – 2027)

Tài liệu này tổng hợp toàn bộ **16 Research Gaps** (**6 Loại A** + **10 Loại B**) lên một ma trận chấm điểm thống nhất theo 5 tiêu chí thực chiến, sau đó chuyển hóa thành **8 Đề xuất Đề tài Cụ thể** có thể bắt tay làm ngay bằng nguồn dữ liệu hiện có trong [datasets_overview/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md) và công nghệ mũi nhọn năm 2026–2027.

---

## 1. Ma trận Chấm điểm Tổng hợp Toàn bộ 16 Gaps

**Thang điểm (1–5):**
- **Impact (Giá trị lâm sàng):** 5 = ảnh hưởng trực tiếp biến chứng/an toàn/ROI bệnh viện; 3 = cải thiện trung gian.
- **Era Fit (Hợp thời 2026+):** 5 = tận dụng đúng làn sóng Video-LLM/GRPO/World Model/Conformal/EU AI Act-FDA PCCP.
- **Openness (Độ mở cạnh tranh):** 5 = vùng trắng chưa ai đụng (Loại A); 2–4 = đã có đối thủ nhưng còn kẹt trần lớn (Loại B).
- **Lab Feasibility (Khả thi ở quy mô Lab):** 5 = làm được ngay với dataset Public/đăng ký nhanh + GPU Lab (2–8× A100/4090); 1–2 = đòi hỏi dữ liệu bệnh viện đa tầng chưa công khai.

| Gap | Loại | Impact | Era Fit | Openness | Lab Feas. | Tổng / 20 | Track Khuyến nghị |
|---|---|---:|---:|---:|---:|---:|---|
| **A3** — Verifiable Evidence-Linked Op-Notes, CPT & Checklist Audit | A | 5 | 5 | 5 | 4 | **19** | **Academic Lab + Product** *(Điểm ngọt nhất Loại A)* |
| **A4** — Open Multi-Procedure Pre-Injury / 3–10s "Near-Miss" Benchmark | A | 5 | 4 | 5 | 4 | **18** | **Academic Lab** |
| **A6** — Closed-Loop HAT & Cognitive-Load-Aware Alert Suppression | A | 4 | 5 | 5 | 4 | **18** | **Academic Lab + HMI** |
| **B7** — Reliable Agentic Tool-Use, Evidence Grounding & Low-Latency CoT | B | 5 | 5 | 3 | 5 | **18** | **Academic Lab** *(Dữ liệu mở dồi dào)* |
| **B9** — Inter-Rater Ambiguity & Non-Exchangeable Conformal Risk Control | B | 5 | 5 | 3 | 5 | **18** | **Academic Lab** *(Toán–Lâm sàng rất sắc)* |
| **B1** — True Causal Multi-Hour Streaming trên Edge Compute | B | 5 | 5 | 3 | 4 | **17** | **Academic + Edge Product** |
| **B5** — Cross-Hospital & Longitudinal Surgeon/Scope TTA (PCCP-ready) | B | 5 | 5 | 3 | 4 | **17** | **Academic + Product** |
| **A5** — Continuous Post-Deployment Drift & Safety Auditing (IDEAL 3+) | A | 5 | 5 | 5 | 3 | **18** | **Hospital / Regulator / Lab** |
| **B2** — Long-Tail Triplets & 3D/4D Physical Contact Scene Graphs | B | 4 | 4 | 3 | 5 | **16** | **Academic Lab** |
| **B4** — Task-Driven Optical Degradation Robustness (Smoke/Blood/Dark) | B | 5 | 4 | 3 | 5 | **17** | **Academic Lab** |
| **B6** — Action-Faithful Counterfactual Surgical World Models | B | 4 | 5 | 3 | 4 | **16** | **Academic Lab** |
| **B3** — Occluded 6DoF Pose & Topology-Aware 4D Tissue Tracking | B | 5 | 4 | 3 | 4 | **16** | **Academic Lab** |
| **B8** — Actionable Corrective Skill Coaching & Oncological Quality | B | 4 | 4 | 3 | 4 | **15** | **Academic + Training** |
| **B10** — Acute Trauma/LMIC Open Surgery & Role-Adaptive OR HMI | B | 4 | 4 | 3 | 3 | **14** | **Academic + Global Health** |
| **A1** — Full-Length Video → 30-Day Outcomes & Causal Credit Assignment | A | 5 | 5 | 5 | 2 | **17** | **Multi-Center Hospital Collaboration** |
| **A2** — Full 5-Layer Holistic Sociotechnical & Physiological OR Fusion | A | 5 | 5 | 5 | 1 | **16** | **Hospital Consortium / Industry** |

---

## 2. 8 Đề xuất Hướng Đề tài Cụ thể Sẵn sàng Triển khai (2026 – 2027)

*Mọi đề tài dưới đây đều gắn trực tiếp với các dataset thực tế từ [datasets_overview/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md), sử dụng giao thức đánh giá chuẩn chống rò rỉ dữ liệu theo khuyến cáo `arXiv:2511.03769` và `npj Digital Medicine` (2025/2026).*

---

### Đề tài 1 (Target: **Gap A3** — *Điểm ngọt cao nhất*)
**Verifiable Claim-Anchored Surgical Operative Note, Safety Checklist & CPT Auditing**
- **Bài toán & Novelty:** Định nghĩa benchmark & kiến trúc đầu tiên sinh **tường trình phẫu thuật có cấu trúc + kiểm tra bảng kiểm an toàn (CVS / WHO) + mã hóa CPT** sao cho *mọi mệnh đề* đều bắt buộc neo chặt vào `[t_start, t_end, keyframe, bbox/mask]` trong **Surgical Evidence Ledger** và biết tự từ chối nếu bằng chứng video không đủ. Đề xuất bộ metric *Claim Attribution F1*, *Unsupported Hallucination Rate*, và *Clinical Omission Rate*.
- **Dataset tận dụng ngay:** `Endoscapes2023` (Public), `SAGES CVS Challenge 2024` (Public trên HuggingFace), `MultiBypass140` (Public, có 12 pha + 46 bước + 797 IAE) và `Cholec80`/`CholecT50` (Request). Chỉ cần bổ sung schema tường trình chuẩn SAGES/EHR + ánh xạ CPT cho ~100–200 video kiểm định.
- **Công thức kỹ thuật 2026:** Two-stage *Evidence-Bottleneck Ledger Extractor* (nối dài ý tưởng `SEAL` từ VQA sang Structured Clinical Reports) + *Constrained Schema Decoding* dùng GRPO thưởng theo độ khớp bằng chứng ngược (*backward video grounding verification*).
- **Đánh giá chuẩn:** Chia tập tuyệt đối theo *video/center*, hierarchical bootstrap CI, kiểm định bởi 2–3 bác sĩ trên tiêu chí sai sót có ý nghĩa lâm sàng (đối chiếu với baseline **53.2% discrepancy** của bác sĩ trong *JACS* 2025).
- **Target Venues:** MICCAI 2027 / *Medical Image Analysis* / *npj Digital Medicine*.
- **Rủi ro & Giảm thiểu:** Quy định CPT phụ thuộc quốc gia → tách phần *Clinical Fact Ledger* (phổ quát toàn cầu) khỏi lớp ánh xạ CPT (có thể cấu hình theo từng hệ thống).

---

### Đề tài 2 (Target: **Gap B7 + A3**)
**Execution-Verified Tool-Using RL Agents without Evidence Fabrication (`Anti-Hallucination SURGENT`)**
- **Bài toán & Novelty:** `SURGENT` (12/2026) chứng minh **72.4%** ca sai của agent mở là do **tự bịa kết quả công cụ** trước khi tìm bằng chứng (pooled grounding chỉ 25%, E2E 46% vs oracle +48 điểm), còn `SurgCoT` (CVPR'26) phơi bày CoT giả tạo (`Q3 = 47.6%`). Đề tài này huấn luyện tác tử gọi công cụ bằng **Execution-Verified Multi-Turn GRPO**: phần thưởng chỉ được cộng khi chuỗi suy luận thực sự gọi tool trả về *frame/bbox/mask* hợp lệ làm thay đổi phân phối đáp án (counterfactual cue verification), xử phạt triệt để hành vi đoán mò/bịa output.
- **Dataset tận dụng ngay:** `SURGENT` ([GitHub](https://github.com/Tajamul21/SURGENT)), `SurgCoT` (2,841 videos, 78k QA), `SSG-VQA` (Public annotations + CholecT45), `Kvasir-VQA-x1` (Public).
- **Công thức kỹ thuật 2026:** Backbone 3B–7B nhẹ (`Qwen2.5/3-VL` hoặc `SurgJev` intermediate-head routing) + Verifiable Tool-Execution Sandbox + Dual-mode adaptive thinking (`no-think` mặc định <90ms, chỉ bật `think` + tool loop khi bất định cao).
- **Đánh giá chuẩn:** Báo cáo tách biệt *End-to-End Accuracy*, *Tool Grounding IoU/Recall*, *Fabrication Rate*, *Sub-question Step Consistency (Q1→Q3)* và *VRAM/Latency*.
- **Target Venues:** CVPR 2027 / NeurIPS 2026–2027 / MICCAI 2027.

---

### Đề tài 3 (Target: **Gap A4**)
**Pre-Injury & Near-Miss Anticipation (3–10s Lead-Time) via Geometric No-Go Trajectory Forecasting**
- **Bài toán & Novelty:** Chấm dứt phụ thuộc vào *workflow priors* (`STABench`) để chuyển từ phát hiện chảy máu *sau khi đã xảy ra* sang dự báo **vi phạm vùng cấm giải phẫu & cận biến cố (near-miss) trước 3–10 giây**. Xây dựng **Open Multi-Procedure Near-Miss Benchmark** đầu tiên bằng tái chú giải các phân đoạn cận biến cố & IAE.
- **Dataset tận dụng ngay:** `MultiBypass140` (Public — **797 IAE** với SEVERE score), `Endoscapes2023` (Public — phân đoạn cấu trúc ống mật/động mạch/túi mật), `CholecTrack20` (Request — quỹ đạo đầu dụng cụ), và `CoPESD` (ESD).
- **Công thức kỹ thuật 2026:** Biểu diễn đồng thời *Tool Tip Velocity Vector* + *Semantic Go/No-Go Hazard Field* (từ SegFormer/SAM3 + depth ước lượng) → *Distributional Time-to-Hazard / Risk-Calibrated Trajectory Head* tối ưu hàm thưởng *Lead-Time Utility @ Fixed False-Alarm Budget (≤ 2 FA/hour)*.
- **Đánh giá chuẩn:** Đánh giá theo *Event-Level Precision-Recall @ Lead-Time ≥ 3s/5s*, *False Alarms per Hour (FA/h)* và chứng minh vượt trội rõ rệt so với baseline *workflow-prior-only* (kiểu `STABench`).
- **Target Venues:** MICCAI 2027 / *Annals of Surgery* / IEEE TMI.

---

### Đề tài 4 (Target: **Gap B9**)
**Non-Exchangeable Conformal Risk Control & Multi-Rater Ambiguity Calibration for Safe Surgical Abstention**
- **Bài toán & Novelty:** Giải bài toán đánh đổi tàn khốc trong `arXiv:2611.23781` (conformal cứu lỗi tranh cãi nhưng kéo sensitivity CVS từ **35% xuống 10%**) và `TCSR-Monitor` (**40% báo động giả** khi domain shift). Đề xuất **Ambiguity-Aware Adaptive Conformal Risk Control (A²-CRC)**: tách biệt *aleatoric multi-rater disagreement* (học phân bố mềm từ votes chuyên gia kiểu Beta-Binomial) khỏi *epistemic domain shift* (khói/máu/viện mới) và trả về **kết quả phân cấp (*graded semantic abstention*)** thay vì nhị phân thô bạo.
- **Dataset tận dụng ngay:** `SAGES CVS Challenge 2024` (Public — có nhãn 3 raters/video!), `Endoscapes2023` (Public — 3 blinded raters), `SegSTRONG-C` (Public — smoke/bleeding/dark shifts), `MultiBypass140` (Public — IAE severity + 2 centers).
- **Công thức kỹ thuật 2026:** *Weighted Non-Exchangeable Conformal Prediction* (gán trọng số trượt theo độ dịch chuyển thời gian và chỉ số suy giảm quang học) + *Evidential/Beta-Binomial Head* + *Hierarchical Triplet/CVS Deferral* (ví dụ lùi từ `<Grasper, Grasp, Cystic-artery>` sang `<Grasper, Grasp, Vessel>` hoặc `"Abstain: Smoke"`).
- **Đánh giá chuẩn:** *Empirical Risk Coverage*, *Timely Sensitivity @ Disputed-False-Confirmation ≤ 5%*, *False Alarm Rate under Corruptions*, và *ECE*.
- **Target Venues:** MICCAI 2027 / NeurIPS / ICLR / *Medical Image Analysis*.

---

### Đề tài 5 (Target: **Gap B1 + B5**)
**Ultra-Fast Causal Multi-Hour Streaming + On-Site Surgeon/Hospital Test-Time Adaptation (PCCP-Ready)**
- **Bài toán & Novelty:** Phá vỡ giới hạn clip 30 giây (`SurgLQA`, `EndoMamba`) và sụp đổ đa viện (**-46.8 F1** trên `MultiBypass140`). Thiết kế kiến trúc **Dual-Memory Causal Streaming SSM + Unsupervised Protocol TTA** chạy thực tế trên 1080p ở ≥30 FPS xuyên suốt ca mổ 1–6 giờ, đồng thời tự hiệu chỉnh ranh giới pha/bước theo thói quen riêng của từng bệnh viện/phẫu thuật viên trong **5–10 phút đầu ca mổ** mà không chạm dữ liệu bệnh nhân khác.
- **Dataset tận dụng ngay:** `MultiBypass140` (Public — Strasbourg vs Bern workflow variance), `AutoLaparo` (Request — 7 phases + motion), `Cholec80` (Request), `MultiBypass-4C-T40` (4 centers).
- **Công thức kỹ thuật 2026:** Backbone *Causal Mamba/SSM* (`EndoMamba`/`SurgicalMamba`) + *Evidence-Gated Transition Prior* (`StableSPR`) + *Episodic Keyframe Graph Bank* (đọc/ghi nén theo sự kiện) + *Entropy/Consistency-Guided Low-Rank LoRA TTA* cho tầng thời gian.
- **Đánh giá chuẩn:** Chấm nghiêm ngặt *Leave-One-Center-Out* (`Bern ↔ Stras`, `Center 1–3 → Center 4`), báo cáo đồng thời *Strict Acc/F1*, *Temporal Fragmentation Index (TFI)*, *Peak VRAM over 3-hour stream*, và *FPS trên Jetson/IGX Orin hoặc RTX 4090*.
- **Target Venues:** MICCAI 2027 / IEEE TMI / *IEEE JBHI*.

---

### Đề tài 6 (Target: **Gap B2 + B3**)
**From 2D Mask Proxies to 3D/4D Physical Contact & Occlusion-Resilient Scene Graphs**
- **Bài toán & Novelty:** Sửa căn bệnh cốt lõi của `CAT-SG` (92.6% quan hệ chỉ là 2D `"Close to"` và `Pushing = 0.00`) và thất bại nặng của 6DoF Pose khi che khuất (`FoundationPose = 6.02%`). Đề xuất **4D Physical Surgical Scene Graph (4D-PSG)**: ước lượng độ sâu tương đối + quỹ đạo dụng cụ khớp nối bền che khuất → gán nhãn quan hệ vật lý thực (*Grasping-with-Tension, Pushing, Dissecting, Retracting*) và dự báo cấu trúc đuôi dài trên `CholecT50`/`MultiBypass-4C-T40`.
- **Dataset tận dụng ngay:** `SAR-RARP50` (Public — stereo + 10-class seg + 8 gestures), `SCARED` / `StereoMIS` (Public/Request trong `datasets_depth_3D_SLAM.md`), `SurgPose` (Public trên Zenodo), `CAT-SG` (Public annotations), `MultiBypass-4C-T40`.
- **Công thức kỹ thuật 2026:** *Temporal Stereo/Monocular Depth Refiner* (`TETHER`-style) + *Kinematic-Prior 6DoF Tracker* + *3D Distance/Velocity-Conditioned Relational Graph Transformer* kết hợp tái cân bằng đuôi dài (*Compositional Verb–Target Factorization*).
- **Đánh giá chuẩn:** Tách bạch *Head vs Rare (<200 samples) Macro-F1 / AP_IVT*, *Occluded ADD@5mm*, *Cross-Center Hidden Test*, tránh để chỉ số micro-average che lấp lớp hiếm.
- **Target Venues:** CVPR 2027 / ICCV 2027 / MICCAI 2027.

---

### Đề tài 7 (Target: **Gap B4 + B6**)
**Task-Driven Adverse-Condition World & Perception Modeling (Smoke/Bleeding-Resilient 4D Prediction)**
- **Bài toán & Novelty:** `SegSTRONG-C` cho thấy SAM-2 sụp về `0.4373 DSC` khi tối/khói, `SurgClean` cho thấy ảnh sạch hơn chưa chắc giúp ích lâm sàng, còn `SAFE/SurgVerse` cho thấy World Model hay phớt lờ 50–98% lệnh `STOP`. Đề tài này kết hợp **Causal Action-Faithful World Model** làm *mô hình dự báo sinh lý–hình học ngắn hạn (1–3s)* để **tái tạo vùng giải phẫu bị khói/máu che tạm thời dựa trên lịch sử sạch gần nhất và quỹ đạo dụng cụ hiện tại**, phục vụ trực tiếp cho downstream segmentation & safety tracking.
- **Dataset tận dụng ngay:** `SegSTRONG-C` (Public trên HuggingFace — có cặp sạch/nhiễu khói/máu/tối sáng!), `SurgPose` (Public), `EndoVis18` (Registration), `CholecSeg8k` (Public).
- **Công thức kỹ thuật 2026:** *Action-Conditioned Latent Dynamics* (kiểm soát hành động chặt chống motion shortcut kiểu `SurgVerse`) + *End-to-End Downstream Perception Loss* (huấn luyện chung với `SurgSAM2`/detector thay vì chỉ tối ưu PSNR/FVD).
- **Đánh giá chuẩn:** Đo trực tiếp **Downstream DSC/NSD/Tracking Gain dưới khói, máu, thiếu sáng** trên `SegSTRONG-C` + *Counterfactual Command Faithfulness* (kiểm thử lệnh `STOP`/đổi hướng).
- **Target Venues:** CVPR 2027 / MICCAI 2027.

---

### Đề tài 8 (Target: **Gap A5 + A6**)
**Site-Independent Shadow-Auditor & Role-Adaptive Minimalist HMI for Live Surgical AI**
- **Bài toán & Novelty:** Giải quyết trực tiếp nguyên nhân khiến hệ thống thực tế bị rút khỏi bệnh viện (*OR Black Box* `PMC12805492`, *Structural Validation Gap* `PMC13457602`, và phản hồi của 17 bác sĩ trong `CVS Copilot`). Xây dựng bộ đôi: (i) **Label-Free Hospital Shadow-Auditor** phát hiện drift theo hãng camera/khói/mô xơ và tự chọn 5% mẫu bất định gửi hội đồng M&M chấm mỗi tuần theo chuẩn *DECIDE-AI/PCCP*, và (ii) **Role-Adaptive Alert Gating** (tắt overlay liên tục cho bác sĩ chính theo `CVS Copilot`, chỉ bật cảnh báo tối giản khi tải nhận thức cho phép vs chế độ đào tạo cho nội trú).
- **Dataset tận dụng ngay:** Kết hợp luồng đa trung tâm `MultiBypass140` (Stras vs Bern), `SAGES CVS` (54 trung tâm), `SegSTRONG-C` (mô phỏng nhiễu thiết bị/môi trường theo thời gian) + mô phỏng vòng lặp phản hồi bác sĩ dựa trên *synthetic/real-user override traces*.
- **Công thức kỹ thuật 2026:** *Unsupervised Covariate & Temporal Consistency Shift Detector* + *Conformal Selective Sampling* + *Contextual Bandit Alert Policy* tối ưu hóa hàm thưởng `Safety Gain − λ·Distraction Cost`.
- **Đánh giá chuẩn:** Kiểm thử qua chuỗi giả lập trôi phân phối đa trung tâm (đo *Time-to-Detect Drift* và *Label Budget Saved*), kèm nghiên cứu người dùng chuẩn *NASA-TLX + Override Rate* với bác sĩ nội trú và bác sĩ chính.
- **Target Venues:** *npj Digital Medicine* / *Nature Biomedical Engineering* / CHI / MICCAI 2027.

---

## 3. Lộ trình Thực thi Gợi ý (Theo Năng lực Nguồn lực)

- **Nếu ưu tiên Xuất bản Nhanh & Độ Mở Cao (Lab 2–4 GPU, không cần IRB bệnh viện ngay):** Chọn **Đề tài 2** (Agentic Tool-Use GRPO trên `SURGENT` + `SurgCoT`), **Đề tài 4** (Conformal Ambiguity trên `SAGES CVS` + `Endoscapes` + `SegSTRONG-C`), hoặc **Đề tài 1** (Verifiable Op-Note & Checklist Ledger trên `MultiBypass140` + `Endoscapes`).
- **Nếu có Đối tác Bệnh viện / Dữ liệu Nội bộ (Tạo đột phá *Nature Medicine* / *Annals of Surgery*):** Nhắm thẳng **Gap A1** (Video toàn ca → Biến chứng 30 ngày có khử nhiễu nhân quả) hoặc **Gap A5** (Shadow-Auditor giám sát drift sau triển khai IDEAL Stage 3+).
- **Lưu ý Đánh giá Bắt buộc cho Mọi Đề tài (Theo `arXiv:2511.03769`):**
  1. Tuyệt đối **chia tập ở cấp độ bệnh nhân/bệnh viện** (tuyệt đối cấm frame-level split).
  2. Luôn báo cáo **Hierarchical Bootstrap Confidence Intervals** (cấp video) thay vì chỉ điểm trung bình.
  3. Tách riêng kết quả trên **khung hình nhiễu/hiếm** (*stratified evaluation* cho khói, máu, che khuất, lớp đuôi dài) và **kiểm thử ngoại viện** tối thiểu trên 1 trung tâm chưa thấy khi train.
