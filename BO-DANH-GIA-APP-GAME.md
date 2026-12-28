# Bộ đánh giá app và game (Hợp nhất v2.0)

Phiên bản **2.0**, 22/12/2026 — hợp nhất **Bộ đánh giá 14 mảng** (v1.0, Claude, 21/12/2026) và **Khung Kiểm Tra Độc Lập Dự Án Ứng Dụng — 10 Trụ Cột** (Antigravity, 22/12/2026). Bộ câu kiểm dùng chung để kiểm định độc lập, phản biện khách quan, dựa trên bằng chứng cho một app hay một game chạy trên điện thoại, máy tính bảng, máy tính hoặc web.

Dùng trực tiếp từ kho này hoặc chép nguyên file sang dự án cần chấm. Đừng đổi mã câu, đừng đánh số lại: mã giữ nguyên thì kết quả của các kỳ và các dự án mới so được với nhau.

## 1. Mục đích và nguyên tắc kiểm tra độc lập

Bộ này giúp người làm sản phẩm, kể cả người làm lần đầu, cùng vài phiên AI chấm sản phẩm theo cùng một thước đo, kỳ này qua kỳ khác. Bộ gồm:

- **14 mảng / 16 nhóm mã** ánh xạ gọn vào **10 Trụ cột kiểm định** (bảng điểm `0–5` mỗi trụ, tối đa **50 điểm**, hoặc **45 điểm** quy đổi `%` khi app không có game/gamification).
- **186 câu kiểm** và **14 câu hỏi cho người dùng thử** (tổng **200 câu**). Trong đó 168 câu kiểm và 13 câu hỏi giữ nguyên mã của bộ gốc; 19 câu chỉ có ở bản dùng chung mang đuôi `g` (thêm 6 câu ở v2.0: `U21g`, `Q12g`, `B16g`, `R10g`, `F9g`, `F10g`).
- **Cách chấm ba lớp:** mức nặng/ưu tiên của từng lỗi (`P0–P3` ↔ thang Nielsen `4–1`), điểm từng mảng và 10 Trụ cột (`0–5`), cùng **5 Cờ đỏ chặn phát hành (`Red-Flag Veto Gates`)** & các câu cổng (`Cổng? = Có`).
- **Ma trận 9 trạng thái UI QA** và **Mẫu báo cáo kiểm định chuẩn** (Executive Verdict: `PASS` / `CONDITIONAL PASS` / `BLOCKED`).

### Bốn nguyên tắc vận hành kiểm tra độc lập

1. **Độc lập & chống thiên kiến xác nhận (Anti-Confirmation Bias):** Không mặc định tin lời mô tả của đội phát triển; luôn kiểm chứng bằng mã nguồn, luồng thao tác thực tế, màn hình thực và tiêu chuẩn khách quan.
2. **Dẫn chiếu chuẩn gốc (Evidence-Based Citations):** Mọi phát hiện (*Finding*) phải gắn với **bằng chứng cụ thể** (file/dòng mã/màn hình/ảnh/số đo) và **căn cứ chuẩn mực** từ mục 8 (nguồn công khai) hoặc kho tham chiếu `library/` (nếu dự án có gắn kèm).
3. **Ưu tiên theo rủi ro (Risk-First):** Xếp từ `P0 — Blocker` → `P1 — High` → `P2 — Medium` → `P3 — Optimization` (mục 4.1).
4. **Đề xuất sửa đổi khả thi (Actionable Fixes & Trade-offs):** Không chỉ chỉ trích — mỗi lỗi phải kèm hướng khắc phục cụ thể và rõ **Trade-off** (công sức vs. tác động).

**Hai điều cần nhớ trước khi dùng.**

- Đây là nghiên cứu để thiết kế, không phải tư vấn pháp lý. Điểm nào dính tới luật (quyền riêng tư, trẻ em, bảo vệ người tiêu dùng, Luật BVDLCN Việt Nam 91/2025/QH15 & NĐ 356/2025) thì đọc văn bản gốc còn hiệu lực, hoặc hỏi người có chuyên môn luật.
- Chính sách của App Store, Google Play và các con số ngưỡng (Android vitals, Core Web Vitals, API đích, cỡ ảnh cửa hàng) thay đổi thường xuyên. Nguồn v1.0 tra vào tháng 12/2026. Trước mỗi lần nộp, mở lại bản mới nhất của từng trang chính sách rồi mới chấm các nhóm C, M, B, R.

### Bảng ánh xạ 10 Trụ cột kiểm định ↔ 14 mảng / 16 nhóm mã

| Trụ cột (0–5) | Tên miền kiểm định (Khung 10 Trụ cột) | Mảng / Nhóm mã tương ứng | Trọng tâm chính |
| --- | --- | --- | --- |
| **Pillar 1** | **Giá trị cốt lõi & Kiến trúc thông tin (Product-User Fit & IA)** | `K14`, `T1–T2`, `U6`, `U21g` | Giải quyết đúng nỗi đau? Luồng chính rõ? Không Feature Creep? |
| **Pillar 2** | **Thiết kế UI/UX, Công thái học di động & Heuristic** | `U1–U14`, `U19–U20g`, `H1–H5`, `G4` | 10 NN/g Heuristics, Thumb Zone, 44pt/48dp, Progressive Disclosure |
| **Pillar 3** | **Tải nhận thức & Tâm lý học hành vi** | `U21g`, `N1–N2`, `N10–N11`, `M2–M3` | *Cognitive Load*, *Choice Overload*, *Peak-End*, *Zeigarnik*, *Paradox of the Active User* |
| **Pillar 4** | **Thiết kế thói quen, Giữ chân & Động lực lành mạnh** | **Q** (`Q1–Q12g`), **N** (`N3–N9`) | `B = MAP`, `EAST`, dừng yên, nhân văn khi lỡ 1 ngày, thông báo đúng ngữ cảnh |
| **Pillar 5** | **Game Design & Gamification** *(N/A nếu app thuần)* | **K** (`K1–K15`), **T** (`T1–T11`), **H** (`H6–H12`) | *MDA*, *SDT*, *Flow*, Core Loop, FTUE, cân bằng kinh tế công bằng |
| **Pillar 6** | **Đạo đức thiết kế & Chống Dark Patterns** | **D** (`D1–D8`), **M** (`M4–M9`, `M12–M13`, `M16g`) | Không *Roach Motel*, không tích sẵn, không khẩn cấp giả, không *Confirmshaming* |
| **Pillar 7** | **Khả năng tiếp cận & Thiết kế hòa nhập (Accessibility)** | **G** (`G1–G8`), **A** (`A1–A14g`) | WCAG 2.2 AA, tương phản 4,5:1, không chỉ màu, 200%, VoiceOver/TalkBack, giảm chuyển động |
| **Pillar 8** | **Bảo mật, Quyền riêng tư & Pháp lý Store / VN 2026** | **B** (`B1–B16g`), **R** (`R1–R10g`), **C** (`C6–C7`, `C10–C11g`), `T12–T13` | OWASP MASVS / Top 10:2025 / ASVS 5.0, Store rules, xóa tài khoản, Luật BVDLCN VN 2026 |
| **Pillar 9** | **Hiệu năng, Độ tin cậy & Kiến trúc phần mềm** | **F** (`F1–F10g`), `H11–H12`, `B5`, `B16g`, `Q2` | Core Web Vitals, Android vitals, Doherty `< 400ms`, 12-Factor, Offline-first, Idempotency |
| **Pillar 10** | **Đo lường, Monetization, i18n/Tiếng Việt & 9 Trạng thái QA** | **S** (`S1–S8g`), **M** (`M1–M3`, `M10–M11`, `M14–M16g`), **C** (`C1–C5`, `C8–C9`), `T14`, `U15–U18`, `U20g` | HEART + GSM, paywall minh bạch, ASO, dấu tiếng Việt, ma trận 9 trạng thái UI QA |

*(Với app không có yếu tố Game/Gamification: đánh dấu Pillar 5 là `N/A`, tính tổng trên 9 trụ cột = **45 điểm** và quy đổi `%` tương đương.)*

### 14 mảng và 16 nhóm mã

| Mảng | Nhóm mã | Số câu | Áp dụng chính | Có điểm 1–5? |
| --- | --- | --- | --- | --- |
| 1. Cốt truyện | T | 14 | Game (T12–T14 dùng cho cả app) | Có |
| 2. Đồ họa | H | 12 | Cả hai, vài câu chỉ cho game | Có |
| 3. Người mua và đạo đức thu tiền | M | 16 (gồm M16g) | Cả hai, khi có thu tiền (M14 luôn bật) | Có |
| 4. Người chơi và động lực | N | 11 | Game, vài câu cả hai | Có |
| 5. Phương pháp và phát hành | C (cổng cửa hàng); P (câu hỏi người thử) | 11 (gồm C11g); 14 (gồm P14g) | Cả hai | C: chỉ đạt hoặc không; P: đầu vào, không chấm |
| 6. Thiết kế game và kinh tế | K | 15 | Game (K12, K14 dùng cho cả app) | Có |
| 7. Giao diện và trải nghiệm | U | 21 (gồm U20g, U21g) | Cả hai | Có |
| 8. Tiếp cận | G (màn chạm, chữ, màu); A (người khuyết tật) | 8; 14 (gồm A14g) | Cả hai | Có, hai điểm riêng |
| 9. Thói quen và hành vi | Q | 12 (gồm Q11g, Q12g) | Cả hai | Gộp với D |
| 10. Đạo đức thiết kế | D | 8 | Cả hai | Gộp với Q |
| 11. Bảo mật | B | 16 (gồm B13g–B16g) | Cả hai | Gộp với R |
| 12. Quyền riêng tư | R | 10 (gồm R7g–R10g) | Cả hai | Gộp với B |
| 13. Hiệu năng & Độ tin cậy | F | 10 (gồm F9g, F10g) | Cả hai | Có (tính cả H11, H12) |
| 14. Đo lường sản phẩm | S | 8 (gồm S8g) | Cả hai, chỉ sau phát hành | Không, chỉ so với chính nó |

### Cách đọc bảng câu kiểm

- **Áp dụng:** Game, App hoặc Cả hai. Sản phẩm là app thì bỏ các câu ghi "Game", và ngược lại. Câu chỉ đúng cho một nền tảng (ví dụ Android) thì có ghi ngay trong câu.
- **Cổng?:** "Có" nghĩa là câu chỉ đạt hoặc không đạt; không đạt thì tính là lỗi mức 4, phải sửa trước khi nộp. "Tùy hồ sơ" nghĩa là câu thành cổng khi hồ sơ dự án chọn như vậy. "Nếu khai nhãn" chỉ dùng cho A7.
- **Nguồn:** tên ngắn, trùng với tên in đậm ở mục 8 (Danh mục nguồn). Chữ trong ngoặc chỉ trang hay mục cụ thể, ví dụ "Apple Review (3.1.1)".
- Chữ **đề xuất** nghĩa là con số do bộ này gợi ý, không phải chuẩn của nền tảng. Chữ **suy luận** nghĩa là ý của bộ này, không lấy thẳng từ nguồn.

## 2. Quy trình tiếp nhận & đánh giá trong 5 bước (Multi-Layer Audit)

1. **Xác định phạm vi & ngữ cảnh (Scope Triage).** Xác định loại sản phẩm (Mobile Native / Cross-platform / Web / Game), đối tượng người dùng mục tiêu, thị trường (Việt Nam / Quốc tế), giai đoạn (Ý tưởng / Thiết kế / MVP / Sắp nộp / Đã phát hành). App không kể chuyện thì bỏ mảng 1; không có tiền/tài nguyên game thì bỏ phần lớn mảng 6 (Pillar 5 = `N/A`); chưa phát hành thì bỏ mảng 14.
2. **Điền hồ sơ dự án** (mục 3). Mỗi câu trả lời bật hay tắt một số câu. Câu bị tắt ghi "Không áp dụng" kèm lý do một dòng, để kỳ sau khỏi phải nghĩ lại.
3. **Chọn người chấm** (mục 4.6): chủ dự án cùng 2–3 phiên AI độc lập. Câu về cảm giác phải có người thật trả lời.
4. **Quét đa tầng & chấm điểm.** Mỗi người chấm riêng:
   - *Có mã nguồn:* kiểm kiến trúc, bảo mật client/API, state/offline/idempotency/error, hiệu năng, accessibility attributes, i18n/tiếng Việt, SDK tracking/analytics, xử lý quyền thiết bị.
   - *Có giao diện / bản chạy thử:* đi qua trọn hành trình (Onboarding → Core Task → Edge Cases → Settings/Privacy/Delete Account → Paywall/Monetization) theo 10 Trụ cột và Ma trận 9 trạng thái UI QA.
   - *Có PRD / GDD / Figma:* phản biện giả định hành vi, rủi ro retention, mô hình kinh tế, điểm mù kỹ thuật & pháp lý trước khi tốn chi phí code.
   - Ghi trạng thái, lỗi kèm mức nặng (`P0–P3` ↔ Nielsen `4–1`), bằng chứng, chuẩn đối chiếu, **hướng sửa + Trade-off**.
5. **Ghi kết quả & lộ trình khắc phục** theo mẫu ở mục 7, kèm Executive Verdict (`PASS` / `CONDITIONAL PASS` / `BLOCKED`). Đề xuất sửa chỉ thành việc phải làm khi chủ dự án duyệt và ghi vào sổ quyết định của dự án.

**Câu giao việc cho một phiên AI chấm** (chép, sửa chỗ trong ngoặc vuông):

> Bạn là một người chấm độc lập (tuân thủ chống thiên kiến xác nhận). Đọc `BO-DANH-GIA-APP-GAME.md` (v2.0) và hồ sơ dự án ở [đường dẫn]. Chấm các trụ cột / nhóm [ví dụ 10 Trụ cột, hoặc U, G, A, B, R] trên [phiên bản, commit, repo, Figma, bộ ảnh, đoạn phim]. Không đọc kết quả của kỳ trước hay của người chấm khác. Với mỗi câu đang bật, ghi trạng thái (Đạt, Một phần, Không đạt, Không áp dụng, Chưa kiểm), mức ưu tiên (`P0–P3` ↔ Nielsen `4–1`), bằng chứng cụ thể, căn cứ chuẩn, hướng sửa và Trade-off. Soát thêm 5 Cờ đỏ chặn phát hành và Ma trận 9 trạng thái UI QA. Câu nào không có bằng chứng thì ghi "Chưa kiểm", đừng đoán. Ghi theo mẫu ở mục 7. Không sửa mã.

## 3. Hồ sơ dự án

Điền bảng này trước kỳ chấm đầu tiên, sửa khi dự án đổi. Mỗi kỳ đánh giá ghi kèm bản hồ sơ đã dùng.

| # | Mục | Ghi của dự án (ví dụ) | Câu trả lời này bật hay tắt gì |
| --- | --- | --- | --- |
| 1 | Loại sản phẩm, thể loại | Game mô phỏng kinh doanh; app ghi chú | App: tắt mọi câu "Game". Game không có truyện hay nhân vật: tắt T1–T11, P1, P2 |
| 2 | Có tiền, tài nguyên hay điểm để tiêu trong sản phẩm không | Có / Không | Không: tắt K1–K7 |
| 3 | Đồ họa | 2D tĩnh, 2D động hay 3D; máy quay người dùng điều khiển; dựng trên lưới ô | Không 3D: tắt H6, H8, H11, F6. Không có máy quay di chuyển: tắt A4. Không dựng trên lưới: tắt H7 |
| 4 | Nền tảng và bản hệ điều hành thấp nhất | iOS 17; Android 8 (API 26, tức mức phiên bản của nền tảng Android); macOS 13 | Không có iOS: tắt R1, A7 và phần Apple trong các câu khác. Không có Android: tắt G7, B1, B3, C7, C8, C10, C11g. Không chạy trên máy tính hay máy tính bảng dùng chuột: tắt U10 |
| 5 | Kênh phát hành | App Store, Google Play; hay Steam, web, tải thẳng | Ngoài App Store và Google Play: tắt C, phần cửa hàng ở M, B2–B4, S1–S4. Bộ này chưa có nguồn cho các kênh khác (mục 9) |
| 6 | Công cụ làm | Engine (bộ công cụ làm game, như Godot, Unity); hay Swift, Kotlin, Flutter | Tài liệu engine ở mục 8.16 là ví dụ của Godot; dùng công cụ khác thì thay bằng trang tương đương. Ảnh hưởng tới A1, A2, A12, A13, F6, F8, U15, U16, B10 |
| 7 | Máy yếu nhất để thử | Tên máy, chip, RAM, bản hệ điều hành | Dùng cho H12, F1–F8. Không có máy thật thì các câu này ghi "Chưa kiểm" |
| 8 | Thị trường phát hành | Việt Nam, EU, Anh, Mỹ… | EU: D7, R4 (GDPR, luật bảo vệ dữ liệu của EU), M (nguyên tắc của CPC, mạng lưới bảo vệ người tiêu dùng EU; UCPD, luật EU về thực hành thương mại không công bằng). Anh: D4 (Bộ quy tắc trẻ em của ICO, cơ quan bảo vệ dữ liệu của Anh). Mỹ: R3, R4, M14 (COPPA, luật bảo vệ trẻ dưới 13 tuổi khi lên mạng), A14g. Thị trường khác, kể cả Việt Nam: bộ này chưa có nguồn luật, ghi vào câu hỏi cho chủ dự án |
| 9 | Ngôn ngữ | Tiếng Việt (chính), tiếng Anh | Một ngôn ngữ và không định dịch: tắt T14, U15, U16. Có tiếng Việt hay ngôn ngữ có dấu chồng: bật U17 |
| 10 | Đối tượng tuổi; có thể thu hút trẻ em không | Khai 13+; nhân vật hoạt hình dễ thương nên có thể thu hút trẻ | Có thể có người dưới 18 tuổi dùng: làm đủ D3–D5, N9 thành cổng, xem kỹ M5, M7, M12, M14, Q6, R4. Nhắm tới trẻ dưới 13 tuổi: theo chương trình Kids (Apple), Families (Google) và COPPA; bộ này chỉ có nguồn nền, cần đọc thêm |
| 11 | Cách thu tiền | Miễn phí hoàn toàn; trả trước; mua một lần trong app; vật phẩm dùng hết hay tiền ảo; gói đăng ký; quảng cáo; thưởng ngẫu nhiên có trả phí; có phần miễn phí rồi mới trả | Miễn phí hoàn toàn, không quảng cáo: tắt nhóm M (trừ M14), T3, C3, C9, B2–B4, B11, S4, P9. Trả trước, không bán thêm: chỉ giữ M1, M14. Có mua trong app: bật M1–M11, M14, M15, B2–B4. Vật phẩm dùng hết hay tiền ảo: bật M13. Thưởng ngẫu nhiên: bật M12. Gói đăng ký: bật M16g. Quảng cáo: bật R9g. Có phần miễn phí rồi mới trả: bật M2, C9 |
| 12 | Có thu dữ liệu không, kể cả qua SDK (bộ thư viện của bên thứ ba gắn vào app) | Không thu; số liệu ẩn danh; dữ liệu cá nhân; danh sách SDK | Không thu: R3 kiểm "không có gì gửi ra ngoài". Có thu: bật R8g, S8g; R4 phải ghi đủ từng loại dữ liệu |
| 13 | Mạng, máy chủ, tài khoản, liên lạc giữa người dùng | Không mạng; chỉ dùng mạng cho cửa hàng; có máy chủ riêng; có đăng nhập; có nhắn tin | Có máy chủ riêng: bật B13g, B15g. Có tài khoản: bật B14g, R7g; C2 cần tài khoản thử. Có liên lạc giữa người dùng: bật A14g (an toàn nội dung chưa có nguồn, mục 9). Không có máy chủ: B4 dựa vào cửa hàng |
| 14 | Thông báo đẩy | Có / Không | Có: bật Q11g |
| 15 | Cam kết giá trị của dự án | Không ép thời gian; không bán lợi thế; không thu dữ liệu; không quảng cáo | Mỗi cam kết thành một dòng ở D6. Cam kết "không ép thời gian": N9 thành cổng |
| 16 | Ngưỡng tự chọn | Khung hình mục tiêu và có giới hạn khung hình không (F1, H12); kích thước gói (F5); thời gian khởi động nếu muốn chặt hơn mức nền tảng (F4); thời gian tới hành động có ích đầu tiên (U11); thời gian xong việc chính đầu tiên (N10); thời lượng hiệu ứng (U5); mức tụt khung vì nóng máy (F2); mức báo đỏ khi đo chuẩn (F8); bề ngang màn hẹp nhất được hỗ trợ (G6) | Ngưỡng chưa chốt thì câu đó ghi "Chưa kiểm". Xem bảng ngưỡng ở mục 4.5 |
| 17 | Giai đoạn hiện tại | Ý tưởng; nguyên mẫu; bản thử nội bộ; sắp nộp; đã phát hành | Ý tưởng, nguyên mẫu: chỉ chấm câu thiết kế (K14, K15, N8, D3, và M2–M7, Q trên bản vẽ). Bản thử: thêm T, H, G, N, U, A, K, P. Sắp nộp: thêm mọi câu cổng, F, B, R, C. Đã phát hành: thêm S, B11 |

## 4. Cách chấm

### 4.1 Ba lớp chấm điểm & quy đổi P0–P3 ↔ Nielsen 0–4

Một nhóm nhỏ cần cách chấm ít thang, ít bàn cãi, và cho ra danh sách việc sửa ngay. Vì vậy có ba lớp thống nhất giữa bảng 14 mảng và bảng 10 Trụ cột:

- **Lớp 1 — Mức nặng từng lỗi:** thang Nielsen `0–4`, quy đổi thẳng sang mức ưu tiên Risk-First **`P0–P3`** (Nielsen 1994).
- **Lớp 2 — Điểm mảng / 10 Trụ cột:** thang `0–5` mỗi trụ cột (tổng `/50`, hoặc `/45` quy đổi `%` khi Pillar 5 là `N/A`), neo theo lỗi nặng nhất để một con số đẹp không che được lỗi nặng. *(Mức `0` dùng cho bảng 10 Trụ cột khi dính lỗ hổng `P0` nghiêm trọng hoặc vắng mặt hoàn toàn.)*
- **Lớp 3 — Cổng chặn phát hành:** mọi câu có `Cổng? = Có` và **5 Cờ đỏ chặn phát hành (`Red-Flag Veto Gates`)** ngay dưới đây. Không đạt bất kỳ mục nào → **`BLOCKED`**, không xét tổng điểm.

| Ưu tiên | Mức nặng (Nielsen) | Nghĩa thực tế | Điểm mảng / Trụ cột (0–5) | Nghĩa điểm |
| --- | --- | --- | --- | --- |
| **`P0 — Blocker`** | **4** | Thảm họa: chặn phát hành / pháp lý / bảo mật / mất dữ liệu / Dark Pattern nghiêm trọng | **0** *(hoặc **1** ở mảng chi tiết)* | **0:** nguy hiểm / vắng mặt hoàn toàn (`P0` chí mạng). **1:** hỏng / chặn phát hành (có ít nhất một `P0`) |
| **`P1 — High`** | **3** | Lỗi lớn: tác động mạnh tới Retention / Conversion / Core UX / niềm tin | **2** | Dưới chuẩn / vấn đề lớn: chạy được happy path nhưng nhiều ma sát hoặc nợ lớn |
| **`P2 — Medium`** | **2** | Lỗi nhỏ / Edge cases: trạng thái biên, hiển thị tiếng Việt, accessibility cơ bản, khó bảo trì | **3** | Đạt ngưỡng phát hành MVP (không còn `P0`, đáp ứng chuẩn cơ bản) |
| **`P3 — Optimization`** | **1** | Thẩm mỹ / tinh chỉnh: micro-interactions, copywriting, tối ưu ASO / telemetry | **4** | Tốt (Industry Strong): nhất quán, mượt mà, xử lý tốt hầu hết trạng thái biên |
| — | **0** | Không phải lỗi | **5** | Xuất sắc (Best-in-Class): ít nhất 3 người chấm & người dùng thử đều không thấy lỗi |

**Kết luận sẵn sàng phát hành (Executive Verdict):**
- **`BLOCKED`:** còn bất kỳ **Cờ đỏ `P0`** hoặc câu cổng (`Cổng? = Có`) ở trạng thái `Không đạt` / `Chưa kiểm`.
- **`CONDITIONAL PASS`:** hết `P0` và qua hết Cờ đỏ, nhưng còn lỗi `P1` cần chốt ngày sửa hoặc chấp nhận rủi ro bằng văn bản.
- **`PASS`:** không còn `P0`/`P1` mở, đạt ≥ 3 ở mọi trụ cột đang bật.

#### Bộ 5 Cờ Đỏ Chặn Phát Hành (`P0 Red-Flag Veto Gates`)

Dù tổng điểm cao đến đâu, dự án **KHÔNG ĐẠT NGƯỠNG PHÁT HÀNH (`BLOCKED`)** nếu dính bất kỳ mục nào:
1. **Bảo mật nghiêm trọng (`B6`, `B13g–B15g`):** Hardcode API secret / private key trong client; lưu mật khẩu / token plaintext ở vùng không bảo vệ (`MASVS-STORAGE`); truyền dữ liệu nhạy cảm qua HTTP không mã hóa (`MASVS-NETWORK`); thiếu kiểm soát phân quyền phía server (`OWASP A01:2025 Broken Access Control`).
2. **Vi phạm pháp lý / Quyền riêng tư (`C6`, `R3`, `R7g`, `R10g`):** Thu thập dữ liệu cá nhân / tracking trước khi có đồng ý rõ ràng; không có luồng **xóa tài khoản & dữ liệu** khi có tài khoản (vi phạm Apple/Google & Luật BVDLCN VN 2026); thiếu Privacy Policy công khai.
3. **Dark Patterns bất hợp pháp (`M4`, `M7`, `M16g`):** Tích sẵn ô mua hàng / đồng ý chia sẻ dữ liệu; hủy gói khó hơn đăng ký (*Roach Motel*); giấu giá gia hạn tự động; ẩn nút đóng quảng cáo / paywall.
4. **Hỏng luồng lõi / Mất dữ liệu (`B3`, `B5`, `B16g`, `Q2`):** Crash lặp lại ở luồng chính; **trừ tiền hai lần khi bấm đúp / mạng chập chờn (thiếu idempotency)**; mất trắng dữ liệu người dùng nhập khi lỗi mạng hoặc chuyển app.
5. **Vi phạm chính sách Store (`M1`, `M10`, `M12`, `C2`, `R7g`):** Lách hệ thống thanh toán IAP sai quy định Apple §3.1 / Google Play; không công khai tỷ lệ gacha / loot box; bắt đăng nhập vô lý khi không dùng tính năng tài khoản (Apple §5.1.1(v)).

Danh sách mẫu lừa và mẫu xấu trong bộ này là lời nhắc để soi, không phải bản án: khái niệm "mẫu lừa" chưa đủ vững để tự nó kết luận về đạo đức (Deterding 2020). Mỗi lỗi vẫn phải có bằng chứng và lý do.

### 4.2 Năm trạng thái của một câu

| Trạng thái | Khi nào dùng |
| --- | --- |
| Đạt | Có bằng chứng là đạt |
| Một phần | Đạt một phần; ghi lỗi kèm mức nặng cho phần chưa đạt |
| Không đạt | Có bằng chứng là không đạt; ghi lỗi kèm mức nặng |
| Không áp dụng (viết tắt KAD) | Hồ sơ dự án tắt câu này; ghi lý do một dòng |
| Chưa kiểm | Chưa có bằng chứng: cần máy thật, cần người thật, cần số liệu sau phát hành, hay chưa có thời gian |

Quy ước cho "Chưa kiểm":

- "Chưa kiểm" không bao giờ tính là đạt.
- Câu cổng còn "Chưa kiểm" thì chưa được nộp.
- Mảng nào có hơn một phần ba số câu đang bật ở trạng thái "Chưa kiểm" thì ghi điểm mảng là "chưa đủ căn cứ", không ghi con số.

### 4.3 Mảng nào có điểm

- **11 điểm 1–5:** T, H, G, N, M, K, U, A, Q gộp D, B gộp R, F. Điểm F tính cả H11 và H12; hai câu này cũng tính vào điểm H.
- **C:** chỉ ghi đạt hết, hoặc còn bao nhiêu câu chưa đạt.
- **S:** không có điểm 1–5. Chỉ so mỗi chỉ số với chính nó tháng trước và với trung vị của nhóm app tương tự; ghi "chưa đủ mẫu" cho tới khi có ba tháng dữ liệu.
- **P:** là đầu vào cho các mảng khác, không chấm điểm.
- Mảng mà mọi câu đều "Không áp dụng" thì ghi KAD.

### 4.4 Chấm từng món đồ họa (tùy chọn)

Muốn chấm riêng một món đồ họa theo thang 1–10 thì mỗi điểm phải kèm lý do gắn với một câu H, để các người chấm hiểu cùng một cách. Góp ý không kèm lý do thì không hơn cảm tính (Art feedback).

### 4.5 Ngưỡng của nền tảng và ngưỡng dự án tự chọn

Bộ này có nhiều con số. Chỉ một phần là ngưỡng chính thức. Bảng dưới giúp người chấm không coi một đề xuất là luật.

| Ngưỡng | Loại | Câu | Nguồn |
| --- | --- | --- | --- |
| Văng dưới 1,09% chung và 8% mỗi dòng máy; treo (ANR, app không phản hồi) dưới 0,47%; phiên game chậm khi hơn 25% số khung trễ quá 50 ms (chỉ số phụ ở 34 ms); khởi động lạnh 5 giây, ấm 2 giây, nóng 1,5 giây; bộ nhớ của game 2,25 GB ở máy 4 GB | Nền tảng (Google) | H12, F3, F4, S1 | Android vitals |
| Gói tải 200 MB (trên mức này người dùng dữ liệu di động gặp cảnh báo) | Nền tảng | F5 | Size Limits |
| Xác nhận lần mua trên Android trong 3 ngày | Nền tảng | B3 | Play Billing |
| Tài khoản Google Play cá nhân mới: 12 người thử kín, liên tục 14 ngày | Nền tảng | C11g | Play: phát hành |
| Tương phản 4,5:1 cho chữ thường, 3:1 cho chữ lớn và nút; vùng chạm 44×44 pt (Apple), 48×48 dp (Android), 24×24 px (WCAG, chuẩn trợ năng của W3C); chữ phóng tới 200%; chữ thân không dưới 11 pt (iOS), 12 sp (Android). Pt, dp, sp là đơn vị kích thước trên màn hình của Apple và Android | Nền tảng và chuẩn | G1, G4, A1, U19 | Apple HIG; Android A11y Guide; WCAG 2.2; Apple Labels |
| Không quá 3 chớp sáng mỗi giây trên vùng lớn | Chuẩn (W3C) | A3 | WCAG 2.2 |
| Core Web Vitals (Web / WebView): `LCP ≤ 2,5 s`, `INP ≤ 200 ms`, `CLS ≤ 0,1` | Nền tảng (Google Web) | F9g | Core Web Vitals |
| Doherty Threshold: phản hồi thị giác `< 400 ms` (hoặc hiện trạng thái chờ rõ) | Nguyên tắc UX | F9g, U4 | Laws of UX |
| Mức khung hình mục tiêu trên máy yếu nhất (ví dụ 30 khung đều nhịp) và có giới hạn khung hình không | Dự án chọn | F1, H12 | — |
| Khung hình tụt không quá một mức sau 20–30 phút (ví dụ 20%) | Dự án chọn | F2 | — |
| Báo đỏ khi thời gian khung ở phân vị 95 (mức mà 95% số khung nhanh hơn) tệ hơn bản trước (ví dụ 10%) | Dự án chọn | F8 | — |
| Hành động có ích đầu tiên trong 60 giây; xong việc chính đầu tiên trong khoảng 10 phút | Dự án chọn (đề xuất) | U11, N10 | — |
| Hiệu ứng phản hồi dưới 0,5 giây | Dự án chọn (đề xuất) | U5 | — |
| Kinh tế: không dồn ứ quá lâu; đổi một hệ số 10% không làm kết quả nhảy vọt | Dự án chọn (đề xuất) | K1, K7 | — |
| Dưới phân vị 25 của nhóm thì xem lại trang cửa hàng | Dự án chọn (đề xuất) | S2 | — |
| Số chạm tối đa khi kiểm ma sát | Chưa có ngưỡng có bằng chứng; chỉ so hai chiều | Q7 | — |

### 4.6 Người chấm

- Nielsen Norman Group khuyên 3–5 người soi độc lập, vì một người luôn bỏ sót (NN/g Heuristic). Làm gần đúng bằng chủ dự án cùng 2–3 phiên AI mới.
- Mỗi phiên nhận cùng một bộ: bộ ảnh chuẩn, đoạn phim, hồ sơ dự án, danh sách câu đang bật. Các phiên không thấy kết quả của nhau, không thấy điểm kỳ trước, để khỏi bị neo theo con số cũ (suy luận).
- Nhiều lần chạy của cùng một mô hình AI không thật sự độc lập. Nên trộn công cụ (ví dụ Claude, Gemini, Codex) và luôn có ít nhất một người thật.
- **AI làm tốt:** câu đọc được từ mã, gói xuất, nhật ký, ảnh chụp: K (từ mô phỏng), B, R, C, phần lớn U, G, A trên ảnh, F khi đã có số đo.
- **Phải có người thật:** câu về cảm giác và hành vi: H1, T9, N5, N10, Q3, Q4, U6, U11 và toàn bộ nhóm P.
- **Chỉ chủ dự án làm được:** D1, B12, các câu cần máy riêng hay tài khoản nhà phát triển.
- **Cần người trong cộng đồng được thể hiện:** T12, T13.
- **A3** cần một bản quay toàn màn hình.
- Gộp kết quả: mức nặng của mỗi lỗi lấy trung bình các người chấm; trung bình của khoảng 3 người là đủ dùng (Nielsen 1994). Lỗi chỉ một người thấy vẫn ghi.

**Bảng hỏi sau buổi thử.**

- Game: phát GUESS-18 (18 câu) hoặc miniPXI (11 câu) sau mỗi buổi thử; ở mốc lớn phát thêm BANGS. Không dùng GEQ như một thang có điểm chuẩn (GEQ review). PENS được cho là có điều khoản riêng của công ty Immersyve (chưa kiểm), nên tạm dùng BANGS.
- App: bộ nguồn này chưa có bảng hỏi chuẩn (mục 9).
- Với khoảng 5 người mỗi vòng thì không làm thống kê được. Chỉ so điểm của cùng một người qua các bản, và dùng câu chấm thấp để hỏi tiếp "vì sao".
- Chưa có bảng hỏi nào kiểm định bằng tiếng Việt. Muốn dùng thì dịch xuôi, nhờ người khác dịch ngược sang tiếng Anh, so lại, và ghi "bản dịch chưa kiểm định". GUESS-18 theo giấy phép CC BY-ND: muốn phát hành bản dịch thì hỏi tác giả trước.

### 4.7 Nhịp đánh giá

| Nhịp | Làm gì | Ai làm | Thời lượng |
| --- | --- | --- | --- |
| Mỗi lần cài bản lên máy thật | G6, G7, G8, C1, Q2; thêm H8 nếu vừa sửa cảnh 3D | Phiên AI đang làm sản phẩm; chủ dự án xem ảnh | 15–25 phút |
| Mỗi lần đổi số liệu kinh tế (game) | Chạy mô phỏng hay máy tự chơi; K1–K5, K7 | Phiên AI | Khoảng 30 phút |
| Mỗi tính năng lớn | N8, K14, K15, Q8, Q9, Q11g, U1–U5; R6 nếu đụng tới mạng, SDK, dữ liệu | Phiên AI; chủ dự án duyệt | Theo tính năng |
| Mỗi đợt đồ họa | Bộ ảnh chuẩn trước và sau; H4, H6, H7, H9, H10; F8 trên máy yếu nhất; A3 nếu đổi hiệu ứng sáng | Chủ dự án và một phiên AI | Theo đợt |
| Mỗi 2 tuần hoặc mỗi mốc | Kỳ đầy đủ các mảng đang bật: T, H, G, N, M, K, U, A, Q, cùng D1, D2, D6. Thiếu giờ thì mỗi kỳ chấm các mảng bị thay đổi gần đây đụng tới nhiều nhất, cộng hai mảng xoay vòng (suy luận) | Chủ dự án và 2–3 phiên AI độc lập | Mỗi người 2–3 giờ soi, 30 phút chấm |
| Mỗi tháng | Vòng thử với 5 người mới (nói to suy nghĩ trong 15–20 phút đầu) và 2–3 người cũ; mỗi nhóm ngôn ngữ ít nhất 3 người; câu P; GUESS-18 hoặc miniPXI (game); bấm giờ N10, U11, Q4; BANGS ở mốc lớn (game); Q10 | Chủ dự án tổ chức; AI chép lại và gom lỗi | Mỗi buổi 30–60 phút |
| Trước mỗi lần nộp | Đọc lại bản mới của chính sách cửa hàng; mọi câu cổng đang bật; F1–F7 trên máy thật; R4; U14, U17, U18 | Chủ dự án duyệt; AI chuẩn bị bằng chứng | Nửa ngày tới một ngày |
| Mỗi bản lớn | D3, D4, D5, F8 | Chủ dự án và một phiên AI | 2–3 giờ |
| Khi nâng engine hay công cụ dựng | B10, A12, F6 | Phiên AI | Khoảng 1 giờ |
| Mỗi quý | B9, R5, D7 (luật EU), xem lại S7 | Một phiên AI; chủ dự án đọc tóm tắt | 1–2 giờ |
| Mỗi 6 tháng | B12; D7 (luật về trẻ em) | Chủ dự án (khóa ký, xác thực hai bước); một phiên AI (luật) | Khoảng 1 giờ |
| Sau phát hành, mỗi tháng | S1–S6, thêm S8g nếu có công cụ đo; cần ít nhất một tháng dữ liệu | Chủ dự án và một phiên AI | 30–45 phút |
| Sau 3 và 12 tháng phát hành | B11 | Chủ dự án và một phiên AI | Khoảng 1 giờ |

Nhịp này dựa trên vòng thử nhỏ lặp lại (Nielsen 2000), cách soi độc lập (NN/g Heuristic), thử theo mốc (Bromley), nhịp 28 ngày của Android vitals và cách kiểm toán ma sát định kỳ (Sunstein 2022).

Sắp tới hạn nộp mà lịch kín: làm sớm các câu chỉ cần đọc mã và gói xuất (B5, B6, B7, R1, R2, R3, U16, C7); kỳ cuối trước khi nộp chỉ tập trung vào câu cổng và lỗi mức 3–4; phần còn lại để sau phát hành.

### 4.8 So sánh giữa các kỳ và giữa các dự án

- Mã câu không bao giờ đổi. Câu bị bỏ thì để trống mã, không dùng lại. Câu mới chỉ có ở bản dùng chung mang đuôi "g".
- So hai dự án thì chỉ so các câu cùng bật ở cả hai. So điểm mảng thì ghi kèm số câu "Không áp dụng" và "Chưa kiểm".
- Khi một câu đổi cách kiểm (do bộ lên phiên bản mới hay do dự án chặt hơn), ghi rõ trong báo cáo kỳ, để điểm thấp hơn không bị hiểu nhầm là sản phẩm kém đi.
- So với bộ gốc, tám câu đã đổi phạm vi khi tách ra; so với kết quả cũ của bộ gốc thì đọc kỹ: G7 (bỏ quy tắc riêng "không bao giờ thoát thẳng"), N9 (từ cổng cố định thành cổng tùy hồ sơ), M7 (từ "không giảm giá có hạn" thành "không khẩn cấp giả"), M12 (từ một tính năng cụ thể thành mọi phần thưởng ngẫu nhiên), M13 (bỏ điều kiện "tổng chi tối đa nhỏ"), A12 (từ "đọc lại khi nâng engine" thành "trình đọc màn hình dùng được"), A13 (từ một nền tảng thành mọi nền tảng), R3 (từ "không có SDK" thành "khớp với phần đã khai").

## 5. Bộ câu kiểm theo 14 mảng

Mỗi bảng có sáu cột: Mã, Câu kiểm, Áp dụng, Cổng?, Cách kiểm, Nguồn. Cuối mỗi bảng ghi mã đã bỏ và mã thêm.

### Mảng 1. Cốt truyện (T)

Câu hỏi lớn nhất không nằm ở câu chữ: luật chơi và câu chuyện có đề cao cùng một giá trị không. Nếu cách thắng nhiều nhất là điều truyện phê phán, game sẽ dạy điều ngược với chính nó (Hocking 2007). Truyện thường ghép từ nhiều mẩu nhỏ mở theo điều kiện (storylet); danh sách mẩu đang mở quá dài làm người chơi ngợp (Short 2016).

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| T1 | Cách chơi hiệu quả nhất (lãi nhất, điểm cao nhất) có cũng là cách chơi mà câu chuyện đề cao không? | Game | – | Xem người chơi giỏi nhất, hoặc máy tự chơi, đạt kết quả cao nhất bằng cách nào: có phải làm điều truyện phê phán không | Hocking 2007 |
| T2 | Các nhánh kết (nếu có) thưởng cho điều truyện đề cao hơn là cho điểm hay tiền? Người chơi có đoán được mình đang đi về hướng nào mà không bị lộ trước? | Game | – | Đọc điều kiện từng nhánh; hỏi người thử ở giai đoạn cuối | Hocking 2007; Ashwell 2015 |
| T3 | Không phần truyện nào tới nhanh hơn nhờ trả tiền thật? | Game | Có | Soát điều kiện mở của từng mẩu truyện và từng món bán | Hocking 2007 |
| T4 | Mỗi mẩu truyện có điều kiện mở ghi rõ, và tới được khi chơi bình thường? | Game | – | Lập bảng điều kiện; chơi, hoặc cho máy tự chơi, hết cốt truyện | Short 2016; Kreminski 2018 |
| T5 | Khi nhiều mẩu truyện cùng đủ điều kiện, game chọn mẩu nào? Mỗi lượt nổi bật mấy mẩu mới? | Game | – | Đếm trong 30 lượt đầu và một đoạn giữa game; đề xuất tối đa một mẩu nổi bật mỗi lượt (suy luận) | Short 2016; Kreminski 2018 |
| T6 | Lượt chơi tệ (thua, lỗ) vẫn có một phần thưởng truyện nhỏ? | Game | – | Cố ý chơi một lượt tệ, ghi lại những gì nhận được | Hades |
| T7 | Kết quả kém vẫn có kết nhẹ nhàng và chơi tiếp được; không giọng phạt, không hối thúc; khoảnh khắc lớn có chỗ thở? | Game | – | Đọc lời kết của nhánh thấp nhất; xem các hoạt cảnh lớn | Project Horseshoe; Unpacking 2022 |
| T8 | Mỗi câu thoại ngắn (1–2 câu) và nhắc tới điều nhân vật sẽ để ý (thời tiết, nơi chốn, việc người chơi vừa làm)? | Game | – | Lấy ngẫu nhiên 20 câu thoại | Hades (Kasavin) |
| T9 | Che tên người nói rồi đọc một câu: có nhận ra nhân vật nào không? Nhân vật có đời sống riêng ngoài vai trò với người chơi? | Game | – | Thử với 5 câu của 5 nhân vật; người thật chấm | Project Horseshoe; Meng 2022 |
| T10 | Quan hệ với nhân vật (nếu có bậc thân thiết) mở dần điều mới và có hồi kết? Quà không mang tính đổi chác? Không có câu trả lời "sai" bị phạt? | Game | – | Đọc trọn các bậc của từng nhân vật | Project Horseshoe; Unpacking 2022 |
| T11 | Nhìn khung cảnh, không cần chữ, có đoán được ai sống hay làm gì ở đó? Có đồ vật nào gửi một ý không mong muốn? | Game | – | Gộp vào phép thử 5 giây (H1) | Jenkins 2004; Unpacking 2022 |
| T12 | Nội dung về một nền văn hóa, một nghề, một món ăn cụ thể đã được người trong cuộc đọc lại, có ghi tên người duyệt? | Cả hai | – | Bảng nội dung văn hóa có cột "người duyệt" | Venba 2024 |
| T13 | Biểu tượng tôn giáo, lịch sử, chính trị đúng và tôn trọng cộng đồng được thể hiện? Không chế giễu giọng nói, không "lạ hóa"? | Cả hai | – | Trước tiên hỏi "vì sao nội dung này cần có mặt"; nhờ 2–3 người trong cộng đồng xem và ghi góp ý; người ngoài cộng đồng có một dòng giải thích phong tục | Kate Edwards; UNU Macau; de Wildt |
| T14 | Có bộ tài liệu cho người dịch (bối cảnh, giọng, bảng thuật ngữ, cách xưng hô)? Bản dịch dịch ý, và đã có người bản ngữ đọc, kể cả khi dịch bằng máy hay AI? | Cả hai | Có | Kiểm tài liệu dịch; ghi tên người đọc. Tràn chữ xem U15–U18 | IGDA LocSIG; Mangiron 2006; Kate Edwards |

Mã bỏ: không. Mã thêm: không.

### Mảng 2. Đồ họa (H)

Dễ đọc trước, đẹp sau: phong cách hình ảnh tồn tại để người dùng "đọc" màn hình thật nhanh. Bóng hình rõ, nền màu dịu, bớt chi tiết lăn tăn, chỗ quan trọng giữ màu đậm (Valve TF2 2007). Mọi câu dùng chung một **bộ ảnh chuẩn**: mỗi màn hay khu chính chụp cùng góc, cùng độ phóng (và cùng giờ nếu có ngày đêm), trên máy đẹp nhất và máy yếu nhất. Mỗi kỳ chụp lại đúng bộ đó và đặt cạnh bản trước.

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| H1 | Người chưa biết sản phẩm xem ảnh một màn trong 5 giây: nói được đây là gì? Ba từ cảm giác có gần cảm giác mục tiêu? Có ai dùng từ trái ngược (ví dụ "lạnh", "rùng rợn")? | Cả hai | – | 5–10 người lạ; không báo trước là thời gian xem ngắn | NN/g Visual Design |
| H2 | Ở độ phóng mặc định, thứ quan trọng nhất (nhân vật, vật tương tác, dấu nhiệm vụ; với app là nút chính, nội dung chính) có nổi nhất? | Cả hai | – | Bộ ảnh chuẩn; chuyển sang trắng đen để xem | Valve TF2 2007 |
| H3 | Nền chủ yếu màu dịu, chỉ vài mảng đậm? Không có vùng chi tiết lăn tăn? Vật lặp lại (cây, cột, rào) không nhân bản đều như máy? | Game | – | Bộ ảnh chuẩn | Valve TF2 2007 |
| H4 | Tô đen từng nhân vật, vật, icon trên nền sáng: vẫn nhận ra và phân biệt được? | Cả hai | – | Phép thử bóng hình cho mọi hình mới | Valve TF2 2007; Valve GDC 2008 |
| H5 | Mỗi khu hay mỗi màn có quy tắc hình ảnh ghi thành chữ (bảng màu, vật liệu hay kiểu icon, dáng khối), kèm nguồn bảng màu? Ảnh thật có khớp? | Cả hai | – | So bộ ảnh chuẩn với ghi chép | Valve TF2 2007; A Short Hike |
| H6 | Vùng bóng có màu theo ý đồ (thường ngả lạnh), không xám đen? Mặt khuất sáng vẫn thấy khối? | Game | – | Đo màu vùng bóng trên ảnh | Valve TF2 2007 |
| H7 | Game dựng trên lưới ô: nhìn ảnh chụp từ trên xuống, người lạ có nhận ra lưới không? | Game | – | Hỏi 3 người lạ | Townscaper |
| H8 | Phóng sát chỗ vật chạm đất (chân người, gốc cây, chân rào) ở các giờ khác nhau: bóng dính liền, không hở, không vệt sọc? | Game | – | Ảnh phóng gần trên máy đẹp nhất và máy yếu nhất | Godot: hiệu năng (Shadows) |
| H9 | Mỗi khu có ít mẫu cây, vật trang trí, nhưng mỗi mẫu có bóng hình rõ? | Game | – | Đếm số mẫu theo khu | Firewatch |
| H10 | Icon thu nhỏ còn đọc được (icon 16×16 thu về 8×8 vẫn đoán được)? Icon gần giống nhau phân biệt bằng hình, không chỉ bằng màu? Với pixel art: lọc nearest (giữ điểm ảnh sắc nét), phóng theo bội số nguyên, không nén? | Cả hai | – | Xem bằng mắt mỗi lần thêm icon | SLYNYRD 2023; GAG (Cơ bản); Godot: hiệu năng (GPU) |
| H11 | Mô hình 3D mới dùng lại vật liệu, gộp lưới, không thêm vùng trong suốt lớn? Đèn mới không đổ bóng thừa, trong giới hạn đèn của engine? | Game | – | Đọc mã hay cảnh mỗi khi thêm mô hình | Godot: hiệu năng (3D, Shadows) |
| H12 | Trên máy yếu nhất, màn nặng nhất đạt mức khung hình dự án đã chốt? Bóng và cạnh không vỡ răng cưa ở độ phóng mặc định? | Cả hai | Có | Đo trên bản phát hành, ba màn nặng nhất (ví dụ cảnh rộng nhất, hoạt cảnh nhiều hiệu ứng, danh sách dài); bỏ phút đầu, ghi 3 phút. Với mục tiêu 30 khung: đạt khi dưới 25% số khung chậm hơn 34 ms và gần như không khung nào quá 50 ms | Godot: hiệu năng (GPU); Android vitals (Slow sessions) |

Mã bỏ: không. Mã thêm: không.

### Mảng 3. Người mua và đạo đức thu tiền (M)

Bật khi sản phẩm có thu tiền; riêng M14 luôn bật. Mô hình "dùng miễn phí rồi trả tiền" dựa trên những hiệu ứng đã được đo kỹ: giá bằng 0 kéo người ta mạnh hơn mức tính toán (Shampanier 2007); người ta định giá cao thứ mình đã có (Kahneman 1990); đã bỏ công thì muốn đi tiếp (Arkes 1985); và nếp dùng có thể đã thành trước lúc gặp lời mời mua (Lally 2010). Vì vậy phải báo trước: một cơ chế đã công bố rõ thì không còn là mẫu lừa (Zagal 2013).

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| M1 | Trang cửa hàng ghi rõ phần nào miễn phí, phần nào phải trả (mua trong app, gói đăng ký)? Không hứa nội dung chưa có? Ảnh không ghi giá, không ghi "miễn phí"? | Cả hai | Có | Đọc trang cửa hàng và bộ ảnh ở mọi ngôn ngữ | Apple Review (2.3.2, 2.3.7, 2.3.14); Play: chính sách (Payments); Play: trang cửa hàng; UCPD |
| M2 | Ngay buổi đầu, người dùng biết phần miễn phí kéo dài bao lâu hay gồm gì, cái gì sẽ cần trả tiền, giá bao nhiêu (đọc từ cửa hàng)? | Cả hai | – | Dùng 10 phút đầu như một người mới | Apple Review (3.1.1); Zagal 2013; Lally 2010 |
| M3 | Màn mời mua liệt kê đủ những gì nhận được trước khi mở hộp mua của cửa hàng? Giá lấy từ cửa hàng, không viết cứng, không giá gạch? | Cả hai | – | Xem màn mời mua ở mọi bố cục và ngôn ngữ | CPC 2025; Apple Review (2.3.14) |
| M4 | Nút từ chối ("Để sau") to, rõ, dễ bấm như nút mua? Không lựa chọn nào được chọn sẵn có lợi cho người bán, ở bất kỳ đâu (mua thêm, chia sẻ, nhận tin)? | Cả hai | Có | Chụp màn mời mua ở mọi bố cục; đo cỡ hai nút | deceptive.design; ICO (chuẩn 13, chuẩn 7); DFA (Phụ lục I) |
| M5 | Lời mời mua chỉ báo tin (nhận gì, giá bao nhiêu, không mua vẫn dùng được gì)? Không làm người từ chối thấy có lỗi, không nài, không trách? Không nói như với trẻ em, không bảo "hỏi bố mẹ"? | Cả hai | Có | Đọc từng câu; nhờ một người ngoài dự án đọc | deceptive.design; CPC 2025 |
| M6 | Sau khi người dùng từ chối, lời mời chỉ hiện lại khi họ tự tìm, không bật lại mỗi lần mở? | Cả hai | – | Từ chối rồi mở lại sản phẩm 3 lần | deceptive.design |
| M7 | Không có khẩn cấp giả: đồng hồ đếm ngược, "chỉ hôm nay", "sắp hết" không đúng sự thật? | Cả hai | Có | Soát chữ và giao diện. Sản phẩm có trẻ em dùng thì đánh giá kỹ cả ưu đãi giới hạn thời gian thật | deceptive.design; CMA 2026; CPC 2025; ICO (Games) |
| M8 | Mọi lần mua đi qua hộp xác nhận của cửa hàng; không có chỗ nào chạm nhầm là mua? | Cả hai | Có | Mua thử trong môi trường thử của cửa hàng | FTC Epic |
| M9 | Người chưa mua giữ nguyên dữ liệu và tiến độ; phần miễn phí vẫn dùng được, không bị hỏng dần hay bị đe dọa? | Cả hai | – | Dừng ở chỗ cần mua một lúc, rồi mở lại | Zagal 2013 |
| M10 | Có nút "Khôi phục giao dịch" dễ thấy, tới được sớm, chạy được sau khi cài lại và trên máy khác, ở mọi nền tảng? Hoàn tiền chỉ thu lại món đã hoàn, không xóa dữ liệu khác? | Cả hai | Có | Cài lại trên hai máy, bấm khôi phục; mở app thì đọc quyền đang có từ cửa hàng (B4) | Apple Review (3.1.1); FTC Epic; StoreKit |
| M11 | Thưởng mời bạn (nếu có) nhỏ, không bao giờ là điều kiện để tiến? Chỉ mở bảng chia sẻ của hệ thống, không xin danh bạ, không tự gửi? Thưởng cho hành động trong app, không cho lượt cài của người được mời? | Cả hai | – | Soát nút mời và phần thưởng | Zagal 2013; Apple Review (5.1.1(v), 3.2.2(x)); Google 2017 |
| M12 | Phần thưởng ngẫu nhiên (hộp quà, quay số, gacha, quẻ): không bán theo lượt; nếu có trả phí thì công bố tỉ lệ trước khi mua và theo luật nơi phát hành? Không bậc hiếm, không bộ sưu tập phải gom đủ, không bấm lại được ngay? | Cả hai | Có | Soát thiết kế. Thứ dựa trên thực hành tâm linh (xin xăm, bói) thì không làm thành máy quay số, không hứa hiệu quả ngoài đời | Apple Review (3.1.1); Spicer 2021; King 2018; ACDP 2023; DFA (Điều 15) |
| M13 | Bán vật phẩm dùng hết, tiền ảo hay gói tăng tốc: người không mua vẫn đi hết sản phẩm với cân bằng như cũ? Giá thật rõ, không đổi qua nhiều tầng tiền ảo? Gói khác loại (trang trí, nội dung), không chỉ khác sức mạnh? | Cả hai | Có | Chạy mô phỏng hay máy tự chơi có và không có gói: phần miễn phí cho kết quả như nhau. Gói không được thành "trả tiền để khỏi phiền" | Zagal 2013; Petrovskaya 2022; CPC 2025; FTC HoYoverse; Cook 2021 |
| M14 | Khai độ tuổi (IARC, hệ thống xếp hạng tuổi dùng chung của nhiều cửa hàng) đúng sự thật? Tên, mô tả, ảnh, biểu tượng không ngụ ý trẻ em là người dùng chính khi không nhắm tới trẻ? Nhắm tới trẻ thì theo chương trình Kids hay Families? | Cả hai | Có | Đọc phần khai và trang cửa hàng. Google có thể tự đánh giá lại đối tượng theo hình ảnh và ngôn từ | Apple Review (1.3, 2.3.6, 5.1.4); Play: chính sách (Families); COPPA; FTC HoYoverse |
| M15 | Trả lời bằng lời năm câu hỏi của Zagal về tiền: có dễ hối tiếc? dễ mất dấu số đã chi? người dùng biết mình mua được gì? dễ mua nhầm? biết tổng phải chi? | Cả hai | – | Viết 5 câu trả lời ngắn | Zagal 2013 |
| M16g | Gói đăng ký: trước khi mua có ghi rõ giá, chu kỳ, nhận được gì, khi nào dùng thử chuyển sang tính tiền, cách hủy? Hủy không khó hơn đăng ký? | Cả hai | Có | Đi trọn luồng đăng ký và hủy trên mọi nền tảng; đếm số chạm hai chiều (Q7) | Apple Review (3.1.2); deceptive.design; DFA |

Mã bỏ: không. Mã thêm: M16g.

### Mảng 4. Người chơi và động lực (N)

Ba nhu cầu năng lực, tự chủ, gắn kết, mỗi cái độc lập dự báo mức thích và ý định chơi tiếp (Ryan 2006). Game nhắm cảm giác thư giãn, kiểu "ấm cúng" (an toàn, dư dả, mềm mại), phải tránh những thứ phá cảm giác ấy: đe dọa, việc bắt buộc, thông báo, kích thích đột ngột, so bì, khẩn cấp giả (Project Horseshoe). Số giờ chơi gần như không liên quan tới sức khỏe tinh thần; điều đáng hỏi là sản phẩm hợp với đời sống người dùng tới đâu (Vuorre 2022; Ballou 2025).

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| N1 | Báo cáo cuối lượt chỉ ra nguyên nhân của kết quả, không chỉ con số? | Game | – | Hỏi người thử "vì sao lượt này thua (lỗ)": đạt khi họ nói do mình chọn ("tôi đặt giá cao"), không nói "game khó" | Ryan 2006; GameFlow; Juul 2009 |
| N2 | Lúc nào người dùng cũng biết mục tiêu hay bước kế tiếp, và còn bao xa? Mục tiêu hiện tại xem được trong một chạm từ màn chính? | Cả hai | – | Hỏi người thử ở phút 10 và phút 30 | GameFlow; GAG (Trung cấp) |
| N3 | Người chơi không tối ưu vẫn tiến được, chỉ chậm hơn? | Game | – | Ghi kết quả của từng người thử, so với máy chơi tối ưu (nếu có). Thêm vài kiểu máy chơi (ẩu, cẩn trọng, tích trữ): đa số đạt mốc chính | Project Horseshoe; Holmgård 2019; EA 2018 |
| N4 | Có ít nhất hai cách chơi khác nhau mà vẫn tiến? Bỏ nhiệm vụ phụ hay thua thử thách không bị phạt nặng? | Game | – | Thử hai lối chơi khác hẳn nhau | Ryan 2006; BANGS; Quantic Foundry |
| N5 | Một lượt chỉ dạo, ngắm, không tối ưu có làm thiệt nặng không? Chi phí định kỳ (bảo trì, hạn dùng, tiền thuê) có tạo cảm giác bị phạt? Có cách sửa sai nhẹ nhàng? | Game | – | Tự chơi một lượt như vậy; hỏi người thử. Bắt buộc với game nhắm cảm giác thư giãn | Project Horseshoe |
| N6 | Sau giai đoạn đầu, mỗi lượt còn ít nhất một quyết định có hai phương án đều hợp lý? Không có công thức thắng lặp mãi? Có lý do đổi cách chơi, ngoài việc mở nội dung mới? | Game | – | Chơi tay giai đoạn giữa; bản thử có thể có nút tua nhanh | GameFlow; Cook 2012; Koster 2012 |
| N7 | Mỗi giai đoạn lớn có nội dung mới cho các động cơ chính game nhắm tới (ví dụ chiến lược, hoàn thành, thiết kế, khám phá, cốt truyện)? | Game | – | Lập bảng nội dung theo giai đoạn | Quantic Foundry |
| N8 | Tính năng mới có thứ gì phá cảm giác mục tiêu (với game thư giãn: đe dọa, việc bắt buộc lặp lại, thông báo, tiếng hay màu đột ngột, so bì, khẩn cấp giả)? | Game | – | Rà khi duyệt mỗi tính năng | Project Horseshoe |
| N9 | Không có tiến độ nào gắn với giờ thật (thưởng đăng nhập, chuỗi ngày, năng lượng hồi theo giờ), không phạt vắng mặt, không đoạn cày chỉ để kéo dài; có chỗ dừng tự nhiên? | Cả hai | Tùy hồ sơ | Soát danh sách tính năng; có thể viết test "logic chính không đọc giờ hệ thống". Hồ sơ không cam kết điều này thì ít nhất: tính năng kiểu đó tắt được và vắng mặt không bị phạt | Zagal 2013; Vuorre 2022; Wood 2016; DFA (Điều 17) |
| N10 | Người mới, không ai giúp, tự xong việc chính đầu tiên trong thời gian dự án chọn (ví dụ 10 phút), hiểu các khái niệm chính, nói được một điều sẽ làm khác lần sau? Họ dừng quá 20 giây ở đâu? | Cả hai | – | Quan sát im lặng, quay màn hình | Andersen 2012; Hodent |
| N11 | Giai đoạn đầu mỗi lượt chỉ thêm một cơ chế mới? Chỉ dẫn không phủ kín màn? Lượt đầu không thể thất bại nặng? | Game | – | Soát kịch bản các lượt đầu | Andersen 2012; Hodent |

Mã bỏ: không. Mã thêm: không.

### Mảng 5. Cổng cửa hàng (C)

Bật khi phát hành qua App Store hay Google Play. Mọi câu là cổng, kiểm trước mỗi lần nộp, trên bản mới nhất của trang chính sách. Phần phương pháp của mảng này (người chấm, vòng thử) nằm ở mục 4.6 và 4.7; câu hỏi cho người thử nằm ở mục 6.

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| C1 | Bản phát hành không còn nhãn nháp, chữ giữ chỗ (lorem, TODO), nút thử, dữ liệu giả, chế độ gỡ lỗi (debug)? | Cả hai | Có | Xuất bản phát hành, mở trên máy thật, xác nhận mọi nút chỉ dành cho bản thử đã biến mất | Apple Review (2.1); Godot: xuất bản (Android) |
| C2 | Người duyệt của cửa hàng tới được mọi tính năng chính, kể cả món mua trong app, trong thời gian ngắn? Ghi chú cho người duyệt nói rõ chỗ và cách tới, kèm tài khoản thử nếu cần đăng nhập? | Cả hai | Có | Đi từ lần cài mới tới chỗ mua; đọc lại ghi chú duyệt | Apple Review (2.1, 3.1.1) |
| C3 | Mua thử thật đã thành công trên mọi cửa hàng phát hành? | Cả hai | Có | Apple: môi trường thử (Sandbox) hoặc TestFlight (công cụ phát bản thử của Apple). Google: kênh thử nội bộ kèm người thử bản quyền. Gồm cả B2–B4 | Apple ASC (TestFlight); Play: phát hành (Internal testing) |
| C4 | Ảnh cửa hàng cho thấy sản phẩm thật, hợp lứa tuổi đã khai? Đủ bộ cỡ ảnh bắt buộc cho mỗi loại máy hỗ trợ; có hình đặc trưng (1024×500) và icon (512×512) cho Google? Có ảnh riêng cho mỗi ngôn ngữ chính? | Cả hai | Có | Kiểm cỡ từng file theo trang quy cách hiện hành | Apple ASC (Screenshots); Apple Review (2.3.3, 2.3.8); Play: trang cửa hàng |
| C5 | Sản phẩm chạy không văng trên mọi loại máy đã khai hỗ trợ (iPhone, iPad, Mac, điện thoại, máy tính bảng), ít nhất trên máy ảo cỡ nhỏ nhất và lớn nhất? | Cả hai | Có | Máy thật và máy ảo | Apple Review (2.1) |
| C6 | Link chính sách quyền riêng tư công khai, ổn định, có ngày cập nhật, nằm trong App Store Connect, Play Console (trang quản lý app của Apple và Google) và một chỗ dễ thấy trong app? Nhãn quyền riêng tư của Apple và mục Data safety của Google đã điền đúng thực tế, kể cả phần của SDK? | Cả hai | Có | Mở link từ một máy lạ; đối chiếu nhãn với R3, R4 | Apple Review (5.1.1); Apple Privacy Details; Play Data Safety |
| C7 | Android: nhắm đúng API đích Google đang đòi, khai đúng loại (game hay app)? Mỗi năm, trước hạn nâng API (thường tháng 8), đã xem lại API đích và bản iOS thấp nhất? | Cả hai | Có | Đọc gói bằng `aapt2 dump badging` (công cụ của Android SDK) | Play: phát hành (Target API); Android 16 |
| C8 | Android: đã xem báo cáo trước ra mắt (Pre-launch report) của Google: không văng, khởi động không chậm? | Cả hai | Có | Xem trong Play Console sau khi tải gói lên; công cụ này khó đi sâu vào game | Play: phát hành (Pre-launch) |
| C9 | Phần miễn phí (nếu có) là một trải nghiệm trọn vẹn, không giống bản dùng thử bị cắt? | Cả hai | Có | Dùng trọn phần miễn phí | Apple Review (2.2, 4.2) (cách hiểu là suy luận) |
| C10 | Android: gói xuất là AAB (Android App Bundle, dạng gói Google Play đòi cho app mới), ký bằng khóa tải lên, đã bật Play App Signing (Google giữ khóa ký app)? | Cả hai | Có | Xem cấu hình xuất; Play Console mục App signing; sau đó chạy lại C7, B1 | Godot: xuất bản (Android); Play App Signing |
| C11g | Android: tài khoản nhà phát triển cá nhân tạo sau 13/11/2023 đã chạy thử kín với ít nhất 12 người, liên tục 14 ngày, trước khi xin phát hành? | Cả hai | Có | Xem Play Console. Quy định hay đổi: đọc lại trang trước khi lên lịch | Play: phát hành (12 testers) |

Mã bỏ: không. Mã thêm: C11g.

### Mảng 6. Thiết kế game và kinh tế (K)

K1–K7 bật cho game có tiền, tài nguyên hay điểm để tiêu; K8–K15 cho mọi game; K12 và K14 dùng được cho app. Phần lớn câu đọc được từ một bảng tính hay một máy tự chơi: sau mỗi lần đổi số liệu, sinh bảng ví của người chơi cuối mỗi giai đoạn, tổng nguồn kiếm và tổng chỗ tiêu theo loại, và phân bố các lựa chọn chính. Cook khuyên giữ chỗ tiêu nhỉnh hơn nguồn kiếm một chút, và cảnh báo kiểu hỏng "ngập": nguồn tăng như đầu tư lấn dần chỗ tiêu chỉ tăng đều (Cook 2021). Ngưỡng dưới đây là gợi ý để dự án chốt, không phải chuẩn ngành.

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| K1 | Tiền hay tài nguyên trong game có dồn ứ đến mất ý nghĩa không? | Game | – | Vẽ ví cuối mỗi giai đoạn; tính ví chia giá món đáng mua kế tiếp. Đạt khi không có quãng dài mà tiền dư gấp nhiều lần giá mọi thứ còn mua được | Cook 2021; Schreiber |
| K2 | Chuỗi kinh tế có "căng" ở mọi giai đoạn, không chỉ phần đầu? | Game | – | Bảng tổng nguồn và chỗ tiêu mỗi giai đoạn; chỗ tiêu xấp xỉ hoặc nhỉnh hơn nguồn | Cook 2021 |
| K3 | Mỗi nguồn kiếm và chỗ tiêu đã được phân loại? Có nguồn kiểu "đầu tư" nào thiếu trần hay thiếu chỗ tiêu cùng sức? | Game | – | Bảng loại: nguồn có trần, nhỏ giọt, cày, đầu tư, ngẫu nhiên; chỗ tiêu cố định, lặp lại, lũy thừa, cạnh tranh | Cook 2021 |
| K4 | Giá có tăng kịp thu nhập không? | Game | – | So tốc độ tăng của giá các thứ đáng mua với thu nhập của người chơi giỏi; không giai đoạn nào thu nhập tăng nhanh hơn hẳn mọi chỗ tiêu | Pecorella 2016; GD Economy 2021 |
| K5 | Có nguồn hay đầu vào nào thành "lựa chọn chết" (gần như không ai chọn)? | Game | – | Tỉ lệ chọn từng nguồn trong nhật ký; nguồn nào cũng được chọn ở vài tình huống rõ | Cook 2021 |
| K6 | Phần thưởng nào không tác động? | Game | – | Bỏ từng phần thưởng rồi chạy lại mô phỏng. Thứ gần như không đổi kết quả phải được gọi đúng là để thể hiện hay để kể chuyện, không quảng cáo như nâng cấp | EA 2018 |
| K7 | Kinh tế có nhạy quá không? | Game | – | Đổi từng hệ số chính lên xuống 10%; kết quả không nhảy vọt, không vượt hay tụt mốc chỉ vì một hệ số | Schreiber; EA 2018; Machinations |
| K8 | Lựa chọn chính (nơi chơi, thời điểm, chiến thuật) có tùy tình huống không? | Game | – | Đếm từ nhật ký; lựa chọn tốt nhất đổi theo tình huống; không lựa chọn nào gần như luôn đúng | Meier 2012; Cook 2021 |
| K9 | Hệ thống chấm điểm hay thi đấu có tiêu chí áp đảo không? | Game | – | Thử dồn hết vào một tiêu chí: không thắng được | Meier 2012 |
| K10 | Phần đầu (nhất là phần miễn phí) có thành một bài hướng dẫn kéo dài không? | Game | – | Ghi lúc người chơi gặp đánh đổi thật đầu tiên và thất bại nhẹ đầu tiên; cả hai nên tới sớm. Phần đầu dễ quá thì người chơi tưởng đã "thấy hết game" | Juul 2009 |
| K11 | Nhịp mở khóa có đều không? | Game | – | Vẽ lịch mở khóa theo thời gian chơi; không quãng trống quá dài, không dồn nhiều thứ phức tạp cùng lúc | Meier 2012; Cook 2012 |
| K12 | Người dùng có đủ thông tin ngay tại chỗ quyết định? | Cả hai | – | Soát các màn có quyết định: thông tin cần để chọn hiện ngay ở đó, không phải đi tìm | Meier 2012 |
| K13 | Giai đoạn giữa và cuối có căng thẳng mới (luật hay ràng buộc mới làm đổi cách chơi tốt nhất), không chỉ số to hơn? | Game | – | Liệt kê ràng buộc mới của mỗi giai đoạn | Bobrov 2024; Koster 2012 |
| K14 | Mỗi tính năng gắn với một trụ cột thiết kế (vài câu về trải nghiệm phải có) và một kiểu vui (game) hay một nhu cầu người dùng (app)? | Cả hai | – | Kiểm tài liệu thiết kế đã có trụ cột viết thành câu; tính năng không gắn được thì đánh dấu để cân nhắc cắt | MDA; Design pillars; Meier 2012 |
| K15 | Hệ thống mới đã qua 12 câu tự soát của Koster, nhất là phản hồi biến thiên, người giỏi không phải cày phần dễ, thất bại có giá? | Game | – | Trả lời từng câu; câu nào trả lời "không" thì xem lại hệ thống đó | Koster 2012 |

Mã bỏ: không. Mã thêm: không.

### Mảng 7. Giao diện và trải nghiệm (U)

Ba nguyên tắc kiểm được: mỗi lúc chỉ một hộp nổi; phản hồi ngắn và gắn đúng hành động; chuyển động không là kênh duy nhất mang tin (Apple HIG). Dạy bằng cách cho dùng, gợi ý đúng lúc, và cho trải nghiệm trước rồi mới mời mua hay xin đánh giá (Apple HIG; NN/g Onboarding). Hình "vùng ngón cái" phổ biến trên mạng có cơ sở yếu; điều đáng giữ là chạm ở góc kém chính xác hơn chạm ở giữa (Hoober).

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| U1 | Không lúc nào có hai hộp nổi chồng nhau (trừ cảnh báo hệ thống hay hộp hỏi thoát)? | Cả hai | – | Thử các lúc dễ vấp: nhiều sự kiện cùng lúc, vừa mở màn mua. Nên có hàng chờ cho hộp nổi | Apple HIG (Modality) |
| U2 | Mọi hộp nổi có tiêu đề nói rõ để làm gì, có nút đóng nhìn thấy được, và nút Back đóng được? | Cả hai | – | Mở từng hộp nổi; phần nút Back xem G7 | Apple HIG (Modality); NN/g Bottom Sheets |
| U3 | Hộp xác nhận chỉ dùng cho việc làm mất dữ liệu hay tốn tiền thật? Việc đảo ngược được thì không hỏi thừa? | Cả hai | – | Liệt kê mọi hộp xác nhận. Hỏi trước việc không đảo ngược được là ma sát tốt | NN/g Games; Sunstein 2022; DAH 2025 |
| U4 | Mọi nút có trạng thái nhấn nhìn thấy được dù ngón tay che, kèm tiếng hoặc rung khi hợp? Mọi thao tác có phản hồi ngay bằng hình hay tiếng? | Cả hai | – | Bấm từng nút chính trên điện thoại | Apple HIG (Game controls); Meier 2012 |
| U5 | Hiệu ứng phản hồi ngắn (đề xuất dưới 0,5 giây), không lặp vô hạn, không mang thông tin mà chữ hay số không có? | Cả hai | – | Quay màn hình, đếm thời lượng | Apple HIG (Motion); Hicks 2019 |
| U6 | Người mới nhìn màn chính 5 giây có nói được trạng thái quan trọng (số dư, thời gian, việc cần làm tiếp)? | Cả hai | – | Phép thử 5 giây với 3–5 người. Số cần đọc liên tục nằm cố định trên lớp HUD (lớp thông tin nằm đè lên khung cảnh), đừng giấu vào khung cảnh chỉ vì đẹp | NN/g Visual Design; York 2018 |
| U7 | Cùng một icon luôn mang cùng một nghĩa? Nút Đóng hay Quay lại nằm cùng một chỗ trên mọi màn? | Cả hai | – | Soát ảnh của mọi màn và hộp nổi | NN/g Games |
| U8 | Đặt ngón lên nút quan trọng (mua, gửi, xóa), kéo ra ngoài rồi mới nhả: không có gì xảy ra? | Cả hai | – | Thử tay trên điện thoại | WCAG 2.2 (2.5.2) |
| U9 | Xoay máy, chia đôi màn hình, đổi cỡ cửa sổ trên máy tính trong lúc đang mở hộp nổi: bố cục chuyển đúng, không vỡ, không mất dữ liệu? | Cả hai | – | Thử trên máy tính bảng và máy tính. Bố cục chọn theo cỡ cửa sổ, không theo loại máy | Window size classes; Apple HIG (Designing for games) |
| U10 | Có chuột, trackpad hay bàn phím: mọi nút bấm được bằng con trỏ, danh sách cuộn được bằng hai ngón hay bánh xe, cử chỉ chạm có cách làm tương đương? | Cả hai | – | Thử tay trên máy tính và máy tính bảng có chuột | Apple HIG (Designing for games, Pointing devices) |
| U11 | Người mới làm được hành động có ích đầu tiên trong thời gian dự án chọn (đề xuất 60 giây), không phải đọc chuỗi màn hướng dẫn? | Cả hai | – | Bấm giờ trong buổi thử | Apple HIG (Onboarding); NN/g Onboarding |
| U12 | Mỗi gợi ý hiện đúng lúc người dùng gặp tính năng đó lần đầu, và đóng được bằng một chạm? | Cả hai | – | Ghi thứ tự gợi ý trong các buổi dùng đầu | NN/g Onboarding; GAG (Trung cấp) |
| U13 | Mọi gợi ý đã hiện xem lại được ở một chỗ cố định? | Cả hai | – | Tìm lại ba gợi ý bất kỳ | Apple HIG (Onboarding); GAG (Trung cấp) |
| U14 | Không lời mời mua hay xin đánh giá nào bật ra trước khi người dùng đã trải nghiệm đủ (mốc dự án chốt)? | Cả hai | – | Dùng từ đầu tới mốc. Một mục Mua hay Khôi phục nằm yên trong menu không tính là lời mời | Apple HIG (Onboarding) |
| U15 | Bật chế độ dịch giả (pseudolocalization: tự kéo dài chuỗi thêm 30–50%, thay chữ bằng chữ có dấu) rồi đi qua mọi màn ở mọi bố cục, kể cả màn hẹp nhất: không chữ nào tràn, cắt hay chồng? | Cả hai | – | Dùng chế độ dịch giả của engine hay hệ điều hành; gỡ ra trước khi nộp. Chuỗi ngắn tới 10 ký tự có thể dài ra 200–300% khi dịch | Godot: nền tảng (Pseudolocalization); W3C Text size |
| U16 | Bật chế độ thay mọi ký tự bằng ký hiệu: không còn chuỗi nào hiện bình thường, tức là không còn chữ viết cứng trong mã? | Cả hai | – | Làm trước đợt dịch đầu tiên | Godot: nền tảng (Pseudolocalization) |
| U17 | Chữ có dấu chồng (tiếng Việt: Ẫ Ặ Ỗ Ữ Ỷ Ở, Đ) không bị cắt ở mép trên ô chữ, nút, thẻ, ở cỡ nhỏ nhất và lớn nhất, với mọi font đang dùng? | Cả hai | – | Màn thử chữ trong bản thử; xem trên từng nền tảng, vì font mỗi nơi khác nhau | VN Typography; Apple Labels (Larger Text) |
| U18 | Số, ngày, tiền viết theo quy ước của ngôn ngữ đang chọn (ví dụ "49.832" trong tiếng Việt, "49,832" trong tiếng Anh)? | Cả hai | – | Xem các màn có số ở mọi ngôn ngữ | CLDR |
| U19 | Chữ tự thu nhỏ cho vừa chỗ không bao giờ xuống dưới 11 pt (iOS) hay 12 sp (Android) với chữ thân? | Cả hai | – | Tìm mọi chỗ dùng chữ tự co trong mã | Apple HIG (Accessibility); Android A11y Guide |
| U20g | Lỗi và trạng thái chờ (đang tải, mất mạng, danh sách trống) có lời nói rõ chuyện gì xảy ra và làm gì tiếp? Không màn trắng, không vòng quay mãi, không chỉ hiện mã lỗi? | Cả hai | – | Cố ý gây lỗi: tắt mạng, nhập sai, xóa hết dữ liệu | NN/g 10 Heuristics; `nng-error-message-guidelines.md` |
| U21g | Tải nhận thức & kiến trúc thông tin gọn: áp dụng *Occam's Razor* & *Progressive Disclosure*, tránh *Choice Overload* và Feature Creep, tối ưu *Peak-End* / *Zeigarnik* lành mạnh, tôn trọng *Paradox of the Active User*? | Cả hai | – | Soát luồng chính và các màn cài đặt; đếm số lựa chọn cạnh tranh trên mỗi màn | Sweller 2019; Laws of UX; GOV.UK / USWDS |

#### Ma trận 9 Trạng thái UI QA (kiểm cho mọi màn chính & luồng giao dịch)

| # | Trạng thái | Kiểm gì | Câu liên quan |
| --- | --- | --- | --- |
| 1 | **Normal / Happy path** | Dữ liệu chuẩn, luồng hoàn thành trọn vẹn | U6, U11 |
| 2 | **Empty** | Chưa có dữ liệu: có giải thích & nút hành động đầu tiên | U20g |
| 3 | **Loading** | Có skeleton / spinner / phản hồi `< 400 ms`, không đơ | U20g, F9g |
| 4 | **Error** | Lời báo rõ nguyên nhân + bước sửa tiếp, không lộ mã lỗi thô | U20g |
| 5 | **Offline** | Không sập, không quay mãi; báo rõ tính năng nào dùng được offline | U20g, F10g, B4 |
| 6 | **Overflow / Long i18n text** | Chuỗi dài, dấu chồng tiếng Việt, số lớn, 200% font không cắt/tràn | U15, U17, A1, G6 |
| 7 | **Permission Deny** | Người dùng từ chối camera/vị trí/thông báo: phần còn lại vẫn chạy | R8g, Q11g |
| 8 | **Interruption** | Xoay màn hình (dọc ↔ ngang), chia đôi màn, khóa máy, chuyển app, cuộc gọi tới: không mất dữ liệu hay vỡ modal | U9, G8, Q2 |
| 9 | **Undo / Recover** | Hủy được việc chưa vĩnh viễn; hộp xác nhận chỉ cho việc mất dữ liệu/tốn tiền thật | U3, U8 |

Mã bỏ: không. Mã thêm: U20g, U21g.

### Mảng 8. Tiếp cận: màn chạm, chữ, màu (G) và người khuyết tật (A)

G là các câu tối thiểu mà mọi người dùng đều hưởng lợi; A là các câu sâu hơn cho người khuyết tật. WCAG (chuẩn trợ năng của W3C, viết cho web nhưng cũng dùng cho app) và hướng dẫn của Apple, Android, Xbox là nguồn chính. Apple có 9 nhãn Dinh dưỡng Trợ năng (Accessibility Nutrition Labels); một nhãn chỉ được khai khi mọi việc chính làm được bằng tính năng đó, và phải khai riêng cho từng loại máy (Apple Labels). Một số engine game chưa hỗ trợ trình đọc màn hình hay chưa đọc được thiết lập trợ năng trên iOS, Android; khi đó tùy chọn phải tự làm trong app. Khoảng 1 trên 4.000 người có thể lên cơn khi gặp hình nhấp nháy (XAG).

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| G1 | Chữ thường tương phản từ 4,5:1, chữ lớn (từ 18 pt hoặc chữ đậm) từ 3:1; nút, viền, icon trạng thái từ 3:1; trên mọi nền (sáng, tối, ảnh)? | Cả hai | Có | Đo từng cặp màu bằng công cụ đo tương phản; đo cả chế độ tối và chữ đặt trên ảnh | Apple HIG (Accessibility); Apple Labels (Contrast); Visa WCAG; Unity A11y |
| G2 | Chiều cao thân chữ nhỏ nhất trên máy thật đạt khoảng 4,6 mm? | Cả hai | – | Đo trên ảnh chụp, quy đổi theo mật độ màn hình (tương đương 18 px ở 100 DPI, ước tính) | XAG (101) |
| G3 | Không thông tin cốt yếu nào chỉ báo bằng màu (đúng hay sai, lãi hay lỗ, còn hay hết, trạng thái)? | Cả hai | Có | Dùng trọn một luồng chính với bộ lọc Grayscale (thang xám) của hệ điều hành | GAG (Cơ bản); Apple Labels (No Color) |
| G4 | Mọi vùng chạm từ 44×44 pt trên iOS (nút phụ không dưới 28×28 pt), từ 48×48 dp và cách nhau từ 8 dp trên Android? Nút sát mép hay ở góc có vùng chạm lớn hơn nút ở giữa? | Cả hai | Có | Đo trên ảnh chụp; icon nhỏ phải nằm trong vùng chạm lớn hơn nó | Apple HIG (Accessibility, Game controls); Android A11y Guide; Hoober |
| G5 | Khối chữ dài giãn dòng từ 1,5, không quá khoảng 80 ký tự mỗi dòng, không viết hoa toàn bộ? Chữ dài sang trang bằng chạm, không tự chạy theo giờ? | Cả hai | – | Xem các màn nhiều chữ và hộp thoại | XAG (101); GAG (Cơ bản) |
| G6 | Không chữ hay nút nào nằm dưới tai thỏ, Dynamic Island (vùng đen ở đỉnh màn iPhone đời mới), thanh trạng thái, thanh Home hay thanh cử chỉ? Chữ mọi ngôn ngữ không tràn ở màn hẹp nhất được hỗ trợ, ở mọi bố cục? | Cả hai | Có | Chụp ảnh trên máy thật và máy ảo cỡ nhỏ nhất; dùng dịch giả (U15) để tìm chỗ tràn trước khi có bản dịch | Android 16; XAG (101); Apple HIG (Game controls) |
| G7 | Android: nút Back (cả ba phím lẫn cử chỉ vuốt) đóng lớp trên cùng trước (hộp nổi, bảng, màn con) rồi mới lùi màn, và không bao giờ làm mất dữ liệu? Game nên hỏi trước khi thoát ở màn gốc | Cả hai | Có | Thử trên bản phát hành, trên bản Android mới nhất và máy cũ nhất. Nhắm API 36 thì phải dùng cơ chế Back mới; engine đã sửa thì vẫn phải thử trên máy thật | Android 16; Godot: xuất bản (PR 117653) |
| G8 | Khóa máy, chuyển ứng dụng, xoay máy giữa chừng rồi quay lại: không mất trạng thái? | Cả hai | – | Thử ở nhiều lúc: giữa thao tác, giữa hoạt cảnh, lúc đang mở màn mua. iOS chỉ cho khoảng 5 giây để làm xong việc sau khi app xuống nền. Mất tiến độ khi app bị tắt hẳn xem Q2 | Korhonen 2006; Godot: nền tảng (Node) |

Mã bỏ: không. Mã thêm: không.

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| A1 | Có cài đặt cỡ chữ (theo hệ thống hoặc trong app) tới ít nhất 200% cho chữ thân? Ở 200% không chồng chữ, không cắt tới mức không đọc được, mọi việc chính vẫn làm được? | Cả hai | – | App dựng bằng giao diện gốc của hệ điều hành thường theo được cỡ chữ hệ thống; engine game thường phải tự làm. Nên cho xuống dòng thay vì cắt | Apple Labels (Larger Text); Android A11y Test |
| A2 | Có cách giảm chuyển động (theo thiết lập hệ thống hoặc công tắc trong app): tắt thị sai, xoay, phóng, chuyển động kéo dài; chuyển động mang nghĩa thì thay bằng mờ dần? | Cả hai | – | Bật thiết lập rồi đi qua mọi hoạt cảnh | Apple Labels (Reduced Motion); Apple HIG (Accessibility); XAG (117) |
| A3 | Mọi hiệu ứng chớp sáng không quá 3 chớp mỗi giây trên vùng lớn hơn khoảng 20–25% màn hình, và không chớp màu đỏ bão hòa? | Cả hai | Có | Quay toàn màn hình, đếm khung hoặc dùng PEAT (công cụ đo nhấp nháy, miễn phí); lưu bằng chứng kèm phiên bản. Bỏ hẳn chớp sáng tốt hơn ghi cảnh báo | WCAG 2.2 (2.3.1); XAG (118); Epilepsy 2024 |
| A4 | Không rung máy quay? Máy quay không tự xoay, tự phóng khi người dùng không điều khiển? Độ nhạy xoay chỉnh được? | Game | – | Xoay nhanh, xoay chậm, phóng to thu nhỏ | XAG (117); GAG (Trung cấp) |
| A5 | Nhạc, tiếng động, giọng nói chỉnh âm lượng riêng được? Tín hiệu nào báo bằng âm thanh cũng có tín hiệu hình, và có phụ đề nếu có lời nói? | Cả hai | – | Dùng trọn một luồng khi tắt tiếng | GAG (Trung cấp); Apple HIG (Designing for games) |
| A6 | Không thông tin quan trọng nào tự biến mất trước khi kịp đọc, hoặc nếu có thì xem lại được? Không thao tác nào bị giới hạn thời gian gắt? | Cả hai | – | Tìm mọi thông báo tự ẩn | GAG (Trung cấp); Apple HIG (Accessibility) |
| A7 | Đã tự đánh giá 9 nhãn Dinh dưỡng Trợ năng của Apple, riêng cho từng loại máy, theo các việc chính (mở lần đầu, việc chính, mua, cài đặt)? Chỉ khai nhãn đạt trọn? | Cả hai | Nếu khai nhãn | Lập bảng tự đánh giá, làm lại mỗi bản cập nhật. Nhãn hiện còn tự nguyện; không khai thì không phải làm gì thêm | Apple Labels |
| A8 | Đặt cỡ chữ hệ thống lớn nhất (Android 200%, iOS Dynamic Type lớn nhất) và bật kính lúp: sản phẩm phản ứng thế nào? Accessibility Scanner (công cụ soát trợ năng của Android) báo gì? | Cả hai | – | Ghi kết quả kèm ảnh | Android A11y Test |
| A9 | Mọi cử chỉ nhiều ngón (chụm để phóng, xoay hai ngón) có cách làm bằng một ngón (nút cộng trừ, nút xoay, chạm đúp)? | Cả hai | – | Thử bằng một ngón; có lợi cả cho người cầm máy một tay | WCAG 2.2 (2.5.1); Apple HIG (Accessibility) |
| A10 | Không thao tác nào bắt giữ ngón lâu, chạm hai ngón cùng lúc, hay chạm vào vật đang di chuyển, trừ khi đó là thử thách cốt lõi và có tùy chọn thay thế? | Cả hai | – | Soát mọi thao tác | GAG (Trung cấp) |
| A11 | Chỉ dẫn quan trọng không bao giờ chỉ có chữ; luôn kèm icon, mũi tên hay vùng được làm nổi? | Cả hai | – | Soát hướng dẫn lần đầu và các dấu nhiệm vụ | GAG (Trung cấp) |
| A12 | Trình đọc màn hình (VoiceOver của Apple, TalkBack của Android) dùng được cho việc chính: nút có nhãn, thứ tự đọc hợp lý, vật chỉ để trang trí bị giấu? Engine chưa hỗ trợ trên nền tảng nào thì ghi rõ và xem lại mỗi lần nâng engine? | Cả hai | – | Bật trình đọc màn hình, làm một việc chính mà không nhìn màn hình | Apple HIG (Accessibility); Android A11y Test; Godot: nền tảng (DisplayServer) |
| A13 | Sản phẩm lấy thiết lập trợ năng của hệ điều hành (giảm chuyển động, tăng tương phản, chữ đậm) làm mặc định cho cài đặt trong app, trên mọi nền tảng mà engine đọc được? | Cả hai | – | Bật thiết lập trong hệ thống rồi mở sản phẩm | Apple HIG (Designing for games); Godot: nền tảng (DisplayServer) |
| A14g | Có liên lạc giữa người dùng (nhắn tin, gọi thoại, gọi video) và phát hành ở Mỹ: phần liên lạc dùng được với người khuyết tật theo luật CVAA? | Cả hai | – | Đọc hướng dẫn của FCC; đối chiếu từng tính năng liên lạc | FCC CVAA |

Mã bỏ: không. Mã thêm: A14g.

### Mảng 9. Thói quen và hành vi (Q)

Thói quen là liên kết giữa bối cảnh và phản ứng, học qua lặp lại có thưởng. Kiểu thưởng theo khoảng thời gian (như năng lượng hồi theo giờ) dễ tạo thói quen nhất, và thói quen đó vẫn chạy kể cả khi phần thưởng đã mất giá (Wood 2016). Trung bình cần khoảng 66 ngày để một việc mới thành gần như tự động, dao động rất rộng (Lally 2010). Người dùng rời sản phẩm dễ chịu nhất ở chỗ khép lại, và rất coi trọng việc không mất tiến độ (Alexandrovsky 2024). Ma sát là xấu (sludge) khi cản người dùng làm điều họ muốn, là tốt khi giúp họ dừng lại trước việc không đảo ngược được (Sunstein 2022).

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| Q1 | Vắng mặt có bị phạt không? | Cả hai | – | Bỏ sản phẩm một tuần đời thực rồi quay lại: không mất gì, không có lời gây cảm giác tội lỗi | Code of ethics; ACDP 2023 |
| Q2 | Dừng đột ngột có mất tiến độ không? | Cả hai | – | Đưa xuống nền giữa chừng rồi để hệ điều hành tắt app (hoặc dùng hẹn giờ ứng dụng của Digital Wellbeing); mở lại thì còn nguyên. Lưu khi xuống nền phải xong trong khoảng 5 giây trên iOS | ICO (chuẩn 5); Alexandrovsky 2024; Digital Wellbeing; Godot: nền tảng (Node) |
| Q3 | Cuối mỗi lượt hay phiên có một trạng thái yên để dừng mà không mất gì, không bị nhử? Nội dung mới hiện ngay sau khi xong một lượt có tạo áp lực "làm tiếp ngay" không? | Cả hai | – | Dùng ba lượt, quan sát lúc vừa xong; hỏi P11. Với app, tự phát tiếp và cuộn không hồi kết cũng tính (suy luận) | Alexandrovsky 2024; ACDP 2023 |
| Q4 | Người dùng đoán được một lượt hay một phiên mất bao lâu? | Cả hai | – | Bấm giờ ở 3 người (mới và quen); so với câu trả lời P12 | DAH 2025 |
| Q5 | Lúc dùng buổi tối, khuya: màu và âm thanh dịu, không chớp sáng hay âm thanh dồn dập; không có cơ chế cố ý kéo dài lúc khuya? | Cả hai | – | Dùng trong phòng tối; xem cả chế độ tối nếu có | Giấc ngủ |
| Q6 | Sản phẩm không bắt nghỉ, không bật bảng nhắc giờ giữa chừng, không tự áp giới hạn? Nếu hỗ trợ tự điều chỉnh thì chỉ cho xem thông tin một cách thụ động, người dùng tự chọn? | Cả hai | – | Soát tính năng. Lời khuyên nhắc nghỉ cho trẻ (ICO) va với việc người dùng ghét bị bắt nghỉ: nếu làm thì để người dùng tự bật | Alexandrovsky 2024; ICO (Games) |
| Q7 | Lựa chọn có lợi cho người dùng (từ chối, bỏ qua, tắt tiếng, thoát, hủy) có tốn nhiều chạm hơn lựa chọn có lợi cho sản phẩm (mua, tiếp tục, đăng ký) không? | Cả hai | – | Đếm số chạm cho từng cặp. Chưa có ngưỡng có bằng chứng, chỉ so hai chiều | Sunstein 2022; Thaler 2018 |
| Q8 | Mọi yếu tố ngẫu nhiên ảnh hưởng tới kết quả đều phản hồi theo lựa chọn của người dùng? Không có nguồn thưởng ngẫu nhiên lặp lại được ngay (kéo làm mới kiểu máy đánh bạc)? | Cả hai | – | Soát tính năng và dữ liệu | Hopson 2012; ACDP 2023 |
| Q9 | Có lợi thế nào chỉ vì ngồi dùng nhiều giờ liền trong một phiên không? | Cả hai | – | Soát tính năng | ICO (chuẩn 5) |
| Q10 | Điểm Digital Attention Heuristics (8 nguyên tắc) kỳ này so với kỳ trước? | Cả hai | – | Chạy công cụ chấm trên web, lưu báo cáo và biểu đồ radar. Công cụ viết cho giao diện số nói chung, chưa kiểm riêng cho game | DAH 2025 |
| Q11g | Thông báo đẩy (nếu có): chỉ xin phép khi người dùng hiểu để làm gì (suy luận); tắt được theo từng loại; không dùng nỗi sợ bỏ lỡ hay hình phạt để kéo người dùng quay lại; không bắt bật để đổi lấy tính năng hay phần thưởng? | Cả hai | – | Liệt kê mọi loại thông báo: nội dung, lúc gửi, cách tắt | Apple Review (5.1.2(i)); Project Horseshoe; ICO (Games); ACDP 2023; DFA (Điều 17) |
| Q12g | Thiết kế thói quen theo **`B = MAP`** và **`EAST`**: giảm ma sát (*Ability*) trước khi đẩy nhắc nhở (*Prompt*); vòng lặp bền vững, nhân văn khi người dùng lỡ 1 ngày (không reset phạt nặng)? | Cả hai | – | Soát Onboarding, nhắc nhở, streak (nếu có) | Fogg B=MAP; BIT EAST; PMC11161714 |

Mã bỏ: không. Mã thêm: Q11g, Q12g.

### Mảng 10. Đạo đức thiết kế (D)

Bộ khung gọn vừa sức một nhóm nhỏ: phân tích bên liên quan và kịch bản giá trị (VSD); Digital Attention Heuristics (mảng 9); các chuẩn chính của Bộ quy tắc trẻ em ICO; khung RITEC-8 của UNICEF; và đề xuất Digital Fairness Act của EU làm phép thử hướng tới tương lai. Rối loạn chơi game chỉ gặp ở một tỉ lệ nhỏ người chơi (WHO). Phản ứng tương xứng là không dựng tính năng cưỡng bách ngay từ đầu, và tránh cả hai cực: thao túng, hoặc lên lớp và bắt nghỉ. Phán xét bằng bằng chứng, không bằng cảm tính (Hodent 2024).

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| D1 | Người làm có tự dùng sản phẩm này không? Nó có làm đời người dùng tốt hơn chút nào (thư giãn, học được, làm chủ được việc)? | Cả hai | – | Chủ dự án trả lời hai câu, ghi vào báo cáo kỳ. Ô cần tránh: làm thứ mình không dùng và không giúp ai | Eyal |
| D2 | Mỗi cơ chế "đẩy" (lời mời mua, nhắc nhở, quà giới thiệu, lựa chọn mặc định) có giải thích thẳng được trước công chúng mà không ngại? | Cả hai | – | Viết một câu giải thích công khai cho từng cơ chế | Thaler 2018 |
| D3 | Mỗi bản lớn có một trang bên liên quan (trực tiếp, gián tiếp) và hai kịch bản giá trị, trong đó một kịch bản về người dùng nhỏ tuổi hay dễ tổn thương (ví dụ một em 9 tuổi dùng máy của bố mẹ lúc 22 giờ)? | Cả hai | – | Viết trang đó trong báo cáo kỳ | VSD |
| D4 | Đã đi qua các chuẩn 1, 3, 4, 5, 7, 13 của Bộ quy tắc trẻ em ICO (khi trẻ dưới 18 tuổi có thể dùng); chuẩn nào không áp dụng thì ghi lý do? | Cả hai | – | Bảng từng chuẩn. Bộ quy tắc áp cả cho sản phẩm không nhắm tới trẻ nếu có đáng kể trẻ dùng | ICO (15 chuẩn, Games, Likely) |
| D5 | Đã chấm tám chiều RITEC-8 (an toàn, đa dạng, tự chủ, cảm xúc, năng lực, quan hệ, sáng tạo, bản sắc), ghi cả điểm mạnh? | Cả hai | – | Bảng tám dòng. Đây là lăng kính, không phải danh sách phải tích đủ; khung viết cho chơi số, app dùng để tham khảo | RITEC |
| D6 | Mỗi cam kết giá trị của dự án (ví dụ "không ép thời gian", "không thu dữ liệu", "không bán lợi thế") có một test tự động hay một dòng trong sổ quyết định giữ nó? | Cả hai | – | Đối chiếu danh sách cam kết (hồ sơ, dòng 15) với test và sổ quyết định | IEEE 7000 |
| D7 | Luật ở các thị trường phát hành có gì mới ảnh hưởng tới sản phẩm không? | Cả hai | – | Mỗi quý xem tiến trình Digital Fairness Act (EU); mỗi 6 tháng xem bản sửa Bộ quy tắc trẻ em ICO và COPPA; thêm luật của các thị trường khác ghi trong hồ sơ | DFA; ICO; COPPA |
| D8 | Trang cửa hàng và chữ trong sản phẩm không hứa lợi ích sức khỏe tâm thần hay chữa lành chưa có bằng chứng; chỉ tả cảm giác ("thư thái", "dễ chịu")? | Cả hai | – | Đọc trang cửa hàng và chữ quảng bá (suy luận từ cách WHO định nghĩa rối loạn chơi game) | WHO |

Mã bỏ: không. Mã thêm: không.

### Mảng 11. Bảo mật (B)

OWASP MASVS v2 (chuẩn bảo mật cho app di động của OWASP, một tổ chức phi lợi nhuận về bảo mật phần mềm) có 24 kiểm soát trong 8 nhóm: lưu trữ, mật mã, xác thực, mạng, nền tảng, mã nguồn, chống sửa, riêng tư. Làm tương xứng với thứ cần giữ. App không mạng, không tài khoản thì tập trung vào lưu trữ, mã nguồn và thư viện, nền tảng; chống sửa và chống dịch ngược chỉ làm vừa phải. Có mua trong app mà không có máy chủ: coi cửa hàng là nguồn sự thật, bản lưu "đã mua" trên máy chỉ là bộ đệm để dùng khi mất mạng. B13g–B15g chỉ bật khi có mạng, tài khoản hay máy chủ.

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| B1 | Android: manifest (file khai quyền và cấu hình của app) sau khi gộp cả thư viện có sao lưu (`allowBackup`) đúng quyết định đã ghi, không `debuggable`, không quyền thừa? | Cả hai | Có | Xem manifest trong gói xuất. Tắt sao lưu thì người đổi máy mất dữ liệu (lượt mua vẫn khôi phục được): đây là quyết định sản phẩm, phải ghi rõ | Godot: xuất bản (Android); MASVS; OWASP Top 10 (M8) |
| B2 | Chỉ mở quyền với giao dịch đã xác minh (iOS) và trạng thái đã mua PURCHASED (Android); lần mua đang chờ chỉ báo "đang chờ"? | Cả hai | Có | Thử bằng môi trường thử StoreKit và thẻ thử "chậm" của Google Play | StoreKit; Play Billing |
| B3 | Android: mọi lần mua được xác nhận (acknowledge) trong 3 ngày; mở lại app thì xác nhận nốt lần mua còn sót; lỗi tạm thời không làm người mua thật bị hoàn tiền oan? | Cả hai | Có | Mua thử, tắt app trước khi xác nhận, mở lại; xem trạng thái trong Play Console sau 3 ngày. Không xác nhận thì Google tự hoàn tiền và thu quyền | Play Billing |
| B4 | Cửa hàng (hay máy chủ) là nguồn sự thật: hoàn tiền hay thu hồi làm mất quyền ở lần mở kế tiếp có mạng; mất mạng không làm mất quyền đã có; mở app thì đọc quyền đang có, để người cài lại không phải chờ? | Cả hai | – | Hoàn tiền thử trong môi trường thử; bật chế độ máy bay rồi mở app | StoreKit; Play Billing (Security) |
| B5 | File lưu, cài đặt hay bộ đệm bị hỏng hoặc bị sửa sai định dạng không làm sập app và không tự mở quyền? | Cả hai | Có | Test tự động nạp dữ liệu rác, thiếu khóa, sai kiểu | MASVS; OWASP Top 10 (M4) |
| B6 | Gói xuất không chứa bí mật: khóa API bí mật (ví dụ chuỗi bắt đầu bằng `sk_`), khóa ký, file cấu hình có mật khẩu, mã định danh không cần? | Cả hai | Có | Giải nén gói AAB và IPA (gói cài của iOS), tìm chuỗi | OWASP Top 10 (M1); MASVS |
| B7 | Kho mã (git) bỏ qua file khóa ký và hồ sơ ký (`*.keystore`, `*.jks`, `*.p12`, `*.mobileprovision`, file cấu hình chứa mật khẩu); không file nào loại đó đang bị theo dõi? | Cả hai | – | Đọc `.gitignore`; chạy `git ls-files` | Godot: xuất bản (VCS) |
| B8 | Mỗi thư viện bên thứ ba quan trọng (mua hàng, quảng cáo, đăng nhập, phân tích) được ghim phiên bản, có ghi mã băm của gói tải, giấy phép và ghi chú bên thứ ba đi kèm bản phát hành? Có lớp ngăn để thay được nếu thư viện ngừng? | Cả hai | – | Đối chiếu ghi chép với thư mục thư viện | MASVS; OWASP Top 10 (M2) |
| B9 | Thư viện quan trọng có bản mới, lỗ hổng, hạn ngừng hỗ trợ nào không? Bộ câu này còn khớp cấu trúc mới của OWASP MAS không? | Cả hai | – | Mỗi quý xem trang phát hành; mỗi năm đối chiếu danh mục điểm yếu MASWE và các bài kiểm MASTG | MAS news 2026 |
| B10 | Nâng engine, framework hay công cụ dựng xong đã chạy lại C1, C6, C7, C10, B1, R1? | Cả hai | – | Dùng danh sách kiểm sau khi nâng | Godot: xuất bản; Apple Required Reason |
| B11 | Quyết định không dùng máy chủ xác minh, không mã hóa gói, không kiểm toàn vẹn bản cài vẫn hợp với số liệu thật (tỉ lệ hoàn tiền, dấu hiệu bản lậu)? | Cả hai | – | Xem số liệu cửa hàng sau 3 và 12 tháng phát hành. Mã hóa gói khi khóa nằm ngay trong bản cài chỉ làm chậm kẻ dịch ngược | Godot: xuất bản (PCK); Play Integrity |
| B12 | Đã mở thử khóa tải lên từ bản dự phòng; xác thực hai bước của tài khoản nhà phát triển còn bật; danh sách người có quyền đúng? | Cả hai | – | Thử thật, ghi ngày; giữ hai bản sao khóa ở hai nơi. Với người làm một mình, rủi ro lớn nhất là mất khóa chứ không phải bị trộm (suy luận) | Play App Signing |
| B13g | Có kết nối mạng: mọi kết nối dùng HTTPS (mã hóa bằng TLS), không tắt bước kiểm chứng chỉ, không gửi dữ liệu nhạy cảm qua đường không mã hóa? | Cả hai | Có | Theo dõi mạng bằng proxy (phần mềm đứng giữa để xem app gửi gì) trên máy thử; tìm chuỗi `http://` trong mã | MASVS (NETWORK) |
| B14g | Có tài khoản: mật khẩu và mã đăng nhập (token) không lưu dạng chữ trơn, không ghi vào nhật ký; dùng kho khóa của hệ thống (Keychain của Apple, Keystore của Android); đăng xuất thì xóa? | Cả hai | Có | Đọc mã phần lưu trữ; xem nhật ký khi đăng nhập | MASVS (STORAGE, AUTH); OWASP Top 10 (M1, M9) |
| B15g | Có máy chủ: mọi kiểm tra quan trọng (quyền đã mua, quyền xem dữ liệu của người khác) làm ở máy chủ, không tin dữ liệu app gửi lên (`OWASP A01:2025 Broken Access Control`)? | Cả hai | – | Trên môi trường thử, gửi yêu cầu đã sửa tay tới máy chủ | Play Billing (Security); MASVS (AUTH); OWASP Top 10:2025 |
| B16g | Giao dịch / thao tác nhạy cảm có **idempotency** (chống trừ tiền hai lần, tạo đơn trùng hoặc ghi đè sai khi bấm đúp, mạng chập chờn hoặc retry)? | Cả hai | Có | Bấm đúp nhanh, ngắt mạng giữa request, gửi lại cùng idempotency key trên môi trường thử | Play Billing; StoreKit; OWASP ASVS 5.0 |

Mã bỏ: không. Mã thêm: B13g, B14g, B15g, B16g.

### Mảng 12. Quyền riêng tư (R)

Không thu dữ liệu không có nghĩa là không có việc phải làm: cả hai cửa hàng đều bắt có link chính sách quyền riêng tư và bắt điền phần khai, kể cả khi không thu gì. Theo Apple, "thu thập" là gửi dữ liệu ra khỏi máy và giữ lâu hơn mức cần để phục vụ yêu cầu ngay lúc đó; dữ liệu do SDK bên thứ ba thu vẫn tính là của app (Apple Privacy Details). GDPR và COPPA chỉ bị kích hoạt khi xử lý dữ liệu cá nhân. Nhưng phong cách dễ thương, nhân vật hoạt hình là yếu tố mà cơ quan quản lý và cửa hàng xét khi đánh giá sản phẩm có nhắm tới trẻ em không (COPPA; Play: chính sách).

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| R1 | iOS: file khai quyền riêng tư (`PrivacyInfo.xcprivacy`) khai đủ lý do dùng các API cần lý do (ví dụ UserDefaults, mốc thời gian file, dung lượng đĩa, thời gian khởi động máy) của app và của từng thư viện động? Báo cáo quyền riêng tư của Xcode không báo thiếu? | Cả hai | Có | Chạy "Generate Privacy Report" trên bản archive (bản dựng để nộp) trong Xcode; theo dõi email cảnh báo của App Store Connect | Apple Required Reason; Godot: xuất bản (iOS) |
| R2 | Không đọc bộ nhớ tạm (clipboard) khi người dùng không yêu cầu; chỉ ghi khi người dùng bấm chép hay chia sẻ? | Cả hai | – | Tìm lệnh đọc bộ nhớ tạm trong mã. Hệ điều hành mới báo cho người dùng mỗi khi app đọc | Pasteboard |
| R3 | Những gì app và mọi SDK gửi ra khỏi máy khớp đúng với nhãn Apple, Data safety và chính sách? Khai "không thu thập" thì không có SDK phân tích, quảng cáo, báo lỗi, không gọi mã định danh máy? | Cả hai | Có | Liệt kê thư viện trong bản dựng; theo dõi mạng khi dùng, kể cả lúc mua và khôi phục | Apple Privacy Details; Play Data Safety; Apple Review (5.1.4); COPPA |
| R4 | Chính sách quyền riêng tư nói đủ: thu gì (hay không thu), lưu ở đâu, ai xử lý thanh toán, chia sẻ với ai, cách xóa dữ liệu, email hỗ trợ dùng làm gì và giữ bao lâu, câu về trẻ em, ngày cập nhật? Không có câu sai sự thật (ví dụ "không dùng mạng" trong khi việc mua cần mạng)? | Cả hai | – | Đọc chính sách đặt cạnh danh sách tính năng | Apple Privacy Details; EU Data Protection; COPPA |
| R5 | Chính sách quyền riêng tư của các cửa hàng có đổi gì ảnh hưởng tới sản phẩm không? | Cả hai | – | Mỗi quý đọc lại Apple 5.1.x, 3.1.1, 1.3; App privacy details; Data safety; Families; ghi ngày đã xem. Đợt đổi lớn thường quanh WWDC (tháng 6) và hạn API của Google (tháng 8) | Apple Review; Play Data Safety |
| R6 | Thay đổi nào làm sản phẩm mở mạng, thêm SDK, thêm đăng nhập hay thu thêm dữ liệu thì đã rà lại cả nhóm R và C6, cập nhật nhãn trước khi gửi duyệt? | Cả hai | – | Điểm kích hoạt: bật quyền internet, thêm thư viện, thêm lệnh gọi mạng | Apple Privacy Details; Play Data Safety |
| R7g | Có tài khoản: người dùng xóa được tài khoản và dữ liệu ngay trong app, và với Google Play còn có cách yêu cầu xóa từ trang web? | Cả hai | Có | Tạo tài khoản thử rồi xóa; kiểm dữ liệu đã bị xóa ở máy chủ | Apple Review (5.1.1(v)); Play: xóa tài khoản |
| R8g | Có xin quyền (vị trí, ảnh, danh bạ, micro): chỉ xin khi cần tới tính năng đó, nói rõ để làm gì; từ chối thì phần còn lại vẫn dùng được? | Cả hai | – | Từ chối từng quyền rồi dùng lại sản phẩm. Ý "từ chối vẫn dùng được" là suy luận từ 5.1.1, chưa đối chiếu lời văn | Apple Review (5.1.1); MASVS (PRIVACY) |
| R9g | Có quảng cáo hay theo dõi người dùng qua app và web khác: xin phép App Tracking Transparency (hộp hỏi phép theo dõi của Apple) trước khi theo dõi; không ép đồng ý để đổi lấy tính năng; dữ liệu SDK quảng cáo thu đã khai đủ? | Cả hai | Có | Liệt kê SDK quảng cáo, đối chiếu nhãn; thử từ chối theo dõi rồi dùng tiếp | Apple Review (5.1.2(i)); Apple Privacy Details; Play Data Safety |
| R10g | **Phát hành tại Việt Nam (từ 2026):** đáp ứng Luật Bảo vệ dữ liệu cá nhân **91/2025/QH15** & Nghị định **356/2025** (thông báo minh bạch, sự đồng ý rõ ràng trước khi xử lý dữ liệu cá nhân, quyền xem/sửa/xóa dữ liệu, không chuyển/chia sẻ trái phép)? | Cả hai | Tùy hồ sơ | Đối chiếu chính sách & luồng consent thực tế với văn bản luật hiện hành *(không thay tư vấn pháp lý)* | VN PDPL 2026 (`library/06-.../vietnam-personal-data-protection-2026.md`) |

Mã bỏ: không. Mã thêm: R7g, R8g, R9g, R10g.

### Mảng 13. Hiệu năng (F, cùng H11, H12)

Mỗi khung hình chỉ có 16,7 ms ở 60 khung mỗi giây, 33,3 ms ở 30 khung. Khung ngắn xen khung dài cũng bị người dùng thấy là giật (Frame Pacing). Google coi một phiên game là "chậm" khi hơn 25% số khung trễ quá 50 ms (Android vitals). Sản phẩm nhịp chậm thường nên nhắm khung hình đều nhịp trên máy yếu nhất hơn là khung hình cao mà chập chờn; không đặt giới hạn khung hình thì máy màn 120 Hz có thể vẽ nhiều hơn mức cần, tốn pin và nóng máy (suy luận). Bộ test chạy không màn hình không đo được hiệu năng: phải đo trên máy thật, ở bản phát hành.

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| F1 | Đã chốt mức khung hình mục tiêu trên máy yếu nhất, và có đặt giới hạn khung hình hay không? Có ghi thời gian khung ở phân vị 95 hay 99 (mức mà 95% hay 99% số khung nhanh hơn), không chỉ trung bình? Game trên Android: thư viện nhịp khung (Frame Pacing) có bật? | Cả hai | – | Ghi quyết định vào hồ sơ; đo bằng công cụ của engine hay hệ điều hành | Frame Pacing; Godot: hiệu năng (General); Apple HIG (Motion) |
| F2 | Dùng liên tục 20–30 phút trên máy yếu nhất: khung hình ở phút cuối không tụt quá mức dự án chọn (ví dụ 20%) so với phút thứ hai? | Cả hai | – | Ghi kèm nhiệt độ phòng và máy có nóng tay không | Thermal API |
| F3 | Bộ nhớ khi dùng thấp hơn hẳn ngưỡng của Android vitals (với game, ngưỡng theo hạng RAM, ví dụ 2,25 GB ở máy 4 GB)? Trên iOS, đi hết các màn nặng không bị hệ thống tắt? | Cả hai | – | Công cụ đo của engine và hệ điều hành. Ngưỡng bộ nhớ của Play cho game bắt đầu ảnh hưởng hiển thị từ 15/02/2027 (đang ở dạng xem trước) | Android vitals; Apple Memory |
| F4 | Khởi động lạnh (mở khi app chưa có trong bộ nhớ) dưới 5 giây, ấm dưới 2 giây, nóng dưới 1,5 giây, trên máy yếu nhất? | Cả hai | – | Bấm giờ từ lúc chạm icon tới khung hình đầu | Android vitals (Startup) |
| F5 | Gói tải mỗi nền tảng dưới 200 MB, hoặc dưới mức dự án chọn? | Cả hai | – | Ghi con số mỗi bản phát hành | Size Limits |
| F6 | Trên máy yếu nhất, đồ họa chạy đúng đường dự định (ví dụ Vulkan hay Metal, giao diện đồ họa của Android và Apple), không tự lùi về đường dự phòng làm hình khác đi? | Game | – | So ảnh; đọc nhật ký khởi động của bản gỡ lỗi | Godot: hiệu năng (Renderers) |
| F7 | Không giữ máy thức khi chạy nền, không tự thức dậy làm việc nền thừa? | Cả hai | – | Soát mã trước khi phát hành; sau đó xem Android vitals | Android vitals |
| F8 | Có một cảnh hay luồng đo chuẩn cố định, ghi khung hình trung bình, phân vị 95, số lệnh vẽ và bộ nhớ ra file, mỗi bản mỗi máy một dòng; báo đỏ khi phân vị 95 tệ hơn bản trước quá mức chọn (ví dụ 10%)? | Cả hai | – | Cảnh đo chỉ có ở bản thử. Tách số theo trạng thái (màn chính, lúc thao tác, hoạt cảnh) | Godot: hiệu năng (Profiler); Apple Responsiveness |
| F9g | **Web / WebView & độ trễ tương tác:** đạt Core Web Vitals (`LCP ≤ 2,5 s`, `INP ≤ 200 ms`, `CLS ≤ 0,1`) với web; mọi thao tác chính trên app phản hồi thị giác trong `< 400 ms` (*Doherty Threshold*) hoặc hiện trạng thái chờ ngay? | Cả hai | – | Lighthouse / DevTools / đo trên máy thật | Core Web Vitals; Laws of UX (Doherty) |
| F10g | **Kiến trúc & độ tin cậy (12-Factor / SRE SLOs):** tách cấu hình khỏi mã, offline-first hợp lý, không khóa trạng thái mong manh phía client; dịch vụ có server xác định SLO (tỉ lệ lỗi, độ trễ) và ngân sách lỗi cơ bản? | Cả hai | – | Rà mã cấu hình, thử ngắt mạng, xem SLO/giám sát (nếu có server) | 12-Factor App; Google SRE SLOs |

Mã bỏ: không. Mã thêm: F9g, F10g.

### Mảng 14. Đo lường sản phẩm (S)

Chỉ có sau phát hành. Không cần công cụ đo trong app, hai cửa hàng vẫn cho: lượt hiển thị, lượt xem trang, tỉ lệ chuyển đổi hay tỉ lệ bấm, lượt tải, giữ chân (của Apple, chỉ từ người đồng ý chia sẻ), người trả tiền, văng, và so với nhóm app tương tự. Đổi lại, mọi số bên trong sản phẩm (ai đi tới đâu, bỏ ở đâu) không thấy được, và bản cài bằng cáp lên máy thử không hiện trong các số này. Khung HEART của Google (hài lòng, gắn bó, chấp nhận, giữ chân, hoàn thành việc) giúp chọn ít chỉ số mà đúng: đi từ mục tiêu tới tín hiệu rồi mới tới chỉ số, và dùng tỉ lệ thay cho số tổng (HEART). Mỗi tháng rà một buổi 30–45 phút. Chỉ so mỗi chỉ số với chính nó tháng trước và với trung vị nhóm; chưa đặt mục tiêu tuyệt đối khi chưa có ba tháng dữ liệu; mẫu nhỏ thì ghi "chưa đủ mẫu".

| Mã | Câu kiểm | Áp dụng | Cổng? | Cách kiểm | Nguồn |
| --- | --- | --- | --- | --- | --- |
| S1 | Chất lượng kỹ thuật có vượt ngưỡng nào không? | Cả hai | – | Play: văng dưới 1,09% chung và 8% mỗi dòng máy, treo (ANR) dưới 0,47%, phiên chậm (game). Apple: văng, treo, khởi động trong Xcode Organizer. Khoảng 5 phút | Android vitals; Apple Responsiveness |
| S2 | Phễu cửa hàng đang ở đâu so với trung vị nhóm? | Cả hai | – | Apple: hiển thị, xem trang, chuyển đổi, tải lần đầu. Play: xem trang, tỉ lệ bấm, lượt cài theo nguồn. Không so thẳng tỉ lệ bấm của Play với tỉ lệ chuyển đổi của Apple. Dưới phân vị 25 thì xem lại ảnh và mô tả (đề xuất) | ASC Analytics; Play Listing Stats; Peer Benchmarks |
| S3 | Giữ chân ngày 1, 7, 28 thế nào? | Cả hai | – | Số của Apple, ghi kèm tỉ lệ đồng ý chia sẻ và cỡ mẫu; so phân vị nhóm | ASC Analytics; ASC Opt-in |
| S4 | Bao nhiêu người trả tiền trên số lượt tải? | Cả hai | – | Xem theo nhóm ngày tải, vì người mua có thể tới muộn (Apple chỉ đếm tải thành trả tiền tới ngày 35); xem cả hoàn tiền. Chưa có chuẩn công khai đáng tin: vài ca riêng lẻ cho thấy từ dưới 1% tới khoảng 5% | ASC Analytics; Ca tỉ lệ mua |
| S5 | Người dùng nói gì? | Cả hai | – | Đọc hết đánh giá mới, gắn một nhãn HEART và một nhãn chủ đề, đếm ba chủ đề nhiều nhất. Trả lời đánh giá là gửi tin thay chủ dự án: chủ dự án tự làm hoặc duyệt từng câu | HEART |
| S6 | Tháng này rút ra quyết định gì? | Cả hai | – | Tối đa 1–3 việc; chỉ thành việc khi chủ dự án duyệt | HEART |
| S7 | Đã chọn một chỉ số chính và hai chỉ số sớm chưa? | Cả hai | – | Ví dụ: lượt mua trên mỗi 100 lượt tải mới (chỉ số trễ), kèm giữ chân ngày 7 và điểm sao. Không lấy "trung bình ngành" trên blog làm mục tiêu cứng; đặt giá trị cho người dùng trên chỉ số | HEART; North Star; CHT |
| S8g | Có công cụ đo trong app: mỗi sự kiện đo gắn với một mục tiêu và một tín hiệu HEART; không thu thứ không dùng; đã khai trong nhãn và chính sách? | Cả hai | – | Lập bảng sự kiện: tên, câu hỏi nó trả lời, dữ liệu gửi đi; đối chiếu R3 | HEART; Apple Privacy Details |

Mã bỏ: không. Mã thêm: S8g.

## 6. Câu hỏi cho người dùng, người chơi thử (P)

Hỏi bằng lời, không dẫn dắt, hỏi cả trong lúc dùng lẫn sau khi dùng (Schell Games). Trong lúc nghe, ghi nguyên văn những câu kiểu "cái này vô nghĩa", "chán", "không để ý thấy", "không biết để làm gì": đó là tín hiệu để lần về chỗ hỏng (Cook 2021). Ba vòng 5 người, sửa giữa các vòng, tốt hơn một vòng 15 người; nhóm người dùng khác nhau thì mỗi nhóm 3–4 người (Nielsen 2000).

| Mã | Câu hỏi | Áp dụng | Đo gì | Nguồn |
| --- | --- | --- | --- | --- |
| P1 | Bạn kể lại câu chuyện chính được không? Vì sao nhân vật chính làm việc đó? Bạn nhớ tên nhân vật nào, và một điều về họ? | Game | Hiểu truyện, gắn kết | Qin 2007; Dankoff |
| P2 | Bạn quý nhân vật nào? Bạn muốn biết gì tiếp? | Game | Đồng cảm, tò mò | Qin 2007 |
| P3 | Có đoạn chữ nào dài quá hay khó hiểu không? | Cả hai | Độ dài, độ rối | Schell Games; SFWA 2024 |
| P4 | Hôm nay bạn thấy mình giỏi lên ở đâu? Lúc nào bạn thấy mình kém hay bị ép? | Cả hai | Năng lực, bị cản trở | BANGS; Ryan 2006 |
| P5 | Có lúc nào bạn làm một việc chỉ vì sản phẩm bắt không? | Cả hai | Tự chủ | Ryan 2006 |
| P6 | Lúc nào bạn quên mất thời gian? Lúc nào bạn thấy chán hay rối? | Cả hai | Sự cuốn hút (flow), chỗ rối | GameFlow |
| P7 | Dùng xong bạn thấy dễ chịu hơn, như cũ hay mệt hơn? Sản phẩm này có chỗ dễ chịu trong ngày của bạn không? | Cả hai | Giá trị cảm nhận | Ballou 2025 |
| P8 | Có chi tiết nào làm bạn nhớ tới một nơi, một người, một kỷ niệm thật không? | Game | Hoài niệm | Project Horseshoe |
| P9 | Lời mời trả tiền có công bằng không? Bạn có biết từ trước là sẽ phải trả tiền không? | Cả hai | Cảm nhận về lời mời mua | Zagal 2013 |
| P10 | Mai bạn có dùng tiếp không? Vì sao? | Cả hai | Ý định dùng tiếp | Ryan 2006 |
| P11 | Lần này bạn dừng vì sao? Dừng có dễ không, có sợ mất gì không? | Cả hai | Điểm khép lại, nỗi lo mất tiến độ | Alexandrovsky 2024; ICO (chuẩn 5) |
| P12 | Bạn đoán một lượt hay một phiên mất mấy phút? Bạn hay dùng lúc nào, ở đâu? | Cả hai | Phiên đoán trước được, bối cảnh dùng (so với số bấm giờ ở Q4) | DAH 2025; Alexandrovsky 2024 |
| P13 | Có món, đồ, nút nào bạn thấy vô nghĩa hay không biết để làm gì? | Cả hai | Chỗ hỏng trong chuỗi giá trị, phần thưởng không tác động | Cook 2021; EA 2018 |
| P14g | Có lúc nào bạn muốn làm một việc mà không biết làm thế nào, hay bị kẹt không? Ở đâu? | Cả hai | Hoàn thành việc | HEART; Schell Games |

Mã bỏ: không. Mã thêm: P14g.

## 7. Mẫu báo cáo kiểm định chuẩn (Standard Audit Report)

Chép khối dưới đây vào file kết quả của dự án, mỗi kỳ một bản.

```markdown
# Kỳ đánh giá [số] – [ngày]

- Sản phẩm: [tên]. Hồ sơ dự án: [đường dẫn, ngày sửa gần nhất]
- Bộ đánh giá: BO-DANH-GIA-APP-GAME.md, phiên bản [2.0]
- Phiên bản hoặc commit: [số bản, mã commit]
- Máy và bố cục đã xem: [máy, bản hệ điều hành, dọc / ngang / màn rộng, ngôn ngữ]
- Người chấm: [tên hoặc công cụ AI và mô hình]. Chấm độc lập: [có / không]. Đã xem kỳ trước: [không]
- Nhóm đã chấm: [ví dụ 10 Trụ cột, hoặc U, G, A, Q, D, B, R]. Nhóm bỏ và lý do: [...]

## Tóm tắt điều hành (Executive Verdict)

- **Tổng điểm 10 Trụ cột:** [X/50] (hoặc [X/45 · Y%] nếu Pillar 5 = N/A)
- **Trạng thái sẵn sàng phát hành:** [`PASS` / `CONDITIONAL PASS` / `BLOCKED`]
- **3 điểm mạnh nhất:** 1) ... 2) ... 3) ...
- **3 rủi ro chí mạng nhất:** 1) ... 2) ... 3) ...

## Bảng kiểm 5 Cờ đỏ chặn phát hành (P0 Red-Flag Veto Gates)

| # | Cờ đỏ | Trạng thái (`Đạt` / `Không đạt` / `Chưa kiểm` / `KAD`) | Bằng chứng |
| --- | --- | --- | --- |
| 1 | Bảo mật nghiêm trọng (`B6`, `B13g–B15g`) | | |
| 2 | Pháp lý / Quyền riêng tư (`C6`, `R3`, `R7g`, `R10g`) | | |
| 3 | Dark Patterns bất hợp pháp (`M4`, `M7`, `M16g`) | | |
| 4 | Hỏng luồng lõi / Mất dữ liệu / Idempotency (`B3`, `B5`, `B16g`, `Q2`) | | |
| 5 | Vi phạm chính sách Store (`M1`, `M10`, `M12`, `C2`, `R7g`) | | |

## Bảng điểm 10 Trụ cột (0–5)

| Trụ cột | Tên miền | Điểm (0–5 / N/A) | Nhận xét ngắn |
| --- | --- | --- | --- |
| Pillar 1 | Giá trị cốt lõi & IA | | |
| Pillar 2 | UI/UX, công thái học & Heuristic | | |
| Pillar 3 | Tải nhận thức & Tâm lý hành vi | | |
| Pillar 4 | Thói quen, Giữ chân & Động lực | | |
| Pillar 5 | Game Design & Gamification | | |
| Pillar 6 | Đạo đức thiết kế & Chống Dark Patterns | | |
| Pillar 7 | Accessibility (WCAG 2.2 AA) | | |
| Pillar 8 | Bảo mật, Quyền riêng tư & Pháp lý | | |
| Pillar 9 | Hiệu năng, Độ tin cậy & Kiến trúc | | |
| Pillar 10 | Đo lường, Monetization, i18n & 9 Trạng thái QA | | |

## Bảng điểm chi tiết 14 mảng (giữ để so với các kỳ v1.0)

| Mảng | Điểm 1–5 hoặc "chưa đủ căn cứ" | Số lỗi P0(4) / P1(3) / P2(2) / P3(1) | Đạt / Một phần / Không đạt / KAD / Chưa kiểm | Kỳ trước | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| T Cốt truyện | | | | | |
| H Đồ họa | | | | | |
| G Màn chạm, chữ, màu | | | | | |
| N Người chơi | | | | | |
| M Người mua | | | | | |
| K Thiết kế game, kinh tế | | | | | |
| U Giao diện | | | | | |
| A Người khuyết tật | | | | | |
| Q + D Hành vi, đạo đức | | | | | |
| B + R Bảo mật, riêng tư | | | | | |
| F Hiệu năng & Độ tin cậy (cả H11, H12) | | | | | |
| C Cổng cửa hàng | Đạt hết / còn [n] câu | – | | | |
| S Đo lường | Không chấm điểm | – | | | So với tháng trước, trung vị nhóm |
| P Người dùng thử | Không chấm điểm | – | – | | Tóm tắt điều nghe được |

## Ma trận 9 Trạng thái UI QA (tóm tắt)

| Trạng thái | Đạt / Lỗi / Chưa kiểm | Màn nào bị lỗi | Ghi chú |
| --- | --- | --- | --- |
| Normal / Empty / Loading / Error / Offline / Overflow-VN / Permission Deny / Interruption-Rotate / Undo | | | |

## Danh sách phát hiện chi tiết (P0 → P1 → P2 → P3)

| # | Ưu tiên (Nielsen) | Mã câu | Vấn đề | Bằng chứng cụ thể | Căn cứ chuẩn | Tác động & Đề xuất sửa (Trade-off: Công sức vs. Tác động) | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `P1 (3)` | [G4] | [mô tả ngắn] | [ảnh, phim, file:dòng, số đo] | [Apple HIG / WCAG…] | [cách sửa · Công sức thấp / Tác động cao] | Mở / Đã sửa / Đã kiểm lại |

## Câu cổng chưa đạt

| Mã | Không đạt hay Chưa kiểm | Việc cần làm | Ai | Hạn |
| --- | --- | --- | --- | --- |

## Lộ trình khắc phục (Prioritized Action Plan)

- **Làm ngay trước khi phát hành (`P0` / Cờ đỏ):** ...
- **Sprint kế tiếp (`P1`):** ...
- **Tối ưu dài hạn (`P2–P3`):** ...

## Câu hỏi cho chủ dự án

1.

## Câu "Chưa kiểm"

| Mã | Vì sao chưa kiểm | Cần gì để kiểm | Kỳ nào kiểm |
| --- | --- | --- | --- |

## Câu đổi cách kiểm so với kỳ trước

- [mã]: [đổi thế nào, vì sao]

## Lỗi kỳ trước đã kiểm lại

| # kỳ trước | Mã | Kết quả kiểm lại |
| --- | --- | --- |
```

## 8. Danh mục nguồn

**Độ tin cậy.** **Cao**: văn bản chính thức của Apple, Google, W3C, OWASP, cơ quan nhà nước; bài có bình duyệt; xưởng game tự công bố cách làm. **TB** (trung bình): báo ngành, phỏng vấn, sách phổ thông của chuyên gia, bản thảo chưa bình duyệt, bài của hãng luật hay hãng bán công cụ. **Thấp**: blog cá nhân, diễn đàn, bài sinh viên, khảo sát của công ty.

**Nhãn phụ.** "Chưa mở lại": đường dẫn lấy từ hiểu biết sẵn có, chưa mở lại trong đợt tìm. "Từ tóm tắt" hay "đoạn trích": chưa đọc toàn văn. "Chưa đọc": sách hay bài trả phí chưa ai đọc; bộ này không dẫn ý nào từ nội dung của chúng. "Hay đổi": chính sách đổi thường xuyên, đọc lại trước khi dùng. "Mới thêm": thêm khi tách bộ dùng chung, chưa mở lại.

### 8.1 Cốt truyện và bản địa hóa

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Hocking 2007** | [Ludonarrative Dissonance in Bioshock](https://clicknothing.typepad.com/click_nothing/2007/10/ludonarrative-d.html) | Clint Hocking, 2007 | Miễn phí | Cao; chưa mở lại | Luật chơi và truyện phải đề cao cùng một giá trị (T1–T3) |
| **Jenkins 2004** | [Game Design as Narrative Architecture](https://web.mit.edu/~21fms/People/henry3/games&narrative.html) | Henry Jenkins (MIT), 2004 | Miễn phí | Cao; chưa mở lại | Kể chuyện bằng không gian và đồ vật (T11) |
| **Short 2016** | [Beyond Branching](https://emshort.blog/2016/04/12/beyond-branching-quality-based-and-salience-based-narrative-structures/) | Emily Short, 2016 | Miễn phí | Cao | Truyện ghép từ mẩu nhỏ mở theo điều kiện (T4, T5) |
| **Kreminski 2018** | [Sketching a Map of the Storylets Design Space](https://link.springer.com/10.1007/978-3-030-04028-4_14) | Kreminski, Wardrip-Fruin, 2018 | Trả phí (thường có bản tác giả) | Cao (bình duyệt) | Chọn mẩu nào khi nhiều mẩu cùng đủ điều kiện (T4, T5) |
| **Ashwell 2015** | [Standard Patterns in Choice-Based Games](https://www.ifwiki.org/Standard_Patterns_in_Choice-Based_Games) | Sam Kabo Ashwell, 2015 | Miễn phí | TB–Cao | Các kiểu rẽ nhánh, "rẽ nhánh trễ" (T2) |
| **Unpacking 2022** | [Unpacking: 1,000 household items](https://www.gamedeveloper.com/gdc2022/gdc-2022-unpacking-a-narrative-through-1-000-household-items) | Witch Beam, GDC 2022; Game Developer tường thuật | Miễn phí | Cao | Đồ vật kể chuyện; khoảnh khắc lớn cần chỗ thở (T7, T10, T11) |
| **Hades** | [Narrative rewards trong Hades](https://gamedeveloper.com/design/how-supergiant-weaves-narrative-rewards-into-i-hades-i-cycle-of-perpetual-death); [Kasavin trên GameSpot](https://gamespot.com/articles/hades-writer-explains-script-philosophy-after-player-discovers-incredible-detail/1100-6482650/) | Game Developer, 2020; GameSpot | Miễn phí | TB–Cao | Lượt thua vẫn nhích truyện; thoại nhắc tình trạng người chơi (T6, T8) |
| **Venba 2024** | [Venba: food and culture for immigrants](https://www.gamedeveloper.com/design/how-venba-uses-food-to-explore-connections-and-disconnections-with-culture-for-immigrants) | Joel Couture, Game Developer, 2024 | Miễn phí | TB–Cao (phỏng vấn người làm) | Người cùng văn hóa duyệt nội dung (T12) |
| **Kate Edwards** | [Văn hóa hóa cho nhóm nhỏ](https://www.pocketgamer.biz/kate-edwards-geogrify-culturalisation-small-teams/); [Cảnh báo về AI](https://www.pocketgamer.biz/we-need-to-remain-the-authors-of-our-culture-why-former-microsoft-strategist-kate-edwards-is-wary-of-ai-in-games/) | Pocket Gamer.biz phỏng vấn Kate Edwards | Miễn phí | TB | Văn hóa hóa là quản lý rủi ro; bản dịch AI phải có người thật đọc (T13, T14) |
| **IGDA LocSIG** | [Best Practices for Game Localization](https://igda.org/resources-archive/best-practices-for-game-localization/) | IGDA Localization SIG, bản sửa 2021 | Miễn phí | Cao; từ tóm tắt | Tính chuyện dịch từ đầu; tài liệu cho người dịch (T14) |
| **Mangiron 2006** | [Game Localisation: Unleashing Imagination](https://www.jostrans.org/article/view/7269) | Mangiron, O'Hagan, JoSTrans, 2006 | Miễn phí (CC BY 4.0) | Cao (bình duyệt) | Dịch sáng tạo, tái tạo trải nghiệm (T14) |
| **Qin 2007** | [Measuring Player Immersion in the Game Narrative](https://dl.ifip.org/index.html/db/conf/iwec/icec2007/QinRS07.pdf) | Qin, Rau, Salvendy, 2007 | Miễn phí | Cao; từ tóm tắt | Các chiều nhập tâm vào truyện (P1, P2) |
| **Dankoff** | [Narrative Review Process](https://gdcvault.com/play/1022166/Narrative-Review-Process-Getting-Useful) | Jonathan Dankoff (Ubisoft), GDC, khoảng 2015 | Trang GDC Vault | TB; chỉ đọc trang giới thiệu | Cách lấy góp ý dùng được về truyện (P1) |
| **SFWA 2024** | [Playtesting narrative content](https://sfwa.org/2024/09/10/playtesting-narrative-content-in-board-games/) | Will McDermott, SFWA, 2024 | Miễn phí | TB (viết cho board game) | Người thử hay phàn nàn chữ dài, rối (P3) |
| **Meng 2022** | [Narrative Review: Spiritfarer](https://media.gdcvault.com/GDC+2022/Game+Narrative+Poster+Review/Meng+Paper.pdf) | Xiaoying Meng, GDC 2022 | Miễn phí | Thấp–TB (bài sinh viên) | Nét tính cách mâu thuẫn làm nhân vật giống người thật (T9) |

### 8.2 Đồ họa

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Valve TF2 2007** | [Illustrative Rendering in Team Fortress 2](https://www.cs.princeton.edu/courses/archive/fall07/cos597B/papers/mitchell-team-fortress.pdf) | Mitchell, Francke, Eng (Valve), 2007 | Miễn phí | Cao | Dễ đọc: bóng hình, nền dịu, điểm nhấn đậm, bóng ngả lạnh (H2–H6) |
| **Valve GDC 2008** | [Stylization with a Purpose](https://cdn.fastly.steamstatic.com/apps/valve/2008/GDC2008_StylizationWithAPurpose_TF2.pdf) | Valve, GDC 2008 | Miễn phí | Cao | Chọn phong cách vì lối chơi và độ dễ đọc (H4) |
| **Townscaper** | [How Townscaper works](https://www.gamedeveloper.com/game-platforms/how-townscaper-works-a-story-four-games-in-the-making) | Game Developer, không rõ năm | Miễn phí | TB | Khối lớn hơn một ô che cảm giác lưới (H7) |
| **A Short Hike** | [A Short Hike Postmortem](https://80.lv/articles/gdc-a-short-hike-postmortem) (80.lv tóm tắt; [GDC Vault](https://gdcvault.com/play/1026613/Independent-Games-Summit-Crafting-A)) | Adam Robinson-Yu, GDC 2020 | Tóm tắt miễn phí; bài nói một phần cần hội viên | TB–Cao | Mô hình đơn giản; bảng màu lấy từ ảnh thật (H5) |
| **Firewatch** | [Firewatch's trees](https://www.pcgamer.com/uk/why-less-is-more-when-it-comes-to-firewatchs-beautiful-trees/) | PC Gamer tường thuật bài nói của Jane Ng, không rõ năm | Miễn phí | TB | Ít mẫu cây, dùng lại nhiều (H9) |
| **SLYNYRD 2023** | [Pixelblog 47 – Tiny Pixels](https://www.slynyrd.com/blog/2023/11/26/pixelblog-47-tiny-pixels) | Raymond Schlitter, 2023 | Miễn phí | TB | Icon nhỏ: bớt chi tiết; phép thử thu nhỏ (H10) |
| **NN/g Visual Design** | [Testing Visual Design](https://www.nngroup.com/articles/testing-visual-design/) | Nielsen Norman Group, không rõ năm | Miễn phí | Cao | Phép thử 5 giây đo ấn tượng đầu (H1, U6) |
| **Art feedback** | [Democratising Game Art Feedback](https://medium.com/swlh/democratising-game-art-feedback-82a9dfc896d3) | Medium, không rõ năm | Miễn phí | Thấp–TB | Góp ý đồ họa phải kèm lý do (mục 4.4) |

### 8.3 Người mua và thu tiền

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Zagal 2013** | [Dark Patterns in the Design of Games](https://gup.ub.gu.se/file/101018) | Zagal, Björk, Lewis, FDG 2013 | Miễn phí | Cao | Ba loại mẫu lừa; năm câu hỏi về tiền; đã công bố rõ thì không còn là mẫu lừa (M, N9, P9) |
| **deceptive.design** | [Types](https://www.deceptive.design/types) | Harry Brignull, trang cập nhật | Miễn phí | TB–Cao | Danh mục mẫu lừa: nài nỉ, làm người từ chối thấy có lỗi, khẩn cấp giả, chọn sẵn (M4–M7, M16g) |
| **Petrovskaya 2022** | [Predatory Monetisation?](https://link.springer.com/article/10.1007/s10551-021-04970-6) | Petrovskaya, Zendle, Journal of Business Ethics, 2022 | Có vẻ truy cập mở | Cao | 35 kỹ thuật thu tiền người chơi thấy bất công (M13) |
| **Hamari 2017** | [Why do players buy in-game content?](https://trepo.tuni.fi/bitstream/10024/118211/2/why_do_players_buy_in_game_content_2017.pdf) | Hamari và cộng sự, 2017 | Miễn phí | Cao | Sáu nhóm lý do mua; nền cho mảng 3 |
| **Shampanier 2007** | [Zero as a Special Price](https://people.duke.edu/~dandan/webfiles/PapersPI/Zero%20as%20a%20Special%20Price.pdf) | Shampanier, Mazar, Ariely, 2007 | Miễn phí | Cao | Giá bằng 0 kéo mạnh hơn mức tính toán (nền cho M2) |
| **Kahneman 1990** | [Experimental Tests of the Endowment Effect](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Behavioral_Decision_Theory/Kahneman_et_al_1990_Experimental_tests.pdf) | Kahneman, Knetsch, Thaler, 1990 | Miễn phí | Cao | Người ta định giá cao thứ mình đã có (nền cho M2, M9) |
| **Arkes 1985** | [The Psychology of Sunk Cost](https://cognition.aau.at/bg/BA/Arkes%20%26%20Blumer%201985.pdf) | Arkes, Blumer, 1985 | Miễn phí | Cao | Đã bỏ công thì muốn đi tiếp (nền cho M2) |
| **CPC 2025** | [Key Principles on In-game Virtual Currencies](https://esportslegal.news/wp-content/uploads/2025/03/Key-principles-on-in-game-virtual-currencies.pdf) (bản sao) | Mạng lưới bảo vệ người tiêu dùng EU (CPC), 21/03/2025 | Miễn phí | Cao (không bắt buộc) | Giá thật rõ; không thúc trẻ em mua; đủ thông tin trước khi mua (M3, M5, M7, M13) |
| **FTC Epic** | [Epic Games, 2022](https://www.ftc.gov/news-events/news/press-releases/2022/12/fortnite-video-game-maker-epic-games-pay-more-half-billion-dollars-over-ftc-allegations) | FTC (Mỹ), 2022 | Miễn phí | Cao | Cách đặt nút gây mua nhầm, 245 triệu USD hoàn tiền (M8, M10) |
| **FTC HoYoverse** | [HoYoverse, 2025](https://ftc.gov/business-guidance/blog/2025/01/level-tips-businesses-ftcs-settlement-genshin-impact-developer-hoyoverse) | FTC (Mỹ), 2025 | Miễn phí | Cao | Tiền ảo nhiều tầng gây rối; game hút trẻ em vẫn có thể dính COPPA (M13, M14) |
| **King 2018** | [Predatory monetization schemes](https://researchnow.flinders.edu.au/en/publications/predatory-monetization-schemes-in-video-games-eg-loot-boxes-and-i/) | King, Delfabbro, 2018 | Một phần miễn phí | Cao | Thu tiền "săn mồi" giấu chi phí dài hạn (M12) |
| **Spicer 2021** | [Loot boxes and problem gambling](https://www.open-access.bcu.ac.uk/14466/1/Spicer_Loot_Boxes_Problem_Gambling_2021.pdf) | Spicer và cộng sự, 2021 | Miễn phí | Cao | Chi tiền cho hộp quà ngẫu nhiên liên hệ nhỏ nhưng lặp lại được với cờ bạc có vấn đề; chưa rõ nhân quả (M12) |
| **CMA 2026** | [Direct consumer enforcement one year on](https://competitionandmarkets.blog.gov.uk/2026/04/17/direct-consumer-enforcement-one-year-on/) | CMA (Anh), 04/2026 | Miễn phí | Cao | Ưu tiên xử lý giá nhỏ giọt, đánh giá giả, kiến trúc lựa chọn trực tuyến (M7) |
| **UCPD** | [Unfair Commercial Practices Directive](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32005L0029) | Liên minh châu Âu, 2005 | Miễn phí | Cao; chưa kiểm câu chữ | Luật nền về thực hành thương mại không công bằng (M1) |
| **Google 2017** | [Policy on incentivized ratings, reviews and installs](https://android-developers.googleblog.com/2017/06/google-plays-policy-on-incentivized.html?hl=en) | Android Developers Blog, 06/2017 | Miễn phí | Cao; lời văn hiện hành chưa kiểm lại | Lượt cài có thưởng bị lọc khỏi bảng xếp hạng (M11) |
| **DFA** | [Digital Fairness Act](https://commission.europa.eu/law/law-topic/consumer-protection-law/digital-fairness-act_en); phân tích của [Chambers and Partners](https://chambers.com/articles/the-proposed-digital-fairness-act-what-video-game-companies-should-watch-out-for) (19/11/2026) và [Euronews](https://www.euronews.com/2026/11/11/eu-targets-subscription-traps-addictive-design-and-hidden-fees-with-new-digital-rules) (11/11/2026) | Ủy ban châu Âu, đề xuất 11/11/2026 | Miễn phí | Cao (trang EU); TB (bài phân tích, chưa đọc văn bản gốc); chưa có hiệu lực | Điều 17: tắt được tính năng thúc dùng quá mức; Điều 15: thưởng ngẫu nhiên trả phí; Phụ lục I: chọn sẵn là thao túng; bẫy đăng ký (M4, M12, M16g, N9, Q11g, D7) |
| **Ca tỉ lệ mua** | [Eldrum (GameDiscoverCo, 2022)](https://newsletter.gamediscover.co/p/tiktok-how-data-changed-one-devs); [Gasketball (NBC News)](https://www.nbcnews.com/tech/tech-news/how-app-200-000-downloads-led-developer-homelessness-flna946720) | Ca riêng lẻ | Miễn phí | TB | Khoảng 0,67% tới 5,5% lượt tải mua; không phải chuẩn (S4) |

### 8.4 Người chơi và động lực

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Project Horseshoe** | [Coziness in Games](https://www.projecthorseshoe.com/reports/featured/ph17r3.htm) | Tanya X. Short, Daniel Cook, Chelsea Howe và cộng sự, Project Horseshoe 2017 | Miễn phí | Cao (nhóm thiết kế cấp cao; không bình duyệt) | Ấm cúng là an toàn, dư dả, mềm mại; những thứ phá cảm giác ấy (T7, T9, T10, N3, N5, N8, Q11g, P8) |
| **Ryan 2006** | [The Motivational Pull of Video Games](https://www.rochester.edu/warner/lida/wp-content/uploads/2022/11/02bfe513dd59366750000000.pdf) | Ryan, Rigby, Przybylski, 2006 | Miễn phí | Cao | Năng lực, tự chủ, gắn kết dự báo mức thích (N1, N4, P4, P5, P10) |
| **GameFlow** | [GameFlow](https://ntnu.no/wiki/download/attachments/112986425/GameFlow.pdf?api=v2) | Sweetser, Wyeth, 2005 | Miễn phí | Cao (kiểm chứng ban đầu hẹp) | Tám yếu tố cuốn hút: mục tiêu rõ, phản hồi, thử thách… (N1, N2, N6, P6) |
| **BANGS** | [BANGS](https://nickballou.com/docs/bangs) ([bản đọc miễn phí](https://eprints.whiterose.ac.uk/212508)) | Ballou và cộng sự, 2024 | Miễn phí | Cao; thang "bị cản trở tự chủ" kém tin cậy hơn | Bảng hỏi nhu cầu, đo cả mặt bị cản trở; dùng ở mốc lớn (N4, P4) |
| **Quantic Foundry** | [Gamer Motivation Profile](https://quanticfoundry.com/) | Quantic Foundry, trang cập nhật | Bảng hỏi miễn phí | TB (công ty tự công bố) | 12 động cơ chơi, chấm theo điểm chứ không xếp "loại" người chơi (N4, N7) |
| **Vuorre 2022** | [Time spent playing…](https://pmc.ncbi.nlm.nih.gov/articles/PMC9326284) | Vuorre và cộng sự, 2022 | Miễn phí | Cao | Giờ chơi thật của 38.935 người: số giờ gần như không ảnh hưởng sức khỏe tinh thần (N9) |
| **Ballou 2025** | [Perceived value…](https://doaj.org/article/a08bdfb7c8014c32958a5e2afaed07cc) | Ballou và cộng sự, 2025 | Miễn phí | Cao | Điều đáng đo là sản phẩm hợp với đời sống tới đâu (P7) |
| **Deterding 2020** | [Against "Dark Game Design Patterns"](https://eprints.whiterose.ac.uk/156460/1/DiGRA_2020_paper_189.pdf) | Deterding, Stenros, Montola, DiGRA 2020 | Miễn phí | Cao | Danh sách mẫu lừa là lời nhắc, không phải bản án (mục 4.1) |
| **Andersen 2012** | [The Impact of Tutorials](https://grail.cs.washington.edu/projects/game-abtesting/chi2012/) | Andersen và cộng sự, CHI 2012 | Miễn phí | Cao | Thử trên hơn 45.000 người: hướng dẫn chỉ đáng đầu tư ở game phức tạp (N10, N11) |
| **Hodent** | [The Gamer's Brain](https://www.routledge.com/The-Gamers-Brain-How-Neuroscience-and-UX-Can-Impact-Video-Game-Design/Hodent/p/book/9780367638184) (sách); [phỏng vấn](https://www.pocketgamer.biz/interview/76630/celia-hodent-on-the-importance-of-cognitive-science-and-a-ux-framework-to-improve-your-game/) | Celia Hodent; sách bản 1 năm 2018 | Sách trả phí; phỏng vấn miễn phí | TB–Cao; sách chưa đọc | Dễ dùng và cuốn hút; chỉ dẫn quá tay gây bực (N10, N11) |

### 8.5 Phương pháp đánh giá

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **NN/g Heuristic** | [How to Conduct a Heuristic Evaluation](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/) | Moran, Gordon, NN/g, 2023 | Miễn phí | Cao | 3–5 người soi độc lập, mỗi người hai lượt, rồi gộp (mục 4.6) |
| **NN/g 10 Heuristics** | [10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) | Jakob Nielsen, NN/g, trang cập nhật | Miễn phí | Cao | Mười nguyên tắc dễ dùng, gồm cho thấy trạng thái hệ thống và giúp sửa lỗi (U20g) |
| **Nielsen 1994** | [Severity Ratings](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/) | Jakob Nielsen, 1994 | Miễn phí | Cao | Thang mức nặng 0–4; trung bình của khoảng 3 người là đủ dùng (mục 4.1) |
| **Nielsen 2000** | [Why You Only Need to Test with 5 Users](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) | Jakob Nielsen, 2000 | Miễn phí | Cao | Ba vòng 5 người tốt hơn một vòng 15 người (mục 4.7, mục 6) |
| **Bromley** | [2023 Playtest Survey](https://gamesuserresearch.com/the-2023-playtest-survey/); [Milestone playtesting](https://gamesuserresearch.com/milestone-playtesting-for-game-studios-and-publishers/) | Steve Bromley, 2023 | Miễn phí | TB–Cao | Nhiều vòng nhỏ; mỗi mốc một câu hỏi rõ; gần nửa số nhóm chỉ thử với 10 người trở xuống (mục 4.7) |
| **Korhonen 2006** | [Playability Heuristics for Mobile Games](https://www.springerprofessional.de/doi/10.1145/1152215.1152218) | Korhonen, Koivisto, 2006 | Thường trả phí | Cao; chưa đọc toàn văn | Di động: phiên ngắn, bị ngắt, quay lại (G8) |
| **GUESS-18** | [Validation of the GUESS-18](https://research.google/pubs/validation-of-the-guess-18-a-short-version-of-the-game-user-experience-satisfaction-scale-guess/) ([hướng dẫn chấm](https://uxpajournal.org/wp-content/uploads/sites/7/pdf/JUS_Keebler_GUESS-18%20Scoring%20Guidelines.pdf)) | Keebler và cộng sự, 2020 | Miễn phí; giấy phép CC BY-ND | Cao | 18 câu, 9 chiều; phát sau buổi thử; bản dịch phải hỏi tác giả (mục 4.6) |
| **miniPXI** | [miniPXI: đo lại](https://arxiv.org/abs/2407.19516) | arXiv, 2024 | Miễn phí | TB–Cao | 11 câu, ngắn hơn GUESS-18 (mục 4.6) |
| **GEQ review** | [GEQ review](https://osf.io/2kw4g) | Law, Brühlmann, Mekler, 2018 | Miễn phí | Cao | Lý do không dùng GEQ như thang có điểm chuẩn (mục 4.6) |
| **Schell Games** | [The Definitive Guide to Playtest Questions](https://schellgames.com/blog/the-definitive-guide-to-playtest-questions-for-video-game-playtesters) | Schell Games, không rõ năm | Miễn phí | TB–Cao | Tránh câu dẫn dắt; hỏi trong và sau khi dùng (mục 6) |

### 8.6 Cửa hàng và phát hành

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Apple Review** | [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) | Apple, trang cập nhật | Miễn phí | Cao; hay đổi; phần xóa tài khoản của 5.1.1(v), phần "từ chối quyền vẫn dùng được" của 5.1.1 và phần tài khoản thử của 2.1 chưa mở lại | Quy định duyệt: 1.3, 2.1, 2.2, 2.3.x, 3.1.1, 3.1.2, 3.2.2, 4.2, 5.1.x (C, M, R, Q11g) |
| **Apple ASC** | [Screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/screenshot-specifications/); [TestFlight](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers) | Apple, trang cập nhật | Miễn phí | Cao; hay đổi | Cỡ ảnh cửa hàng; thử từ xa tới 10.000 người, bản đầu cho nhóm ngoài phải qua duyệt (C3, C4) |
| **Play: chính sách** | [Payments policy](https://support.google.com/googleplay/android-developer/answer/9858738); [Families policy](https://support.google.com/googleplay/android-developer/answer/9893335) | Google Play, trang cập nhật | Miễn phí | Cao; hay đổi | Hàng số phải qua Play Billing; khai đối tượng và độ tuổi; Google có thể tự đánh giá lại (M1, M14) |
| **Play: trang cửa hàng** | [Store listing](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en) | Google Play | Miễn phí | Cao; hay đổi | Quy định nội dung, ảnh, hình đặc trưng của trang cửa hàng (M1, C4) |
| **Play: phát hành** | [Target API](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en-GB); [Pre-launch report](https://support.google.com/googleplay/android-developer/answer/9842757); [Internal testing](https://support.google.com/googleplay/android-developer/answer/9845334); [12 testers cho tài khoản cá nhân mới](https://support.google.com/googleplay/android-developer/answer/14151465) | Google Play | Miễn phí | Cao; hay đổi | API đích; báo cáo tự động; kênh thử nội bộ tới 100 người; luật 12 người thử trong 14 ngày (C3, C7, C8, C11g) |
| **Play App Signing** | [Use Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756) | Google Play | Miễn phí | Cao; hay đổi | Google giữ khóa ký, nhà phát triển giữ khóa tải lên; mất khóa tải lên thì xin đặt lại được (C10, B12) |
| **Android 16** | [Android 16 behavior changes](https://developer.android.com/about/versions/16/behavior-changes-16) | Android Developers | Miễn phí | Cao | Nhắm API 36 thì phải tự lo nút Back kiểu mới và tràn viền (G6, G7, C7) |

### 8.7 Thiết kế game và kinh tế

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Cook 2021** | [Value chains](https://lostgarden.com/2021/12/12/value-chains/) | Daniel Cook (Lostgarden), 12/2021 | Miễn phí | Cao (nhà thiết kế kỳ cựu) | Phân loại nguồn kiếm và chỗ tiêu; kiểu hỏng dồn ứ, ngập, lựa chọn chết (K1–K8, M13, P13) |
| **Cook 2012** | [Loops and Arcs](https://lostgarden.com/2012/04/30/loops-and-arcs/) | Daniel Cook, 2012 | Miễn phí | Cao | Vòng lặp được chơi nhiều lần, cung truyện chỉ một lần (N6, K11) |
| **Schreiber** | [Game Balance Concepts](https://gamebalanceconcepts.wordpress.com/) ([Level 10](https://gamebalanceconcepts.wordpress.com/2010/09/08/level-10-final-boss/)) | Ian Schreiber, 2010 | Miễn phí | Cao | Lạm phát trong kinh tế game; theo dõi bằng bảng tính (K1, K7) |
| **Machinations** | [Engineering Emergence](https://eprints.illc.uva.nl/id/eprint/2118/) | Joris Dormans, Đại học Amsterdam, 2012 | Miễn phí | Cao (luận án tiến sĩ) | Sơ đồ dòng tài nguyên chạy thử được trước khi dựng (K7, tùy chọn) |
| **MDA** | [MDA](https://users.cs.northwestern.edu/~hunicke/MDA.pdf) | Hunicke, LeBlanc, Zubek, AAAI 2004 | Miễn phí | Cao (trích dẫn rộng, có phê phán) | Cơ chế sinh động lực, động lực sinh cảm xúc; tám kiểu vui (K14) |
| **Meier 2012** | [Interesting Decisions](https://gamedeveloper.com/design/gdc-2012-sid-meier-on-how-to-see-games-as-sets-of-interesting-decisions) ([video](https://gdcvault.com/play/1015756/Interesting)) | Game Developer tường thuật bài GDC 2012 của Sid Meier | Miễn phí | Cao | Lựa chọn thú vị khi có đánh đổi, tùy tình huống, có phản hồi (K8, K9, K11, K12, K14, U4) |
| **Juul 2009** | [Fear of Failing?](https://www.jesperjuul.net/text/fearoffailing/) | Jesper Juul, 2009 | Miễn phí (bản tác giả) | Cao; mẫu nhỏ (85 người) | Thua vài lần rồi qua thì thích hơn; phần đầu dễ quá thì tưởng đã "thấy hết game" (N1, K10) |
| **Koster 2012** | [An atomic theory of fun game design](https://www.raphkoster.com/?p=4090) | Raph Koster, 2012 | Miễn phí | Cao | 12 câu tự soát cho mỗi hệ thống (N6, K13, K15) |
| **EA 2018** | [Exploring Gameplay With AI Agents](https://arxiv.org/abs/1811.06962) | de Mesentier Silva và cộng sự (EA), AIIDE 2018 | Miễn phí | Cao (bình duyệt) | Hàng nghìn ván máy chơi lộ mất cân bằng và phần thưởng không tác động (N3, K6, K7, P13) |
| **Holmgård 2019** | [Procedural Personas](https://arxiv.org/abs/1802.06881) | Holmgård và cộng sự, IEEE Transactions on Games, 2019 | Miễn phí (arXiv) | Cao | Máy chơi theo nhiều kiểu người chơi, không chỉ lối tối ưu (N3) |
| **Bobrov 2024** | [Mediocre gameplay depth in management games](https://www.gamedeveloper.com/design/what-should-we-do-with-mediocre-gameplay-depth-in-management-games-) | Oleg Bobrov, Game Developer, 01/2024 | Miễn phí | TB (ý kiến người làm nghề) | Game quản lý nhạt giữa game vì tiến trình tuyến tính, ít tác động lẫn nhau (K13) |
| **GD Economy 2021** | [Game Economy Design Essentials Part 2](https://www.gamedeveloper.com/game-platforms/game-economy-design-essentials-part-2-best-practices) | Game Developer, UserWise, 2021 | Miễn phí | TB (góc nhìn game miễn phí) | Giá trị phần thưởng trôi theo tiến trình (K4) |
| **Pecorella 2016** | [The Math of Idle Games](https://gamedeveloper.com/design/the-math-of-idle-games-part-i) | Anthony Pecorella (Kongregate), 2016 | Miễn phí | TB–Cao; từ trích đoạn | Chi phí tăng theo hàm mũ, sản lượng tăng tuyến tính (K4) |
| **Design pillars** | [Unity: Define your video game](https://unity.com/blog/define-your-video-game); [Max Pears trên Game Developer](https://gamedeveloper.com/design/design-pillars-the-core-of-your-game) | Unity; Max Pears, không rõ năm | Miễn phí | TB–Thấp; từ trích đoạn | Trụ cột là vài câu về trải nghiệm, dùng để giữ hay cắt tính năng (K14) |

### 8.8 Giao diện và trải nghiệm

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Apple HIG** | [Modality](https://developer.apple.com/design/human-interface-guidelines/modality); [Motion](https://developer.apple.com/design/human-interface-guidelines/motion); [Game controls](https://developer.apple.com/design/human-interface-guidelines/game-controls); [Designing for games](https://developer.apple.com/design/human-interface-guidelines/designing-for-games); [Onboarding](https://developer.apple.com/design/human-interface-guidelines/onboarding); [Pointing devices](https://developer.apple.com/design/human-interface-guidelines/pointing-devices); [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) | Apple Human Interface Guidelines, trang cập nhật (Accessibility viết lại 03/2025; Pointing devices đổi 10/2026) | Miễn phí | Cao; hay đổi | Hộp nổi, chuyển động, nút chạm, bố cục co giãn, hướng dẫn người mới, con trỏ, trợ năng (U, G, A, F1) |
| **NN/g Games** | [10 Usability Heuristics Applied to Video Games](https://www.nngroup.com/articles/usability-heuristics-applied-video-games/) | Alita Kendrick, NN/g, 2019 | Miễn phí | Cao | Hỏi xác nhận quá nhiều làm người ta bấm qua không đọc; nhất quán (U3, U7) |
| **NN/g Onboarding** | [Onboarding Tutorials vs. Contextual Help](https://www.nngroup.com/articles/onboarding-tutorials/) | Page Laubheimer, NN/g, 2023 | Miễn phí | Cao | Gợi ý đúng lúc tốt hơn chuỗi màn hướng dẫn (U11–U13) |
| **NN/g Bottom Sheets** | [Bottom Sheets](https://www.nngroup.com/articles/bottom-sheet/) | Page Laubheimer, NN/g, 2023 | Miễn phí | Cao | Back đóng bảng; có nút X; không chồng bảng (U2) |
| **Hoober** | [How Do Users Really Hold Mobile Devices?](https://www.uxmatters.com/mt/archives/2013/02/how-do-users-really-hold-mobile-devices.php) (2013); [Design for Fingers, Touch, and People, Part 3](https://www.uxmatters.com/mt/archives/2017/07/design-for-fingers-touch-and-people-part-3.php) (2017) | Steven Hoober, UXmatters | Miễn phí | TB | Chạm chính xác khoảng 7 mm ở giữa, 12 mm ở góc; bỏ qua hình vùng ngón cái (G4) |
| **Window size classes** | [Use window size classes](https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes) | Android Developers | Miễn phí | Cao | Bố cục theo bề ngang cửa sổ (dưới 600, 600–840, trên 840 dp), không theo loại máy (U9) |
| **York 2018** | [Thí nghiệm HUD](https://www.yorku.ca/mack/ec2018.html) | MacKenzie lab, Đại học York, 2018 | Miễn phí | Cao; từ tóm tắt | Kết quả không đồng nhất; có thông tin đặt trên HUD tốt hơn hẳn (U6) |
| **Hicks 2019** | [Juicy Game Design](https://unpaywall.org/10.1145%2F3311350.3347171) | Hicks, Gerling, Dickinson, Vanden Abeele, CHI PLAY 2019 | Có thể trả phí | Cao; chưa đọc kết quả | Hiệu ứng trang trí chỉ hỗ trợ thông tin đã truyền bằng cách khác (U5) |
| **W3C Text size** | [Text size in translation](https://www.w3.org/International/articles/article-text-size) | W3C Internationalization | Miễn phí | Cao | Chuỗi ngắn có thể dài ra 200–300% khi dịch từ tiếng Anh (U15) |
| **VN Typography** | [Vietnamese Typography](https://vietnamesetypography.com/diacritical-details/) | Donny Trương, bản 2, 2018 | Miễn phí | TB–Cao | Dấu chồng hai tầng dễ va, dễ bị cắt (U17) |
| **CLDR** | [Unicode CLDR: số tiếng Việt](https://github.com/unicode-org/cldr-json/blob/main/cldr-json/cldr-numbers-full/main/vi/numbers.json) | Unicode Consortium | Miễn phí | Cao | Quy ước dấu ngăn số theo ngôn ngữ (U18) |
| **Game UI Database** | [Game UI Database 2.0](https://80.lv/articles/game-ui-database-2-0-has-been-released) | Edd Coates, 08/2024 | Miễn phí | TB | Kho ảnh giao diện game để tham khảo khi làm màn mới, không chép (ảnh thuộc bản quyền từng game) |

### 8.9 Tiếp cận và người khuyết tật

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **XAG** | [101 Text display](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/101) ([bản mới](https://docs.xbox.com/build/game-principles/accessibility/xag-deep-dives/xag-101-text-display)); [117 Visual distractions and motion](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/117); [118 Photosensitivity](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/118) ([bản mới](https://docs.xbox.com/build/game-principles/accessibility/xag-deep-dives/xag-118-photosensitivity)) | Microsoft, Xbox Accessibility Guidelines, cập nhật 12/2026 | Miễn phí | Cao | Cỡ chữ tối thiểu, phóng 200%; máy quay và chuyển động; nhấp nháy, khoảng 1/4.000 người có thể lên cơn (G2, G5, A2–A4) |
| **GAG** | [Cơ bản](https://gameaccessibilityguidelines.com/basic/); [Trung cấp](https://gameaccessibilityguidelines.com/intermediate/) | Game Accessibility Guidelines, không rõ năm | Miễn phí | Cao; chưa rõ ai duy trì | Chữ dễ đọc, không chỉ dùng màu, nút lớn; giữ vật đứng yên, nhắc mục tiêu, chỉnh âm lượng riêng (G3, G5, H10, N2, A4–A6, A10, A11, U12, U13) |
| **Android A11y Guide** | [Accessibility](https://developer.android.com/design/ui/mobile/guides/foundations/accessibility) | Android Developers | Miễn phí | Cao | Vùng chạm 48×48 dp cách nhau 8 dp; chữ thân từ 12 sp (G4, U19) |
| **Android A11y Test** | [Android 14 features](https://developer.android.com/about/versions/14/features); [Test your app's accessibility](https://developer.android.com/training/accessibility/testing) | Android Developers | Miễn phí | Cao | Chữ hệ thống phóng tới 200%; Accessibility Scanner báo phần tử nhỏ hơn 48×48 dp (A1, A8, A12) |
| **Apple Labels** | [Tổng quan](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/overview-of-accessibility-nutrition-labels); [Larger Text](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/larger-text-evaluation-criteria); [Reduced Motion](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/reduced-motion-evaluation-criteria); [No Color (Differentiate Without Color Alone)](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/differentiate-without-color-alone-evaluation-criteria); [Contrast (Sufficient Contrast)](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/sufficient-contrast-evaluation-criteria); [WWDC25 phiên 224](https://developer.apple.com/videos/play/wwdc2025/224) | Apple, 2025 | Miễn phí | Cao | 9 nhãn trợ năng và tiêu chí khai từng nhãn; khai riêng từng loại máy (A1, A2, A7, G1, G3, U17) |
| **WCAG 2.2** | [2.5.1 Pointer Gestures](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html); [2.5.2 Pointer Cancellation](https://www.w3.org/WAI/WCAG22/Understanding/pointer-cancellation.html); [2.5.8 Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html); [2.3.1 Three Flashes](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) | W3C | Miễn phí | Cao | Cử chỉ làm được bằng một ngón; hủy bằng kéo ra; vùng chạm 24×24 px; không quá 3 chớp mỗi giây (U8, A3, A9) |
| **Visa WCAG** | [Visa: Color and contrast (WCAG 1.4.11)](https://design.visa.com/global-accessibility-requirements/mobile/visual/) | Visa, không rõ năm | Miễn phí | TB (nguồn thứ cấp dẫn lại WCAG) | Tương phản 3:1 cho thành phần không phải chữ (G1) |
| **Unity A11y** | [Accessibility basics](https://unity.com/blog/video-game-accessibility-basics) | Unity, không rõ năm | Miễn phí | TB–Cao | Tương phản 4,5:1; kèm màu với hình dạng, icon, nhãn (G1) |
| **Epilepsy 2024** | [International Guidelines for Photosensitive Epilepsy](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11872230/) | Tổng quan, 2024 | Miễn phí | Cao | Qua phép thử vẫn có thể gây cơn ở một số người; ưu tiên bỏ chớp sáng (A3) |
| **AbleGamers APX** | [Accessible Player Experiences](https://accessible.games/accessible-player-experiences/access-patterns/) | AbleGamers, không rõ năm | Miễn phí | TB | Mẫu thiết kế tiếp cận rút từ hơn 400 người chơi khuyết tật; lăng kính khi thêm tính năng |
| **FCC CVAA** | [Accessibility of Communications in Video Games](https://www.fcc.gov/consumers/guides/accessibility-communications-video-games) | FCC (Mỹ) | Miễn phí | Cao | Luật CVAA áp cho game có liên lạc giữa người chơi (A14g) |

### 8.10 Thói quen và hành vi

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Wood 2016** | [Psychology of Habit](https://dornsife.usc.edu/wendy-wood/wp-content/uploads/sites/183/2023/10/wood.runger.2016.pdf) | Wendy Wood, Dennis Rünger, Annual Review of Psychology, 2016 | Miễn phí (bản trên trang tác giả) | Cao | Thưởng theo khoảng thời gian tạo thói quen trơ với giá trị phần thưởng (N9, mảng 9) |
| **Lally 2010** | [How are habits formed](https://bps.org.uk/research-digest/how-form-habit) (tóm tắt của BPS) | Lally và cộng sự, European Journal of Social Psychology, 2010 | Bài gốc trả phí; tóm tắt miễn phí | Cao; từ tóm tắt | Trung bình 66 ngày để thành tự động, dao động 18 tới khoảng 254 ngày; "21 ngày" là giai thoại (M2) |
| **Fogg** | [Fogg Behavior Model](https://behaviormodel.org/) | BJ Fogg (Stanford), trang cập nhật | Miễn phí | TB | Hành vi xảy ra khi có cùng lúc động lực, khả năng, lời nhắc; nền cho mảng 9 |
| **Eyal** | [The Morality of Manipulation](https://www.nirandfar.com/morality-of-manipulation/); phê bình của [Per Axbom](https://axbom.com/nir-eyal-habit-danger/) | Nir Eyal; Per Axbom | Miễn phí | TB; phê bình Thấp–TB | Hai câu hỏi đạo đức cho người làm; vòng "móc" gần cách sòng bạc giữ khách (D1) |
| **Alexandrovsky 2024** | [Disengagement From Games](https://arxiv.org/html/2406.00189v1) | Alexandrovsky, Gerling và cộng sự (KIT), arXiv, 2024 | Miễn phí | TB (bản thảo; 16 phỏng vấn, 111 khảo sát) | Dừng dễ chịu ở chỗ khép lại; không mất tiến độ; ghét bị bắt nghỉ (Q2, Q3, Q6, P11, P12) |
| **Giấc ngủ** | [Exelmans và Van den Bulck](https://pubmed.ncbi.nlm.nih.gov/25358428/); [tổng quan chơi game có vấn đề và giấc ngủ](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8216490/) | PubMed; PMC | Tóm tắt miễn phí | Cao (tương quan) | Ở 844 người lớn, mỗi giờ chơi thêm đi kèm giờ ngủ muộn hơn khoảng 7 phút; nhân quả chưa rõ (Q5) |
| **Thaler 2018** | [Nudge, not sludge](https://ui.adsabs.harvard.edu/abs/2018Sci...361..431T/abstract) | Richard Thaler, Science, 2018 | Trả phí | Cao; chưa mở lại | Ma sát xấu làm quyết định tốt khó hơn; cú đẩy nên công khai được (Q7, D2) |
| **Sunstein 2022** | [Sludge audits](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/12A7E338984CE8807CC1E078EC4F13A7/S2398063X19000320a.pdf/div-class-title-sludge-audits-div.pdf) | Cass Sunstein, Behavioural Public Policy, 2022 | Miễn phí | Cao | Kiểm toán ma sát định kỳ; ma sát đè nặng nhất lên người dễ tổn thương (Q7, U3) |
| **Hopson 2012** | [10 years of behavioral game design](https://gamedeveloper.com/design/10-years-of-behavioral-game-design-with-bungie-s-research-boss) | John Hopson (Bungie), Game Developer, 2012 | Miễn phí | TB–Cao | Phần thưởng chỉ có nghĩa khi làm sản phẩm vui hơn (Q8) |
| **ACDP 2023** | [Attention Capture Deceptive Designs](https://deceptive.design/articles/defining-and-identifying-attention-capture-deceptive-designs-in-digital-interfaces) ([poster](https://elite.polito.it/assets/files/acdps-3dfb335d9c12a2a6d9b7735585043042.pdf)) | Monge Roffarello, Lukoff, De Russis, CHI 2023 | Miễn phí (tóm tắt, poster) | Cao (bình duyệt); danh sách đủ 11 loại chưa kiểm trên toàn văn | Mẫu giành sự chú ý: ép quay lại theo giờ hẹn, làm mất cảm giác thời gian, kéo làm mới kiểu máy đánh bạc (Q1, Q3, Q8, Q11g, M12) |
| **DAH 2025** | [Digital Attention Heuristics](https://elite.polito.it/research/initiatives/digital-attention-heuristics) | Monge Roffarello, De Russis, Lukoff, ACM TOCHI, 2025 | Miễn phí (có công cụ chấm trên web) | Cao; chưa kiểm cho game | Tám nguyên tắc tôn trọng sự chú ý (U3, Q4, Q10, P12) |
| **Digital Wellbeing** | [Digital Wellbeing](https://support.google.com/android/answer/9346420?hl=en); [Screen Time API](https://developer.apple.com/documentation/screentimeapidocumentation.md) | Google; Apple | Miễn phí | Cao | Hẹn giờ ứng dụng hết giờ thì đóng app (Q2) |

### 8.11 Đạo đức thiết kế và trẻ em

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **VSD** | [A Survey of Value Sensitive Design Methods](https://dmice.ohsu.edu/bedricks/courses/cs692_winter_2020/pdf/friedman_2017.pdf); sách [Value Sensitive Design](https://penguinrandomhouse.com/books/657957/value-sensitive-design-by-batya-friedman-and-david-g-hendry) | Friedman, Hendry, Borning, 2017; sách MIT Press 2019 | Bài miễn phí; sách trả phí, chưa đọc | Cao | Phân tích bên liên quan và kịch bản giá trị (D3) |
| **ICO** | [15 chuẩn](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/faqs-on-the-15-standards-of-the-children-s-code/); [chuẩn 5](https://cy.ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/age-appropriate-design-a-code-of-practice-for-online-services/5-detrimental-use-of-data/); [chuẩn 13](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/age-appropriate-design-a-code-of-practice-for-online-services/13-nudge-techniques/); [chuẩn 7 qua GOV.UK](https://www.gov.uk/guidance/child-online-safety-data-protection-and-privacy); [Games: Top tips for games designers](https://ico.org.uk/for-organisations/childrens-code-hub/top-tips-for-games-designers-how-to-comply-with-the-children-s-code); [Likely to be accessed by children](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/likely-to-be-accessed-by-children); [PDF v2.1](https://ico.org.uk/media/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/age-appropriate-design-a-code-of-practice-for-online-services-2-1.pdf) | ICO (Anh) | Miễn phí | Cao; đang được sửa theo Data (Use and Access) Act 2025, chưa xác minh; trang Games và Likely chỉ đọc qua đoạn trích (trang chặn công cụ đọc) | Bộ quy tắc trẻ em: cho nghỉ bất cứ lúc nào không mất tiến độ, không tính năng "dính", mặc định riêng tư cao, không đẩy lệch lựa chọn (M4, M7, Q2, Q6, Q9, Q11g, D4, D7, P11) |
| **RITEC** | [RITEC](https://www.unicef.org/innovation/responsible-innovation-technology-children-ritec); [RITEC Design Toolbox](https://www.unicef.org/childrightsandbusiness/workstreams/responsible-technology/online-gaming/ritec-design-toolbox) | UNICEF, LEGO Foundation và đối tác; báo cáo 2022, cập nhật 2024 | Miễn phí | Cao | Tám chiều phúc lợi của trẻ khi chơi số, xây cùng 787 trẻ ở 18 nước (D5) |
| **Hodent 2024** | [Ethical Games: Toward Evidence-Based Guidance](https://deceptive.design/articles/ethical-games-toward-evidence-based-guidance-for-safeguarding-players-and-developers) | Hodent, Blumberg, Deterding, ACM Games, 2024 | Tóm tắt miễn phí | Cao; chưa mở bản đầy đủ | Tách mối lo có cơ sở khỏi hoảng loạn đạo đức (mảng 10) |
| **Code of ethics** | [Game File, 08/2024](https://gamefile.news/p/video-game-code-of-ethics); [Game Developer](https://www.gamedeveloper.com/disciplines/there-s-a-new-initiative-to-create-a-game-industry-code-of-ethics) | Bộ quy tắc đạo đức ngành game, bản nháp do Celia Hodent dẫn dắt | Miễn phí | TB; chưa thấy bản hoàn tất | Hệ thống thưởng cho chơi liên tục là phạt việc rời đi (Q1) |
| **CHT** | [Draft Humane Product Principles](https://humanetech.substack.com/p/draft-humane-product-principles) | Erika Anderson, Center for Humane Technology, 11/2024, bản nháp | Miễn phí | TB (tổ chức vận động) | Đặt giá trị cho người dùng trên chỉ số (S7) |
| **ACM** | [ACM Code of Ethics](https://www.acm.org/code-of-ethics) | ACM, 2018 | Miễn phí | Cao; chưa mở lại (trang chặn công cụ đọc) | Nền chung cho mảng 10: tránh gây hại, trung thực, tôn trọng riêng tư |
| **IEEE 7000** | [IEEE 7000-2021](https://standards.ieee.org/ieee/7000/6781/) | IEEE, 2021 | Trả phí | Cao | Truy vết mỗi giá trị đạo đức tới yêu cầu thiết kế (D6) |
| **WHO** | [Gaming disorder: FAQ](https://www.who.int/standards/classifications/frequently-asked-questions/gaming-disorder) | WHO | Miễn phí | Cao | Ba dấu hiệu, thường thấy rõ trong ít nhất 12 tháng; chỉ một tỉ lệ nhỏ người chơi mắc (D8) |
| **UNU Macau** | [Levelling Up Ethics](https://unu.edu/macau/brief/levelling-ethics-video-game-design-and-global-responsibility) | UNU Macau (Boch, Stuart, Johnson), 05/2025 | Miễn phí | TB–Cao (bản tóm tắt chính sách) | Tham vấn cộng đồng để thể hiện văn hóa chân thực (T13) |
| **de Wildt** | [The Pop Theology of Videogames](https://library.oapen.org/bitstream/20.500.12657/62224/1/9789048555130.pdf) | Lars de Wildt, Amsterdam University Press | Miễn phí (truy cập mở) | Cao | Tôn giáo trong game: người làm và người chơi hiểu thế nào (T13) |

### 8.12 Bảo mật

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **MASVS** | [OWASP MASVS](https://mas.owasp.org/MASVS/); [MASVS-STORAGE](https://mas.owasp.org/MASVS/05-MASVS-STORAGE/) | OWASP Foundation, v2 | Miễn phí | Cao; lời văn từng kiểm soát lấy qua bản chép; nhóm NETWORK, AUTH chưa đọc chi tiết | Chuẩn bảo mật app di động, 8 nhóm (B, R8g) |
| **MAS news 2026** | [MASTG v2.0.0 Removes MAS Checklists](https://mas.owasp.org/news/2026/07/14/checklists-removal/) | OWASP, 14/07/2026 | Miễn phí | Cao | Bảng kiểm cũ thay bằng danh mục điểm yếu MASWE và bài kiểm MASTG-TEST (B9) |
| **OWASP Top 10** | [OWASP Mobile Top 10 2024](https://owasp.github.io/www-project-mobile-top-10/2023-risks) | OWASP, 2024 | Miễn phí | Cao | Mười rủi ro: dùng sai thông tin xác thực (M1), chuỗi cung ứng (M2), kiểm đầu vào (M4), cấu hình sai (M8), lưu trữ không an toàn (M9) (B1, B5, B6, B8, B14g) |
| **StoreKit** | [Transaction.currentEntitlements](https://developer.apple.com/documentation/storekit/transaction/currententitlements); [Transaction.updates](https://developer.apple.com/documentation/storekit/transaction/updates); [AppTransaction](https://developer.apple.com/documentation/storekit/apptransaction) | Apple | Miễn phí | Cao | Giao dịch có chữ ký; món hoàn tiền tự bị loại; nghe cập nhật ngay khi mở app (M10, B2, B4) |
| **Play Billing** | [Integrate the Google Play Billing Library](https://developer.android.com/google/play/billing/integrate); [Security](https://developer.android.com/google/play/billing/security) | Google | Miễn phí | Cao | Xác nhận lần mua trong 3 ngày; chỉ mở quyền khi PURCHASED; nên đưa logic nhạy cảm lên máy chủ (B2–B4, B15g) |
| **Play Integrity** | [Play Integrity API](https://developer.android.com/google/play/integrity/overview) | Google | Miễn phí | Cao | Cho biết bản cài có từ Play không, máy có toàn vẹn không; mô hình cần máy chủ (B11) |

### 8.13 Quyền riêng tư

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Apple Privacy Details** | [App privacy details on the App Store](https://developer.apple.com/app-store/app-privacy-details/) | Apple | Miễn phí | Cao; hay đổi | Định nghĩa "thu thập"; dữ liệu SDK bên thứ ba phải khai (C6, R3, R4, R6, R9g, S8g) |
| **Apple Required Reason** | [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api) | Apple | Miễn phí | Cao | Khai lý do dùng API dễ bị lạm dụng; từ 01/05/2024 không nhận bản thiếu khai báo (R1, B10) |
| **Play Data Safety** | [Data safety section](https://support.google.com/googleplay/android-developer/answer/10787469) | Google Play | Miễn phí | Cao; hay đổi | Không thu gì vẫn phải điền; dữ liệu SDK gửi đi tính là của app (C6, R3, R5, R6, R9g) |
| **Pasteboard** | [UIPasteboard](https://developer.apple.com/documentation/uikit/uipasteboard); [Copy and paste](https://developer.android.com/develop/ui/views/touch-and-input/copy-paste) | Apple; Android | Miễn phí | Cao | Hệ thống báo người dùng khi app đọc bộ nhớ tạm của app khác (R2) |
| **EU Data Protection** | [Data protection explained](https://commission.europa.eu/law/law-topic/data-protection/data-protection-explained_en) | Ủy ban châu Âu | Miễn phí | Cao | GDPR áp cả cho bên ngoài EU khi phục vụ người ở EU (R4) |
| **COPPA** | [Complying with COPPA: FAQ](https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions); [COPPA sửa đổi 2025](https://www.federalregister.gov/documents/2025/04/22/2025-05904/childrens-online-privacy-protection-rule) | FTC (Mỹ); Federal Register, 22/04/2025 | Miễn phí | Cao; FAQ chưa cập nhật theo bản sửa đổi | Áp khi thu thông tin cá nhân của trẻ dưới 13 tuổi; "nhắm tới trẻ" xét cả hình ảnh, nhân vật (M14, R3, R4, D7) |
| **Play: xóa tài khoản** | [Yêu cầu xóa tài khoản trong app](https://support.google.com/googleplay/android-developer/answer/13327111) | Google Play | Miễn phí | Cao; mới thêm, chưa mở lại | App cho tạo tài khoản phải cho xóa trong app và qua web (R7g) |

### 8.14 Hiệu năng

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Frame Pacing** | [Frame Pacing library](https://developer.android.com/games/sdk/frame-pacing) | Android Developers | Miễn phí | Cao | Khung lệch nhịp gây giật; thư viện chọn tần số quét hợp để đỡ pin (F1) |
| **Android vitals** | [Tổng quan](https://developer.android.com/topic/performance/vitals); [Slow sessions](https://developer.android.com/google/play/vitals/slow-session); [Startup time](https://developer.android.com/google/play/vitals/launch-time) | Google Play | Miễn phí | Cao; ngưỡng hay đổi | Ngưỡng văng, treo, phiên chậm, khởi động, bộ nhớ (H12, F3, F4, F7, S1) |
| **Thermal API** | [Thermal API](https://developer.android.com/games/optimize/adpf/thermal); [ADPF](https://developer.android.com/games/optimize/adpf) | Android Developers | Miễn phí | Cao | Máy chỉ giữ hiệu năng cao một lúc rồi hạ xung vì nhiệt (F2) |
| **Apple Memory** | [os_proc_available_memory](https://developer.apple.com/documentation/os/os_proc_available_memory); [increased-memory-limit](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.kernel.increased-memory-limit) | Apple | Miễn phí | Cao | Apple không công bố giới hạn bộ nhớ cố định; app hỏi lúc chạy (F3) |
| **Size Limits** | [Play: App size limits](https://support.google.com/googleplay/android-developer/answer/9859372); [Apple: Maximum build file sizes](https://developer.apple.com/help/app-store-connect/reference/app-uploads/maximum-build-file-sizes); [MacRumors](https://www.macrumors.com/how-to/download-large-apps-over-cellular-iphone-ipad/) | Google; Apple; MacRumors | Miễn phí | Cao (Google, từ tóm tắt); Cao (Apple); TB (MacRumors) | Mốc 200 MB với người dùng dữ liệu di động (F5) |
| **Apple Responsiveness** | [Analyzing responsiveness issues](https://developer.apple.com/documentation/xcode/analyzing-responsiveness-issues-in-your-shipping-app); [WWDC26: Meet the new MetricKit](https://developer.apple.com/videos/play/wwdc2026/222/) | Apple, 2026 | Miễn phí | Cao | Xcode Organizer cho tỉ lệ treo không cần thêm mã; tách số đo theo trạng thái (F8, S1) |

### 8.15 Đo lường sản phẩm

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **HEART** | [Measuring the User Experience on a Large Scale](https://research.google.com/pubs/archive/36299.pdf) | Rodden, Hutchinson, Fu (Google), CHI 2010 | Miễn phí | Cao | Năm nhóm chỉ số; đi từ mục tiêu tới tín hiệu tới chỉ số (S5–S8g, P14g) |
| **ASC Analytics** | [Analytics dashboard](https://developer.apple.com/help/app-store-connect-analytics/overview/analytics-dashboard/) | Apple, App Store Connect | Miễn phí | Cao | Hiển thị, chuyển đổi, giữ chân ngày 1, 7, 14, 28, tải thành trả tiền ngày 1, 7, 35; Apple không công bố ngưỡng tối thiểu để hiện số (S2–S4) |
| **Peer Benchmarks** | [Peer group benchmarks](https://developer.apple.com/help/app-store-connect-analytics/benchmarks/peer-group-benchmarks/) | Apple | Miễn phí | Cao | So với nhóm cùng danh mục, cùng mô hình kinh doanh ở phân vị 25, 50, 75 (S2) |
| **ASC Opt-in** | [App Store opt-in](https://developer.apple.com/documentation/analytics-reports/app-store-opt-in) | Apple | Miễn phí | Cao | Tỉ lệ người dùng đồng ý chia sẻ số liệu (S3) |
| **Play Listing Stats** | [Store listing performance](https://support.google.com/googleplay/android-developer/answer/9859173?hl=en) | Play Console Help, 2026 | Miễn phí | Cao; hay đổi | Năm 2026 Play đổi sang tỉ lệ bấm thay cho tỉ lệ chuyển đổi cũ (S2) |
| **North Star** | [North Star Playbook](https://amplitude.com/books/north-star/about-north-star-framework) | Amplitude | Miễn phí | TB (hãng bán công cụ) | Một chỉ số chính kèm vài chỉ số đầu vào; doanh thu là chỉ số trễ (S7) |

### 8.16 Ví dụ tài liệu engine: Godot

Các câu có dẫn "Godot: …" dùng tài liệu của Godot làm ví dụ. Dùng engine hay framework khác thì thay bằng trang tương đương. Tài liệu Godot trên mạng thường là bản mới nhất; muốn khớp bản đang dùng thì đổi số bản trong đường dẫn.

| Tên ngắn | Tài liệu | Tác giả hay tổ chức, năm | Phí | Tin cậy | Dùng cho |
| --- | --- | --- | --- | --- | --- |
| **Godot: hiệu năng** | [GPU optimization](https://docs.godotengine.org/en/stable/tutorials/performance/gpu_optimization.html); [3D (Optimizing 3D performance)](https://docs.godotengine.org/en/stable/tutorials/performance/optimizing_3d_performance.html); [Shadows (3D lights and shadows)](https://docs.godotengine.org/en/stable/tutorials/3d/lights_and_shadows.html); [General optimization](https://docs.godotengine.org/en/stable/tutorials/performance/general_optimization.html); [Profiler (Debugger panel)](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/debugger_panel.html); [Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html); [Renderers (bản 4.7)](https://docs.godotengine.org/en/4.7/tutorials/rendering/renderers.html) | Godot Engine | Miễn phí | Cao | Gộp lưới, vật trong suốt đắt trên máy di động, tầm bóng, đo khung hình, đường đồ họa dự phòng (H8, H10, H11, H12, F1, F6, F8) |
| **Godot: xuất bản** | [Exporting for Android](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html); [EditorExportPlatformAndroid](https://docs.godotengine.org/en/stable/classes/class_editorexportplatformandroid.html); [iOS (EditorExportPlatformIOS)](https://docs.godotengine.org/en/stable/classes/class_editorexportplatformios.html); [VCS (Version control systems)](https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html); [File paths](https://docs.godotengine.org/en/stable/tutorials/io/data_paths.html); [PCK (encryption key)](https://docs.godotengine.org/en/stable/engine_details/development/compiling/compiling_with_script_encryption_key.html); [PR 117653 (nút Back khi nhắm API 36)](https://github.com/godotengine/godot/pull/117653) | Godot Engine | Miễn phí | Cao | Ký bằng khóa phát hành, app mới lên Play từ 08/2021 phải là AAB, sao lưu và quyền, khai lý do API trên iOS, bỏ qua file bí mật trong git, mã hóa gói (C1, C10, B1, B7, B10, B11, R1, G7) |
| **Godot: nền tảng** | [Node (bản 4.7)](https://github.com/godotengine/godot/blob/4.7/doc/classes/Node.xml); [DisplayServer (bản 4.7)](https://github.com/godotengine/godot/blob/4.7/doc/classes/DisplayServer.xml); [AccessibilityServer (nhánh master)](https://github.com/godotengine/godot/blob/master/doc/classes/AccessibilityServer.xml); [Pseudolocalization (ProjectSettings bản 4.7)](https://github.com/godotengine/godot/blob/4.7/doc/classes/ProjectSettings.xml); [Godot 4.5 release notes](https://godotengine.org/releases/4.5/) | Godot Engine | Miễn phí | Cao | Tín hiệu tạm dừng và giới hạn khoảng 5 giây trên iOS; trình đọc màn hình chỉ chạy trên máy tính ở bản 4.7; chế độ dịch giả (G8, Q2, A12, A13, U15, U16) |

### 8.17 Tham chiếu bổ sung từ thư viện Khung Kiểm Tra Độc Lập 10 Trụ Cột (`library/`)

Các đường dẫn dưới đây lấy nguyên văn từ Khung 10 Trụ cột (nếu dự án kiểm định có kèm thư mục `library/`). Không nằm trong kho này:

- **01-design-ui-ux:** `govuk-design-principles.md`, `uswds-design-principles.md`, `laws-of-ux-complete.md` (*Occam's Razor*, *Mental Model*, *Doherty Threshold*), `nng-10-usability-heuristics.md`, `hoober-*.md`, `android-core-app-quality.md`.
- **02-game-design:** `MDA-*.pdf`, `SDT-Motivational-Pull-*.pdf`, `game-accessibility-guidelines-full.md`, `_synthesis-game-design-*.md`.
- **03-user-habits:** `fogg-behavior-model-official.md` (`B = MAP`), `BIT-EAST-*.pdf`, `PMC11161714-*.md`, `nng-persuasive-design-and-habits.md`, `_synthesis-habits-*.md`.
- **04-behavioral-psychology:** `Sweller-2019-*.pdf` (*Cognitive Load*), `nng-minimize-cognitive-load.md`, `Ryan-Deci-2000-*.pdf`, `EDPB-03-2022-*.pdf`, `deceptive-design-patterns-taxonomy.md`, `nng-deceptive-patterns.md`.
- **05-accessibility-inclusive:** `W3C-WCAG-2.2-Recommendation.md`, `W3C-COGA-*.md`, `W3C-Mobile-*.md`, `android-accessibility-principles.md`.
- **06-security-privacy-compliance:** `OWASP-MASVS-latest.pdf`, `OWASP-Mobile-Top-10-2024.pdf`, `OWASP-Top-10-2025.md`, `OWASP ASVS 5.0`, `NIST-Privacy-Framework.pdf`, `apple-app-store-review-guidelines.md`, `vietnam-personal-data-protection-2026.md` (Luật BVDLCN VN `91/2025/QH15` & Nghị định `356/2025`).
- **07-performance-reliability-architecture:** `google-core-web-vitals.md`, `android-vitals-performance.md`, `the-twelve-factor-app.md`, `google-sre-slos-and-error-budgets.md`.
- **08-metrics-monetization-growth:** `Rodden-2010-Google-HEART-*.pdf`, `_synthesis-monetization-*.md`.
- **09-i18n-content-qa:** `W3C-i18n-Quick-Tips.md`, `nng-error-message-guidelines.md`, `_synthesis-i18n-*.md`.

## 9. Chỗ trống chưa có nguồn

- Không có bảng hỏi trải nghiệm nào đã kiểm định bằng tiếng Việt.
- Không có bảng hỏi chuẩn cho app trong bộ nguồn này (ví dụ SUS, bảng hỏi 10 câu về độ dễ dùng, chưa được đọc trong đợt tìm).
- Không có số liệu chuẩn công khai đáng tin về tỉ lệ người mua, cả với app tải miễn phí lẫn mua một lần; chỉ có vài ca riêng lẻ.
- Không có tỉ lệ chuẩn giữa nguồn kiếm và chỗ tiêu trong kinh tế game; Cook chỉ khuyên chỗ tiêu "nhỉnh hơn một chút".
- Không có dữ liệu đáng tin về độ dài phiên dùng của game trả tiền một lần.
- Không có số liệu về độ dài chữ khi dịch từ tiếng Việt sang ngôn ngữ khác; W3C chỉ có chiều từ tiếng Anh.
- Không có nghiên cứu nào về phần thưởng ngẫu nhiên không có giá trị (lời chúc, quẻ, xin xăm) trong game.
- Không có nguồn về điều nhạy cảm riêng của từng cộng đồng (ví dụ người Việt xa xứ): phải hỏi người trong cộng đồng.
- Không có nguồn về luật quản lý game trực tuyến và bảo vệ người tiêu dùng Việt Nam. Riêng bảo vệ dữ liệu cá nhân Việt Nam đã tham chiếu Luật **91/2025/QH15** & Nghị định **356/2025** từ Khung 10 Trụ cột (`R10g`), nhưng cần đối chiếu trực tiếp văn bản pháp luật gốc hiện hành trước khi chốt tuân thủ. Các thị trường ngoài EU, Anh, Mỹ và VN chưa có nguồn luật.
- Không có nguồn cho các kênh phát hành ngoài App Store và Google Play (Steam, Microsoft Store, web, tải thẳng).
- Không có nguồn về an toàn nội dung khi có nhắn tin hay nội dung do người dùng tạo (lọc, báo cáo, chặn); mục 1.2 của Apple về nội dung do người dùng tạo chưa được đọc.
- Không có nguồn riêng cho bảo mật máy chủ và đăng nhập (ví dụ OWASP ASVS, chuẩn kiểm bảo mật cho ứng dụng web và máy chủ; OAuth, chuẩn đăng nhập qua bên thứ ba); B13g–B15g chỉ dựa trên tên các nhóm của MASVS.
- Không có nguồn về quảng cáo trong app (tần suất, vị trí, quảng cáo có thưởng), ngoài phần quyền riêng tư.
- Apple không công bố ngưỡng tối thiểu để hiện số liệu trong App Store Connect, cũng không công bố ngưỡng văng nào làm giảm hiển thị.
- Một số engine game chưa hỗ trợ trình đọc màn hình trên iOS hay Android (Godot 4.7 chỉ hỗ trợ trên máy tính; chưa có lộ trình công khai cho iOS).
- Trang của ICO và ACM chặn công cụ đọc tự động, nên vài ý từ đó lấy qua đoạn trích hay bản sao.
- Sách trả phí được nhắc tới nhưng chưa ai đọc, nên bộ này không dẫn ý nào từ nội dung của chúng: *The Art of Game Design* (Schell), *Rules of Play* (Salen, Zimmerman), *Game Design Workshop* (Fullerton), *Writing for Games* (Nicklin), *Understanding Comics* (McCloud), *Color and Light* (Gurney), *Flow* (Csikszentmihalyi), *A Theory of Fun* (Koster), *Game Mechanics: Advanced Game Design* (Adams, Dormans), *Clockwork Game Design* (Burgun), *Hooked* (Eyal), *Nudge* (Thaler, Sunstein), *Tiny Habits* (Fogg), *The Gamer's Brain* (Hodent), *Game Balance* (Schreiber, Romero), *The Art of Failure* (Juul), *Value Sensitive Design* (Friedman, Hendry).

## 10. Lịch sử phiên bản

- **Phiên bản 2.0, 22/12/2026:** hợp nhất **v1.0** (Claude, 21/12/2026) và **Khung Kiểm Tra Độc Lập 10 Trụ Cột** (Antigravity, 22/12/2026). Giữ nguyên toàn bộ 180 câu kiểm và 14 câu hỏi gốc (không đổi mã, không đánh số lại). Bổ sung:
  - 4 nguyên tắc kiểm tra độc lập & quy trình quét đa tầng (`Scope Triage`).
  - Bảng ánh xạ **10 Trụ cột (0–5, tổng /50 hoặc /45 quy đổi %)** ↔ 14 mảng / 16 nhóm mã.
  - Quy đổi ưu tiên Risk-First **`P0–P3` ↔ Nielsen `4–1`**, Executive Verdict (`PASS` / `CONDITIONAL PASS` / `BLOCKED`), và **Bộ 5 Cờ đỏ chặn phát hành (`Red-Flag Veto Gates`)**.
  - **6 câu kiểm mới** đuôi `g`: `U21g` (tải nhận thức & IA), `Q12g` (`B = MAP` & `EAST`), `B16g` (idempotency / chống trừ tiền hai lần), `R10g` (Luật BVDLCN VN `91/2025/QH15` & NĐ `356/2025`), `F9g` (Core Web Vitals & Doherty `< 400 ms`), `F10g` (12-Factor / SRE SLOs). Tổng hiện tại: **186 câu kiểm + 14 câu hỏi người thử = 200 câu**.
  - **Ma trận 9 Trạng thái UI QA**, cột `Trade-off` & lộ trình khắc phục trong Mẫu báo cáo (mục 7), và mục 8.17 tham chiếu `library/` của Khung 10 Trụ cột.
- **Phiên bản 1.0, 21/12/2026:** tách từ bộ tài liệu đánh giá Bánh Mì Ngon (bộ gốc: 168 câu kiểm, 13 câu hỏi người thử). Giữ nguyên mọi mã của bộ gốc, viết lại câu cho mọi app và game, thêm 13 câu chỉ có ở bản dùng chung (C11g, M16g, U20g, A14g, Q11g, B13g, B14g, B15g, R7g, R8g, R9g, S8g, P14g). Không bỏ mã nào.
