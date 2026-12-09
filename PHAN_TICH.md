# Phân tích lỗi: mã giới thiệu bạn bè

## 1. Chạy tay `valid_chars("@B")` và `valid_chars("A@")`

Trên mã nguồn cũ (`return code[0] in LETTERS + DIGITS or valid_chars(code[1:])`):

**Với `valid_chars("@B")`:**

| Lời gọi | Chuỗi | Giá trị trả về |
|---|---|---|
| 1 | `"@B"` | `'@' in LETTERS + DIGITS` là `False`, đánh giá tiếp `valid_chars("B")` -> `False or True` = `True` |
| 2 | `"B"` | `'B' in LETTERS + DIGITS` là `True` -> `True or ...` đoản mạch (short-circuit) trả về `True` |

**Với `valid_chars("A@")`:**

| Lời gọi | Chuỗi | Giá trị trả về |
|---|---|---|
| 1 | `"A@"` | `'A' in LETTERS + DIGITS` là `True` -> `True or ...` đoản mạch trả về `True` (thậm chí không kiểm tra `'@'`) |

- **Hàm hiện tại đang kiểm tra:** Dùng toán tử `or` kết hợp với cơ sở `""` trả về `True` khiến hàm trả về `True` cho **mọi chuỗi bất kỳ** (kể cả `"@@@"`, vì nếu không đoản mạch ở ký tự hợp lệ thì cuối cùng vẫn chạm `valid_chars("") == True`, và `False or True` vẫn ra `True`). Về mặt ý nghĩa, `or` là kiểm tra "tồn tại ít nhất một phần tử thỏa" chứ không phải "mọi phần tử đều thỏa".
- **Phần ghép đúng:** `return code[0] in LETTERS + DIGITS and valid_chars(code[1:])`.

## 2. Cơ sở của `valid_chars`

- Với phần ghép đúng (`and`), cơ sở `if code == "": return True` là **đúng**: chuỗi rỗng không có ký tự nào vi phạm và `True` là phần tử đơn vị của phép `and` (`x and True == x`).
- Nếu cơ sở trả về `False`, thì khi đệ quy chạm `""` ở cuối chuỗi, `False` sẽ lan ngược lên qua phép `and` và khiến **mọi mã** (kể cả mã hợp lệ như `"MOMO2024"`) đều trả về `False`.

## 3. Chạy tay `count_digit_chars("MOMO100")`

| Lời gọi | Chuỗi | `code[0]` có trong `"123456789"`? | Giá trị trả về |
|---|---|---|---|
| 1 | `"MOMO100"` | `'M'` -> Không | `count_digit_chars("OMO100")` = `1` |
| 2 | `"OMO100"` | `'O'` -> Không | `count_digit_chars("MO100")` = `1` |
| 3 | `"MO100"` | `'M'` -> Không | `count_digit_chars("O100")` = `1` |
| 4 | `"O100"` | `'O'` -> Không | `count_digit_chars("100")` = `1` |
| 5 | `"100"` | `'1'` -> Có | `1 + count_digit_chars("00")` = `1 + 0` = `1` |
| 6 | `"00"` | `'0'` -> Không | `count_digit_chars("0")` = `0` |
| 7 | `"0"` | `'0'` -> Không | `count_digit_chars("")` = `0` |
| 8 | `""` | (Cơ sở) | `0` |

- **Vì sao ra 1:** Chuỗi `"123456789"` bị thiếu ký tự `'0'`, nên hai chữ số `'0'` trong `"MOMO100"` không được đếm.
- **Cách sửa:** Đổi `"123456789"` thành `DIGITS` (`"0123456789"`).

## 4. Điều kiện độ dài; độ dài biên

- Quy định "dài từ 6 đến 10 ký tự (tính cả hai đầu)" bị viết sai ở `len(code) > 6` trong `is_valid_code`, làm loại mất các mã dài đúng `6` ký tự.
- **Cách sửa:** Đổi thành `len(code) >= 6 and len(code) <= 10` (hay `6 <= len(code) <= 10`).
- **Các độ dài biên cần thử:** `5` (không hợp lệ), `6` (hợp lệ), `10` (hợp lệ), `11` (không hợp lệ).

## 5. `is_valid_code("")` và thứ tự điều kiện

- `is_valid_code("")` không báo `IndexError` nhờ cơ chế **đánh giá đoản mạch (short-circuit evaluation)** của toán tử `and` từ trái sang phải: với `""`, điều kiện độ dài đầu tiên (`6 <= len(code) <= 10`) trả về `False` nên Python dừng ngay và trả về `False`, không chạy tới `code[0] in LETTERS`.
- Nếu đổi thứ tự để `code[0] in LETTERS` đứng **trước** kiểm tra độ dài, lời gọi `is_valid_code("")` sẽ truy cập `""[0]` và phát sinh lỗi `IndexError: string index out of range`.

## 6. Bảng thử (8 mã kịch bản và 4 mã biên)

| Mã | Mã hiện tại | Mong đợi | Quy định liên quan |
|---|---|---|---|
| `"MOMO2024"` | Hợp lệ | Hợp lệ | Đủ cả 4 quy định (dài 8, đầu `M`, chỉ A-Z/0-9, 4 chữ số) |
| `"MOMO@24"` | Hợp lệ (sai) | Không hợp lệ | Quy định 3: chỉ gồm chữ in hoa A-Z và chữ số 0-9 (chứa `@`) |
| `"MOMO10"` | Không hợp lệ (sai) | Hợp lệ | Quy định 1: dài 6 đến 10 ký tự (dài đúng 6) |
| `"AB1234"` | Không hợp lệ (sai) | Hợp lệ | Quy định 1: dài 6 đến 10 ký tự (dài đúng 6) |
| `"MOMO100"` | Không hợp lệ (sai) | Hợp lệ | Quy định 4: có ít nhất 2 chữ số (có 3 chữ số `1`, `0`, `0`) |
| `"1MOMO23"` | Không hợp lệ | Không hợp lệ | Quy định 2: bắt đầu bằng chữ in hoa A-Z (bắt đầu bằng `'1'`) |
| `"MOMOVN"` | Không hợp lệ | Không hợp lệ | Quy định 4: có ít nhất 2 chữ số (có 0 chữ số) |
| `""` | Không hợp lệ | Không hợp lệ | Quy định 1: dài 6 đến 10 ký tự (dài 0) |
| `"AB123"` (biên 5) | Không hợp lệ | Không hợp lệ | Quy định 1: dài 6 đến 10 ký tự (dài 5 < 6) |
| `"ABCD12"` (biên 6) | Không hợp lệ (sai) | Hợp lệ | Quy định 1: dài 6 đến 10 ký tự (dài đúng 6) |
| `"ABCDEFGH12"` (biên 10) | Hợp lệ | Hợp lệ | Quy định 1: dài 6 đến 10 ký tự (dài đúng 10) |
| `"ABCDEFGHI12"` (biên 11) | Không hợp lệ | Không hợp lệ | Quy định 1: dài 6 đến 10 ký tự (dài 11 > 10) |
