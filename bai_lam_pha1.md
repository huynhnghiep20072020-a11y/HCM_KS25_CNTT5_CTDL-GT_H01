# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:Huỳnh Nhơn Nguyên Nghiệp
- **Lớp:CNTT5
- **Link repository:https://github.com/huynhnghiep20072020-a11y/HCM_KS25_CNTT5_CTDL-GT_H01
- **Hệ điều hành (Windows/macOS):**
- **Phiên bản Python (gõ `python --version`):**

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Vòng lặp for phải duyệt qua toàn bộ n phần tử của ds_khach_tiem khi khách tiêm ở cuối danh sách hoặc không tồn tại. |
| loc_trung | O(n^2) | Vòng lặp for chạy n lần và mỗi lần lặp thực hiện phép kiểm tra not in trên list ket_qua tốn O(n) khi mọi mã tiêm chủng đều khác nhau. |
| goi_het | O(n^2) | Vòng lặp while chạy n lần và mỗi lần gọi ds_cho.pop(0) phải dịch chuyển toàn bộ các phần tử còn lại trong list tốn O(n). |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] huy_tiem
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
VXXV
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Điều kiện dừng chỉ kiểm tra `len(ma) == 1` nên với chuỗi đối xứng có độ dài chẵn (hoặc chuỗi rỗng), sau khi cắt hai đầu sẽ gọi đệ quy vào chuỗi rỗng `""` và gây lỗi khi truy cập `ma[0]`.