# Tổng quan & Phân loại Survey: Agentic AI in Surgical Videos (2022 – 12/2026)

- **Ngày cập nhật & xác minh:** `2026-12-16`
- **Quy mô tổng hợp:** **78 công trình, bài tổng quan & benchmark độc lập** (không trùng lặp, kèm 3 hệ thống Workshop/Challenge MICCAI và bản đồ 12 phòng Lab đầu ngành), phân bổ qua:
  - **18** công trình nền tảng, VLM phẫu thuật đời đầu & hệ thống Agentic AI đầu tiên trong phẫu thuật (`2022 – 05/2025`) tại [01_seminal_and_foundational_works.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/01_seminal_and_foundational_works.md)
  - **16** hệ thống mới nhất (`06/2025 – 12/2026`) về *Multi-Agent Workflows, Intraoperative Copilots, Voice/4D Tool-Use & Evidence Auditing* tại [02_recent_2025_2026_video_agents_and_copilots.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/02_recent_2025_2026_video_agents_and_copilots.md)
  - **31** công trình mới nhất (`06/2025 – 12/2026`) tập trung vào *Long-Horizon Surgical Video Memory, Real-Time Streaming & RL/CoT Reasoning* (**27** bài hiểu video) kèm cầu nối ngắn sang *Surgical VLA* (**4** bài, ~13%) tại [03_recent_2025_2026_memory_reasoning_and_vla.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/03_recent_2025_2026_memory_reasoning_and_vla.md)
  - **9** Surveys/Scoping Reviews + **3** cụm Workshop/Challenge (`AAIM`, `EndoVis`, `MultiBypass`) + **14** Benchmarks & Datasets (4 bộ thuần benchmark độc lập không trùng bảng trên) + **12** Lab/PI lớn tại [04_benchmarks_surveys_labs_and_clinical_translation.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/04_benchmarks_surveys_labs_and_clinical_translation.md)
- **Tỷ lệ xác minh trực tiếp (`browser-verified`):** **100%** đối chiếu nguồn gốc trên `arxiv.org`, `papers.miccai.org`, `openaccess.thecvf.com`, `aclanthology.org`, `ojs.aaai.org`, `ieeexplore.ieee.org`, `science.org`, `pubmed.ncbi.nlm.nih.gov` và `github.com`. *(Đối chiếu cùng bức tranh tổng quát tại [agentic_ai_in_vision/](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/00_overview_and_taxonomy.md).)*

---

## 1. Định nghĩa: Agentic AI trong Surgical Videos khác gì với Surgical VLMs & General Video Agents?

Trong **Surgical Data Science**, **Passive Surgical VLMs** (*Surgical-VQA, SurgicalGPT, SurgVLP, EndoChat*) xử lý một ảnh hoặc một đoạn clip trích mẫu đều theo một lượt truyền thẳng (*single-pass*) để trả lời câu hỏi hoặc nhận diện pha mổ. Ngược lại, một hệ thống **Agentic AI trong Video Phẫu thuật** vận hành như một tác tử nhận thức khép kín gồm 5 năng lực cốt lõi:

1. **Active & Noise-Resilient Perception:** Không xử lý thụ động mọi khung hình giống nhau — tác tử lọc bỏ hàng chục nghìn khung hình nội soi dư thừa (*EndoAgent*, *AdaBIMBA*), phục hồi suy giảm quang học do khói/máu (*SurgVisAgent*), hoặc giữ trạng thái nhân quả thời gian thực (*SurgOnAir*, *EndoMamba*).
2. **Hierarchical Surgical Planning & Reasoning:** Phân rã mục tiêu lâm sàng phức tạp theo cấu trúc phân cấp *Phase → Step → Action Triplet (`<I,V,T>`)* và các khu vực an toàn (*Go Zone* trong *SurGo-R1*, *CVS* trong *CVS Copilot*).
3. **Clinical Tool Orchestration & 3D/4D Grounding:** Tự động gọi công cụ chuyên khoa (phân đoạn MRI/nội soi, tracking dụng cụ, đăng ký 3D tiền–trong mổ, dựng biểu diễn 4D từ video đơn sắc, tra cứu hướng dẫn/EHR qua RAG) — như trong *Surgical AI Copilot*, *MONAI*, *Surg4D* và *SURGENT*.
4. **Long-Horizon Structured Memory:** Duy trì bộ nhớ dài hạn vượt qua ranh giới 30 phút – 6 giờ của ca mổ thông qua vòng lặp đọc–ghi (*SurgVTG*), đồ thị thực thể & thời gian (*MemSurg*, *OR³*, *TopoOR*), hoặc bộ nhớ ưu tiên lịch sử gần (*CSAP-Assist*).
5. **Auditable Verification & Safety Guardrails:** Thực hiện hội chẩn đa tác tử (*SurgRAW*, *CARES*), kiểm định nhất quán ảnh–tri thức & thời gian (*EndoCogniAgent*) và ép qua nút thắt kiểm toán bằng chứng tường minh (*SEAL*) trước khi đưa kết luận cho bác sĩ.

> **Điểm khác biệt cốt lõi so với General Video Agents:** Video web/egocentric đời thường chấp nhận trễ nhiều giây và tỷ lệ ảo giác vừa phải; ngược lại, tác tử video phẫu thuật phải đối mặt với **che khuất/khói/máu**, **độ trễ phòng mổ/xử lý biên (Holoscan/IGX)**, **giao diện rảnh tay/tối giản tránh alert fatigue (*CVS Copilot*, *VISA*)** và yêu cầu **truy vết bằng chứng lâm sàng kiểm toán được (*SEAL*, *SURGENT*)**.

---

## 2. Lộ trình Tiến hóa & Bản đồ Phân loại (2022 – 12/2026)

```mermaid
flowchart LR
    G1["Nền móng VQA & VLP (2022–2024)<br/>Surgical-VQA, Surgical-VQLA,<br/>SurgicalGPT, SurgVLP, SSG-QA,<br/>HecVL, PeskaVLP, LLaVA-Surg, SRT"] --> TP["Khởi phát Surgical Agents (12/2024–05/2025)<br/>SurgBox (IEEE BigData'24),<br/>MONAI Surgical Agent (03/2025),<br/>Surgical AI Copilot (AAAI'26), SurgRAW (RA-L'26),<br/>Zou & Topol (Lancet'25)"]
    TP --> W25["Mở rộng 2025–2026 (MICCAI'25/26, CVPR'26, EMNLP'26, AAAI'27)"]
    W25 --> B1["1. Intraoperative Copilots & Tool-Use<br/>CSAP-Assist, VISA, Surg4D, CVS Copilot,<br/>MedClaw, EndoAgent, Colon-Bench, SURGENT"]
    W25 --> B2["2. Multi-Agent Auditing & Verification<br/>CARES, EndoCogniAgent, SEAL (AAAI'27),<br/>RelConcept-Margin (MICCAI'26)"]
    W25 --> B3["3. Long-Video Memory & Real-Time Streaming<br/>SurgLQA, SurgVTG, SurgOnAir, SurgTEMP,<br/>MemSurg, EndoMamba, StableSPR, RASP"]
    W25 --> B4["4. RL (GRPO) & CoT Surgical Reasoning<br/>Surg-R1, SurGo-R1, SurgCoT (CVPR'26),<br/>VigilSAM3, SurgMind-R1 (EMNLP'26)"]
    W25 --> B5["5. Cầu nối ngắn Embodied Surgical VLA<br/>SRT-H (Science Robotics'25), SurgVIL,<br/>Robotic Ultrasound Agent (MICCAI'26)"]
```

---

## 3. Cấu trúc Bộ Tài liệu trong `surgical_agentic_ai/`

| File | Nội dung chính | Số mục verified |
| --- | --- | --- |
| [00_overview_and_taxonomy.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/00_overview_and_taxonomy.md) | Tổng quan, định nghĩa, lộ trình tiến hóa, Must-Read tracks, Master Index & xu hướng mở | — |
| [01_seminal_and_foundational_works.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/01_seminal_and_foundational_works.md) | Nền móng VQA/VLP (2022–2024) + Những hệ thống Agentic AI đầu tiên trong phẫu thuật (12/2024–05/2025) | **18** mục |
| [02_recent_2025_2026_video_agents_and_copilots.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/02_recent_2025_2026_video_agents_and_copilots.md) | Multi-Agent Workflows, Intraoperative Copilots, Voice/4D Tool-Use, EndoAgent & Evidence Auditing | **16** công trình |
| [03_recent_2025_2026_memory_reasoning_and_vla.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/03_recent_2025_2026_memory_reasoning_and_vla.md) | Long-Horizon Video Memory & Streaming (**20**) + RL/CoT Reasoning (**7**) + Cầu nối ngắn VLA (**4**) | **31** công trình |
| [04_benchmarks_surveys_labs_and_clinical_translation.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/surgical_agentic_ai/04_benchmarks_surveys_labs_and_clinical_translation.md) | Surveys (**9**) + Workshops/Challenges (**3**) + Benchmarks (**14**) + Labs (**12**) + Triển khai lâm sàng | **38** mục |

---

## 4. Lộ trình đọc "Must-Read" Đề xuất

### Track A — Nền móng & Những tác tử Phẫu thuật Đầu tiên (8 bài)
1. `Surgical-VQA` (MICCAI'22) & `SurgVLP` (`arXiv:2307.15220` / MedIA'25) — Khai sinh VQA và tiền huấn luyện từ bài giảng mổ.
2. `SSG-QA / SSG-VQA` (IPCAI'24 Best Paper) & `PeskaVLP` (NeurIPS'24 Spotlight) — Chuẩn hóa scene graph & DTW quy trình.
3. `SurgBox` (IEEE BigData'24, 12/2024) — Cột mốc multi-agent OR sandbox + Surgery Copilot đầu tiên.
4. `Surgical AI Copilot` (AAAI'26) & `SurgRAW` (IEEE RA-L'26) — Hai kiến trúc Planner–Tool Copilot & Multi-Agent CoT/RAG đầu tiên.
5. `NVIDIA MONAI VLM-Surgical-Agent-Framework` (03/2025) & `Zou & Topol` (*The Lancet*, 02/2025) — Chuẩn open-source thực chiến và định nghĩa khái niệm đồng đội agentic.

### Track B — Intraoperative Copilots, Tool-Use & Evidence Auditing (8 bài)
1. `CSAP-Assist` (MICCAI'25) — Đối thoại tác tử trung tâm–dụng cụ + bộ nhớ ưu tiên gần.
2. `CARES` (`arXiv:2508.08764`) & `EndoCogniAgent` (`arXiv:2508.07292`) — Phát hiện lỗi phân tầng rủi ro & kiểm định nhất quán kép.
3. `SEAL` (AAAI 2027 Accepted) — Kiến trúc *Evidence Bottleneck* kiểm toán được cho VideoQA phẫu thuật.
4. `SURGENT` (`arXiv:2612.06609`) — Benchmark chuyên sâu đánh giá Agent gọi 20 công cụ trên video phẫu thuật.
5. `EndoAgent` (IEEE JBHI'26) & `Colon-Bench` (MICCAI'26) — Tác tử lọc thưa–soi sâu & gán nhãn đa tác tử cho nội soi dài.
6. `CVS Copilot` (`arXiv:2606.26886`) & `Surg4D` (`arXiv:2604.00867`) — HMI lấy bác sĩ làm trung tâm & công cụ ngữ nghĩa 4D không cần fine-tune.

### Track C — Long-Horizon Memory, Streaming & RL Reasoning (8 bài)
1. `SurgLQA` (MICCAI'26 Early Accept) & `SurgVTG / HMS-SurgVTG` (MICCAI'26) — Nén bảo toàn thời gian và vòng lặp đọc–ghi xóa cô lập chunk.
2. `SurgOnAir` (MICCAI'26) & `EndoMamba` (MICCAI'25) — Streaming *frame-to-token* không nhìn trước tương lai với *transition tokens*.
3. `MemSurg` (`arXiv:2611.10917`) & `SurgTEMP` (`arXiv:2603.29962`) — Đồ thị bộ nhớ cấu trúc liên kết thời gian + thực thể.
4. `Surg-R1` (`arXiv:2603.12430`) & `SurGo-R1` (`arXiv:2602.21706`) — GRPO phân tầng và suy luận vùng an toàn Go Zone đa lượt.
5. `SurgCoT` (CVPR'26) & `SurgMind-R1` (EMNLP'26) — Benchmark CoT 78K câu & chống sụp đổ suy luận giữ độ trễ thấp (*và đọc lướt thêm `SRT-H` Science Robotics'25 cho hướng VLA*).

---

## 5. Master Index (65 Công trình Lõi + 9 Surveys + 4 Benchmarks Độc lập + 3 Workshops)

| Nhóm / File | Danh sách nhanh (theo thứ tự xuất hiện) |
| --- | --- |
| **Seminal & First Surgical Agents (18)** — `01` | Surgical-VQA, Surgical-VQLA, SurgicalGPT, SurgVLP, SSG-QA/SSG-VQA, HecVL, LLaVA-Surg, PeskaVLP, SRT, EndoChat, SurgBox, Surgical AI Copilot (PitAgent), SurgRAW, MONAI VLM-Surgical-Agent-Framework, AgentPolyp, FUAS-Agents, Zou & Topol (*Lancet*'25), Liawrungrueang (*Neurospine*'25) |
| **Multi-Agent, Copilots & Tool-Use (16)** — `02` | CSAP-Assist, LLM-SAP, Agentic Surgical AI (Style Fingerprinting), SurgVisAgent, CARES, EndoCogniAgent, VISA, Speak-Segment-Track-Navigate, Surg4D, CVS Copilot, MedClaw, Colon-Bench, Agent-Guided Relational Concept Discovery, EndoAgent, SURGENT, SEAL (AAAI'27) |
| **Long-Video Memory & Streaming (20)** — `03 §1` | ReSurgSAM2, SPA, EndoMamba, SurgVidLM, SurgPub-Video/SurgLLaVA-Video, SurgTEMP, SurgLQA, SurgVTG/HMS-SurgVTG, SurgOnAir, SurgMLLM, HyperVLP, OR³, From Perception to Anticipation, RASP, StableSPR, AdaBIMBA, PhaseMamba, TopoOR, OR-Action, MemSurg |
| **RL & CoT Surgical Reasoning (7)** — `03 §2` | Surgery-R1, SurGo-R1, Surg-R1, SurgCoT, RL over Digital Twins, VigilSAM3, SurgMind-R1 |
| **Brief Surgical VLA Bridge (4)** — `03 §3` | SRT-H (*Science Robotics*'25), Robotic Ultrasound Agent (MICCAI'26), SurgVLA-Bench (MICCAI'26), SurgVIL |
| **Surveys & Workshops (9 + 3)** — `04 §1` | Varghese (*Nat Med*'24), Khan (2025), Arboit (2025), Carstens/Maier-Hein (*npj*'25), Kewalramani (*IJS*'26), Rafati Fard/Stoyanov (*npj*'26), Henriques/Navab (*MedIA*'26), Yu (*npj*'26), Huang (2026) · + Workshops/Challenges: AAIM (2025/2026), EndoVis (2025/2026), MultiBypassTriplets2026 |
| **Standalone Benchmarks (4)** + **Cross-Linked (10)** — `04 §2` | *Độc lập:* CholecT50, CholecTrack20, SurgBench, MultiBypass-4C-T40 · *Đi kèm bài trên:* Surgical-VQA, SSG-QA, PitAgent, SurgCoTBench, SurgPub-Video, Colon-Bench, Colon-LQA, SurgCoT, CholeVidQA-32K, SURGENT |

---

## 6. Năm Xu hướng Chủ đạo (2025–2026) & Khoảng trống Nghiên cứu Mở

### 6.1. Xu hướng kỹ thuật nổi bật
1. **Bộ nhớ dài hạn chuyển từ "trượt cửa sổ" sang Read-Write Loop & Đồ thị thực thể:** *SurgVTG*, *MemSurg*, *SurgTEMP* và *OR³* tách bạch trí nhớ gần (*recency*) với liên kết thực thể/digital twin để xuyên suốt ca mổ nhiều giờ.
2. **Streaming nhân quả đúng nghĩa phòng mổ (*On-Air Causal Inference*):** *SurgOnAir* (*transition tokens*), *EndoMamba* và *StableSPR* loại bỏ phụ thuộc khung hình tương lai để đạt độ trễ thời gian thực.
3. **Bùng nổ GRPO / RL có phần thưởng kiểm chứng được cho suy luận & gating:** *Surg-R1*, *SurGo-R1*, *Surgery-R1*, *SurgMind-R1*, *VigilSAM3* và *RL over Digital Twins* chứng minh RL giúp gắn chặt lý giải CoT với tọa độ/vùng an toàn Go Zone hoặc quyết định *Trust/Correct/Reset* bộ nhớ.
4. **Kiểm toán Bằng chứng & Thiết kế Tool-Use trở thành thước đo trung tâm:** *SEAL* (AAAI'27) và *SURGENT* (12/2026) phơi bày rằng nút thắt lớn nhất của các MLLM hiện đại không phải khả năng viết văn bản, mà là tìm đúng bằng chứng bằng công cụ và tự kiểm toán trước khi kết luận.
5. **Chú trọng HMI & Hạ tầng biên thực tế:** Từ *MONAI* (Whisper + Holoscan + vLLM) tới *CVS Copilot* và *VISA*, nghiên cứu đang chuyển từ demo offline sang giao diện rảnh tay, tối giản, chạy cục bộ trong phòng mổ.

### 6.2. Khoảng trống Nghiên cứu Mở
* **Khoảng cách lớn về Tool-Use tự chủ (`SURGENT`):** Tỷ lệ giải quyết đầu-cuối của các agent mạnh nhất trên tác vụ phẫu thuật dùng 20 công cụ mới đạt ~46% (mô hình mở ~31%), trong khi *oracle evidence* đẩy hiệu năng lên +48 điểm — cho thấy còn dư địa rất lớn cho *agentic tool-selection RL* chuyên biệt phẫu thuật.
* **Khái quát hóa đa chuyên khoa & đa bệnh viện:** Phần lớn dữ liệu agentic hiện vẫn xoay quanh nội soi túi mật (`CholecT50/80`) và đại tràng (`REAL-Colon`); cần mở rộng sang nhiều trung tâm và chuyên khoa hơn (*MultiBypass-4C-T40*, *SurgPub-Video*, *SurgCoT*).
* **Thử nghiệm lâm sàng tiến cứu (*Prospective Validation*):** Chưa có tác tử phẫu thuật đa phương thức tự chủ nào chứng minh đầy đủ hiệu quả an toàn qua thử nghiệm lâm sàng ngẫu nhiên đa trung tâm trên người thật — vẫn phụ thuộc mạnh vào kiểm soát *HITL* và hành lang pháp lý.
