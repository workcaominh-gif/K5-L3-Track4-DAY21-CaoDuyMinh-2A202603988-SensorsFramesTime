# Báo cáo Lab Day 21: Cảm biến, hệ toạ độ và thời gian

## 1. Dự đoán

Điền mục này **trước** khi viết mã, và không sửa lại sau đó. Bạn sẽ đối chiếu dự đoán với kết quả ở mục 6.

| # | Câu hỏi | Dự đoán và lý do |
|---|---|---|
| 1 | Robot đứng yên mà điểm LiDAR vẫn lệch khỏi cọc trong ảnh. Nguyên nhân là gì? | Sai số lắp đặt (extrinsics) của LiDAR so với camera: LiDAR bị xoay lệch một góc θ quanh trục đứng và/hoặc dịch ngang d so với giá trị trong calib. Là lệch hình học, cố định, không phụ thuộc robot có chạy hay không. |
| 2 | Khi robot chạy, điểm LiDAR lệch thêm theo hướng chạy. Nguyên nhân là gì? | Độ trễ thời gian τ: driver gắn timestamp LiDAR trễ hơn lúc đo thật, nên khi robot chạy, điểm LiDAR được ghép với pose cũ và lệch theo hướng chạy một đoạn khoảng v·τ. |
| 3 | Loại lệch nào thay đổi theo khoảng cách tới vật, và thay đổi thế nào? | Lệch tịnh tiến d: Δu ≈ f·d/Z, giảm theo 1/Z (vật càng xa càng ít lệch). Lệch xoay θ cho Δu ≈ f·tanθ gần như không đổi theo khoảng cách. |
| 4 | Loại lệch nào thay đổi theo vận tốc, và thay đổi thế nào? | Lệch thời gian: độ dịch ≈ v·τ, tỉ lệ thuận với vận tốc (0,75 m/s dịch khoảng một nửa so với 1,5 m/s). Lệch xoay và tịnh tiến hình học không phụ thuộc vận tốc. |
| 5 | Đoạn nào (S0 đứng yên, S1 chạy 1,5 m/s, S2 chạy 0,75 m/s, S3 quay 90°/s) đo độ lệch thời gian rõ nhất? | S3 (quay tại chỗ 90°/s): quay nhanh làm pixel đổi mạnh theo thời gian nên đáy đường cost nhọn nhất; S0 không đo được τ, S2 đáy thoải. |
| 6 | Khi mất GNSS 30 s, nguồn nào đáng tin nhất: IMU, encoder hay giữ nguyên mẫu GNSS cuối? | Encoder (đo quãng đường, sai số tích luỹ nhỏ). IMU tích phân hai lần với bias nên trôi theo t²; giữ mẫu GNSS cuối thì sai bằng đúng quãng robot đã đi (khoảng 45 m). |

## 2. Cảm biến (CP1)

Lấy số từ `results/cp1_sensors.json` (log của MSHV 2A202603988):

| Luồng | Tần số đo được (Hz) | Khoảng mất mẫu (thời điểm, độ dài) | Độ cũ p95 của mẫu khi có ảnh (ms) |
|---|---|---|---|
| camera | 30,01 | (8,040 s; 66,6 ms) và (12,474 s; 66,5 ms), tức 2 khung bị mất | — |
| LiDAR | 9,998 | không có | 87,42 |
| odom | 100,00 | không có | 9,84 |
| GNSS | 10,00 | (11,95 s; 3,10 s), mất tín hiệu dưới mái che | 2051,93 |

(IMU: 200,00 Hz, không mất mẫu. Jitter p95 của camera 0,54 ms, LiDAR 0,29 ms.)

Sai số vị trí sau 30 s mất GNSS (m): IMU 30,88, encoder 0,32, giữ mẫu GNSS cuối 45,00 (quãng đường thật 45 m).

Vì sao sai số vị trí của IMU tăng theo t²: gia tốc kế có bias b không đổi. Tích phân một lần cho sai số vận tốc δv(t) = b·t, tích phân lần hai cho sai số vị trí δp(t) = ½·b·t². Vì vậy thời gian gấp đôi thì sai số gấp bốn: δp(2t) = 4·δp(t). Ví dụ b = 0,05 m/s², t = 30 s cho ½·0,05·900 = 22,5 m (đúng ví dụ của đề). Cùng cơ chế với gyro: bias ước lượng −0,0105 rad/s khi đứng yên làm yaw trôi −0,0484 rad sau 4,6 s, ngoại suy 60 s ≈ −36,2° (`drift.yaw_drift_60s_extrapolated_deg`).

## 3. Bảng chẩn đoán (CP4, CP5)

| Triệu chứng | Nguyên nhân | Phép thử để phân biệt | Số đo trên log của bạn | Cách sửa | Sửa ở đâu |
|---|---|---|---|---|---|
| Đứng yên (S0): lệch Δu từ 10,4 px (cọc gần, Z = 5,7 m) đến 15,5 px (cọc xa, Z = 29,6 m); RMS 13,80 px | Sai lắp đặt LiDAR so với camera: vừa xoay quanh trục đứng, vừa dịch ngang. Đây là lệch hình học, không liên quan thời gian vì robot đứng yên | Fit Δu = a + b/Z trên 5 cọc ở các khoảng cách 5,7 / 9,7 / 19,7 / 24,7 / 29,6 m: số hạng a (không đổi theo Z) là xoay, số hạng b/Z là tịnh tiến. Hình `results/fig_cp4_du_vs_Z.png` | classify_offset: a = 16,52 px, b = −35,24 px·m, θ = 1,183°, d = −4,40 cm, kind = "both". Sau quét lưới (refine): θ = 1,183°, d = −5,38 cm; RMS tái chiếu trước/sau khi sửa: 13,80 / 0,032 px | Cập nhật ᴮT_L: quay thêm θ quanh z và dịch +d theo y_B (calib_mới = `results/calib_corrected.json`) | File calib (extrinsics ᴮT_L) |
| Khi chạy: lệch 0,160 m ở 1,5 m/s và 0,079 m ở 0,75 m/s (khi chưa trừ τ, tức τ = 0) | Độ trễ timestamp LiDAR: driver gắn scan_stamp muộn hơn lúc quét thật một lượng τ; pose odom bị lấy sai thời điểm | So độ dịch cọc trong {W} ở S1 và S2: tỉ lệ 2,03 ≈ 1,5/0,75, tức độ dịch tỉ lệ với vận tốc (nếu do hình học thì không phụ thuộc vận tốc). Thêm đường cost ở S0 phẳng so với S3 nhọn (`results/fig_cp5_cost.png`) | τ = 106,75 ms (calib đã sửa). world_shift: τ_S1 = 106,8 ms, τ_S2 = 105,1 ms; dx_S1 = 0,160 m, dx_S2 = 0,079 m, v_S1 = 1,500 m/s, v_S2 = 0,750 m/s | Trừ τ khi ghép (t_point = scan_stamp − τ + t_rel), nội suy pose theo t_point đúng | Driver gắn timestamp (gốc rễ: gắn lúc nhận, không phải lúc quét); tạm thời sửa ở bước nội suy pose của pipeline (hằng số τ) |

Kiểm lại sau va chạm: chạy lại refine_extrinsics trên đoạn đứng yên (RMS phải < 1 px), rồi estimate_tau trên đoạn quay; nếu τ vẫn ≈ 107 ms và RMS S3 ≈ 1 px thì calib ổn.

Hình dẫn chứng: `results/fig_cp4_du_vs_Z.png`, `results/fig_cp5_cost.png`.

![du theo Z](../results/fig_cp4_du_vs_Z.png)
![cost theo tau](../results/fig_cp5_cost.png)

RMS pixel theo từng đoạn (`rms_px_by_segment_tau0` và `rms_px_by_segment_tau_est` trong `results/cp5_time.json`):

| Đoạn | τ = 0 (không bù) | τ = 106,75 ms (đã ước lượng) |
|---|---|---|
| S0 đứng yên | 0,86 px | 0,94 px |
| S1 chạy 1,5 m/s | 10,25 px | 0,98 px |
| S2 chạy 0,75 m/s | 1,75 px | 1,52 px |
| S3 quay 90°/s | 175,81 px | 1,11 px |

Về con số 175,8 px ở S3: đây là sai số khi **chưa** bù τ (τ = 0), không phải kết quả cuối. Khi robot quay 90°/s, trễ 106,75 ms nghĩa là LiDAR được ghép với hướng robot cũ hơn khoảng 90·0,10675 ≈ 9,6°. Với f = 800 px, 9,6° đổi thành khoảng f·tan(9,6°) ≈ 135 px ở tâm ảnh và còn lớn hơn ở rìa, nên RMS 175,8 px là hợp lý. Đây chính là "trường hợp thất bại có chủ đích" của đoạn S3: quay làm pixel đổi nhanh theo thời gian nên S3 nhạy với τ nhất. Sau khi dùng τ ước lượng, RMS S3 giảm về 1,11 px. S0 gần như không đổi (0,86 so với 0,94 px) vì robot đứng yên. (Đây là diễn giải của tôi từ phép tính trên; số 135 px là ước lượng thô, chưa tính riêng cho từng cọc.)

## 4. Đo được và không đo được

1. Camera và LiDAR chỉ cho ta biết vị trí tương đối của hai cảm biến: mọi điểm được đổi {L} → {C} qua ᶜT_L = (ᴮT_C)⁻¹·ᴮT_L. Thêm cùng một phép biến đổi vào cả ᴮT_L và ᴮT_C (cùng đi theo đế robot) thì tích không đổi, nên số đo giống hệt nhau. Do đó lab quy ước coi ᴮT_C đúng và chỉ sửa ᴮT_L.
2. Đường cost theo τ (các `curves.S0`–`curves.S3` trong `results/cp5_time.json`): S0 phẳng, dao động quanh 0,85–0,90 px trên cả dải −50…250 ms (robot đứng yên nên τ không làm đổi vị trí điểm). S1 (1,5 m/s) có đáy cực tiểu 0,99 px ở 106 ms, hai đầu dải lên 14,5 và 17,1 px; S2 (0,75 m/s) đáy thoải hơn: cực tiểu 1,47 px ở 92 ms, hai đầu chỉ 2,0 và 1,9 px, vì tốc độ nhỏ nên mỗi ms trễ chỉ dịch một nửa. S3 (quay) đáy nhọn nhất: cực tiểu 1,57 px ở 106 ms, hai đầu 262,5 và 242,7 px, vì quay làm pixel đổi nhanh nhất. Cực tiểu của S2 (92 ms) lệch khỏi 106,75 ms 15 ms, cho thấy S2 đo τ kém chính xác; ước lượng cuối dựa vào tổng của S1–S3, trong đó S3 và S1 có trọng số lớn.
3. Chỉ có log đứng yên: tìm được θ và d (vì Δu theo Z đủ để tách xoay và tịnh tiến) nhưng không tìm được τ (đường cost S0 phẳng). Muốn hiệu chuẩn lại sau va chạm cần ít nhất một đoạn đứng yên (cho θ, d) và một đoạn có chuyển động, tốt nhất là quay tại chỗ vì nhạy nhất với τ, cộng thêm một đoạn chạy thẳng để xác nhận độ dịch tỉ lệ với vận tốc.
4. Trong `results/cp5_time.json`, τ theo calib ban đầu (`tau_initial_calib_ms`) là 99,5 ms. Chênh lệch ban đầu trừ đã sửa (`tau_delta_initial_minus_corrected_ms`) là −7,25 ms (calib đã sửa cho τ = 106,75 ms). Giải thích: khi dùng calib chưa sửa, lỗi xoay θ = 1,18° bị đổ nhầm sang τ, vì ở S3 lệch xoay 1,18° giống hệt trễ 1,18/90 ≈ 13 ms. Kết quả thực là −7,25 ms vì S1 và S2 kéo ngược lại một phần (diễn giải của tôi, chưa tách riêng từng đoạn để kiểm). Bài học: phải sửa extrinsics (CP4) trước rồi mới đo τ.

## 5. Bốn lỗi cài sẵn

Thông báo lấy khi tôi cố ý đặt lại từng lỗi vào mã đã sửa (bản sao tạm, chạy pytest):

| Lỗi | Triệu chứng (thông báo của test trước khi sửa) | Nguyên nhân | Cách sửa |
|---|---|---|---|
| B1 `camera.normalize` | `test_normalize_b1`: "normalize sai với ảnh 1280×720: kiểm lại cx, cy…"; nhận (0,45; 0,05) thay vì (0,1; 0,05) | Lấy cx từ K[1,2] (đang là cy = 360) và cy từ K[0,2] (đang là cx = 640): đảo hai chỉ số. Ảnh vuông không phát hiện vì cx = cy | x = (u − K[0,2])/K[0,0], y = (v − K[1,2])/K[1,1] |
| B2 `frames.chain` | `test_chain_order_b2`: "chain(A, B) phải bằng A @ B…"; phần tịnh tiến (0,3) nhận 1,0 thay vì −1,0 | Tích bị nhân ngược: `out = T @ out` làm chain(A,B) = B @ A | `out = out @ T` để chain(A,B,C) = A @ B @ C |
| B3 `frames.R_B_from_C` | `test_R_B_from_C_slide29_b3`: "(1; 0,5; 10) trong {C} = (10; −1; −0,5) trong {B}"; y_B nhận +1 thay vì −1 | Hàng thứ hai viết [1,0,0] trong khi y_B = −x_C | Hàng thứ hai thành [−1, 0, 0] (định thức +1) |
| B4 `timing.camera_time` | `test_camera_time_b4`: "ghép theo thời điểm đo, không theo lúc nhận"; nhận [1,03; 2,03] thay vì [1,0; 2,0] | Trả `t_recv` (trễ 30 ms do truyền) thay vì `t_meas` | Trả `cam["t_meas"]` |

## 6. Đối chiếu dự đoán

1. Đúng. Nguyên nhân là sai extrinsics ᴮT_L, cụ thể θ = 1,183° và d = −5,38 cm (kind = "both"). Tôi chưa dự đoán được rằng cả hai loại lệch cùng có mặt.
2. Đúng. Độ trễ τ = 106,75 ms; ở 1,5 m/s lệch 0,160 m, đúng với v·τ ≈ 1,5·0,107.
3. Đúng. Lệch tịnh tiến d thay đổi theo 1/Z (b = −35,2 px·m), còn xoay là số hạng không đổi a = 16,5 px ≈ f·tan θ. Δu quan sát từ 10,4 đến 15,5 px khi Z từ 5,7 đến 29,6 m. Vì d âm nên Δu tăng theo Z trong log này.
4. Đúng. Lệch thời gian tỉ lệ vận tốc: dx_S1/dx_S2 = 2,03 ≈ 2. Lệch hình học không phụ thuộc vận tốc.
5. Đúng. S3 nhọn nhất: hai đầu dải 262,5 và 242,7 px, đáy 1,57 px (so với S2 chỉ 2,0 px ở hai đầu, S0 phẳng).
6. Đúng. Encoder sai 0,32 m, IMU 30,88 m, giữ mẫu GNSS cuối 45,00 m (đúng bằng quãng đường đi được). Tôi dự đoán "khoảng 45 m" cho phương án giữ GNSS, đúng.

## 7. Deskew

RMS khoảng cách từ điểm tường tới đường thẳng, trước/sau deskew: 0,1406 / 0,0166 m (`results/cp5_deskew.json`, đoạn S3, trung vị trên 32 vòng quét). Sau deskew đạt ngưỡng ≤ 3 cm.

Deskew sửa được méo trong một vòng quét (100 ms) do robot quay/chạy trong lúc LiDAR quét: mỗi điểm được đưa về hệ {B} tại cùng một thời điểm t0, nên tường cong trở lại thẳng. Không sửa được: sai τ (ta phải cấp t0 đúng), sai extrinsics, nhiễu khoảng cách 2 cm của LiDAR (RMS sau deskew còn 1,66 cm), và lỗi odometry; cũng không sửa lệch giữa các vòng quét khác nhau.

![deskew](../results/fig_cp5_deskew.png)

## 8. Giới hạn

Log mô phỏng: cọc phản quang đứng yên thay cho người đi bộ, điểm LiDAR đã phân đoạn sẵn, odometry coi là chuẩn (nhiễu chỉ 2 mm và 0,03°), τ là hằng số, camera không méo (dist = 0), nhiễu pixel nhỏ. Robot thật có odometry trôi và trượt bánh, τ thay đổi theo tải CPU, ánh sáng và méo ống kính, phân đoạn có lỗi. Vì thế các sai số cỡ 0,03 px hay 0,3 ms ở đây là lạc quan; kết luận về cách phân biệt xoay/tịnh tiến theo 1/Z và đo τ bằng chuyển động quay vẫn đúng về nguyên lý, nhưng độ chính xác trên robot thật sẽ thấp hơn. Chỉ có 5 cọc trên log này nên fit a + b/Z có ít bậc tự do.

## 9. Giải thích toán từng hàm (để vấn đáp)

Tác giả mã là một AI agent (Claude) theo chỉ đạo của học viên; mục này giúp học viên giải thích lại.

- `stream_stats`: dt = hiệu giữa các timestamp liên tiếp (`np.diff`); chu kỳ = trung vị của dt (không bị vài khoảng mất mẫu kéo lệch); tần số = 1/chu kỳ; jitter = phân vị 95 của |dt − chu kỳ|; khoảng mất mẫu = chỗ dt > 1,5 chu kỳ, ghi (thời điểm bắt đầu, dt).
- `sample_age`: `searchsorted(side="right") − 1` cho chỉ số mẫu mới nhất có t ≤ t_query; độ cũ = t_query − t mẫu đó; chỉ số âm là chưa có mẫu nên NaN.
- `integrate_gyro`: quy tắc hình thang ψ_k = Σ ½(w_i + w_{i−1})·Δt_i, ψ_0 = 0; `dead_reckon` tích phân hai lần (gia tốc → vận tốc có v0 → vị trí có p0).
- `project`: u = f_x·X/Z + c_x, v = f_y·Y/Z + c_y (chia cho Z, nên vật xa nhỏ đi); Z ≤ 0 là sau camera, gán NaN. `backproject` là phép ngược: X = (u − c_x)/f_x·Z, Y = (v − c_y)/f_y·Z. `ray`: hướng (x_n, y_n, 1) chuẩn hoá (một pixel chỉ cho một tia, không cho độ sâu). `depth_from_ground`: điểm chạm đất cách trục quang h theo chiều xuống, v − c_y = f_y·h/Z nên Z = f_y·h/(v − c_y); v ≤ c_y là trên đường chân trời. `reprojection_rmse` = √(trung bình ‖u − û‖²) bỏ NaN.
- `make_T`, `rot_z`: T = [R t; 0 1]; rot_z(ψ) = [[cos, −sin, 0], [sin, cos, 0], [0,0,1]]. `inv_T`: vì Rᵀ·R = I, nghịch đảo của p' = R·p + t là p = Rᵀ·p' − Rᵀ·t nên T⁻¹ = [Rᵀ, −Rᵀt]. `lidar_to_camera_T` = (ᴮT_C)⁻¹·ᴮT_L: đi từ {L} vào {B} rồi từ {B} sang {C}.
- `classify_offset`: bình phương tối thiểu Δu = a + b/Z với cột [1, 1/Z]; xoay θ: Δu ≈ f·tan θ không phụ thuộc Z nên θ = atan(a/f); tịnh tiến d: Δu ≈ f·d/Z nên d = b/f.
- `pole_residuals`: tâm cọc LiDAR (trung bình theo cọc, đoạn S0) → {C} bằng ᶜT_L → chiếu lên ảnh; trừ vị trí camera thấy; cho Δu, Δv và Z.
- `refine_extrinsics`: hàm cost(θ, d) dựng ᴮT_L mới = [rot_z(θ)·R, t + (0, d, 0)], chiếu tâm cọc, trả RMS pixel; quét lưới thô 31×31 quanh kết quả của classify_offset, rồi lưới mịn với bước 1/10 quanh điểm tốt nhất (cực tiểu hoá RMS, phi tuyến nên dùng lưới thay vì giải trực tiếp).
- `interp_pose`: `np.interp` từng thành phần x, y, yaw (đã `np.unwrap`, để 3,1 → −3,1 rad đi cung ngắn qua ±π thay vì nhảy 2π); ném ExtrapolationError nếu ngoài khoảng odom.
- `project_center_at_camera_time`: p_B = T_B_L·c_L; p_W = R(yaw lúc LiDAR đo)·p_B + (x, y, 0); p_B' = R(yaw lúc camera chụp)ᵀ·(p_W − (x, y, 0)); p_C = (ᴮT_C)⁻¹·p_B'; rồi chiếu. Bước đi qua {W} bù chuyển động giữa hai thời điểm.
- `estimate_tau`: với mỗi τ thử, t_point = t_raw − τ; chi phí = Σ rms²·n trên các đoạn S1–S3 (tổng bình phương sai số pixel); chọn τ nhỏ nhất, sau đó quét mịn ±3 ms bước 0,25 ms. Chỉ chuyển động mới làm chi phí phụ thuộc τ.
- `world_shift`: cọc đứng yên trong {W}; đưa tâm cọc sang {W} bằng pose tại t_point; độ dời so với S0 là v·Δτ nên τ_đoạn = τ + dx/v, với v = quãng đường đầu–cuối / thời gian đoạn.
- `deskew_scan`: điểm i đo lúc t0 + t_rel[i]; {L} → {B} → {W} bằng pose lúc đó → {B} tại t0 (pose lúc t0); mọi điểm về cùng một hệ nên robot đã chuyển động trong 100 ms không còn làm cong tường.
