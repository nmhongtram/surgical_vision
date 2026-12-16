# Surveys, Benchmarks, Bản đồ Labs/Tác giả & Cầu nối Medical/Surgical Vision Agents (2025 – 2026)

Tài liệu này tổng hợp hệ sinh thái hỗ trợ nghiên cứu **Agentic AI in Vision** tính đến `2026-12-16`: (1) các bài Survey & Awesome-list mới nhất, (2) hệ thống **Benchmarks chuẩn hóa** (đặt trọng tâm vào **Agentic Video Understanding**), (3) bản đồ các **Lab lớn & Nhân vật tên tuổi**, và (4) **cầu nối ứng dụng sang Medical & Surgical Vision Agents** (tổng hợp thuần túy từ các công bố học thuật bên ngoài đã xác minh `browser-verified`).

---

## Phần 1: Các bài Survey & Kho Awesome-List Cập nhật nhất (2025 – 2026)

| # | Title | Date & Venue | Authors & Labs | Scope & Taxonomy | Paper / GitHub Links | Verification |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **Agentic Video Understanding: A Survey** | Sep–Oct 2026 · **DICTA 2026 (Accepted)** | Xinyu Deng, Siwen Luo, Daochang Liu (UWA) | Khảo sát **94** phương pháp Video Agent; phân loại 4 không gian trạng thái (P-I Bag of Frames → P-IV World State) và ánh xạ thách thức–thiết kế (context bottleneck, evidence sparsity, temporal causality). | [arXiv:2609.31713](https://arxiv.org/abs/2609.31713) · [GitHub](https://github.com/DXY0711/Awesome-Agentic-Video-Understanding) | `browser-verified` |
| 2 | **Visual Reasoning in Foundation Models: A Unified Decision-Theoretic Framework...** | Dec 12, 2026 · **arXiv preprint** | Xu Lin, Yong Liu et al. (RUC, Tencent, CAS/SIAT, Shenzhen Univ.) | Đề xuất khung lý thuyết quyết định thống nhất cho visual reasoning, agentic vision, video reasoning, RLVR và duy trì kho giấy tờ đồng bộ hàng ngày. | [arXiv:2612.20089](https://arxiv.org/abs/2612.20089) · [GitHub](https://github.com/isLinXu/awesome-visual-reasoning) | `browser-verified` |
| 3 | **A Survey on Agentic Multimodal Large Language Models** | Oct 13, 2025 · **arXiv preprint** | Huanjin Yao, Jiaxing Huang, Guanbin Li, Dacheng Tao et al. (NTU, CUHK-SZ, SYSU, CityU HK) | Tổ chức Agentic MLLMs theo 3 trụ cột: *Internal Intelligence* (planning, memory, reflection), *External Tool Invocation*, và *Environment Interaction*. | [arXiv:2510.10991](https://arxiv.org/abs/2510.10991) · [GitHub](https://github.com/HJYao00/Awesome-Agentic-MLLMs) | `browser-verified` |
| 4 | **Thinking with Images for Multimodal Reasoning: Foundations, Methods, and Future Frontiers** | Jun–Jul 2025 · **arXiv preprint** | Zhaochen Su, Zhengyuan Yang, Linjie Li, Heng Ji, Junxian He, Yi R. Fung et al. (HKUST, UNC, Microsoft, CUHK, UIUC) | Phân loại lộ trình tiến hóa 3 pha: *(1) Tool-Driven Visual Exploration*, *(2) Programmatic Visual Manipulation*, *(3) Intrinsic Visual Imagination*. | [arXiv:2506.23918](https://arxiv.org/abs/2506.23918) · [GitHub](https://github.com/zhaochen0110/Awesome_Think_With_Images) | `browser-verified` |
| 5 | **Agentic AIGC: A Survey of Visual Generation Agents** | Sep 2, 2026 · **Preprints.org** | Zihan Xing, Zhou Zhao, Shengyu Zhang, Fei Wu et al. (AI4GC Lab ZJU, HKUST, Cornell) | Theo dõi **389** công trình qua ảnh, video, 3D/CAD/world, UI/Web và tài liệu với thang tự chủ **5 cấp (L1–L5)**. | [DOI](https://doi.org/10.20944/preprints202609.0173.v1) · [GitHub](https://github.com/xzhxjc/Agentic-AIGC-A-Survey-of-Visual-Generation-Agents) | `browser-verified` |
| 6 | **Video Understanding With Large Language Models: A Survey** | May 2025 · **IEEE TCSVT** | Yunlong Tang et al. (Univ. of Rochester, SUSTech, HKU) | Tổng quan có hệ thống về Video-LLMs (nền tảng cho giai đoạn chuyển sang Video Agents). | [arXiv:2312.17432](https://arxiv.org/abs/2312.17432) · [DOI](https://doi.org/10.1109/tcsvt.2025.3566695) | `browser-verified` |
| 7 | **A Comprehensive Survey on Multi-Agent Systems for Audio-Visual Generation and Understanding** | Dec 15, 2025 · **TechRxiv** | Wentao Lei et al. | Khảo sát hệ đa tác tử (MAS) phối hợp xử lý và sinh nội dung nghe–nhìn (audio-visual). | [DOI](https://doi.org/10.36227/techrxiv.176583352.26143196/v1) | `browser-verified` |

---

## Phần 2: Hệ thống Benchmarks chuẩn hóa cho Agentic Vision

### 2.1. Trọng tâm: Benchmarks cho Agentic Video Understanding

Khác với đánh giá clip ngắn truyền thống, **Agentic Video Understanding** đòi hỏi bộ kiểm thử ở 4 chiều năng lực: **(1) Video siêu dài (hàng giờ)** buộc tác tử phải tìm kiếm chủ động; **(2) Luồng video thời gian thực (Streaming/Online)** đòi hỏi bộ nhớ động và quyết định *Wait vs. Answer*; **(3) Trí tuệ không gian–thời gian 3D (Spatial-Temporal)**; và **(4) Tiếp thu tri thức chuyên sâu**.

| # | Benchmark | Venue & Date | Authors & Labs | Focus / Horizon | Key Evaluation Dimensions | Canonical Links | Verification |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **EgoSchema** | **NeurIPS 2023** | Karttikeya Mangalam et al. (UC Berkeley) | Very Long-Form Egocentric (3 phút, câu hỏi chứng nhận tầm xa) | Chẩn đoán khả năng tổng hợp chứng cứ thời gian thực sự thay vì đoán từ 1 khung hình (*temporal certificate*). | [arXiv:2308.09126](https://arxiv.org/abs/2308.09126) | `browser-verified` |
| 2 | **HourVideo** | **NeurIPS 2024** | Keshigeyan Chandrasegaran et al. (Stanford Univ.) | 1-Hour Egocentric Video (20–120 phút) | Kiểm thử tóm tắt, theo dõi đối tượng, điều hướng không gian và suy luận dài hạn trên video góc nhìn thứ nhất. | [arXiv:2411.04998](https://arxiv.org/abs/2411.04998) | `browser-verified` |
| 3 | **LongVideoBench** | **NeurIPS 2024** | Haoning Wu et al. (Rhymes AI) | Long-Context Interleaved Video-Language (tới 1 giờ) | Đánh giá truy xuất và suy luận đa bước trên câu hỏi cần định vị ngữ cảnh chèn giữa video–text. | [arXiv:2407.15754](https://arxiv.org/abs/2407.15754) | `browser-verified` |
| 4 | **Video-MME** | **CVPR 2025** | Chaoyou Fu et al. (NJU, XMU, HKU, PKU, CUHK, ECNU, CASIA) | Toàn diện đa miền (Short/Medium/Long tới 60 phút, w/ & w/o subtitles) | Benchmark chuẩn phổ biến nhất cho cả Video-LLMs và Video Agents (đặc biệt nhánh **Long**). | [arXiv:2405.21075](https://arxiv.org/abs/2405.21075) | `browser-verified` |
| 5 | **MLVU** | **CVPR 2025** | Junjie Zhou et al. (BUPT, BAAI, SJTU, ZJU, PKU) | Multi-Task Long Video (3 phút – >2 giờ) | Kết hợp QA tổng thể, tìm kiếm kim trong đống cỏ (*needle-in-a-haystack*), tóm tắt và phân tích hành động. | [arXiv:2406.04264](https://arxiv.org/abs/2406.04264) | `browser-verified` |
| 6 | **OVO-Bench** | **CVPR 2025** | Joeunn Li et al. (Shanghai AI Lab, Beihang, Tsinghua, CUHK) | **Online / Streaming Video Understanding** | Đánh giá nhận thức thời gian thực theo đúng mốc timestamp đặt câu hỏi: *Backward Tracing*, *Real-Time Visual Perception*, *Forward Active Responding*. | [arXiv:2501.05510](https://arxiv.org/abs/2501.05510) | `browser-verified` |
| 7 | **VSI-Bench** | **CVPR 2025** | Jihan Yang, Saining Xie et al. (NYU, Yale, Stanford) | **Visual-Spatial Intelligence** từ video egocentric trong nhà | Đo lường khả năng xây dựng *cognitive map* không gian 3D, ước lượng khoảng cách, hướng và bố cục qua video. | [arXiv:2412.14171](https://arxiv.org/abs/2412.14171) | `browser-verified` |
| 8 | **LVBench** | **ICCV 2025** | Weihan Wang et al. (Zhipu AI, Tsinghua) | **Extreme Long Video** (trung bình >1 giờ) | Kiểm tra trí nhớ dài hạn và trích xuất thông tin thưa trên các video cực dài (thước đo chính của DVD, VideoSeek, WorldMM, LongVideo-R1). | [arXiv:2406.08035](https://arxiv.org/abs/2406.08035) | `browser-verified` |
| 9 | **StreamingBench** | **ICASSP 2026** | Junming Lin et al. (BUPT, Tsinghua, XJTU) | **Real-Time Streaming Video** | Kiểm thử hiểu thị giác thời gian thực, đa nguồn (omni-source) và nhận thức ngữ cảnh liên tục trên luồng video. | [arXiv:2411.03628](https://arxiv.org/abs/2411.03628) | `browser-verified` |
| 10 | **Video-MMMU** | **ACL 2026 (Main)** | Kairui Hu et al. (S-Lab NTU, CMU) | Multi-Discipline Professional Knowledge Acquisition | Kiểm thử 3 nấc nhận thức (*Perception → Comprehension → Adaptation*) khi tác tử học kiến thức chuyên ngành từ bài giảng video. | [arXiv:2501.13826](https://arxiv.org/abs/2501.13826) | `browser-verified` |
| 11 | **M3-Bench / SAGE-Bench / VideoSIAH** | **ICLR 2026** (`M3`) & **CVPR 2026** (`SAGE`, `VideoSIAH`) | ByteDance Seed · AllenAI/UW · NTU/EvolvingLMMs-Lab | Agentic Long-Term Memory & Native Tool Benchmarks | `M3-Bench` (100 robot + 920 web videos kèm audio/entity); `SAGE-Bench` (>700s avg); `VideoSIAH` (1,280 QA kiểm thử *think-with-video tool calling*). | [M3-Agent](https://arxiv.org/abs/2508.09736) · [SAGE](https://arxiv.org/abs/2512.13874) · [LongVT](https://arxiv.org/abs/2511.20785) | `browser-verified` |

### 2.2. Benchmarks cho Active High-Res Perception & Visual Tool Reasoning

| Benchmark | Venue | Authors & Labs | Focus | Link | Verification |
| --- | --- | --- | --- | --- | --- |
| **V\* Bench** | **CVPR 2024** | Penghao Wu, Saining Xie (UCSD, NYU) | Tìm kiếm thuộc tính và quan hệ không gian của vật thể siêu nhỏ trong ảnh độ phân giải cao. | [arXiv:2312.14135](https://arxiv.org/abs/2312.14135) | `browser-verified` |
| **HR-Bench** | **AAAI 2025** | Wenbin Wang, Dacheng Tao et al. (Wuhan, USyd, NTU) | Đánh giá nhận thức ảnh siêu phân giải (4K/8K) cho MLLMs. | [arXiv:2408.15556](https://arxiv.org/abs/2408.15556) | `browser-verified` |
| **VisualAgentBench** | **ICLR 2025** | Xiao Liu et al. (Tsinghua, ZJU, OSU) | Chuẩn đánh giá LMM đóng vai trò tác tử thị giác đa miền (Embodied, GUI, Visual Design). | [arXiv:2408.06327](https://arxiv.org/abs/2408.06327) | `browser-verified` |
| **TreeBench** | **ICLR 2026** | Haochen Wang et al. (CASIA, UCAS, ByteDance) | 405 mẫu chẩn đoán suy luận bậc hai kèm truy vết bằng chứng bounding-box (kiểm thử OpenAI o3 & RL models). | [arXiv:2507.07999](https://arxiv.org/abs/2507.07999) | `browser-verified` |

### 2.3. Benchmarks cho Visual GUI / Computer-Use Agents

| Benchmark | Venue | Authors & Labs | Focus | Link | Verification |
| --- | --- | --- | --- | --- | --- |
| **VisualWebArena** | **ACL 2024** | Jing Yu Koh, Graham Neubig, Daniel Fried et al. (CMU) | Tác vụ điều hướng web thực tế đòi hỏi nhận thức thị giác & SoM. | [arXiv:2401.13649](https://arxiv.org/abs/2401.13649) | `browser-verified` |
| **OSWorld** | **NeurIPS 2024** | Tianbao Xie, Tao Yu et al. (HKU, Salesforce, CMU, Waterloo) | 369 tác vụ mở trên môi trường OS thực (Ubuntu/Windows/macOS) chấm theo trạng thái thực thi. | [arXiv:2404.07972](https://arxiv.org/abs/2404.07972) | `browser-verified` |
| **AndroidWorld** | **ICLR 2025** | Christopher Rawles et al. (Google DeepMind) | Môi trường động đánh giá tác tử tự chủ trên hệ điều hành Android. | [arXiv:2405.14573](https://arxiv.org/abs/2405.14573) | `browser-verified` |
| **ScreenSpot-Pro** | **ACM MM 2025** | Kaixin Li, Tat-Seng Chua et al. (NUS, ECNU, HKBU) | Neo tọa độ GUI trên phần mềm chuyên nghiệp độ phân giải cao đa ngành. | [arXiv:2504.07981](https://arxiv.org/abs/2504.07981) | `browser-verified` |
| **MMBench-GUI** | **CVPR 2026** | Xuehui Wang, Jifeng Dai, Wenhai Wang et al. | Đánh giá phân tầng trên 6 nền tảng với thước đo hiệu quả–chất lượng (EQA). | [CVPR Open Access](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_MMBench-GUI_A_Unified_Hierarchical_Evaluation_Framework_for_Multi-Platform_GUI_Agents_CVPR_2026_paper.html) | `browser-verified` |

---

## Phần 3: Bản đồ các Phòng Lab lớn & Nhân vật Tên tuổi (2025 – 2026)

| Lab / Tổ chức | Nhân vật tiêu biểu (PI / Senior Leads) | Hướng đi đặc trưng trong Agentic Vision | Các công trình dấu ấn (2023–2026) |
| --- | --- | --- | --- |
| **OpenAI** | — | RL test-time *"Thinking with Images"* và CUA thống nhất | `o3 / o4-mini Thinking with images` (04/2025), `Operator / CUA / ChatGPT Agent` (2025) |
| **Google DeepMind** | Rohan Doshi, Andy Zeng, Pete Florence, Gemini Robotics Team | Agentic Vision/Video qua thực thi mã trong Gemini; AndroidWorld; Embodied VLA | `Socratic Models`, `Code as Policies`, `AndroidWorld`, `Project Mariner / Gemini CUA`, `Agentic Vision & Video in Gemini` (2026), `Gemini Robotics 1.0–2.5` |
| **Allen Institute for AI (AI2) & UW** | Aniruddha Kembhavi, Ranjay Krishna, Luke Zettlemoyer, Noah A. Smith | Khai sinh Visual Programming, Visual Sketchpad & Any-Horizon Video RL | `VisProg` (CVPR'23 Best Paper), `Visual Sketchpad` (NeurIPS'24), `SAGE` (CVPR'26) |
| **Stanford Univ. & NYU & Columbia** | Serena Yeung-Levy, Fei-Fei Li, Saining Xie, Carl Vondrick, Shuran Song | VideoAgent, Active Visual Search, VSI-Bench, Python Vision Execution, 3D Scenes | `ViperGPT` (ICCV'23), `V*/SEAL` (CVPR'24), `VideoAgent` (ECCV'24), `HourVideo` (NeurIPS'24), `VSI-Bench` (CVPR'25), `SAGE 3D` (CVPR'26) |
| **UNC Chapel Hill** | Mohit Bansal, Gedas Bertasius, Huaxiu Yao | Trụ cột **Agentic Video Understanding** (cây phân cấp, reward-driven multi-agent) | `LLoVi` (EMNLP'24), `VideoTree` (CVPR'25), `ReAgent-V` (NeurIPS'25), `MMedAgent-RL` (ICLR'26) |
| **Microsoft Research (Redmond & Asia)** | Jianfeng Gao, Chunyuan Li, Lijuan Wang, Nan Duan, Zhengyuan Yang | Tool-augmented VLMs, Set-of-Mark, Deep Video Discovery, GUI Grounding | `Visual ChatGPT`, `MM-REACT`, `HuggingGPT`, `Chameleon`, `SoM`, `LLaVA-Plus`, `DVD` (NeurIPS'25), `GUI-Actor` (NeurIPS'25) |
| **ByteDance Seed** | Guang Shi, Yujia Qin, Hang Li, Xiangtai Li | Long-Term Multimodal Memory (`M3-Agent`), Native Multi-Turn RL GUI (`UI-TARS`), `TreeVGR` | `UI-TARS / UI-TARS-2` (2025), `M3-Agent` (ICLR'26), `TreeVGR / TreeBench` (ICLR'26) |
| **NVIDIA Research** | Linxi "Jim" Fan, Yuke Zhu, Ming-Yu Liu, Yukang Chen | Scaling Long-Video RL, Physical AI World Models, Humanoid VLA, 3D Scene Agents, OO Agents | `LongVILA-R1` (NeurIPS'25), `GR00T N1/N1.5` (2025), `Cosmos 1–3` (2025–2026), `SAGE 3D` (CVPR'26), `NOOA` (2026) |
| **CUHK / Shanghai AI Lab / HKU / Tsinghua** | Xiangyu Yue, Dahua Lin, Yu Qiao, Jie Tang, Tao Yu, Ziwei Liu | `Video-R1`, `SenseSearch`, `OSWorld/OS-Atlas/Aguvis`, `CogAgent`, `LongVT`, `EvoGraph-R1` | `CogAgent` (CVPR'24), `OSWorld` (NeurIPS'24), `OS-Atlas` (ICLR'25), `Aguvis` (ICML'25), `Video-R1` (NeurIPS'25), `SenseSearch` & `LongVT` (CVPR'26) |
| **Meta Reality Labs / UW–Madison** | Yong Jae Lee, Hyo Jin Kim, Arka Sadhu | Egocentric Very-Long Video Agents với Entity Scene Graph | `EGAgent` (ACL 2026 Main) |
| **KAIST / NTU Singapore** | Sung Ju Hwang, Jaehong Yoon, Hanwang Zhang | Dynamic Multimodal Memory Video Agents (`WorldMM`) & Continuous Action RL (`NV-CoT`) | `WorldMM` (CVPR'26 Highlight), `NV-CoT` (NeurIPS'26 Oral) |
| **Physical Intelligence** | Chelsea Finn, Sergey Levine, Karol Hausman, Kevin Black | Open-World Hierarchical VLA | `π₀.₅` (`pi0.5`, 2025) |

---

## Phần 4: Cầu nối sang Medical & Surgical Vision Agents (2025 – 2026)

Trong y khoa và **thị giác phẫu thuật (Surgical Vision)**, video nội soi/robot thường kéo dài hàng giờ, nhiều khói/máu/che khuất và đòi hỏi độ tin cậy giải thích được cao — biến lĩnh vực này thành điểm ứng dụng tự nhiên cho hai mũi nhọn của Agentic Vision: **Agentic Video Understanding** và **Closed-Loop Tool-Use Validation**. Dưới đây là tổng hợp các công trình công bố bên ngoài (2025–2026) đã được xác minh:

| # | System | Date & Venue | Authors & Labs | Architectural Bridge to General Agentic Vision | Paper Links | Verification |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **CSAP-Assist** | 2025 · **MICCAI 2025** | Jie Zhang, Mengya Xu, Qi Dou et al. (CUHK) | **Recency-Centric Focus Memory + Hybrid Multi-Agent Dialogue** giữa central planner và local instrument agents cho lập kế hoạch hành động phẫu thuật. | [MICCAI 2025](https://papers.miccai.org/miccai-2025/0199-Paper0427.html) | `browser-verified` |
| 2 | **SurgVisAgent** | Jul 2025 · **arXiv preprint** | Zeyu Lei, Zhen Chen et al. (UCAS, Xiaomi, CASIA) | **Tool-Orchestrated Visual Enhancement:** MLLM agent tự phân loại mức độ suy giảm ảnh nội soi (khói, tối, chói, mờ) và gọi chuyên gia tăng cường ảnh tương ứng. | [arXiv:2507.02252](https://arxiv.org/abs/2507.02252) | `browser-verified` |
| 3 | **CARES** | Aug 2025 · **arXiv preprint** | Chang Han Low, Danail Stoyanov, Evangelos B. Mazomenos, Yueming Jin et al. (NUS, UCL) | **Multi-Agent Risk-Aware Routing:** Phân rã phát hiện lỗi phẫu thuật zero-shot qua 3 tác tử CoT chuyên về *thời gian*, *không gian* và *quy trình*. | [arXiv:2508.08764](https://arxiv.org/abs/2508.08764) | `browser-verified` |
| 4 | **EndoCogniAgent** | Aug 2025 – Sep 2026 · **arXiv preprint** | Yi Tang, Guang-Quan Zhou et al. (Southeast Univ., CUHK) | **Closed-Loop Self-Consistency Validation:** Bộ lập kế hoạch chẩn đoán nội soi kết hợp kiểm định nhất quán ảnh–tri thức và nhất quán thời gian trước khi chốt bằng chứng. | [arXiv:2508.07292](https://arxiv.org/abs/2508.07292) | `browser-verified` |
| 5 | **Surgical AI Copilot** | 2026 · **AAAI 2026** | Jiayuan Huang, Danail Stoyanov, Hani Marcus et al. (KCL, UCL, NHNN) | Lập kế hoạch và điều phối workflow công cụ trong mổ tuyến yên (phân đoạn MRI/nội soi, chồng ảnh 3D, theo dõi dụng cụ, VQA). | [arXiv:2503.09474](https://arxiv.org/abs/2503.09474) · [DOI](https://doi.org/10.1609/aaai.v40i3.37164) | `browser-verified` |
| 6 | **SurgRAW** | 2026 · **IEEE RA-L 2026** | Chang Han Low, Evangelos B. Mazomenos, Yueming Jin et al. (NUS, A\*STAR, UCL) | Bộ điều phối phân cấp + RAG + cơ chế hội chẩn (*panel discussion*) đa tác tử cho phân tích video phẫu thuật robot (giới thiệu `SurgCoTBench`). | [arXiv:2503.10265](https://arxiv.org/abs/2503.10265) · [DOI](https://doi.org/10.1109/lra.2026.3665443) | `browser-verified` |
| 7 | **MMedAgent-RL** | 2026 · **ICLR 2026** | Peng Xia, Huaxiu Yao et al. (UNC Chapel Hill, Microsoft, CMU, Yale) | Huấn luyện tác tử phân luồng (*triage*) và bác sĩ điều phối bằng RL có điều chỉnh entropy để định tuyến và sửa lỗi cho tác tử chuyên khoa. | [arXiv:2506.00555](https://arxiv.org/abs/2506.00555) | `browser-verified` |
| 8 | **MedAgent-Pro** | 2026 · **ICLR 2026** | Ziyue Wang, Junde Wu, Yueming Jin et al. (NUS, Oxford, HIT, ZJU) | Tách lập kế hoạch chẩn đoán cấp bệnh lý (RAG) và suy luận từng bước cấp bệnh nhân có gọi công cụ định lượng thị giác + tự kiểm chứng. | [arXiv:2503.18968](https://arxiv.org/abs/2503.18968) | `browser-verified` |
| 9 | **Colon-Bench** | 2026 · **MICCAI 2026** | Abdullah Hamdi, Changchun Yang, Xin Gao (KAUST) | Quy trình tác tử đa chặng (đề xuất thời gian, theo dõi, xác nhận thị giác + human-in-the-loop) gán nhãn dày đặc trên 528 video nội soi đại tràng toàn quy trình. | [MICCAI 2026](https://papers.miccai.org/miccai-2026/0183-Paper1043.html) | `browser-verified` |
| 10 | **EndoAgent** | Dec 2026 · **IEEE JBHI** | Jianqiao Zhu, Guanbin Li, Jiancong Hu et al. (Sun Yat-sen Univ., BIT) | Tác tử đa phương thức phân cấp với *Fast-Scan Filter* lọc dư thừa và phân đoạn theo sự kiện cho video nội soi viên nang siêu dài. | [DOI](https://doi.org/10.1109/jbhi.2026.3759171) | `browser-verified` |
| 11 | **SEAL (Surgical Video QA)** | Dec 2026 · **AAAI 2027 (Accepted)** | — *(xác minh qua `awesome-visual-reasoning` / arXiv)* | Pipeline **Evidence-Bottleneck** có thể kiểm toán cho Surgical Video QA, giải quyết trực tiếp bài toán chứng cứ minh bạch trong video phẫu thuật. | [arXiv:2612.17180](https://arxiv.org/abs/2612.17180) | `browser-verified` |
| 12 | **SURGENT** | Dec 2026 · **arXiv preprint** | — *(xác minh qua `awesome-visual-reasoning` / arXiv)* | Bộ benchmark chuyên biệt đánh giá tác tử gọi công cụ (**Tool-Using Agents**) trên video phẫu thuật đục thủy tinh thể (*Cataract Surgical Videos*). | [arXiv:2612.06609](https://arxiv.org/abs/2612.06609) | `browser-verified` |

**Nhận xét cầu nối:** Xu hướng thiết kế trong Surgical/Medical Vision Agents năm 2025–2026 phản chiếu chính xác lộ trình của General Agentic Vision: (1) **tách lọc khung hình thưa trên video siêu dài** (*EndoAgent*, *Colon-Bench*) tương đồng với *VideoSeek/VideoARM*; (2) **hội đồng đa tác tử & phản chiếu tự kiểm chứng** (*CARES*, *SurgRAW*, *EndoCogniAgent*) tương đồng với *VideoHV-Agent/SVAgent*; và (3) **huấn luyện RL điều phối công cụ & kiểm toán bằng chứng** (*MMedAgent-RL*, *SEAL*, *SURGENT*) nhằm đáp ứng chuẩn an toàn lâm sàng.
