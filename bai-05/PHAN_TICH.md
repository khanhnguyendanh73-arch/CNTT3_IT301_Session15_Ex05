# Phân tích lỗi: màn hình thứ tự giao

## 1. Chạy tay mã hiện tại

Kịch bản đầu vào:
- codes = ["LZ501", "LZ502", "LZ503", "LZ504", "LZ505"]
- minutes = [42, 18, 35, 12, 27] (n = 5, vòng lặp i chạy từ 0 đến 3).

| Lượt | codes_out | minutes_out |
|---|---|---|
| Ban đầu | ['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505'] | [42, 18, 35, 12, 27] |
| i = 0 (min_index = 3, giá trị 12; chỉ đổi minutes_out[0] và minutes_out[3]) | ['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505'] | [12, 18, 35, 42, 27] |
| i = 1 (min_index = 1, giá trị 18; đổi minutes_out[1] với chính nó) | ['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505'] | [12, 18, 35, 42, 27] |
| i = 2 (min_index = 4, giá trị 27; chỉ đổi minutes_out[2] và minutes_out[4]) | ['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505'] | [12, 18, 27, 42, 35] |
| i = 3 (min_index = 4, giá trị 35; chỉ đổi minutes_out[3] và minutes_out[4]) | ['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505'] | [12, 18, 27, 35, 42] |

Mã LZ504 (12 phút) nằm ở đâu sau khi xếp?
LZ504 vẫn nằm ở chỉ số 3 (vị trí thứ tư) và bị ghép nhầm với 35 phút, thay vì lên chỉ số 0 đi cùng 12 phút. Ngược lại, LZ501 (vốn 42 phút) ở chỉ số 0 lại bị ghép nhầm với 12 phút.

## 2. Lỗi sửa dữ liệu gốc

- Dòng gây lỗi: dòng 5 trong bang_don.py (mã gốc):
  python
  minutes_out = minutes
  
- Nguyên nhân: Phép gán = trong Python không tạo list mới mà chỉ tạo thêm một tên (tham chiếu) cùng trỏ vào list minutes gốc. Khi hàm đổi chỗ các phần tử trên minutes_out, list minutes gốc cũng bị xếp lại theo.
- Vì sao codes gốc không bị đổi?
  Có hai lý do: thứ nhất, dòng 4 đã sao chép bằng codes_out = codes.copy() nên codes_out là một list độc lập; thứ hai, trong mã cũ hàm thậm chí chưa hề đổi chỗ phần tử nào trong codes_out.
- Cách sửa: Đổi dòng 5 thành minutes_out = minutes.copy().

## 3. Lỗi mã không đi cùng thời gian

- Dòng gây lỗi: dòng 12 trong bang_don.py (mã gốc):
  python
  minutes_out[i], minutes_out[min_index] = minutes_out[min_index], minutes_out[i]
  
- Nguyên nhân: codes_out và minutes_out là hai list song song, nhưng bước đổi chỗ chỉ hoán đổi trên minutes_out mà quên hoán đổi ở cùng hai vị trí trên codes_out. Vì vậy sau khi xếp, thời gian đã đổi vị trí nhưng mã đơn vẫn giữ nguyên thứ tự ban đầu.
- Cần sửa thêm gì ở bước đổi chỗ?
  Hoán đổi đồng thời cả hai list tại cùng hai chỉ số i và min_index (chỉ cần đổi khi min_index != i để tránh phép đổi thừa):
  python
  if min_index != i:
      minutes_out[i], minutes_out[min_index] = minutes_out[min_index], minutes_out[i]
      codes_out[i], codes_out[min_index] = codes_out[min_index], codes_out[i]
  

## 4. Lỗi khi không có đơn

- Dòng gây lỗi: dòng 20 (thuộc câu lệnh return ở dòng 19–20) trong bang_don.py (mã gốc):
  python
  sorted_codes[0], sorted_minutes[0], sorted_codes[-1], sorted_minutes[-1])
  
- Lỗi xảy ra ở delivery_board hay summary?
  Lỗi xảy ra ở summary. Khi đầu vào là ([], []), delivery_board([], []) vẫn chạy an toàn và trả về ([], []) (vì n = 0, range(-1) rỗng nên vòng lặp không chạy). Sang summary, hàm không kiểm tra list rỗng trước khi truy cập chỉ số 0 và -1, nên gây IndexError: list index out of range.
- Cách sửa: Thêm kiểm tra ngay sau khi gọi delivery_board:
  python
  if not sorted_codes:
      return "Không có đơn"
  

## 5. Danh sách lỗi và dữ liệu nhỏ nhất làm lộ lỗi

Có 3 lỗi tất cả trong mã gốc:

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| 1. minutes_out = minutes không tạo bản sao, làm minutes gốc bị sửa tại chỗ | Dòng 5 (delivery_board) | codes = ["LZ501", "LZ502"], minutes = [20, 10] → minutes gốc bị đổi thành [10, 20] thay vì giữ [20, 10] |
| 2. Bước đổi chỗ chỉ đổi minutes_out, không đổi codes_out song song | Dòng 12 (delivery_board) | codes = ["LZ501", "LZ502"], minutes = [20, 10] → trả (['LZ501', 'LZ502'], [10, 20]) thay vì (['LZ502', 'LZ501'], [10, 20]) |
| 3. Không kiểm tra list rỗng trước khi truy cập [0] và [-1] | Dòng 19–20 (summary) | codes = [], minutes = [] → summary([], []) ném IndexError thay vì trả "Không có đơn" |

## 6. Bộ nhớ phụ sau khi sửa

- Sau khi sửa, delivery_board tạo hai list bản sao codes_out và minutes_out, mỗi list chứa n phần tử → tốn thêm bộ nhớ phụ O(n) (khoảng 2n ô tham chiếu).
- Vì sao chấp nhận được ở bài này?
  - Nghiệp vụ bắt buộc không được sửa dữ liệu gốc (màn hình "Đơn theo giờ nhận" vẫn dùng codes và minutes ban đầu), nên việc tạo bản sao trước khi xếp là cần thiết để bảo toàn dữ liệu.
  - Số đơn chờ tại mỗi điểm giao trong thực tế không quá lớn, nên bộ nhớ phụ O(n) là rất nhỏ và hoàn toàn chấp nhận được.

## 7. Số phép so sánh và đổi chỗ với 2.000 đơn

Với Selection sort trên n = 2.000 đơn:
- Số phép so sánh: n × (n - 1) / 2 = 2.000 × 1.999 / 2 = 1.999.000 phép so sánh (không phụ thuộc dữ liệu đã xếp hay chưa).
- Số lần đổi chỗ tối đa (mỗi lần đổi đồng thời cả hai list tính là 1 lần): n - 1 = 1.999 lần đổi chỗ (nhờ kiểm tra if min_index != i:, trường hợp đã xếp sẵn sẽ là 0 lần đổi chỗ).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| 1. Rỗng: codes = [], minutes = [] | delivery_board: ([], []); dữ liệu gốc không đổi; summary: "Không có đơn" | delivery_board: ([], []); gốc không đổi (True); summary: 'Không có đơn' — Đạt |
| 2. Một đơn: codes = ["LZ501"], minutes = [15] | delivery_board: (['LZ501'], [15]); gốc không đổi; summary: "Gần nhất: LZ501 (15 phút) | Xa nhất: LZ501 (15 phút)" | delivery_board: (['LZ501'], [15]); gốc không đổi (True); summary: 'Gần nhất: LZ501 (15 phút) | Xa nhất: LZ501 (15 phút)' — Đạt |
| 3. Hai đơn cùng thời gian: codes = ["LZ501", "LZ502"], minutes = [20, 20] | delivery_board: (['LZ501', 'LZ502'], [20, 20]); gốc không đổi; summary: "Gần nhất: LZ501 (20 phút) | Xa nhất: LZ502 (20 phút)" | delivery_board: (['LZ501', 'LZ502'], [20, 20]); gốc không đổi (True); summary: 'Gần nhất: LZ501 (20 phút) | Xa nhất: LZ502 (20 phút)' — Đạt |
| 4. Đơn gần nhất ở cuối: codes = ["LZ501", "LZ502", "LZ503"], minutes = [40, 25, 10] | delivery_board: (['LZ503', 'LZ502', 'LZ501'], [10, 25, 40]); gốc giữ ['LZ501', 'LZ502', 'LZ503'] và [40, 25, 10]; summary: "Gần nhất: LZ503 (10 phút) | Xa nhất: LZ501 (40 phút)" | delivery_board: (['LZ503', 'LZ502', 'LZ501'], [10, 25, 40]); gốc giữ nguyên (True); summary: 'Gần nhất: LZ503 (10 phút) | Xa nhất: LZ501 (40 phút)' — Đạt |
| 5. Đơn đã xếp sẵn: codes = ["LZ501", "LZ502", "LZ503"], minutes = [10, 20, 30] | delivery_board: (['LZ501', 'LZ502', 'LZ503'], [10, 20, 30]); gốc không đổi; summary: "Gần nhất: LZ501 (10 phút) | Xa nhất: LZ503 (30 phút)" | delivery_board: (['LZ501', 'LZ502', 'LZ503'], [10, 20, 30]); gốc không đổi (True); summary: 'Gần nhất: LZ501 (10 phút) | Xa nhất: LZ503 (30 phút)' — Đạt |
