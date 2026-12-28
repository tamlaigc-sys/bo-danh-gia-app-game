# Bộ đánh giá App & Game (v2.0)

Kho độc lập chứa bộ khung kiểm định dùng chung cho mọi app và game (điện thoại, máy tính bảng, máy tính, web), tách khỏi kho sản phẩm cụ thể để không bị lẫn dữ liệu.

## Tài liệu chính

- **`BO-DANH-GIA-APP-GAME.md`** — phiên bản **2.0**:
  - **10 Trụ cột** kiểm định (`0–5` mỗi trụ, tổng `/50`, hoặc `/45` quy đổi `%` khi không có yếu tố game/gamification).
  - **14 mảng / 16 nhóm mã**, tổng **200 câu** (**186 câu kiểm** + **14 câu hỏi người dùng thử**).
  - **5 Cờ đỏ chặn phát hành (`Red-Flag Veto Gates`)**, quy đổi `P0–P3` ↔ Nielsen `4–1`, và kết luận sẵn sàng phát hành (`PASS` / `CONDITIONAL PASS` / `BLOCKED`).
  - **Ma trận 9 trạng thái UI QA** và **Mẫu báo cáo kiểm định chuẩn** (mục 7).

## Cách dùng nhanh cho dự án khác (3 bước)

1. Điền bảng **Hồ sơ dự án** (mục 3 trong `BO-DANH-GIA-APP-GAME.md`) và lưu ở kho của sản phẩm đang chấm.
2. Giao việc cho phiên AI chấm độc lập bằng câu lệnh mẫu ở mục 2, dẫn chiếu tới `BO-DANH-GIA-APP-GAME.md`.
3. Lưu báo cáo kết quả chấm theo mẫu mục 7 tại kho của sản phẩm đó (không lưu báo cáo riêng của từng app/game vào kho này).

## Quy tắc bảo trì

- Không đổi mã câu, không đánh số lại để giữ khả năng so sánh giữa các kỳ và giữa các dự án.
- Câu bị bỏ thì để trống mã, không dùng lại.
- Câu mới chỉ thêm cho bản dùng chung mang hậu tố `g`.
- Mỗi khi cập nhật bộ khung, ghi rõ thay đổi ở mục **10. Lịch sử phiên bản** trong `BO-DANH-GIA-APP-GAME.md`.
