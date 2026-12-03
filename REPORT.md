# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603238
Link fork GitHub: https://github.com/kanzh24/K5-L2-Day18-NguyenQuocKhanh-2A202603238-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab (GPU T4)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Kết quả sau khi rà nhãn bằng lệnh `labels`:
- **Tập `test_real` (24 ảnh, `results/test_labels.xml`)**: 98 `car`, 38 `person` — so với nhãn gán sẵn: **giữ nguyên 127, chỉnh 2, thêm 7, xóa 14**.
- **Tập `real_train` (30 ảnh, `results/train_labels.xml`)**: 132 `car`, 16 `person` — so với nhãn gán sẵn: **giữ nguyên 137, chỉnh 3, thêm 8, xóa 37**.

Khi rà nhãn, lỗi thường gặp ở nhãn gán sẵn là gán thừa các vùng không hợp lệ (cần xóa bỏ nhiều box thừa) và bỏ sót một số vật thể cần bổ sung thêm, cùng một số ít box cần chỉnh lại cho sát phần nhìn thấy. Trường hợp khó quyết định là các ảnh có chất lượng khá kém và độ phân giải thấp, khiến việc nhận ra `person` khi đứng gần hoặc lẫn với cây cối trở nên khó khăn, điển hình như ở `r027.jpg` và `r071.jpg`.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 54.1 | 63.2 | 45.0 | 79.7 |
| synth_only | 32.6 | 40.3 | 24.9 | 95.5 |

Khi chỉ train trên dữ liệu mô phỏng (`synth_only`), mô hình đạt AP50 rất cao trên tập `test_synth` (95.5) nhưng giảm mạnh xuống còn 32.6 trên ảnh thật (`test_real`), tương ứng mức domain gap lên tới 62.9 điểm AP50. Cụ thể, lớp `person` trên ảnh thật chỉ đạt 24.9 AP50 và recall chung chỉ đạt 25.7% dù precision đạt 83.3%, cho thấy mô hình bỏ sót rất nhiều vật thể khi chuyển sang miền ảnh thật.

Khi quan sát `results/synth_only_misses.jpg`, ảnh `r028.jpg` có toàn bộ các khung vật thể đều màu đỏ (bị bỏ sót hoàn toàn). Sự khác biệt rõ giữa ảnh thật và ảnh mô phỏng là ở `r028.jpg` ánh sáng bị ngược sáng, vùng tối dưới tán cây và khu vực đỗ xe có độ tương phản thấp, nhiều xe đỗ sát che khuất nhau và người đi bộ lẫn vào nền tối; trong khi ảnh mô phỏng CARLA có ánh sáng đồng đều hơn, đường nét và màu sắc tách bạch giữa vật thể với nền đường nên mô hình chỉ học từ synthetic không tổng quát hóa được sang cảnh tối/ngược sáng ở ảnh thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

1. **`thu1` (`real: 1`, `synth.count: 200`, không lọc, không augmentation)**:
   - **Giả thuyết**: Trộn thêm 200 ảnh mô phỏng vào 30 ảnh thật sẽ giúp tăng đa dạng dữ liệu và cải thiện AP50 trên ảnh thật.
   - **Kết quả**: AP50 thật đạt **54.9** (+0.8 so với `real_only` 54.1), trong đó `car` tăng lên 68.9 nhưng `person` giảm xuống 40.8. Khi kiểm tra `results/thu1_batch.jpg`, cả 8/8 ảnh trong batch đều là ảnh mô phỏng và chứa nhiều cảnh ban đêm, mưa, sương mù (`train-s-02-0075.jpg`, `train-s-01-0010.jpg`) lệch hẳn điều kiện ban ngày khô ráo của ảnh thật.
   - **Quyết định**: Lọc bỏ ảnh đêm/mưa/sương mù, giảm số lượng synthetic xuống 100 và tăng lặp ảnh thật để tránh bị lấn át.

2. **`thu2` (`real: 3`, `synth.count: 100`, lọc `night: 0, rain: 0, fog: 0`)**:
   - **Giả thuyết**: Lọc bỏ điều kiện lệch miền (từ 448 ảnh còn 112 ảnh ban ngày quang đãng, lấy 100 ảnh) kết hợp lặp ảnh thật 3 lần (90 lượt ảnh thật) sẽ giúp mô hình học tốt cả `car` và `person`.
   - **Kết quả**: AP50 thật tăng lên **58.3** (+4.2 so với `real_only`), đặc biệt `person` tăng từ 40.8 lên 53.4. Quan sát `results/thu2_batch.jpg` thấy tỉ lệ ảnh thật (`r061.jpg`, `r052.jpg`) và ảnh mô phỏng ban ngày (`m068.jpg`, `train-s-03-0029.jpg`) cân bằng hơn, box ôm sát vật thể.
   - **Quyết định**: Giữ bộ dữ liệu đã lọc ở `thu2` làm nền và thử riêng augmentation đơn giản.

3. **`thu3` (chỉ augmentation đơn giản trên nền `thu2`: `fliplr: 0.5`, `hsv_h: 0.015`, `hsv_s: 0.5`, `hsv_v: 0.4`, `translate: 0.1`, `scale: 0.4`)**:
   - **Giả thuyết**: Lật ngang, biến đổi sáng/màu HSV và dịch chuyển/thu phóng nhẹ giúp mô hình thích nghi tốt hơn với thay đổi ánh sáng và kích thước vật thể trên ảnh thật mà không làm biến dạng cấu trúc ảnh.
   - **Kết quả**: AP50 thật tăng vọt lên **68.7** (+14.6 so với `real_only`), trong đó `car` đạt 72.0, `person` đạt 65.4, Recall 59.6% và Precision 84.4%. Kiểm tra `results/thu3_batch.jpg` cho thấy ảnh sau lật, thu phóng và đổi sáng vẫn tự nhiên, các khung nhãn giữ đúng vị trí sát vật thể.
   - **Quyết định**: Thử riêng augmentation nâng cao (offline) trên nền `thu2` để đối chiếu tác động.

4. **`thu4` (augmentation nâng cao offline trên nền `thu2`: `copies: 1`, `apply_to: "synth"`, `style: "fda"`, `paste_car: 2`, `paste_person: 2`)**:
   - **Giả thuyết**: Đổi phong cách màu FDA theo ảnh thật và dán thêm vật thể nhỏ sẽ kéo phân bố ảnh mô phỏng gần ảnh thật hơn và tăng recall cho vật thể nhỏ.
   - **Kết quả**: AP50 thật chỉ đạt **57.8** (`car` 67.8, `person` 47.8), thấp hơn `thu2` và `thu3`. Khi soát `results/thu4_augmented.jpg`, phép FDA tạo ra nhiều mảng loang màu xanh/vàng bất thường trên thân xe buýt và mặt đường, đồng thời một số xe dán thêm nằm đè hoặc thiếu tự nhiên quanh xe buýt làm nhiễu đặc trưng.
   - **Quyết định**: Thử kết hợp dữ liệu lọc, augmentation đơn giản, `mosaic: 0.8`, offline FDA + dán vật thể cùng `imgsz: 640`, `iterations: 800`, `freeze: 0`.

5. **`thu5` (kết hợp `thu3` + `thu4` + `mosaic: 0.8`, `imgsz: 640`, `iterations: 800`, `freeze: 0`)**:
   - **Giả thuyết**: Tăng độ phân giải đầu vào, số bước train và mở khóa backbone kết hợp nhiều phép biến đổi sẽ giúp nhận diện vật thể nhỏ tốt hơn.
   - **Kết quả**: AP50 thật đạt **63.0** (`car` 73.2, `person` 52.7) — cải thiện so với `thu4` (57.8) và `thu2` (58.3) nhưng vẫn kém `thu3` (68.7). Quan sát `results/thu5_batch.jpg` cho thấy nhiễu màu từ FDA và việc cắt ghép mosaic làm giảm chất lượng hiển thị của `person` nhỏ.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 54.1 | 63.2 | 45.0 | 54.4 | 74.0 | 79.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.6 | 40.3 | 24.9 | 25.7 | 83.3 | 95.5 |
| thu3 | 90+100+0 | 400 | 480 | 10 | 68.7 | 72.0 | 65.4 | 59.6 | 84.4 | 100.0 |
| thu5 | 90+100+100 | 800 | 640 | 0 | 63.0 | 73.2 | 52.7 | 57.4 | 79.6 | 98.9 |
| thu2 | 90+100+0 | 400 | 480 | 10 | 58.3 | 63.2 | 53.4 | 55.9 | 75.2 | 99.8 |
| thu4 | 90+100+100 | 400 | 480 | 10 | 57.8 | 67.8 | 47.8 | 52.2 | 81.6 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 54.9 | 68.9 | 40.8 | 53.7 | 83.0 | 99.8 |

Cấu hình được chọn là **`thu3`**, đạt **68.7 AP50** trên tập ảnh thật `test_real`, tăng **+14.6 điểm AP50** so với baseline `real_only` (54.1), trong đó `car` tăng +8.8 điểm (63.2 lên 72.0) và `person` tăng +20.4 điểm (45.0 lên 65.4). Kết quả cho thấy việc lọc ảnh mô phỏng sát điều kiện ban ngày, cân bằng tỉ lệ với ảnh thật và dùng augmentation đơn giản giữ nguyên cấu trúc ảnh hiệu quả hơn so với biến đổi màu FDA gây loang màu.

Giới hạn của kết luận này là toàn bộ quá trình so sánh và chọn cấu hình đều dựa trên cùng một tập `test_real` chỉ gồm 24 ảnh (98 `car`, 38 `person`) và chạy với một giá trị `seed = 0`, nên dễ xảy ra hiện tượng khớp quá mức (overfit) vào 24 ảnh kiểm thử này và có phương sai khi đánh giá trên tập ảnh thật mới.
