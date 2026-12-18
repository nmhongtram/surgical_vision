# Kiểm toán Dữ liệu (189 Datasets), Khủng hoảng Đánh giá & Thực tế Triển khai Lâm sàng (2022 – 12/2026)

Để trả lời trung thực câu hỏi *"Vì sao hàng trăm bài báo đạt 90%+ nhưng phòng mổ vẫn chưa dùng được?"*, tài liệu này kết hợp:
1. **Kiểm toán định lượng trực tiếp** toàn bộ **189 datasets** trong [datasets_overview/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md) (`local-crossref`).
2. **Tổng hợp các nghiên cứu kiểm toán đánh giá & chất lượng báo cáo (2025–2026)** trên *npj Digital Medicine*, *BJS Open*, *Annals of Surgery*, và Delphi consensus MICCAI (`browser-verified`).
3. **Thực tế triển khai thương mại, pháp lý (FDA/EU AI Act) và hạ tầng IT bệnh viện** (`browser-verified`).

---

## 1. Kiểm toán Định lượng 189 Datasets trong `datasets_overview/` (`local-crossref`)

### 1.1. Phân bố Chuyên khoa & Rào cản Tiếp cận Dữ liệu

| Nhóm Chuyên khoa (File nguồn) | Tổng số Dataset | Tỷ lệ (%) | Public Thuần túy | Giới hạn / Xin phép / Đăng ký / Challenge-only | Tỷ lệ Giới hạn (%) |
|---|---:|---:|---:|---:|---:|
| **Nội soi GI / ENT / Thần kinh / Cột sống / Tim** ([datasets_endoscopy_GI_ENT_neuro.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_endoscopy_GI_ENT_neuro.md)) | 52 | 27.5% | 23 | 29 | 55.8% |
| **Robot / Tiết niệu / Phụ khoa / VR** ([datasets_robotic_urology_gyn.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_robotic_urology_gyn.md)) | 36 | 19.0% | 13 | 23 | 63.9% |
| **Nội soi Ổ bụng (Laparoscopic)** ([datasets_laparoscopic_cholecystectomy.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_laparoscopic_cholecystectomy.md)) | 33 | 17.5% | 5 | 28 | **84.8%** |
| **Phẫu thuật Mở / OR / VQA / Foundation** ([datasets_open_surgery_skill_VQA_other.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_open_surgery_skill_VQA_other.md)) | 31 | 16.4% | 14 | 17 | 54.8% |
| **Depth / 3D / SLAM / Tissue Tracking** ([datasets_depth_3D_SLAM.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_depth_3D_SLAM.md)) | 20 | 10.6% | 8 | 12 | 60.0% |
| **Nhãn khoa / Cataract** ([datasets_ophthalmic_cataract.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_ophthalmic_cataract.md)) | 17 | 9.0% | 7 | 10 | 58.8% |
| **Tổng hợp toàn kho** ([datasets_overview.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md)) | **189** | **100%** | **70** *(37.0%)* | **119** *(trong bảng tổng)* / **121** *(trong `datasets_private_request_access.md`)* | **64.0%** |

> **Phát hiện cốt lõi:** Dù Nội soi ổ bụng (đặc biệt cắt túi mật `Cholec80/T50/Seg8k/Track20`) thống trị tuyệt đối nghiên cứu SVU, có tới **28/33 (84.8%)** bộ dữ liệu thuộc nhóm này bị giới hạn quyền truy cập (DUA, Synapse, đăng ký tác giả hoặc challenge-only). Tính chung toàn ngành, **121/189 (64.0%)** bộ dữ liệu nằm sau cổng xin quyền ([datasets_private_request_access.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_private_request_access.md)), khiến việc tái lập kết quả và kiểm thử ngoại viện (*external validation*) cực kỳ khó khăn.

### 1.2. Độ Lệch Nhãn & Khoảng Trống Đa Phương thức

Quét toàn văn các trường tác vụ và phương thức dữ liệu trên **189 dataset** bộc lộ sự mất cân đối nghiêm trọng:

| Chiều Dữ liệu / Nhãn | Số Dataset Có Hỗ trợ / 189 | Tỷ lệ | Thực trạng & Khoảng trống Lớn |
|---|---:|---:|---|
| **Segmentation / Tool / Phase / Tracking** | 71 (Seg) · 67 (Tool) · 46 (Phase/Step) · 40 (3D/Pose) | 21%–38% | Tập trung dày đặc vào bài toán nhận thức cổ điển. |
| **VQA / Language / Foundation Pretraining** | 23 | 12.2% | Bùng nổ từ 2023–2026 (`SSG-VQA`, `SurgCoT`, `SurgVLM-DB`, `LEMON`). |
| **Skill Assessment (OSATS / GEARS / CSAS)** | 11 | 5.8% | `HeiChole`, `JIGSAWS`, `SAIS`, `SimSurgSkill`, `LASK`, `AVOS`, `OSS2024/25`... nhưng cỡ mẫu lâm sàng nhỏ, khó so chéo. |
| **Phẫu thuật Mở (Open / Egocentric Surgery)** | **6** | **3.2%** | Chỉ gồm `AVOS`, `EgoSurgery-Phase/Tool/HTS`, `OSS2024`, `OSS2025` (trong đó 2 bộ là khâu dry-lab GoPro). Rất thiếu chấn thương/cấp cứu thật. |
| **Toàn cảnh Phòng mổ (Whole-Room OR)** | **5** | **2.6%** | `SensorOR`, `MVOR`, `4D-OR`, `MM-OR`, `OR_anonymization` — phần lớn là chỉnh hình mô phỏng, thiếu đồng bộ camera nội soi + vitals. |
| **Biến cố Bất lợi / Suy giảm Quang học (IAE / Smoke / Bleeding)** | **5** | **2.6%** | `MultiBypass140`, `HiSWA-RLLS`, `SegSTRONG-C`, `CoPESD`, `SurgVLM-DB`. |
| **Âm thanh / Lời thoại Kíp mổ (Audio / Speech)** | **2** | **1.1%** | Chỉ có `MM-OR` (phòng mổ mô phỏng) và `SurgVLP` (bài giảng cắt ghép); hầu như **0 bộ công khai** ghi đồng bộ hội thoại thật + video nội soi + EHR. |
| **Nhãn Kết cục Hậu phẫu (30-day Outcomes / Clavien-Dindo / Leak)** | **0** | **0.0%** | **Không có bất kỳ dataset công khai nào trong 189 bộ** gắn video trong mổ với biến chứng 30 ngày, rò miệng nối hoặc tái phát ung thư. |

Ngoài ra, bài báo `King et al.` (*BJS Open* 2025, [PMC12268333](https://pmc.ncbi.nlm.nih.gov/articles/PMC12268333/), `browser-verified`) khảo sát **122 nghiên cứu** video phẫu thuật xâm lấn cho thấy **79.5% (97/122)** chỉ dùng **1 dataset duy nhất**, **38.5%** không ghi số lượng người gán nhãn và **83.6% (102/122)** không nêu trình độ chuyên môn của người gán nhãn.

---

## 2. Khủng hoảng Đánh giá & Chất lượng Báo cáo (2025 – 2026 Audits)

Bốn công trình kiểm toán quy mô lớn trong giai đoạn 2025–2026 đã phơi bày một thực tế đáng báo động về độ tin cậy khoa học của các chỉ số SOTA hiện nay:

### 2.1. Kiểm toán Hệ thống 188 Nghiên cứu SSU — *Carstens, Reinke, Maier-Hein, Hashimoto, Kolbinger et al.* (*npj Digital Medicine*, 17/12/2025)
- **Nguồn:** [PMID 41407878](https://pubmed.ncbi.nlm.nih.gov/41407878/) · [PMC12820105](https://pmc.ncbi.nlm.nih.gov/articles/PMC12820105/) (`browser-verified`, lọc từ 3,011 bản ghi).
- **Những con số báo động:**
  - **Thiên lệch đơn trung tâm & hồi cứu:** **82.4% (155/188)** chỉ kiểm thử nội bộ hồi cứu; chỉ **10.1% (19/188)** có kiểm thử ngoại viện hồi cứu, **5.9% (11/188)** tiến cứu quan sát, và **5.3% (10/188)** tiến cứu can thiệp. **70.7% (133/188)** lấy dữ liệu từ 1 bệnh viện; **59.0% (111/188)** là cắt túi mật nội soi; cỡ mẫu trung vị chỉ **40 bệnh nhân / 65 video**.
  - **Rò rỉ dữ liệu nghiêm trọng (Data Leakage):** **29.8% (56/188)** chia tập train/test ở **cấp độ khung hình (frame-level)** (cùng bệnh nhân/video xuất hiện cả hai tập), **12.2% (23/188)** không nói rõ cách chia.
  - **Mù mờ bất định thống kê:** **61.7% (116/188)** không báo cáo bất kỳ thước đo phân tán nào; **97.9% (184/188) bỏ qua hoàn toàn khoảng tin cậy (CI)** (chỉ **2.1%** có CI).
  - **Bỏ qua tính thời gian & minh bạch:** **34.6% (65/188)** gộp chỉ số theo frame bỏ qua cấu trúc bệnh nhân; chỉ **1.6% (3/188)** dùng metric có yếu tố thời gian; **70.2%** không chia sẻ mã nguồn; **68.6%** không phân tích lỗi hiệu năng.

### 2.2. Xu hướng Xấu đi tại MICCAI & 18 Cạm bẫy Kiểm định — *Reinke, Kolbinger, Maier-Hein et al.* (`arXiv:2511.03769`, 92 Chuyên gia Delphi)
- **Nguồn:** [arXiv:2511.03769](https://arxiv.org/abs/2511.03769) (`browser-verified`, kiểm toán **MICCAI 2023 n=46** vs **MICCAI 2025 n=89**).
- **Nghịch lý "SOTA càng mới, kỷ luật kiểm định càng lỏng":**
  - Tỷ lệ bài **không nêu rõ tập test nguyên vẹn (untouched test set)** tăng gấp đôi từ **37% (2023) → 74% (2025)** (tập test nguyên vẹn tường minh rớt từ **47% → 22%**).
  - Xử lý cấu trúc phân cấp (hierarchical video/patient): giảm từ **5% → 1%**; báo cáo CI: **2% → 1%**; bỏ qua *inter-rater variability*: **98% → 95%**; bỏ qua công bằng/thiên kiến (fairness/bias): **89% → 94%**; chi tiết tái lập đủ dùng: chỉ **2% → 3%**.
- **Hệ quả định lượng của các cạm bẫy:**
  - *Bẫy rò rỉ frame-level (`P1.6`):* Chia ngẫu nhiên theo frame thổi phồng `DSC = 0.74`, nhưng tụt xuống **`DSC = 0.55`** trên dữ liệu triển khai thật.
  - *Bẫy Bootstrap sai cấp bậc:* Tính CI chuẩn theo frame làm đánh giá quá lạc quan — *hierarchical bootstrapping* đúng cấp độ video khiến CI trên `RobustMIS` rộng gấp **2.3× (DSC)** và trên `CholecTriplet` rộng gấp **13.3× (mAP)**!
  - *Bẫy gộp metric (`P3.1`):* Đổi 6 cách gộp điểm giữa 10 thuật toán RobustMIS làm **thứ hạng #1 bị lật ngược trong 80% trường hợp** (`Kendall's τ = 0.68`).
  - *Bẫy che giấu suy giảm (`P3.2`):* Điểm DSC tổng thể che lấp việc median DSC rơi **0.34** (tối đa **0.52**) khi dụng cụ giao cắt, có khói hoặc mờ chuyển động.

### 2.3. Meta-Analysis AI vs. Bác sĩ — *Rafati Fard, Khan, Stoyanov, Marcus et al.* (*npj Digital Medicine*, 06/03/2026)
- **Nguồn:** [PMID 41786868](https://pubmed.ncbi.nlm.nih.gov/41786868/) · [PMC13086884](https://pmc.ncbi.nlm.nih.gov/articles/PMC13086884/) (`browser-verified`, **146 nghiên cứu**, 76 bài vào HSROC).
- **Phát hiện thực tiễn:**
  - **77.4% (113/146)** dừng ở **IDEAL Stage 0** (tiền lâm sàng); chỉ **2.7% (4/146)** là RCT Stage 3.
  - **53.4% (78/146)** loại bỏ video chất lượng kém trước khi đánh giá — tạo ra ảo giác hiệu năng sạch.
  - **89.0% (130/146)** dựng kịch bản *AI đấu tay đôi (head-to-head) với bác sĩ* trong phòng thí nghiệm (không có bệnh sử/lâm sàng) thay vì *AI hỗ trợ bác sĩ (assistive)* — và khi hỗ trợ bác sĩ chuyên gia, `AI-assisted experts` **không khác biệt có ý nghĩa** so với `AI alone` (sensitivity RR `0.99`, *p* = 0.787).

### 2.4. Khoảng cách Khả tín Phẫu thuật — *SurgVeo & Surgical Plausibility Pyramid (SPP)* (11/2025)
- **Nguồn:** [arXiv:2511.01775](https://arxiv.org/abs/2511.01775) (`browser-verified`, 4 bác sĩ phẫu thuật được cấp chứng chỉ đánh giá **Veo-3**).
- **Hiện tượng "Visual Mimicry vs. Causal Collapse":** Điểm hình ảnh đẹp (Tier 1) giữ cao (**3.72 → 3.56/5** nội soi ổ bụng; **3.88 → 3.41/5** thần kinh), nhưng ở mốc 8 giây, điểm **Phản hồi Môi trường** rớt **~46%** (`1.53–1.64`), **Thao tác Dụng cụ** rớt còn `1.69–1.78`, và **Ý định Phẫu thuật** trong mổ thần kinh sụp xuống **`1.13/5`** (cắt mạch máu không chảy máu, dụng cụ biến hình vô lý).

---

## 3. Thực tế Triển khai Thương mại, Pháp lý & Hạ tầng Phòng mổ (2025 – 2026)

### 3.1. Các Nền tảng Thương mại Thực sự Đang Chạy Tác vụ Gì?

| Nền tảng / Hệ sinh thái | Thực tế Hiện diện tại Bệnh viện (`browser-verified`) | Tác vụ Chính Đang Vận hành | Khoảng cách với Quyết định Trong Mổ Thời gian thực |
|---|---|---|---|
| **Medtronic Touch Surgery Enterprise (TSE)** | Kho video đám mây & phân tích hậu phẫu tại nhiều BV ([PMC13457565](https://pmc.ncbi.nlm.nih.gov/articles/PMC13457565/)). | Tự động ghi/lưu trữ, phân đoạn pha/bước hậu phẫu, thống kê thời gian mổ, đào tạo mô phỏng; mới có pilot màn hình phụ nhận diện pha mổ đục thủy tinh thể ([PMID 40664490](https://pubmed.ncbi.nlm.nih.gov/40664490/)). | Không phải SaMD được FDA cấp phép để dẫn đường hay chẩn đoán giải phẫu thời gian thực trong mổ. |
| **Theator Surgical Intelligence** | Triển khai rộng (~11,080 ca MIS; tích hợp Epic HL7). | Ghi hình tự động (96.7%), làm mờ ẩn danh ngoài cơ thể, tra cứu bước mổ, **sinh tường trình phẫu thuật AI & mã hóa thanh toán** (độ chính xác **87.3% vs 72.8%** của bác sĩ, *p*=0.001, [PMID 39918224](https://pubmed.ncbi.nlm.nih.gov/39918224/)), kiểm toán hồi cứu CVS/WIT ([PMC11685170](https://pmc.ncbi.nlm.nih.gov/articles/PMC11685170/)). | Giá trị lớn nhất hiện nằm ở hậu kiểm & hành chính; định chú giải thời gian thực mới thử nghiệm sơ bộ trên 2 ca tiết niệu. |
| **Caresyntax (PRIME365)** | Nền tảng điều phối phòng mổ & phân tích chu phẫu ([PMC12084850](https://pmc.ncbi.nlm.nih.gov/articles/PMC12084850/)). | Tích hợp luồng dữ liệu OR, tối ưu lịch mổ, phân tầng nguy cơ nhiễm trùng vết mổ trước khi bệnh nhân rời phòng mổ ([PMC10043121](https://pmc.ncbi.nlm.nih.gov/articles/PMC10043121/)). | Chưa có mô hình SSU cấp pixel được FDA cấp phép hỗ trợ quyết định trực tiếp. |
| **Activ Surgical (ActivSight)** | Adapter quang học gắn giữa ống nội soi và camera ([PMC9483347](https://pmc.ncbi.nlm.nih.gov/articles/PMC9483347/)). | Hiển thị tưới máu mô thời gian thực không thuốc nhuộm (LSCI) + ICG (**FDA 510(k) 2021**, [PMC13155831](https://pmc.ncbi.nlm.nih.gov/articles/PMC13155831/)). | Là thiết bị **quang học/vật lý**; không phải mô hình AI phân tích giải phẫu/hành động. |
| **Intuitive da Vinci 5 — Case Insights** | Triển khai từ 03/2024; haptic force feedback đầu tiên được FDA cấp phép ([PMID 40031533](https://pubmed.ncbi.nlm.nih.gov/40031533/)). | Hậu phẫu cung cấp video đánh chỉ mục & **OPIs động học** (quãng đường đi, lực tác động, đổi dụng cụ) để huấn luyện ([PMC13194282](https://pmc.ncbi.nlm.nih.gov/articles/PMC13194282/)). | Khảo sát 23 bác sĩ (05/2026) cho thấy hữu ích cho công thái học/đào tạo nhưng **bằng chứng cải thiện kết cục lâm sàng còn lẫn lộn** & bác sĩ ngại rủi ro pháp lý từ video lưu trữ. |
| **NVIDIA Holoscan SDK & IGX (Orin / Thor)** | Hạ tầng điện toán biên sub-100ms cho phòng mổ. | Pilot trên người thật: phân đoạn tuyến yên DINOv3 (24 fps, 50–100 ms RDMA, **6/8 ca thành công**, 2 ca lỗi boot trước mổ — *Pituitary* 10/2026 [PMC13634013](https://pmc.ncbi.nlm.nih.gov/articles/PMC13634013/)); RARP VLM Copilot đầu tiên (0.499s TTFT, chiếu cho khán giả chứ chưa cho bác sĩ console — [PMC13851224](https://pmc.ncbi.nlm.nih.gov/articles/PMC13851224/)). | Mới ở tầng hạ tầng nghiên cứu/pilot IDEAL 1–2a; các model chạy trên đó chưa có FDA clearance độc lập. |

### 3.2. Bốn Rào cản Cấu trúc Chặn Đường từ Paper ra Phòng mổ

1. **Thực tế Pháp lý & "Predicate Creep" (*Annals of Surgery*, 10/2026, [PMID 42849513](https://pubmed.ncbi.nlm.nih.gov/42849513/)):** Trong **314** thiết bị AI phẫu thuật được FDA thông qua đến 07/2025, hơn **90%** chỉ là công cụ thụ động (**50.6% mô tả**, **40.4% chẩn đoán**, chỉ **1.3% dự báo** và **7.6% khuyến nghị xử trí**); **95.2%** đi qua cửa 510(k) với **37.5%** có nguy cơ *predicate creep* và chỉ **5.1%** có bằng chứng tiến cứu chất lượng cao. Trong nghiên cứu *BJS Open* 11/2026 ([PMC13851224](https://pmc.ncbi.nlm.nih.gov/articles/PMC13851224/)), **0/20 hệ thống** triển khai trực tiếp trên bệnh nhân có giấy phép chuyên biệt cho hỗ trợ quyết định nội soi thời gian thực (**0 ca đạt IDEAL Stage 3**, trung vị tuân thủ DECIDE-AI chỉ **52%**, đánh giá nhân trắc học chỉ có ở **3/20** nghiên cứu).
2. **Thất bại Triển khai & Hủy bỏ Hệ thống (De-implementation):** Nghiên cứu 3 trung tâm về *OR Black Box* (*JAMA Surgery* 03/2026, [PMC12805492](https://pmc.ncbi.nlm.nih.gov/articles/PMC12805492/)) ghi nhận **1/3 bệnh viện đã ngừng triển khai** vì: (i) phải huấn luyện lại AI cho từng viện ngoài dự kiến, (ii) quy trình ẩn danh thủ công của nhà cung cấp chậm trễ không kịp họp giao ban M&M hàng tuần, và (iii) pilot nhỏ không đủ cỡ mẫu chứng minh tác động lên biến chứng hiếm.
3. **Đứt gãy Đồng bộ IT/EHR & Rủi ro Dữ liệu Câm:** Trong thử nghiệm im lặng *DESIRE* (*NEJM AI* 01/2026, [PMID 42932525](https://pubmed.ncbi.nlm.nih.gov/42932525/)), luồng thời lượng mổ bị hỏng khiến hệ thống chỉ dự báo được **86% (114/132)** bệnh nhân; còn nghiên cứu của `Khanna et al.` (*JACS* 2025, [PMID 39918224](https://pubmed.ncbi.nlm.nih.gov/39918224/)) phát hiện **53.2% (84/158)** tường trình phẫu thuật bác sĩ viết tay có sai lệch so với video gốc (**27.2%** sai lệch có ý nghĩa lâm sàng!).
4. **Khoảng trống Trách nhiệm Pháp lý (Medico-Legal Liability):** Theo SAGES White Paper (*Surg Endosc* 06/2026, [PMC13369528](https://pmc.ncbi.nlm.nih.gov/articles/PMC13369528/)), phẫu thuật viên vẫn chịu trách nhiệm pháp lý chính (dễ mắc *automation bias*), trong khi hợp đồng thương mại thường đẩy rủi ro về phía bệnh viện qua điều khoản miễn trừ — tạo ra *"structural validation gap"* được MacAonghusa & Cahill cảnh báo trên *npj Digital Medicine* 08/2026 ([PMC13457602](https://pmc.ncbi.nlm.nih.gov/articles/PMC13457602/)).
