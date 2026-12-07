# Tự đánh giá (Reflection)

## Dùng AI

| Công cụ | Dùng cho việc gì | Chỗ AI gợi ý sai và cách bạn phát hiện |
|---|---|---|
| Claude (Anthropic), chạy như một AI agent trong Claude Code, dưới sự chỉ đạo của học viên (Cao Duy Minh, 2A202603988) | Agent đọc đề, tự viết toàn bộ mã trong `starter/` (21 TODO), sửa 4 lỗi B1–B4, chạy test/`run.py all`/`evaluate.py`, điền `submission/REPORT.md` và `submission/REFLECTION.md`. Sáu dự đoán ở mục 1 của báo cáo cũng do agent viết, trước khi viết mã. Học viên không tự gõ mã; học viên cần đọc mục 9 của báo cáo (giải thích toán từng hàm) để giải thích lại khi vấn đáp. | Lần đầu viết lưới mịn trong `refine_extrinsics`, agent viết sai nửa bề rộng lưới (một biểu thức nhân lung tung). Phát hiện khi đọc lại đoạn mã so với đặc tả (bước mịn = 1/10 bước thô, 31 điểm, nên nửa bề rộng = 15 bước mịn = 1,5 bước thô) và sửa trước khi chạy test. Với B1–B4, agent không đoán mà dựa vào thông báo của test; sau đó đặt lại từng lỗi vào bản sao tạm để chép đúng thông báo vào mục 5 của báo cáo. Không có chỗ AI gợi ý sai nào khác bị test hoặc đánh giá thử phát hiện. |

Kết quả đã tự kiểm chứng: sau khi sửa extrinsics, RMS tái chiếu ở S0 giảm từ 13,80 px xuống 0,032 px (`results/cp4_extrinsics.json`); kiểm bằng cách chạy lại `python run.py all` rồi đối chiếu với `python evaluate.py` (70,0/70,0 trên log công khai P1, P2, sai số θ, d, τ đều nhỏ hơn ngưỡng) và `python run.py test` (51 test qua). Ngoài ra tôi đối chiếu chéo hai cách đo τ độc lập: ước lượng bằng cực tiểu cost (106,75 ms) và `world_shift` từ độ dịch cọc ở S1/S2 (106,8 ms và 105,1 ms) cho gần như cùng một giá trị. Lưu ý: điểm 70/70 chỉ là điểm chấm thử trên dữ liệu công khai, không phải điểm chính thức (log ẩn H1–H5).

## Việc tốn nhiều thời gian nhất

Phần CP5 (đúng thứ tự phép biến đổi {L} → {B} → {W} → {B} → {C} và cách tính chi phí tổng theo đoạn) cần nhiều suy luận nhất; riêng chạy thử và ghi báo cáo từ số thật thì tốn thời gian ở mục 3 và 4 vì phải giải thích từng con số (ví dụ 175,8 px của S3 khi chưa bù τ). Tôi không có số đo thời gian chính xác nên không ghi số phút.

## Một điều bạn sẽ kiểm tra ngay khi làm với robot thật

Kiểm tra xem driver gắn timestamp lúc nào (lúc nhận gói hay lúc bắt đầu quét), bằng cách cho robot quay tại chỗ và vẽ đường cost theo τ; đồng thời kiểm lại extrinsics trên đoạn đứng yên trước, vì lỗi xoay 1° sẽ bị lẫn vào τ khi chưa sửa.
