# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Lưu Đức Anh
- **Lớp:** CNTT3
- **Link repository:** https://github.com/Luu1504/HN-K25-CNTT3_CTDL-GT_H10
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** Python 3.14.6

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may | O(n) | Vòng lặp for duyệt tuần tự tối đa qua toàn bộ n máy trong danh sách để tìm mã bảo hành. |
| loc_trung | O(n^2) | Với mỗi máy trong n máy, toán tử in kiểm tra tuyến tính trong danh sách ket_qua (dài tối đa n phần tử). |
| goi_het | O(n^2) | Vòng lặp while chạy n lần, mỗi lần gọi pop(0) phải dịch chuyển toàn bộ các phần tử còn lại sang trái một vị trí tốn O(n). |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] huy_bao_hanh
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

- **Mã gây lỗi:** `"ABBA"` (khi gọi `la_doi_xung("ABBA")`)
- **Tên lỗi Python báo:** `IndexError: string index out of range`
- **Nguyên nhân:** Trường hợp cơ sở chỉ kiểm tra `len(ma) == 1`, nên với chuỗi đối xứng có độ dài chẵn (như `"ABBA"`), sau các bước cắt `ma[1:-1]` chuỗi giảm về chuỗi rỗng `""` (`len(ma) == 0`); hàm không dừng ở điều kiện cơ sở mà tiếp tục truy cập `ma[0]` trên chuỗi rỗng dẫn đến lỗi `IndexError`.
