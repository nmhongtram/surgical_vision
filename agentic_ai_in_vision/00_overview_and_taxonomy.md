# Tổng quan & Phân loại Survey: Agentic AI in Vision (2022 – 12/2026)

- **Ngày cập nhật & xác minh:** `2026-12-16`
- **Quy mô tổng hợp:** **120 mục duy nhất** (không trùng lặp), gồm:
  - **22** công trình nền tảng & định hình lĩnh vực (2022 – 04/2025) tại [01_seminal_foundational_works.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/01_seminal_foundational_works.md)
  - **62** công trình & hệ thống mới nhất (2025 – 12/2026) chia trên 5 nhánh kỹ thuật tại [02_recent_2025_2026_reasoning_and_video.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/02_recent_2025_2026_reasoning_and_video.md) (**34** bài: **26 Agentic Video Understanding** + 8 *Thinking with Images*) và [03_recent_2025_2026_gui_embodied_and_generation.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/03_recent_2025_2026_gui_embodied_and_generation.md) (**28** bài: 13 GUI/OS + 9 Embodied/3D/VLN + 6 Visual Generation/Multi-Agent)
  - **7** bài Survey chuyên đề, **17** bộ Benchmark mới không trùng bảng (20 tổng bảng Benchmarks) và **12** công trình cầu nối **Medical & Surgical Vision Agents** tại [04_surveys_benchmarks_labs_and_medical_bridge.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/04_surveys_benchmarks_labs_and_medical_bridge.md)
- **Tỷ lệ xác minh trực tiếp (`browser-verified`):** **100%** (toàn bộ bài báo, venue A\*, giải thưởng, tác giả và liên kết đều được đối chiếu trực tiếp từ `arxiv.org`, `openaccess.thecvf.com`, `openreview.net`, `aclanthology.org`, `proceedings.neurips.cc`, `papers.miccai.org`, `github.com` và blog chính thức của các lab).

---

## 1. Định nghĩa: Agentic AI in Vision là gì?

Khác với **Passive Computer Vision** (xử lý 1 khung hình/clip cố định theo 1 lượt truyền thẳng để xuất nhãn/box/mask) và **Standard Monolithic VLMs** (nén ảnh/video vào ngữ cảnh tĩnh rồi sinh văn bản tự hồi quy), một hệ thống **Agentic Vision** vận hành như một **tác tử nhận thức khép kín** gồm 5 thành phần cốt lõi:

1. **Active Perception:** Không tiếp nhận pixel thụ động — tác tử quyết định *xem vùng nào*, *ở độ phân giải nào*, *vào thời điểm nào* và *tần số FPS bao nhiêu* (zoom/crop ảnh, tìm đoạn video, xoay/chọn góc nhìn 3D tiếp theo).
2. **Planning & Reasoning:** Phân rã câu hỏi/mục tiêu phức tạp thành các bước con, lập giả thuyết kiểm chứng và điều phối hành động trong chuỗi suy luận đa phương thức (*Visual CoT*).
3. **Visual Action & Tool Execution:** Thực thi hành động qua công cụ (gọi VFM chuyên biệt, sinh và chạy mã Python xử lý ảnh/cắt video, thao tác chuột/bàn phím trên GUI, hoặc điều khiển robot vật lý).
4. **Structured Multimodal Memory:** Duy trì bộ nhớ làm việc ngắn hạn (*working / KV-cache memory*) và bộ nhớ dài hạn (*episodic event graphs, semantic entity graphs, visual memory*) vượt qua giới hạn cửa sổ ngữ cảnh.
5. **Observation, Verification & Self-Correction:** Quan sát kết quả trả về từ công cụ/môi trường, kiểm chứng chéo lại pixel/khung hình gốc để sửa sai trước khi kết luận.

---

## 2. Lộ trình Tiến hóa & Bản đồ Phân loại (2022 – 12/2026)

```mermaid
flowchart LR
    P0["Tiền đề (2022–05/2023)<br/>ReAct, Socratic Models,<br/>Code as Policies"] --> W1["Làn sóng 1 (2023)<br/>Visual Programming & Tool Routing<br/>VisProg (CVPR'23 Best Paper),<br/>ViperGPT, Visual ChatGPT, HuggingGPT"]
    W1 --> W2["Làn sóng 2 (2024–03/2025)<br/>Active Search, Sketchpad & Domain Agents<br/>V*/SEAL, Visual Sketchpad, SoM,<br/>VideoAgent, VideoTree, CogAgent, OSWorld"]
    W2 --> TP["Bước ngoặt (04/2025)<br/>Native RL 'Thinking with Images'<br/>OpenAI o3 / o4-mini"]
    TP --> W3["Làn sóng 3 (06/2025–12/2026)<br/>End-to-End RL & Agentic Systems (A*)"]
    W3 --> B1["★ TRỌNG TÂM: Agentic Video Understanding<br/>Active Search, Multimodal Memory,<br/>Video RL, Streaming, Multi-Agent"]
    W3 --> B2["Thinking with Images & Active Perception<br/>DeepEyes, Pixel Reasoner, SenseSearch, NV-CoT"]
    W3 --> B3["Visual GUI & Computer-Use Agents<br/>UI-TARS-2, Agent S3, GUI-Actor, CUA"]
    W3 --> B4["Embodied, Spatial/3D & VLN Agents<br/>AgentVLN, GR00T, Gemini Robotics, SAGE 3D"]
    W3 --> B5["Agentic Visual Gen & Multi-Agent<br/>MIRA, EvoGraph-R1, CVPR'26 A4VM"]
```

---

## 3. Cấu trúc Bộ tài liệu Survey trong `agentic_ai_in_vision/`

| File | Nội dung chính | Số mục verified |
| --- | --- | --- |
| [00_overview_and_taxonomy.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/00_overview_and_taxonomy.md) | Tổng quan, định nghĩa, taxonomy, lộ trình đọc Must-Read, Master Index & thách thức mở | — |
| [01_seminal_foundational_works.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/01_seminal_foundational_works.md) | Các nghiên cứu đầu tiên & cột mốc định hình lĩnh vực (2022 – 04/2025) | **22** công trình |
| [02_recent_2025_2026_reasoning_and_video.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/02_recent_2025_2026_reasoning_and_video.md) | **(Trọng tâm)** Agentic Video Understanding & Multimodal Memory (**26** bài) + Native "Thinking with Images" (**8** bài) | **34** công trình |
| [03_recent_2025_2026_gui_embodied_and_generation.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/03_recent_2025_2026_gui_embodied_and_generation.md) | Visual GUI/OS (13) + Embodied/3D/VLN (9) + Agentic Visual Generation/Multi-Agent (6) | **28** công trình |
| [04_surveys_benchmarks_labs_and_medical_bridge.md](file:///home/tram/Documents/AIO/AIO_Research/SurgicalVision/agentic_ai_in_vision/04_surveys_benchmarks_labs_and_medical_bridge.md) | Surveys (7) + Benchmarks (20, gồm 11 Video) + Bản đồ Labs/PI + Cầu nối Medical/Surgical Vision (12) | **30+** mục |

---

## 4. Lộ trình đọc "Must-Read" Đề xuất

### 4.1. Chuyên đề Trọng tâm: Agentic Video Understanding (2024 – 2026)

Nếu chỉ đọc **12 công trình** để nắm trọn bức tranh nghiên cứu hiện đại về **Agentic Video Understanding**:
1. **Nền móng (2024–CVPR'25):** `VideoAgent` (Stanford, ECCV'24) · `VideoAgent` (BIGAI/PKU, ECCV'24) · `VideoTree` (UNC, CVPR'25).
2. **Active Search & Production (2025–2026):** `DVD` (Microsoft, NeurIPS'25) · `VideoSeek` (AMD/Rochester, CVPR'26) · `Agentic Video Understanding with Gemini` (Google DeepMind, 09/2026).
3. **Multimodal Long-Term Memory (2026):** `M3-Agent` (ByteDance Seed, ICLR'26) · `WorldMM` (KAIST/NTU, CVPR'26 Highlight) · `EGAgent` (Meta/UW–Madison, ACL'26).
4. **RL & Streaming Real-Time (2025–2026):** `Video-R1` (NeurIPS'25) · `LongVT` (CVPR'26) · `FluxMem` / `WeaveTime` (CVPR'26) / `ActiveForager` (11/2026).

### 4.2. Top 10 Công trình Nền tảng Định hình Toàn lĩnh vực (2022 – 04/2025)
1. `ReAct` (ICLR'23 Top 5%) · 2. `VisProg` (CVPR'23 Best Paper) · 3. `ViperGPT` (ICCV'23) · 4. `Visual ChatGPT` & `MM-REACT` (MS, 2023) · 5. `HuggingGPT` (NeurIPS'23) · 6. `V* / SEAL` (CVPR'24) · 7. `Set-of-Mark` (2023) & `Visual Sketchpad` (NeurIPS'24) · 8. `CogAgent` (CVPR'24 Highlight) · 9. `OSWorld` (NeurIPS'24) · 10. `OpenAI o3/o4-mini Thinking with images` (04/2025).

### 4.3. Top 10 Công trình Mới nhất (06/2025 – 12/2026) trên Các nhánh Còn lại
1. `Pixel Reasoner` (NeurIPS'25) · 2. `DeepEyes` (ICLR'26) · 3. `TreeVGR` (ICLR'26) · 4. `SenseSearch` (CVPR'26 Highlight) · 5. `NV-CoT` (NeurIPS'26 Oral, Top 0.4%) · 6. `Agentic Vision in Gemini 3 Flash` (DeepMind, 01/2026) · 7. `UI-TARS-2` (ByteDance Seed, 09/2025) & `Agent S3` (TMLR'26) · 8. `GUI-Actor` (NeurIPS'25) · 9. `AgentVLN` (ECCV'26) & `SAGE 3D` (CVPR'26) · 10. `MIRA` (CVPR'26 Findings).

---

## 5. Master Index (84 Công trình Cốt lõi + 7 Surveys + 12 Medical Bridge)

| Nhóm / File | Danh sách nhanh (theo thứ tự xuất hiện) |
| --- | --- |
| **Seminal Works (22)** — `01` | ReAct, Socratic Models, Code as Policies, VisProg, ViperGPT, Visual ChatGPT, MM-REACT, HuggingGPT, Chameleon, Set-of-Mark, V\*/SEAL, CogAgent, VisualWebArena, LLaVA-Plus, VideoAgent (Stanford), VideoAgent (BIGAI), LLoVi, Visual Sketchpad, OSWorld, VideoTree, DrVideo, OpenAI o3/o4-mini |
| **Agentic Video Understanding (26)** — `02 §1` | ReKV, VCA, Video-R1, DVD, LongVILA-R1, StreamBridge, ReAgent-V, M3-Agent, WorldMM, VideoSeek, VideoARM, LongVideo-R1, SAGE (Video), LongVT, VideoHV-Agent, SVAgent, FluxMem, WeaveTime, EGAgent, Gemini Agentic Video, VideoAgent (EMNLP'26), VideoExplorer, Video-EM, StreamAgent, ActiveForager, BiFocal |
| **Thinking with Images (8)** — `02 §2` | Pixel Reasoner, DeepEyes, TreeVGR, VTool-R1, Thyme, Agentic Vision in Gemini 3 Flash, SenseSearch, NV-CoT |
| **GUI / Computer-Use (13)** — `03 §1` | OpenAI Operator/CUA/ChatGPT Agent, Anthropic Computer Use, Project Mariner/Gemini CUA, UGround (GUI), OS-Atlas, Aguvis, UI-TARS & UI-TARS-2, UI-R1, GUI-Actor, Agent S2 & S3, HiconAgent, MMBench-GUI, ScreenCoder |
| **Embodied / 3D / VLN (9)** — `03 §2` | NVIDIA GR00T N1/N1.5, NVIDIA Cosmos/Cosmos 3, Gemini Robotics 1.0/1.5/2.5, Physical Intelligence π₀.₅, AgentVLN, SAGE (3D), AREA3D, CoSMo3D, NOOA |
| **Visual Generation & Multi-Agent (6)** — `03 §3` | Thinking with Generated Images, MIRA, EvoGraph-R1, UGround (Unrolled Transformers), Consensus Matrix, StoryNodes |
| **Surveys (7)** — `04 §1` | Agentic Video Understanding Survey (DICTA'26), Visual Reasoning in Foundation Models, Survey on Agentic MLLMs, Thinking with Images Survey, Agentic AIGC Survey, Video Understanding With LLMs (TCSVT'25), MAS for Audio-Visual Survey |
| **Medical & Surgical Bridge (12)** — `04 §4` | CSAP-Assist (MICCAI'25), SurgVisAgent, CARES, EndoCogniAgent, Surgical AI Copilot (AAAI'26), SurgRAW (RA-L'26), MMedAgent-RL (ICLR'26), MedAgent-Pro (ICLR'26), Colon-Bench (MICCAI'26), EndoAgent (JBHI'26), SEAL Surgical (AAAI'27 acc.), SURGENT |

---

## 6. Xu hướng Chủ đạo (2025–2026) & Khoảng trống Nghiên cứu Mở

### 6.1. Năm xu hướng kỹ thuật chủ đạo
1. **Từ Prompted Tool Wrappers → End-to-End RL Native Tool Use:** Mô hình tự học khi nào nên phóng to, tua video, cắt đoạn hay giữ nguyên ngữ cảnh qua GRPO/RLVR mà không phụ thuộc kịch bản prompt cứng (*DeepEyes*, *Pixel Reasoner*, *LongVT*, *LongVideo-R1*, *UI-TARS-2*).
2. **Đa dạng hóa Bộ nhớ Thị giác Đa phương thức:** Thay vì tóm tắt văn bản thuần gây mất chi tiết, các kiến trúc mới tách bạch bộ nhớ sự kiện, đồ thị thực thể và embedding/frame gốc (*WorldMM*, *M3-Agent*, *EGAgent*, *FluxMem*).
3. **Thoát khỏi nút thắt token tọa độ văn bản rời rạc:** Chuyển sang đầu attention không tọa độ (*GUI-Actor*) hoặc chính sách liên tục Gaussian/Laplace (*NV-CoT*).
4. **Chuẩn hóa Code-Execution Loop trong sản phẩm thương mại:** Cả OpenAI `o3` và Google DeepMind (`Agentic Vision in Gemini 3 Flash`, `Agentic Video in Gemini`) đều dùng vòng lặp sinh & chạy mã/tool làm cơ chế suy luận thị giác mặc định.
5. **Streaming & Anticipatory Perception:** Tác tử video chuyển từ xử lý offline sang chạy trên luồng live, biết *chờ* khung hình tương lai hoặc chỉ truy xuất KV-cache khi entropy bất định vượt ngưỡng (*WeaveTime*, *ActiveForager*, *FluxMem*).

### 6.2. Khoảng trống Nghiên cứu Mở (Open Challenges)
* **Đánh đổi Độ trễ – Chi phí – Độ chính xác trong Video Streaming:** Các vòng lặp nhiều lượt (5–20 turns) vẫn quá chậm cho các tác vụ thời gian thực (phẫu thuật hỗ trợ trực tiếp, robot, kính thông minh); cần các chính sách *early-halting* và *entropy gating* hiệu quả hơn.
* **Chứng cứ minh bạch & Chống tích lũy lỗi (*Error Accumulation*):** Khi bộ nhớ video tự cập nhật qua hàng nghìn bước, một ghi chú sai lệch sớm có thể đầu độc toàn bộ suy luận sau đó (*BiFocal*, *EndoCogniAgent* mới chạm tới phần đầu bài toán).
* **Khoảng cách Sim-to-Real & Dữ liệu chuyên biệt (Y tế/Phẫu thuật):** Hầu hết tác tử hiện nay tối ưu trên video web/egocentric đời thường; chuyển giao sang miền yêu cầu độ an toàn cực cao như phẫu thuật nội soi đòi hỏi *evidence bottleneck* kiểm toán được và dữ liệu chuỗi hành động lâm sàng chuẩn hóa.
