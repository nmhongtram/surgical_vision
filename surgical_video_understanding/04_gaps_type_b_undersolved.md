# Gap Loại B: "Cái chưa ai làm đến nơi đến chốn" (10 Under-Solved Bottlenecks trong SVU)

Khác với Loại A, **10 khoảng trống dưới đây** đều đã có từ vài bài đến hàng chục bài báo (bao gồm 5 hướng được chuyển từ danh sách ứng viên Loại A sang sau kiểm định ngược giai đoạn 2025–2026). Tuy nhiên, tất cả đều đang **kẹt trần nghiêm trọng** khi đối chiếu với yêu cầu lâm sàng, độ trễ phòng mổ, hoặc khả năng tổng quát hóa đa trung tâm.

---

## Gap B1: True Causal Long-Horizon Streaming trên Edge Compute (Ca mổ 1–6 giờ)

1. **Đã làm được (`browser-verified`):**
   - `EndoMamba` (MICCAI'25, [arXiv:2502.19090](https://arxiv.org/abs/2502.19090)): Giữ tốc độ phẳng **46.6–47.1 FPS** trên clip 32–128 frames nhờ SSM `O(Pm²)`.
   - `StableSPR` (MICCAI'26, [arXiv:2605.16387](https://arxiv.org/abs/2605.16387)): Triệt nhiễu nhấp nháy pha online (`TFI` giảm 10× từ 6.42/18.80 xuống 0.26–1.16) mà không nhìn trước tương lai.
   - `SurgOnAir` (MICCAI'26, [arXiv:2605.21132](https://arxiv.org/abs/2605.21132)) & `SurgLQA` (MICCAI'26, [arXiv:2605.17915](https://arxiv.org/abs/2605.17915)): Thử nghiệm streaming VLM và Long-Horizon VQA.
   - Hạ tầng biên `NVIDIA Holoscan` ([arXiv:2610.13809](https://arxiv.org/abs/2610.13809)): Giảm jitter photon-to-display `4.83 ms → 0.66 ms` ở 1080p60.
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Ảo giác "Long-Horizon":** Tập `Colon-LQA` trong `SurgLQA` thực chất chỉ nối các clip trung bình **`~34 giây`**, và BLEU-4 sụp đổ từ **74.37 xuống 38.01** khi gặp câu hỏi ngoài mẫu (*out-of-template*). `EndoMamba` đo tốc độ trên `NVIDIA A800` trung tâm dữ liệu ở độ phân giải `224×224` với clip 32 frames (~32s), chưa phải luồng 1080p60 suốt 1–6 giờ.
   - **Đánh đổi Suy luận vs Độ trễ:** `SurgMind-R1` (EMNLP'26, [ACL Anthology](https://aclanthology.org/2026.emnlp-main.739/)) mất **166.03 ms** (~6 FPS) ở chế độ `think`, ngay cả chế độ `no-think` (88.53 ms, ~11.3 FPS) vẫn chỉ đạt **30.12% strict triplet** và **70.88% phase**.
   - **Trục trặc phòng mổ thật:** Pilot `IGX Orin + Holoscan` trên người thật (*Pituitary* 10/2026, [PMC13634013](https://pmc.ncbi.nlm.nih.gov/articles/PMC13634013/)) thất bại **2/8 ca (25%)** do lỗi cấu hình boot trước mổ; thiết lập thiết bị mất 10–35 phút ([PMC13851224](https://pmc.ncbi.nlm.nih.gov/articles/PMC13851224/)).
3. **Tại sao cấp bách 2026+:** Video-LLMs 7B hiện không thể vừa giữ bộ nhớ 6 giờ không trôi/không tràn VRAM, vừa suy luận nhân quả <50 ms ở 1080p60 trên phần cứng biên IGX.
4. **Nút thắt cần phá vỡ:** Kiến trúc bộ nhớ phân cấp hai tốc độ (*Fast Causal Frame Token Stream* ở >30 FPS + *Slow Episodic Graph Memory* cập nhật theo sự kiện chuyển pha) được đo benchmark chuẩn trên video toàn ca 1–6 giờ thay vì clip 30 giây.
5. **Liên kết workspace:** Xem chi tiết 20 công trình memory/streaming tại [03_recent_2025_2026_memory_reasoning_and_vla.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/03_recent_2025_2026_memory_reasoning_and_vla.md).

---

## Gap B2: Long-Tail Action Triplets & 3D/4D Physical Scene Graphs

1. **Đã làm được (`browser-verified`):**
   - Triplet `<I, V, T>`: `CholecT50` ([arXiv:2204.04746](https://arxiv.org/abs/2204.04746)), `MEJO` ([arXiv:2509.12893](https://arxiv.org/abs/2509.12893)), `MoeCo` ([arXiv:2608.22972](https://arxiv.org/abs/2608.22972)), `MultiBypass-4C-T40 / SPIRIT` ([arXiv:2608.02188](https://arxiv.org/abs/2608.02188)).
   - Scene Graphs: `SSG-QA` ([arXiv:2312.10251](https://arxiv.org/abs/2312.10251)), `CAT-SG` (MICCAI'25, [arXiv:2506.21813](https://arxiv.org/abs/2506.21813)), `SSG-Com` ([arXiv:2507.15541](https://arxiv.org/abs/2507.15541)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Thảm họa Đuôi dài (`CholecT50`):** Tỷ lệ lớp lệch **3 head (>10k mẫu) : 13 medium : 84 tail (<1k mẫu)**. SOTA 2026 `MoeCo-B` mới đạt trần **40.5% `AP_IVT`**, với các đích giải phẫu quan trọng gần như mù (`Omentum 0.9%`, `Gut 7.7%`, `Blood-vessel 11.4%`, `Cystic-artery 19.4%`). Trên `MultiBypass-4C-T40`, các lớp hiếm (<200 mẫu) rớt **-24.1 điểm** so với lớp phổ biến (`SPIRIT-TS 58.6 vs 34.5`), và rớt còn **36.4%** trên bệnh viện Center 4.
   - **Đồ thị cảnh 2D giả tạo (`CAT-SG`):** **92.6% (1,677,724 / 1,811,252)** quan hệ trong `CAT-SG` thực chất chỉ là proxy *"hai mask 2D chạm nhau (`Close to`)"* không có chiều sâu Z hay lực tiếp xúc. Khi chuyển sang động từ vật lý thực, `CatSGG+` rớt xuống **43.11 Macro-F1** (`Retracting 22.55`, `Holding 8.60`, `Pushing 0.00`).
3. **Tại sao cấp bách 2026+:** Trong *MedIA* 2026 ([PMID 42066424](https://pubmed.ncbi.nlm.nih.gov/42066424/)), scene graph là xương sống của *OR Digital Twin* và *Agent Memory* (`MemSurg`, `OR³`); nếu cạnh đồ thị sai vật lý 3D, toàn bộ tầng suy luận phía trên đều sai.
4. **Nút thắt cần phá vỡ:** Nâng cấp Scene Graph từ 2D mask-overlap lên **3D/4D Contact & Strain Graph** (kết hợp stereo depth + tool 6DoF + biến dạng mô) và dùng phân rã cấu trúc/few-shot cho lớp hiếm thay vì lặp lại Cross-Entropy trên CholecT50.
5. **Liên kết workspace:** `CholecT50`, `MultiBypassT40`, `CAT-SG` trong [datasets_overview.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md).

---

## Gap B3: Occluded 6DoF Tool Pose, Re-Entry Tracking & Non-Rigid 4D Tissue Reconstruction

1. **Đã làm được (`browser-verified`):**
   - Tracking dụng cụ: `CholecTrack20` (CVPR'25, [arXiv:2312.07352](https://arxiv.org/abs/2312.07352)), `SurgiTrack` (*MedIA*'25, [arXiv:2405.20333](https://arxiv.org/abs/2405.20333)).
   - 6DoF Pose: `SurgRIPE` (*MedIA*'25, [arXiv:2501.02990](https://arxiv.org/abs/2501.02990)), `SurgPose` (ICRA'25, [arXiv:2505.11439](https://arxiv.org/abs/2505.11439)).
   - 4DGS & Tissue Tracking: `EndoGaussian` ([arXiv:2401.12561](https://arxiv.org/abs/2401.12561)), `FE-4DGS` ([arXiv:2503.06161](https://arxiv.org/abs/2503.06161)), `STIRC2025` ([arXiv:2607.12939](https://arxiv.org/abs/2607.12939)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Mất ID khi dụng cụ ra/vào FOV (`CholecTrack20`):** `Bot-SORT` đạt 69.6 MOTA nhưng Intraoperative IDF1 sụp còn **10.2** (**3,907 ID switches**); ngay cả SOTA `SurgiTrack` vẫn gặp **1,891 IDSW** ở 15.3 FPS.
   - **Sụp đổ 6DoF khi bị che khuất:** Dưới che khuất mô/máu, `FoundationPose` trên `SurgPose` rơi từ **48.29% xuống 6.02% ADD@5mm** (`sai số trung bình 84.90 mm`), `Enhanced SAM-6D` mới đạt **49.06%**, và `SurgRIPE` tăng gấp đôi sai số lên **5.40 mm / 10.71°** — vượt xa ngưỡng an toàn vi phẫu (<1–2 mm).
   - **4DGS gãy khi mô thay đổi cấu trúc:** `STIRC2025` tracking mô 3D ở ngưỡng 2 mm mới đạt **33.04%**; hầu hết mô hình 4DGS tối ưu overfitting theo từng đoạn ngắn và **phá sản giả định canonical space** ngay khi bác sĩ cắt rời, đốt cháy hay hút dịch.
3. **Tại sao cấp bách 2026+:** Phẫu thuật robot tự chủ (VLA như `SRT-H`) và AR đăng ký mạch máu đòi hỏi độ chính xác hình học <2 mm liên tục ngay cả khi mô bị cắt hoặc che khuất.
4. **Nút thắt cần phá vỡ:** Tái dựng 4D *topology-aware* (cho phép sinh/hủy nút Gaussian khi cắt/đốt) + kết hợp ràng buộc động học robot/mỏ kẹp khớp nối (*articulated kinematic priors*) để giữ 6DoF pose qua che khuất.
5. **Liên kết workspace:** Xem 20 bộ dữ liệu tại [datasets_depth_3D_SLAM.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_depth_3D_SLAM.md).

---

## Gap B4: Severe Optical Degradation & Adverse-Condition Robustness

1. **Đã làm được (`browser-verified`):**
   - Benchmarks suy giảm: `SegSTRONG-C` ([arXiv:2407.11906](https://arxiv.org/abs/2407.11906)), `ROBUST-MIS` GLMM Audit ([PMID 36965252](https://pubmed.ncbi.nlm.nih.gov/36965252/)), `SurgClean` (CVPR'26, [CVF Open Access](https://openaccess.thecvf.com/content/CVPR2026/html/Pei_Benchmarking_Endoscopic_Surgical_Image_Restoration_and_Beyond_CVPR_2026_paper.html)).
   - Tác tử phục hồi: `SurgVisAgent` ([arXiv:2507.02252](https://arxiv.org/abs/2507.02252)), `SegMatch` ([EuropePMC 40269041](https://europepmc.org/article/MED/40269041#free-full-text)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Sụp đổ đúng lúc nguy hiểm nhất:** Trên `SegSTRONG-C` ([arXiv:2408.04098](https://arxiv.org/abs/2408.04098)), `UNet` rớt **-36.2 điểm DSC** khi thiếu sáng (`0.9372 → 0.5750`), `SETR_Naive` về gần số 0 (`0.0275 DSC`), và thậm chí **zero-shot `SAM-2` tụt từ `0.9096` xuống `0.4373 DSC` (`0.2882 NSD`)**.
   - **Phục hồi ảnh đẹp chưa giúp ích cho tác vụ lâm sàng:** `SurgVisAgent` nâng PSNR lên 31.95 dB nhưng phân loại mức độ khói chỉ đạt **52%** và **chưa kiểm chứng xem phục hồi ảnh có thực sự cứu được segmentation/triplet phía sau hay không**. `SurgClean` (3,113 ảnh thật, 22 mô hình) kết luận cả 22 phương pháp đều **còn khoảng cách lớn so với chuẩn lâm sàng** (chất lượng ảnh mổ thật khác xa ảnh tự nhiên).
3. **Tại sao cấp bách 2026+:** Trong *npj Digital Medicine* 2026 ([PMC13086884](https://pmc.ncbi.nlm.nih.gov/articles/PMC13086884/)), **53.4% nghiên cứu** lọc bỏ khung hình xấu trước khi test! Ngoài đời, bác sĩ **chỉ cần AI hỗ trợ đúng lúc khói đốt điện mù mịt hoặc máu phun che tầm nhìn**.
4. **Nút thắt cần phá vỡ:** Huấn luyện *Task-Driven Joint Restoration + Perception* (đo bằng *Downstream Triplet/Anatomy Recovery Gain* chứ không chỉ PSNR/SSIM) kết hợp bộ nhớ hình học trước khi khói/máu che phủ.
5. **Liên kết workspace:** `SegSTRONG-C`, `EAD2019/2020`, `ROBUST-MIS` trong [datasets_overview.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md).

---

## Gap B5: Cross-Hospital, Cross-Device & Longitudinal Surgeon/Protocol Adaptation

*(Gồm phần chuyển từ ứng viên A6 sau kiểm định ngược: Federated, Continual, Local VLM & TTA.)*

1. **Đã làm được (`browser-verified`):**
   - Multi-center benchmarks: `MultiBypass140` ([arXiv:2312.11250](https://arxiv.org/abs/2312.11250)), `PolypGen` ([arXiv:2612.08902](https://arxiv.org/abs/2612.08902)), `SurgPub-Video` (AAAI'26, [arXiv:2508.10054](https://arxiv.org/abs/2508.10054)).
   - Adaptation & Privacy-preserving: `Hi-FL` (MICCAI'26 [Paper4826](https://papers.miccai.org/miccai-2026/0467-Paper4826.html)), `GEN-Guard` (IJCARS'26 [PMID 42289602](https://pubmed.ncbi.nlm.nih.gov/42289602/)), `LMT++` (IEEE TMI'25 [PMID 40540372](https://pubmed.ncbi.nlm.nih.gov/40540372/)), `SPA` (MICCAI'25 [arXiv:2506.20254](https://arxiv.org/abs/2506.20254)), `LapaFM` ([arXiv:2610.32263](https://arxiv.org/abs/2610.32263)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Thất bại Đa trung tâm & OOD:** `MultiBypass140` chứng minh khác biệt quy trình (ví dụ chia mạc nối 94% vs 36%) khiến `MTMS-TCN` rớt **79.87% → 33.10% Phase F1 (`-46.8 pts`)** và **23.2–23.8% Step F1**. Trên `PolypGen`, polyp `<2%` bị bỏ sót **15.9%** (`59.1 Dice`). `SurgPub-Video` cho thấy zero-shot `GPT-4o` chỉ đạt **9.07% CVS bAcc** và **2.60 triplet mAP**; `SurgMind-R1` OOD tụt còn **24.99% (`AutoLaparo`)** và **20.31% (`JIGSAWS`)**. `TIGER-SQ-AI2026` tăng vọt từ **0.3733 → 0.7372** w=3 Dice chỉ nhờ có dữ liệu đa trung tâm.
   - **Thiếu Thích nghi Dọc theo Thời gian (Longitudinal Drift):** Các bài Federated/Continual/TTA hiện chỉ kiểm thử trên vài lượt chia dataset tĩnh (*Cholec80/MultiBypass*), chưa có benchmark hay cơ chế thích nghi **liên tục theo từng phẫu thuật viên và nâng cấp thế hệ camera/dụng cụ qua nhiều tháng tại một bệnh viện** mà không rò rỉ dữ liệu bệnh nhân và không trôi nhãn.
3. **Tại sao cấp bách 2026+:** Đây là nguyên nhân trực tiếp khiến bệnh viện gỡ bỏ `OR Black Box` (*JAMA Surg* 2026) vì mô hình cần *site-specific retraining* ngoài dự kiến.
4. **Nút thắt cần phá vỡ:** Test-Time Adaptation (TTA) & LoRA cá nhân hóa theo *Surgeon Style + Hospital Protocol* chạy cục bộ chỉ từ vài ca demo không nhãn hoặc phản hồi thưa của bác sĩ, gắn chặt với chuẩn cập nhật PCCP của FDA.
5. **Liên kết workspace:** `MultiBypass140`, `MultiBypass-4C-T40`, `PolypGen`, `SurgCoT` (35 procedures).

---

## Gap B6: Physics- & Action-Faithful Counterfactual Surgical World Models (Beyond Visual Mimicry)

*(Chuyển từ ứng viên A2 sang Loại B sau khi kiểm định phát hiện 15+ công trình & 5 benchmark mở trong 2025–2026.)*

1. **Đã làm được (`browser-verified`):**
   - `PhysVerse` ([arXiv:2612.04049](https://arxiv.org/abs/2612.04049)) & `EndoGSim` (MICCAI'26 [Paper3071](https://papers.miccai.org/miccai-2026/0347-Paper3071.html)): Kết hợp 4DGS + trường vật liệu MPM (Young's modulus, Poisson's ratio).
   - `SWoMo` (MICCAI'26 [Paper2681](https://papers.miccai.org/miccai-2026/1023-Paper2681.html)), `SAW` (MICCAI'26 [Paper2781](https://papers.miccai.org/miccai-2026/0922-Paper2781.html)), `SurgVista` ([arXiv:2606.19889](https://arxiv.org/abs/2606.19889)), `Cosmos-H-Dreams` ([arXiv:2608.24199](https://arxiv.org/abs/2608.24199)), `SAFE/SurgVerse` ([arXiv:2612.25474](https://arxiv.org/abs/2612.25474)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Ảo giác thị giác (*Visual Mimicry*):** `SurgVeo` ([arXiv:2511.01775](https://arxiv.org/abs/2511.01775)) chứng minh Veo-3 vẽ ảnh đẹp (3.41–3.56/5) nhưng cắt mạch máu không chảy máu và phản hồi môi trường sụp **~46%** (`1.53–1.64/5`), ý định phẫu thuật thần kinh còn **1.13/5**.
   - **Phớt lờ lệnh điều khiển phản thực (`SAFE / SurgVerse`, 12/2026):** Các mô hình thế giới phẫu thuật công khai **vẫn giữ 50–98% chuyển động đã ghi trước dù bị ra lệnh `STOP` tường minh**! Ngay cả `SurgVerse` sau khi tối ưu vẫn **đoán sai 18/24 pha gắp nhanh thất bại** trên SurRoL thành thành công.
   - **Suy giảm tầm nhìn dài:** `SurgVista` sụp từ `Inst AJ 45.76` (ngắn hạn) xuống **27.13** (dài hạn). Và **0 mô hình** được kiểm chứng dự báo chính xác các biến cố bất khả nghịch trên bệnh nhân thật (thủng tạng, vỡ mạch, lan tỏa bỏng nhiệt).
3. **Tại sao cấp bách 2026+:** Muốn dùng World Model làm môi trường RL huấn luyện robot/copilot an toàn (không thể thử-sai trên người thật), mô hình bắt buộc phải tuân thủ hành động counterfactual 100%, không được "bật băng ghi lại video cũ".
4. **Nút thắt cần phá vỡ:** Khử thiên kiến quán tính tự hồi quy (*autoregressive motion shortcut*) bằng ràng buộc động học tường minh + cơ chế sinh biến cố bất khả nghịch (chảy máu/rách mô) có kiểm định *Surgical Plausibility Pyramid*.
5. **Liên kết workspace:** Kết hợp dữ liệu giả lập `LapGym/SurRoL` với video thật trong `datasets_depth_3D_SLAM.md`.

---

## Gap B7: Reliable Agentic Tool-Use, Verifiable Evidence Grounding & Reasoning Latency

*(Tổng hợp giao thoa trực tiếp với kho [surgical_agentic_ai/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/00_overview_and_taxonomy.md).)*

1. **Đã làm được (`browser-verified`):**
   - `SURGENT` ([arXiv:2612.06609](https://arxiv.org/abs/2612.06609)), `SEAL` (AAAI'27, [arXiv:2612.17180](https://arxiv.org/abs/2612.17180)), `SurgCoT` (CVPR'26, [arXiv:2604.20319](https://arxiv.org/abs/2604.20319)), `SurgJev` ([arXiv:2612.23356](https://arxiv.org/abs/2612.23356)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Thất bại Điều phối Công cụ (`SURGENT`):** Tỷ lệ giải quyết đầu-cuối tối đa mới đạt **46.0%** (`GPT-6 Astra`), mô hình mở cao nhất **31.4%** (`Gemma-4-31B`), trung vị **24.0%**. Đáng chú ý: **pooled tool-grounding accuracy chỉ đạt 25.0%** (`GPT-6 Astra` chỉ đạt **1.4%**!), **72.4%** lượt sai của mô hình mở sụp đổ *trước khi* tìm ra bằng chứng (**96–98%** mô hình như `Qwen3.8-27B` / `HealthGPT-Pro-27B` **tự bịa kết quả tool**), và hiệu năng rớt còn **5.9%** với biến cố bất lợi, **3.5%** với ca khó. Cung cấp đúng bằng chứng (*oracle*) lập tức đẩy hiệu năng tăng **+36 đến +48 điểm**!
   - **Suy luận CoT Giả tạo (`SurgCoT` CVPR'26):** `GPT-5` trả lời đúng **76.62%** câu chính `Q`, nhưng rớt xuống **47.60%** ở câu hỏi bước trung gian `Q3` (`Claude-Sonnet-4.5` rớt còn **36.50%**) — tức là đoán trúng đáp án nhờ lối tắt ngôn ngữ nhưng **sai chuỗi lý luận không gian–thời gian**.
   - **Chững lại tại Challenge:** Tại `SurgVU2026` Cat 2 (VideoQA), **không đội nào vượt được đội thắng 2025**. Trên `PSI-AVA`, `SEAL` cũng rớt từ **88.57%** (`CataractVQA`) xuống **50.88% OA / 35.86% OF1**.
3. **Tại sao cấp bách 2026+:** Khi AI trả lời đúng bằng *bịa đặt/đoán mò*, nó cực kỳ nguy hiểm trong y khoa vì tạo ra lời giải thích CoT nghe rất thuyết phục nhưng sai vị trí giải phẫu.
4. **Nút thắt cần phá vỡ:** Chuyển từ *free-form CoT* sang **Execution-Verified Tool-Use RL (GRPO trên quỹ đạo gọi tool thật)** với phần thưởng phạt nặng hành vi tự bịa đầu ra và bắt buộc neo vào *intermediate visual cues* (`SEAL` + `SurgJev` nhẹ hơn 8.6× VRAM).
5. **Liên kết workspace:** Đối chiếu sâu 65 công trình lõi trong [02_recent_2025_2026_video_agents_and_copilots.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/02_recent_2025_2026_video_agents_and_copilots.md).

---

## Gap B8: Actionable Fine-Grained Skill Coaching, Cohort Bias & Clinical Quality Assessment

1. **Đã làm được (`browser-verified`):**
   - Đánh giá kỹ năng: `SAIS + TWIX` (*Nat Biomed Eng* / *npj Digit Med* 2023 [PMID 36997642](https://pubmed.ncbi.nlm.nih.gov/36997642/)), `SurgFusion-Net` ([arXiv:2603.00108](https://arxiv.org/abs/2603.00108)), `GES-Net` (MICCAI'26 [Paper3881](https://papers.miccai.org/miccai-2026/0425-Paper3881.html)), `CoRe-DA` (MICCAI'26 [Paper3901](https://papers.miccai.org/miccai-2026/0206-Paper3901.html)), `R-MSA` (MICCAI'26 [Paper2933](https://papers.miccai.org/miccai-2026/0900-Paper2933.html)).
   - Chất lượng phẫu thuật ung thư: `TIGER-SQ-AI2026` ([GitHub tiger-aims](https://github.com/omariosc/tiger-aims)), `OCHRA` ([PMID 39433583](https://pubmed.ncbi.nlm.nih.gov/39433583/)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Khoảng cách Dry-Lab vs Lâm sàng & Hộp đen Điểm số:** Trên `JIGSAWS`, model RGB đạt `0.83–0.90` Spearman, nhưng trên ca mổ thật (`RAH-skill`, `RARP-skill`), pure RGB rớt xuống **`0.57–0.71` Spearman (`2.02–2.94 MAE`)**; thích nghi miền chéo `CoRe-DA` (MICCAI'26) kẹt ở **0.41 Spearman** lâm sàng. `GES-Net` thừa nhận các model cũ chỉ xuất một *"con số thô không giải thích được"*.
   - **Thiên kiến Thuật toán Nghiêm trọng (`SAIS`):** NPV phân biệt bác sĩ mới vs chuyên gia tụt từ `0.85` (USC) xuống `0.57` (HMH), và lệch theo thể tích tuyến tiền liệt (`0.73 vs 0.88`).
   - **Thử nghiệm Ngẫu nhiên (RCT) Phơi bày Giới hạn Huấn luyện AI Đơn độc:** Cả hai RCT lớn (`VOA` *JAMA Netw Open* 2022 `n=70` [PMID 35191972](https://pubmed.ncbi.nlm.nih.gov/35191972/); `Giglio et al.` *JAMA Surg* 2025 `n=87` [PMID 40768205](https://pubmed.ncbi.nlm.nih.gov/40768205/)) đều chứng minh **gia sư AI tự động đơn độc thua kém nhóm giảng viên con người dùng dữ liệu AI để phản hồi cá nhân hóa** (*p*=0.01–0.02, giảm chảy máu & tổn thương tốt hơn). Chất lượng vét hạch (`TIGER-SQ-AI2026`) mới đạt **0.4995 macro-F1** đa trung tâm.
3. **Tại sao cấp bách 2026+:** Chấm điểm "6/10" không giúp bác sĩ nội trú sửa góc kim hay lực kéo mô; đồng thời chất lượng phẫu thuật ung thư (diện cắt R0, số hạch vét) mới là thước đo sống còn với bệnh nhân.
4. **Nút thắt cần phá vỡ:** Chuyển từ *scalar OSATS regression* sang **Corrective Action Coaching** (chỉ rõ *cần chỉnh góc cổ tay/lực kéo/vị trí kẹp thế nào*) + chuẩn hóa bộ dữ liệu chất lượng ung thư đa viện (giảm thiên kiến thiết bị/quần thể).
5. **Liên kết workspace:** 11 bộ skill trong `datasets_overview/` (`JIGSAWS`, `SAIS`, `LASK`, `OSS2024/25`, `HeiChole`).

---

## Gap B9: Inter-Rater Ambiguity, Non-Exchangeable Conformal Risk Control & Safe Abstention

*(Gồm phần chuyển từ ứng viên A5 sau kiểm định ngược: 7 bài conformal/evidential 2025–2026.)*

1. **Đã làm được (`browser-verified`):**
   - Định lượng bất đồng nhãn: `Endoscapes2023` (*Sci Data* 2025 [EuropePMC 40000637](https://europepmc.org/article/MED/40000637#free-full-text)), `SAGES CVS` ([arXiv:2509.17100](https://arxiv.org/abs/2509.17100)), `ColoWorkflow` (*BJS Open* 05/2026 [PMID 42121322](https://pubmed.ncbi.nlm.nih.gov/42121322/)).
   - Conformal & Evidential SVU: `TCSR-Monitor` ([arXiv:2608.16748](https://arxiv.org/abs/2608.16748)), `Trustworthy SR` (MICCAI'26 [Paper3256](https://papers.miccai.org/miccai-2026/1093-Paper3256.html)), `FoMo-FD` ([arXiv:2607.27511](https://arxiv.org/abs/2607.27511)), `Graded Triplets` ([arXiv:2611.13009](https://arxiv.org/abs/2611.13009)), `Risk-Controlled CVS` ([arXiv:2611.23781](https://arxiv.org/abs/2611.23781)), `B² Loss` (MICCAI'26 [Paper5649](https://papers.miccai.org/miccai-2026/0087-Paper5649.html)), `BetaMixer` ([arXiv:2504.16749](https://arxiv.org/abs/2504.16749)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Bất đồng Chuyên gia Rất Lớn nhưng Vẫn Ép Nhãn Cứng:** `Endoscapes2023` có Cohen's κ tổng thể chỉ **`0.38`** (`0.33` ở tiêu chí C1!). Trên `SAGES CVS`, **27% ca train / 16% ca test không đạt chuẩn vẫn có 1/3 chuyên gia bấm "đạt"**; trên `ColoWorkflow` đa quốc gia, pha đạt κ = `0.72` và bước đạt κ = `0.67`. Ép huấn luyện nhãn cứng làm mô hình tự tin thái quá vào các ca ranh giới.
   - **Đánh đổi Tàn khốc của Conformal Prediction dưới Domain Shift:** `Risk-Controlled CVS` ([arXiv:2611.23781](https://arxiv.org/abs/2611.23781)) chỉ ra hiệu chỉnh chuẩn (α=0.10) dồn **20.5%** báo đạt giả vào đúng các ca tranh cãi; khi siết conformal risk control để hạ báo giả xuống `5.1%`, **độ nhạy phát hiện kịp thời sụp từ `35%` xuống chỉ còn `10%`!** Tương tự, `TCSR-Monitor` ghi nhận tới **40% báo động giả** khi dịch chuyển miền và chuyển giao kém sang SAM2; `BetaMixer` đạt F1 0.76 tổng thể nhưng tổn thương nhiệt độ 5 (hiếm) rớt thảm (`MSE 0.57`).
3. **Tại sao cấp bách 2026+:** Trong phòng mổ, một hệ thống an toàn bắt buộc phải phân biệt được *bất định do dữ liệu nhiễu/biến thể hiếm (epistemic)* với *bất đồng chuyên gia vốn có (aleatoric)* và giữ được độ nhạy hữu ích khi bật cơ chế từ chối (*abstention*).
4. **Nút thắt cần phá vỡ:** *Non-exchangeable Temporal Conformal Risk Control* kết hợp biểu diễn nhãn mềm đa chuyên gia (*Beta-Binomial / Dawson-style multi-rater modeling*) và cơ chế chuyển cấp dự đoán (*graded semantic fallback* từ Triplet → Verb/Tool hoặc "Không kết luận") để không làm sụp độ nhạy xuống 10%.
5. **Liên kết workspace:** `Endoscapes2023`, `SAGES CVS Challenge 2024`, `MultiBypass140`.

---

## Gap B10: Acute Trauma/LMIC Open Surgery & Surgeon-Centered OR HMI

*(Kết hợp hai nhánh tái phân loại thực tiễn: Open Surgery neglect ở ca cấp cứu/LMIC + Thiết kế HMI chống Alert Fatigue.)*

1. **Đã làm được (`browser-verified`):**
   - Open Surgery: `AVOS` (*JAMA Surg* 2024, 1,997 videos, [PMID 38055227](https://pubmed.ncbi.nlm.nih.gov/38055227/)), `OpenSurgery` (*IEEE TIP* 2026, 151h, [PMID 41650402](https://pubmed.ncbi.nlm.nih.gov/41650402/)), `EgoSurgery-Phase/Tool/HTS` ([arXiv:2503.18755](https://arxiv.org/abs/2503.18755)), `Occlusion-free 4DGS` (MICCAI'25 [Paper2138](https://papers.miccai.org/miccai-2025/0647-Paper2138.html)), `SHands` (CVPR'26 [CVF](https://openaccess.thecvf.com/content/CVPR2026/html/Ma_SHands_A_Multi-View_Dataset_and_Benchmark_for_Surgical_Hand-Gesture_and_CVPR_2026_paper.html)).
   - OR HMI: `CVS Copilot` (`n=17` surgeons, [arXiv:2606.26886](https://arxiv.org/abs/2606.26886)).
2. **Chỗ chưa tới nơi tới chốn & Bằng chứng Failure Mode:**
   - **Khoảng trống Chấn thương / Cấp cứu / Bệnh viện Tuyến dưới (LMIC):** Dù `AVOS` và `OpenSurgery` đã mở đường, phần lớn clip đến từ YouTube giáo dục được quay chọn lọc, mổ phiên hoặc bàn mô phỏng (`OSS2024/25`), hoàn toàn thiếu bối cảnh **phẫu thuật mở cấp cứu/chấn thương đa tạng** (máu tràn toàn trường mổ, nhiều đôi tay chéo nhau che khuất, đèn mổ di động, camera đeo đầu rung lắc ở LMIC).
   - **Thiết kế HMI chưa theo chuẩn Phòng mổ:** Khảo sát trên 17 bác sĩ của `CVS Copilot` cho thấy mâu thuẫn sâu sắc với các demo AI truyền thống: **92.9% (13/14)** bác sĩ chính chỉ muốn tín hiệu tối giản đúng thời điểm quyết định (trong khi **100% bác sĩ nội trú** lại cần hướng dẫn liên tục); **58.8%** từ chối âm thanh thường trực; **41.2%** từ chối rung phản hồi và **từ chối hiển thị % độ tự tin dạng số**; **64.7%** đòi giải thích ngay khi AI trái ý kiến mình.
3. **Tại sao cấp bách 2026+:** Hơn 60% ca mổ toàn cầu (nhất là tại các nước đang phát triển và cấp cứu ngoại khoa) là mổ mở; còn ngay tại bệnh viện hiện đại, HMI tồi khiến tỷ lệ phản hồi cảnh báo rớt còn **18.8%** (`PMID 36901201`) và gây kiệt sức nhân viên y tế.
4. **Nút thắt cần phá vỡ:** Phát triển bộ dữ liệu/mô hình mổ mở chịu che khuất cao + chuẩn thiết kế HMI phân vai (*Role-Adaptive Minimalist UI* cho Attending vs Resident), gắn trực tiếp vào đánh giá nhân trắc học (*DECIDE-AI* hiện mới có ở 3/20 ca triển khai thật!).
5. **Liên kết workspace:** `AVOS`, `EgoSurgery`, `OSS2024/25`, `MM-OR` trong [datasets_open_surgery_skill_VQA_other.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_open_surgery_skill_VQA_other.md).
