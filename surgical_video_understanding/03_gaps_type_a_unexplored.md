# Gap Loại A: "Cái chưa ai làm" (6 True White-Space Gaps trong SVU)

Mỗi khoảng trống trong tài liệu này đều đã trải qua **kiểm định ngược nghiêm ngặt (Negative Literature Check, 2022 – 12/2026)** trên `arxiv.org`, `pubmed.ncbi.nlm.nih.gov`, `europepmc.org`, `papers.miccai.org` (2024–2026) và `openaccess.thecvf.com` (CVPR 2025–2026). Những hướng từng được kỳ vọng là "chưa ai làm" nhưng thực tế đã có **7–15+ công trình & benchmark mở** (như *Counterfactual World Models*, *Conformal Prediction*, *Federated/Continual Hospital Adaptation*, *Open Surgery*, *Pre-event Forecasting*) đã được tách bạch trung thực sang **Loại B** ([04_gaps_type_b_undersolved.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_video_understanding/04_gaps_type_b_undersolved.md)). **6 khoảng trống dưới đây** thực sự là *vùng trắng học thuật & công nghệ* tính đến tháng 12/2026.

---

## Gap A1: Full-Length Intraoperative Video → Long-Term Postoperative Outcomes & Deconfounded Causal Credit Assignment

### 1. Định nghĩa Bài toán & Giá trị Thực tiễn
Trong thực hành ngoại khoa, bác sĩ không chỉ quan tâm AI nhận đúng pha mổ hiện tại hay không, mà cần biết: **thao tác nào trong ca mổ kéo dài 2–5 giờ sẽ dẫn đến rò miệng nối (*anastomotic leak*), nhiễm trùng, biến chứng Clavien-Dindo độ III–V trong 30 ngày, hoặc tái phát ung thư sau 1 năm?** Bài toán gồm hai nửa gắn chặt: (i) dự báo kết cục hậu phẫu từ toàn bộ video ca mổ kết hợp hồ sơ nền bệnh nhân, và (ii) **quy gán nhân quả (*causal credit assignment*)** — khoanh đúng phân đoạn giây/phút nào là nguyên nhân kỹ thuật gây biến chứng (khác với do bệnh lý nền nặng sẵn).

### 2. Bằng chứng "Chưa ai làm" (Negative Literature Check 2022–2026)
- **Kho dữ liệu nội bộ (`local-crossref`):** **0 / 189 datasets** trong [datasets_overview/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/datasets_overview/datasets_overview.md) chứa nhãn kết cục lâm sàng hậu phẫu (Clavien-Dindo, rò miệng nối, tái phát).
- **Tài liệu bên ngoài (`browser-verified`):** Toàn bộ tìm kiếm 2022–12/2026 chỉ tìm thấy **5 nghiên cứu tương quan sơ khai/cục bộ** và **1 đề cương chưa có kết quả**:
  - `arXiv:2509.06831` (09/2025): Dùng V-JEPA + dữ liệu OR trên tập nội bộ phẫu thuật gan để dự đoán thời gian nằm viện/biến chứng (chỉ mức tương quan, không công khai dữ liệu, không quy gán nhân quả).
  - *Frame-to-Outcome (`F2O`)* ([arXiv:2511.11899](https://arxiv.org/abs/2511.11899)): Chỉ trích xuất chuỗi cử chỉ 2 giây của **1 bước đơn lẻ** (bảo tồn thần kinh trong RARP) để liên hệ hồi phục cương dương.
  - [PMID 40807083](https://pubmed.ncbi.nlm.nih.gov/40807083/) (*J Clin Med* 08/2025): Dùng CNN trên **5,356 ảnh tĩnh của 26 bệnh nhân** (chia mức frame) dự đoán rò miệng nối đại trực tràng.
  - [PMID 42637944](https://pubmed.ncbi.nlm.nih.gov/42637944/) (*Surg Endosc* 09/2026): Chấm mức độ viêm ruột thừa nền tảng (pathology severity) chứ không phân tích thao tác phẫu thuật viên.
  - [arXiv:2312.03401](https://arxiv.org/abs/2312.03401): Đo độ mở thủy tinh thể trong mổ đục thủy tinh thể.
  - [PMID 41769985](https://pubmed.ncbi.nlm.nih.gov/41769985/) (*JMIR Res Protoc* 02/2026): **Mới là đề cương (protocol)** thu thập 1,200 ca gán nhãn Clavien-Dindo 30 ngày (chưa có kết quả hay dataset phát hành).
- **Kết luận:** **0 công trình hoàn chỉnh** giải quyết quy gán nhân quả khử nhiễu nền (*deconfounded causal credit assignment*) trên video toàn ca đa giờ, và **0 benchmark mở**. *(Các bài tương quan ngắn hạn được xếp riêng sang nhánh phụ của Loại B.)*

### 3. Tại sao Hợp thời đại 2026+
Sự xuất hiện của các mô hình nén chuỗi dài nhiều giờ (*Long-Horizon Video SSMs / Hierarchical Token Compression* như `SurgLQA`, `EndoMamba`, `MemSurg`) cùng công cụ *Causal Representation Learning / Target Trial Emulation* giúp lần đầu tiên có thể biểu diễn toàn bộ ca mổ 100k–500k frames mà không cắt vụn ngữ cảnh. Các nền tảng thương mại (da Vinci 5 Case Insights, Theator) cũng bắt đầu nhận câu hỏi cốt lõi từ lãnh đạo bệnh viện: *"Metric AI đẹp nhưng có giảm tái nhập viện 30 ngày không?"*

### 4. Rào cản Gốc rễ
- Đứt gãy hạ tầng bệnh viện: video mổ nằm ở hệ thống lưu trữ tháp nội soi/PACS, trong khi kết cục 30 ngày nằm trong EHR/Sở y tế và bị che bởi **biến nhiễu đồng thời (*confounding*)** (bệnh nhân xơ gan, béo phì, ung thư giai đoạn muộn vừa làm ca mổ khó về mặt hình ảnh vừa tự có biến chứng cao).
- Cỡ mẫu biến chứng nặng (Clavien-Dindo ≥ III) thường hiếm (2–8%), đòi hỏi liên kết đa trung tâm hàng nghìn ca video.

### 5. Phác thảo Hướng Tiếp cận Khả thi
Xây dựng kiến trúc **Two-Stage Deconfounded Survival / Outcome Attribution**: (1) mã hóa video toàn ca thành đồ thị sự kiện thưa (*Phase + Tool–Tissue Interaction + Thermal/Traction Stress Episodes*), (2) điều chỉnh biến nhiễu tiền phẫu bằng *Propensity / Doubly-Robust Causal Estimator* (tuổi, ASA, BMI, giai đoạn TNM, mức độ viêm ban đầu), và (3) dùng *Multiple-Instance Causal Shapley / Counterfactual Episode Masking* để chỉ ra phân đoạn thao tác cụ thể làm tăng xác suất biến chứng.

### 6. Góc nhìn Học thuật vs. Sản phẩm Lâm sàng
- **Học thuật:** Định nghĩa bài toán mới tinh cho MICCAI / *Nature Medicine* / *Annals of Surgery* AI track; bước đầu có thể xây benchmark bán tổng hợp hoặc sử dụng `MultiBypass140` (có liên kết IAE → biến chứng hậu phẫu `PMID 39890612`) làm cầu nối.
- **Sản phẩm:** "Holy Grail" cho bảo hiểm y tế, kiểm soát chất lượng bệnh viện (M&M review tự động) và hoàn vốn (ROI) của các hệ thống OR video.

---

## Gap A2: Full 5-Layer Holistic Sociotechnical & Physiological OR Fusion

### 1. Định nghĩa Bài toán & Giá trị Thực tiễn
Phẫu thuật không diễn ra chỉ trên màn hình 2D của ống nội soi. Quyết định sinh tử trong phòng mổ phụ thuộc đồng thời vào **5 tầng dữ liệu thời gian thực**:
1. **Intracorporeal Endoscopic Video** (cận cảnh mô, dụng cụ, chảy máu)
2. **Ambient OR Multi-View & Team Speech/Audio** (ai đang nói gì, yêu cầu dụng cụ gì, cảnh báo của gây mê, sự căng thẳng kíp mổ)
3. **Continuous Physiological & Anesthesia Telemetry** (huyết áp xâm lấn, SpO₂, EtCO₂, nhịp tim, liều thuốc vận mạch)
4. **Preoperative 3D Imaging** (CT/MRI mạch máu, khối u đăng ký theo giải phẫu cá thể)
5. **Longitudinal EHR Context** (bệnh nền, thuốc chống đông, giải phẫu bất thường từ lần mổ cũ)

### 2. Bằng chứng "Chưa ai làm" (Negative Literature Check 2022–2026)
- **Kho dữ liệu nội bộ (`local-crossref`):** **0 / 189 datasets** kết hợp đủ 5 tầng. Chỉ có `MM-OR` (CVPR'25) có RGB-D toàn phòng + audio + robot logs, nhưng **hoàn toàn thiếu video nội soi trong cơ thể, thiếu vitals/gây mê, thiếu 3D CT/MRI và thiếu EHR**.
- **Tài liệu bên ngoài (`browser-verified`):** Mới có các mảnh ghép **2–3 phương thức tách rời**:
  - Nhánh phòng mổ ngoài (*Ambient OR*): `MM-OR` ([CVF CVPR'25](https://openaccess.thecvf.com/content/CVPR2025/html/Ozsoy_MM-OR_A_Large_Multimodal_Operating_Room_Dataset_for_Semantic_Understanding_CVPR_2025_paper.html)), `TopoOR` ([MICCAI'26 Paper2412](https://papers.miccai.org/miccai-2026/1068-Paper2412.html)), `Team Dynamics` ([arXiv:2608.23344](https://arxiv.org/abs/2608.23344) — speaker diarization + teamwork), và *Live Expert Narrations* ([arXiv:2611.00028](https://arxiv.org/abs/2611.00028)).
  - Nhánh nội soi + giọng nói + CT: `VISA` ([arXiv:2511.07392](https://arxiv.org/abs/2511.07392)), `BridgeSplat` ([arXiv:2509.18501](https://arxiv.org/abs/2509.18501)).
- **Kết luận:** **0 hệ thống và 0 benchmark công khai** hợp nhất đồng bộ theo thời gian thực cả **5 tầng dữ liệu nội soi + phòng mổ + sinh tồn gây mê + CT/MRI + EHR**. *(Lưu ý: Fusion cục bộ 2–3 phương thức phòng mổ ngoài được phân loại ở Loại B.)*

### 3. Tại sao Hợp thời đại 2026+
Mô hình đa phương thức bản địa (native omni-modal Transformers) kết hợp chuẩn dữ liệu y tế HL7 FHIR / DICOM / IEEE 11073 và hạ tầng biên như NVIDIA Holoscan giúp việc đồng bộ timestamp mili-giây giữa video–âm thanh–sinh tồn–PACS trở nên khả thi về mặt kỹ thuật, khắc phục bài học đắt giá từ *DESIRE silent trial* (*NEJM AI* 01/2026, [PMID 42932525](https://pubmed.ncbi.nlm.nih.gov/42932525/)) nơi đứt gãy luồng dữ liệu làm mất dự báo trên 14% bệnh nhân.

### 4. Rào cản Gốc rễ
- Rào cản phần cứng & bảo mật: Đồng bộ đồng hồ thời gian thực (NTP/PTP) giữa máy gây mê (hộp đen độc quyền), tháp nội soi, micro đa kênh phòng mổ (rủi ro quyền riêng tư nhân viên y tế) và máy chủ EHR bệnh viện ([PMC12513365](https://pmc.ncbi.nlm.nih.gov/articles/PMC12513365/)).
- Thiếu dữ liệu công khai chứa cả danh tính giọng nói kíp mổ lẫn thông số sinh tồn thực tế của bệnh nhân.

### 5. Phác thảo Hướng Tiếp cận Khả thi
Thiết kế **Asynchronous Event-Driven Cross-Modal State Space Model**: giữ mỗi phương thức ở tần số tự nhiên (video 25–60 Hz, audio 16 kHz / ASR streaming, vitals 1–100 Hz, 3D CT/EHR làm token điều kiện tĩnh/cập nhật chậm) và căn chỉnh trên một *Unified Operating Room Clock* (chịu lỗi mất gói khi một cảm biến rớt mạng như trong *DESIRE*).

### 6. Góc nhìn Học thuật vs. Sản phẩm Lâm sàng
- **Học thuật:** Xây dựng bộ benchmark giả lập/mô phỏng hỗn hợp (ví dụ mở rộng `MM-OR` hoặc phòng mổ hybrid với phantom sinh lý + luồng nội soi + giả lập monitor gây mê).
- **Sản phẩm:** Nền tảng "Operating Room Control Tower" thế hệ tiếp theo giúp phát hiện khủng hoảng liên ngành (ví dụ: tụt huyết áp do gây mê xảy ra đồng thời với chảy máu ẩn trong ổ bụng hoặc hiểu nhầm giao tiếp giữa bác sĩ chính và dụng cụ viên).

---

## Gap A3: Verifiable Evidence-Linked Automated Operative Documentation, CPT Coding & Medico-Legal Checklist Auditing

### 1. Định nghĩa Bài toán & Giá trị Thực tiễn
Hồ sơ tường trình phẫu thuật (*operative note*), mã thanh toán bảo hiểm (*CPT/ICD-10*), và bảng kiểm an toàn phẫu thuật (WHO Surgical Safety Checklist / bằng chứng Critical View of Safety) hiện vẫn do bác sĩ tự nhớ lại và gõ tay sau ca mổ. Nghiên cứu của `Khanna et al.` (*J Am Coll Surg* 05/2025, [PMID 39918224](https://pubmed.ncbi.nlm.nih.gov/39918224/)) chứng minh **53.2% (84/158)** tường trình RARP bác sĩ tự viết có sai lệch so với video thật — và **27.2% (43/158)** là sai lệch có ý nghĩa lâm sàng!

Bài toán của Gap A3 không phải *"viết một đoạn văn tóm tắt video"*, mà là **sinh hồ sơ có cấu trúc pháp lý–lâm sàng kèm liên kết bằng chứng kiểm toán được ở cấp từng mệnh đề (*claim-level verifiable linking*)**: mọi câu khẳng định giải phẫu, bước cắt/nối, mã CPT, hay tiêu chí an toàn đều phải trỏ tới cặp `[start_ts, end_ts, keyframe_hash, spatial_bbox/mask]` và **bắt buộc từ chối sinh claim** nếu bằng chứng video không đủ.

### 2. Bằng chứng "Chưa ai làm" (Negative Literature Check 2022–2026)
- **Tài liệu bên ngoài (`browser-verified`):**
  - Các bài học thuật sinh báo cáo video phẫu thuật như [arXiv:2504.19918](https://arxiv.org/abs/2504.19918) (ViViT/LLM trên `CholecT50`) và [arXiv:2603.05732](https://arxiv.org/abs/2603.05732) chỉ tạo văn bản tường thuật, đánh giá bằng *BERTScore* (0.74) — **không gắn timestamp, không sinh mã CPT/modifier, không kiểm tra bảng kiểm an toàn**.
  - Các bài kiểm toán bằng chứng mới nhất như `SEAL` ([arXiv:2612.17180](https://arxiv.org/abs/2612.17180)) và `SURGENT` ([arXiv:2612.06609](https://arxiv.org/abs/2612.06609)) chỉ dừng ở **VideoQA** (trả lời câu hỏi trắc nghiệm/ngắn), chưa xuất cấu trúc hồ sơ phẫu thuật hay kiểm toán pháp y–bảo hiểm.
  - Thương mại (Theator) có tính năng sinh op-report & billing độc quyền (đạt 87.3% accuracy vs 72.8% bác sĩ), nhưng **không có benchmark mở, không có giao thức đánh giá hallucination/attribution chuẩn hóa, và vướng lo ngại khám phá chứng cứ (*malpractice discovery*)** ([PMC13194282](https://pmc.ncbi.nlm.nih.gov/articles/PMC13194282/)).
- **Kết luận:** **0 bài báo mở và 0 benchmark** đánh giá tự động *Evidence-Linked Operative Notes + CPT Coding + Medico-Legal Safety Checklist Auditing*.

### 3. Tại sao Hợp thời đại 2026+
Các mô hình *Evidence-Bottleneck* (`SEAL`), *Tool-Using Video Agents* (`SURGENT`), cùng áp lực tuân thủ *EU AI Act* (minh bạch & truy vết) và giảm gánh nặng hành chính (*burnout*) cho phẫu thuật viên tạo ra nhu cầu cấp bách ngay lập tức.

### 4. Rào cản Gốc rễ
- Cần tập dữ liệu ghép cặp **Video toàn ca ↔ Tường trình chuẩn hóa ↔ Mã CPT/ICD ↔ Nhật ký Checklist** (vốn dính chặt tới dữ liệu bảo mật bệnh viện và quy định bảo hiểm từng quốc gia).
- Metric NLP truyền thống (BLEU/ROUGE/BERTScore) vô dụng với sai sót y khoa nghiêm trọng (ví dụ: viết nhầm *"bảo tồn dây thần kinh hai bên"* khi video chỉ thấy một bên).

### 5. Phác thảo Hướng Tiếp cận Khả thi
Xây dựng pipeline **Structured Claim-First Generation & Fact-Checking**: (1) Agent trích xuất *Surgical Evidence Ledger* (danh sách sự kiện có timestamp, frame keypoint, độ bất định), (2) LLM chỉ được phép điền schema tường trình/CPT/checklist từ các *Evidence ID* hợp lệ trong Ledger (tương tự nút thắt `SEAL`), và (3) bộ chấm điểm **Clinical Attribution F1 & Unsupported-Claim Rate** dựa trên xác minh ngược vào phân đoạn video gốc.

### 6. Góc nhìn Học thuật vs. Sản phẩm Lâm sàng
- **Học thuật:** Rất khả thi tạo **benchmark mở ngay trên dữ liệu sẵn có** (ví dụ ghép `Cholec80`/`Endoscapes2023`/`MultiBypass140` với khung tường trình phẫu thuật chuẩn SAGES/EHR giả lập + mã CPT chuẩn hóa).
- **Sản phẩm:** Tính năng dễ thương mại hóa và dễ qua cửa pháp lý nhất trong ngắn hạn (vì đóng vai trò *administrative & QA copilot* chứ không can thiệp điều khiển trực tiếp trong mổ, nhưng cần cơ chế *privileged QA protection*).

---

## Gap A4: Open Multi-Procedure Pre-Injury & 3–10s "Near-Miss" Anticipation Benchmark

### 1. Định nghĩa Bài toán & Giá trị Thực tiễn
Phần lớn hệ thống phát hiện biến cố hiện nay (`BetaMixer`, `DBT-Bleed`, `EndoPit-IAE`) hoạt động kiểu **phản ứng sau sự việc (*reactive*)**: chỉ báo động *sau khi* máu đã phun hoặc mô đã cháy. Nhưng với bác sĩ phẫu thuật, giá trị bảo vệ an toàn thật sự nằm ở **khả năng cảnh báo trước 3–10 giây khi dụng cụ đang di chuyển sai mặt phẳng giải phẫu (*wrong plane*), kẹp nhầm ống mật chủ, hoặc đầu đốt năng lượng tiến sát dây thần kinh/mạch máu lớn (*near-miss*)** — tức là lúc vẫn còn kịp dừng tay!

### 2. Bằng chứng "Chưa ai làm" (Negative Literature Check 2022–2026)
- **Tài liệu bên ngoài (`browser-verified`):**
  - Dù đã có **2 công trình tiên phong** về dự báo tương tác/sự kiện sớm: `MICCAI'26 Paper2613` ([From Perception to Anticipation](https://papers.miccai.org/miccai-2026/0404-Paper2613.html) — dự báo tương tác mạch máu–dụng cụ trong ESD) và `SurgFUTR / SFPBench` ([arXiv:2510.12904](https://arxiv.org/abs/2510.12904) — học chuyển trạng thái cho sự kiện tương lai), **kiểm định tìm kiếm tuyệt đối ghi nhận 0 bài báo và 0 benchmark mở định nghĩa tường minh khái niệm "near-miss" hoặc đo lường cảnh báo trước vi phạm Go/No-Go Zone 3–10 giây** trên nhiều thủ thuật.
  - Ngược lại, `STABench` (12/2026, [arXiv:2612.24762](https://arxiv.org/abs/2612.24762)) và `V-JEPA vs Priors` ([arXiv:2612.23371](https://arxiv.org/abs/2612.23371)) chứng minh các mô hình dự báo hành động hiện nay thực chất **chỉ đoán dựa theo trình tự thói quen (workflow priors)** — thứ hoàn toàn vô dụng với *near-miss* vốn là **lệch pha bất thường khỏi quy trình chuẩn**!

### 3. Tại sao Hợp thời đại 2026+
Kết hợp giữa *Go/No-Go Anatomical Segmentation* (`SurGo-R1`), *6DoF Tool Velocity/Trajectory Forecasting*, và *Physically-Grounded Pre-Contact Prediction* cho phép định lượng chính xác khoảng cách–vận tốc–hướng tiến tới vùng cấm theo thời gian thực.

### 4. Rào cản Gốc rễ
- *Near-miss* (suýt cắt nhầm, suýt thủng, suýt rách mạch nhưng bác sĩ tự nhận ra và rút lại kịp) là **dữ liệu cực hiếm** và thường **không để lại dấu vết hậu quả rõ ràng** như chảy máu nên rất khó khai thác nhãn từ hồ sơ bệnh án; phải nhờ bác sĩ chuyên gia xem lại video gốc để đánh dấu thời điểm *pre-error intention*.
- Nếu dự báo sai quá nhiều (*false alarms*), bác sĩ sẽ tắt hệ thống ngay lập tức (xem Gap A6).

### 5. Phác thảo Hướng Tiếp cận Khả thi
Xây dựng **Multi-Procedure Near-Miss & Pre-Error Benchmark**: định nghĩa bộ nhãn hình học–lâm sàng gồm `(t_intention_onset, t_near_miss_peak / t_injury, anatomical_no_go_target, lead_time_seconds)` dựa trên tái kiểm định các ca có IAE trong `MultiBypass140`, `Endoscapes`, `CoPESD` và phẫu thuật tuyến yên/sọ não; huấn luyện mô hình dự báo quỹ đạo dụng cụ + vùng nguy hiểm với hàm mất mát cân bằng giữa *Lead-Time Utility* và *False-Alarm Rate per Hour (FA/h)*.

### 6. Góc nhìn Học thuật vs. Sản phẩm Lâm sàng
- **Học thuật:** Khai sinh một chuẩn benchmark hoàn toàn mới, thoát khỏi vết xe đổ đoán pha bằng prior của `STABench`.
- **Sản phẩm:** Tính năng cốt lõi biến Surgical AI từ "máy ghi chép hậu phẫu" thành **hệ thống hỗ trợ phanh khẩn cấp (ADAS) trong phòng mổ**.

---

## Gap A5: Continuous Post-Deployment Drift, Independent Benchmarking & Live Safety Auditing (IDEAL Stage 3+ Gap)

### 1. Định nghĩa Bài toán & Giá trị Thực tiễn
Khi một hệ thống SVU được triển khai ở bệnh viện mới, chỉ một thay đổi nhỏ về hãng camera nội soi, ánh sáng phòng mổ, thói quen dụng cụ mới, hay quần thể bệnh nhân (BMI cao hơn, mô xơ dính nhiều hơn) cũng có thể làm sụp đổ hiệu năng âm thầm (*silent performance degradation*). Ngành phẫu thuật AI đang thiếu hoàn toàn một **hạ tầng hậu kiểm độc lập, liên tục theo thời gian thực tại bệnh viện (post-market clinical surveillance & drift auditing)** để phát hiện mô hình bị trượt phân phối (*data/concept drift*) trước khi gây hại bệnh nhân.

### 2. Bằng chứng "Chưa ai làm" (Negative Literature Check 2022–2026)
- **Tài liệu bên ngoài (`browser-verified`):**
  - *BJS Open* (11/2026, `Cella et al.`, [PMC13851224](https://pmc.ncbi.nlm.nih.gov/articles/PMC13851224/)): Lọc 5,323 công trình chỉ thấy **20 nghiên cứu** chạy trên người thật, **0 hệ thống đạt IDEAL Stage 3**, tuân thủ DECIDE-AI trung vị **52%**, chỉ **6/20** có phân tích failure-mode.
  - *JAMA Surgery* (03/2026, `Thornton et al.`, [PMC12805492](https://pmc.ncbi.nlm.nih.gov/articles/PMC12805492/)): **1/3 bệnh viện triển khai OR Black Box phải hủy bỏ hệ thống** do nhu cầu tái huấn luyện theo từng viện không lường trước và thiếu vòng phản hồi kiểm định nhanh.
  - *npj Digital Medicine* (08/2026, `MacAonghusa & Cahill`, [PMC13457602](https://pmc.ncbi.nlm.nih.gov/articles/PMC13457602/)): Chỉ thẳng **"structural validation gap"** — các nền tảng thương mại chạy hộp đen trong bệnh viện mà **không có kiểm chuẩn độc lập sau triển khai**.
  - *Annals of Surgery* (10/2026, [PMID 42849513](https://pubmed.ncbi.nlm.nih.gov/42849513/)): **37.5%** thiết bị FDA 510(k) có nguy cơ *predicate creep* và thiếu chứng cứ tiến cứu.
- **Kết luận:** **0 framework mã nguồn mở hoặc tiêu chuẩn vận hành** thực hiện kiểm toán drift không cần nhãn đầy đủ (*label-free / sparse-audit drift & safety monitoring*) cho SVU sau khi đưa vào phòng mổ.

### 3. Tại sao Hợp thời đại 2026+
Cả **EU AI Act (2024/2026)** (xếp AI phẫu thuật vào nhóm *high-risk* bắt buộc giám sát hậu mãi liên tục) lẫn **FDA Predetermined Change Control Plan (PCCP, 2025)** đều biến *continuous post-deployment monitoring* từ "việc phụ" thành **điều kiện pháp lý bắt buộc** để duy trì giấy phép lưu hành.

### 4. Rào cản Gốc rễ
- Không có ground-truth tức thì trong lúc mổ (bác sĩ không rảnh ngồi gán nhãn 60 fps sau khi triển khai) → đòi hỏi giám sát drift không cần nhãn (*unsupervised feature/prediction shift*, phát hiện *out-of-scope camera/corruptions*, đối chiếu nhất quán chéo đa mô hình và tự động chọn mẫu trọng tâm gửi chuyên gia kiểm toán hàng tuần).
- Rào cản tiếp cận API/log từ các vendor thương mại đóng.

### 5. Phác thảo Hướng Tiếp cận Khả thi
Thiết kế **Label-Efficient Hospital Shadow-Auditor**: (1) chạy một bộ *Audit Proxy* nhẹ (kiểm tra tính nhất quán thời gian, phân bố bất định/conformal non-conformity score, và mức độ suy giảm quang học) song song với mô hình chính, (2) kích hoạt lấy mẫu phân tầng có chọn lọc (*active clinical audit sampling*) gửi ~5% phân đoạn rủi ro cao cho hội đồng M&M chấm mỗi tuần, và (3) xuất báo cáo tuân thủ chuẩn *DECIDE-AI / IDEAL-3 / PCCP* theo từng hãng camera và từng phẫu thuật viên.

### 6. Góc nhìn Học thuật vs. Sản phẩm Lâm sàng
- **Học thuật:** Khung bài toán *MLOps / Regulatory AI Auditing for Surgery* cực kỳ mới cho *npj Digital Medicine*, *Nature BME*, *Lancet Digital Health*.
- **Sản phẩm:** Tạo thành lớp phần mềm "AI Safety & Governance Firewall" bán trực tiếp cho hội đồng công nghệ bệnh viện để kiểm soát các vendor AI khác.

---

## Gap A6: Closed-Loop Human-Autonomy Teaming (HAT) & Cognitive-Load-Aware Selective Alert Suppression

### 1. Định nghĩa Bài toán & Giá trị Thực tiễn
Hầu hết nghiên cứu SVU hiện tại mặc định: *"AI cứ dự đoán chính xác rồi hiện lên màn hình là bác sĩ sẽ mổ tốt hơn"*. Thực tế lâm sàng chứng minh điều ngược lại: phẫu thuật viên đang chịu tải nhận thức cao (`NASA-TLX` effort 10.83/20, `PMID 31401248`), tỷ lệ phản hồi báo động trong phòng mổ chỉ đạt **18.8%** (`PMID 36901201`), và **92.9% bác sĩ phẫu thuật chính (attendings)** từ chối cảnh báo/overlay liên tục (`CVS Copilot`, [arXiv:2606.26886](https://arxiv.org/abs/2606.26886)).

Gap A6 giải bài toán **Human-Autonomy Teaming (HAT) vòng kín**: hệ thống video phải đồng thời ước lượng **trạng thái nhận thức & kỹ năng của bác sĩ** (bác sĩ nội trú đang lưỡng lự vs chuyên gia đang thao tác nhanh ổn định, mức độ căng thẳng, lịch sử bỏ qua/override cảnh báo) để quyết định **chính sách can thiệp tối ưu (*when to show, how to show, and when to stay silent*)**.

### 2. Bằng chứng "Chưa ai làm" (Negative Literature Check 2022–2026)
- **Tài liệu bên ngoài (`browser-verified`):**
  - *npj Digital Medicine* (03/2026, `Rafati Fard, Stoyanov et al.`, [PMID 41786868](https://pubmed.ncbi.nlm.nih.gov/41786868/)): Trong **146 nghiên cứu**, **89.0% (130/146)** chỉ thi đấu *AI vs bác sĩ*, và ở nhóm chuyên gia, kết hợp AI tĩnh không giúp tăng độ nhạy/độ đặc hiệu so với AI đứng một mình (*p* = 0.787).
  - Các bài tổng quan HAT trong y tế (*JMIR* 2026 [PMID 42826381](https://pubmed.ncbi.nlm.nih.gov/42826381/)) và nghiên cứu *AI Override* ([PMID 43138455](https://pubmed.ncbi.nlm.nih.gov/43138455/)) chỉ mới đặt vấn đề khái niệm.
  - `CVS Copilot` (06/2026, [arXiv:2606.26886](https://arxiv.org/abs/2606.26886)) mới dừng ở **khảo sát định tính thiết kế giao diện** trên 17 bác sĩ, chưa xây dựng chính sách tối ưu hóa vòng kín theo tải nhận thức thực tế.
- **Kết luận:** **0 hệ thống SVU và 0 môi trường benchmark mở** tối ưu hóa đồng thời độ chính xác thị giác + chi phí nhận thức/tỷ lệ override của phẫu thuật viên trong vòng lặp HAT.

### 3. Tại sao Hợp thời đại 2026+
Thế hệ mới của RL (*Contextual Bandits / Offline RL* tối ưu hàm thưởng đa mục tiêu: An toàn lâm sàng − Chi phí gây xao nhãng) kết hợp dữ liệu vi động học dụng cụ (chỉ độ ngập ngừng, run tay, tốc độ thao tác) hoặc ánh nhìn (`EgoSurgery` eye-gaze) cho phép suy ra tải nhận thức mà không cần gắn cảm biến EEG rườm rà lên đầu bác sĩ.

### 4. Rào cản Gốc rễ
- Cần mô phỏng hoặc ghi nhận **tương tác hai chiều (AI output ↔ Hành động/Override của bác sĩ)** trong môi trường thực nghiệm — điều mà các dataset video tĩnh (chỉ có ảnh/video không có phản ứng bác sĩ) chưa cung cấp.

### 5. Phác thảo Hướng Tiếp cận Khả thi
Xây dựng **Cognitive-Aware Alert Gating Policy**: (1) Suy luận trạng thái bất định của ca mổ kết hợp tín hiệu gián tiếp về tải/kinh nghiệm bác sĩ (độ mượt quỹ đạo dụng cụ, tần suất đổi dụng cụ, thời gian dừng ở vùng nguy hiểm), (2) Dùng *Constrained RL / Deferral Policy* chỉ bật overlay hoặc cảnh báo khi **Lợi ích an toàn kỳ vọng > Ngưỡng gây xao nhãng cá nhân hóa** (khác hẳn giữa *resident mode* và *attending mode* như phát hiện của `CVS Copilot`).

### 6. Góc nhìn Học thuật vs. Sản phẩm Lâm sàng
- **Học thuật:** Cực kỳ sắc bén nếu kết hợp dữ liệu mô phỏng phẫu thuật / VR / dVRK có người dùng thật (human-in-the-loop) để đăng MICCAI / CHI / *Nature Human Behaviour* / *npj Digital Medicine*.
- **Sản phẩm:** Điểm khác biệt sống còn quyết định bác sĩ có **bật hay tắt** phần mềm AI trong phòng mổ thật sau tuần đầu tiên dùng thử.
