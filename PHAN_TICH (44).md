# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

* **Mảng build_prefix hiện tại** (độ dài 7): \[800, 1600, 2550, 3750, 4950, 5750, 6500\]
* **Mảng cộng dồn đúng** (độ dài 8): \[0, 800, 1600, 2550, 3750, 4950, 5750, 6500\]
* **Điểm khác nhau**:
  * Mảng hiện tại thiếu phần tử 0 ở đầu nên độ dài chỉ là len(nightly) thay vì len(nightly) + 1.
  * Mọi chỉ số bị lệch 1: prefix_cu\[k\] bằng prefix_dung\[k + 1\] (tổng k + 1 đêm đầu chứ không phải k đêm đầu).

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

* Với mảng hiện tại, stay_total(prefix, 2, 5) tính prefix\[5\] - prefix\[2\] = 5750 - 2550 = 3200.
* Do lệch chỉ số, phép trừ này thực chất lấy (tổng đêm 0..5) trừ (tổng đêm 0..2), tức là cộng **đêm 3, đêm 4 và đêm 5** (1200 + 1200 + 800 = 3200), thay vì **đêm 2, đêm 3 và đêm 4** (950 + 1200 + 1200 = 3350).

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

* **Nhận 0, trả 7 gây IndexError**: stay_total truy cập prefix\[7\], nhưng mảng cũ chỉ có 7 phần tử (chỉ số hợp lệ từ 0 đến 6).
* **Nhận 0, trả 1 ra 800**: phép trừ thành prefix\[1\] - prefix\[0\] = 1600 - 800 = 800 (tức giá đêm 1 trừ giá đêm 0). Đúng do trùng hợp nightly\[0\] == nightly\[1\] == 800.
* **Nếu đêm 1 có giá 950**: prefix\[0\] = 800, prefix\[1\] = 800 + 950 = 1750, hiệu là 950; kèm lỗi số đêm ở report, dòng in ra sẽ là: Nhận 0, trả 1: 2 đêm, 950 nghìn đồng.

## 4. Lỗi số đêm

* Dòng làm số đêm thừa 1 là nights = checkout - checkin + 1 trong hàm report (đúng phải là checkout - checkin).
* Khách nhận 2, trả 5 ở các đêm **2, 3 và 4** (3 đêm).

## 5. Chạy tay sau khi sửa

* stay_total(prefix, 5, 6): trừ **prefix\[6\] - prefix\[5\]** = 5750 - 4950 = 800.
* stay_total(prefix, 0, 7): trừ **prefix\[7\] - prefix\[0\]** = 6500 - 0 = 6500.

## 6. 10.000 lượt báo giá trên 365 đêm

* **Cộng trực tiếp từ đầu mỗi lượt**: trường hợp xấu nhất mỗi lượt cộng tối đa 364 phép cộng, tổng khoảng **3,64 triệu phép cộng** (xấp xỉ $3,65 \times 10^6$).
* **Dùng mảng cộng dồn**: dựng mảng mất 364 phép cộng một lần; sau đó 10.000 lượt báo giá chỉ cần 10.000 phép trừ (0 phép cộng khi truy vấn).

## 7. Độ phức tạp

* build_prefix(nightly): thời gian $O(n)$, bộ nhớ phụ $O(n)$ (mảng prefix có kích thước $n + 1$).
* stay_total(prefix, checkin, checkout): thời gian $O(1)$, bộ nhớ phụ $O(1)$.

## 8. Bộ dữ liệu thử

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
| --- | --- | --- |
| (0, 1) — một đêm đầu tuần | Nhận 0, trả 1: 1 đêm, 800 nghìn đồng | Nhận 0, trả 1: 1 đêm, 800 nghìn đồng |
| (3, 4) — một đêm cuối tuần | Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng | Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng |
| (0, 7) — cả tuần | Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng | Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng |
| (6, 7) — đêm cuối cùng | Nhận 6, trả 7: 1 đêm, 750 nghìn đồng | Nhận 6, trả 7: 1 đêm, 750 nghìn đồng |
| (1, 3) — hai đêm khác giá | Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng | Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng |
