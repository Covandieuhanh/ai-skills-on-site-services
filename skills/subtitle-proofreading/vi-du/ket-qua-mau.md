# Kết quả mẫu: soát phụ đề video giới thiệu xưởng mộc

Kết quả đúng với tệp `du-lieu-mau.md` (Studio Khung Hình Nhỏ và xưởng mộc Tân Lộc là cơ sở tưởng tượng).

## 1. Quy cách đã dùng

- Tối đa 42 ký tự mỗi dòng, tối đa 2 dòng mỗi phụ đề; viết hoa chữ đầu mỗi câu; không đặt dấu chấm ở cuối phụ đề. Cả ba quy cách do anh chị đưa, không có quy cách giả định.
- Số ký tự được đếm gồm cả dấu cách và dấu câu.
- Cấu trúc tệp: 8 phụ đề, số thứ tự liên tục từ 1 tới 8, mốc thời gian đúng dạng, không phụ đề nào chồng thời gian lên nhau.

## 2. Tệp phụ đề đã sửa

```
1
00:00:01,000 --> 00:00:04,200
Xưởng mộc Tân Lộc bắt đầu
từ một gian nhà nhỏ vào năm 1998

2
00:00:04,400 --> 00:00:07,000
Người mở xưởng là anh Khải,
khi đó mới 25 tuổi

3
00:00:07,200 --> 00:00:10,500
Đến nay xưởng có 12 thợ
chuyên làm bàn ghế gỗ óc chó

4
00:00:10,700 --> 00:00:14,000
Mỗi bộ bàn ghế đi qua 6 công đoạn
và mất khoảng 15 ngày để hoàn thành

5
00:00:14,200 --> 00:00:17,000
Gỗ được sấy khô trước khi đóng,
nên ít cong vênh

6
00:00:17,200 --> 00:00:20,500
Mọi sản phẩm của Tân Lộc
được bảo hành 24 tháng

7
00:00:20,700 --> 00:00:23,000
Anh Khải nói:
làm chậm mà chắc

8
00:00:23,200 --> 00:00:26,000
Mời anh chị ghé xưởng
để xem tận mắt
```

Mốc thời gian và số thứ tự giữ nguyên như tệp gốc.

## 3. Bảng thay đổi

| Phụ đề số | Trước | Sau | Loại lỗi | Căn cứ |
|---|---|---|---|---|
| 1 | Tân Lọc | Tân Lộc | Tên riêng | Danh sách đúng: tên xưởng Tân Lộc |
| 1 | năm 1989 | năm 1998 | Con số | Danh sách đúng: năm mở xưởng 1998 |
| 1 | Một dòng 58 ký tự | Hai dòng 25 và 32 ký tự | Độ dài dòng | Quy cách 42 ký tự mỗi dòng |
| 2 | anh Khãi | anh Khải | Tên riêng | Danh sách đúng: anh Khải |
| 3 | 21 thợ | 12 thợ | Con số | Danh sách đúng: số thợ 12 |
| 4 | mỗi bộ bàn ghế | Mỗi bộ bàn ghế | Viết hoa đầu câu | Quy cách viết hoa chữ đầu mỗi câu |
| 4 | Một dòng 69 ký tự | Hai dòng 33 và 35 ký tự | Độ dài dòng | Quy cách 42 ký tự mỗi dòng |
| 6 | bảo hành 12 tháng | bảo hành 24 tháng | Con số | Danh sách đúng: bảo hành 24 tháng |
| 6 | Có dấu chấm cuối phụ đề | Bỏ dấu chấm | Dấu câu | Quy cách không đặt dấu chấm cuối phụ đề |

Tổng cộng 9 chỗ sửa ở 5 phụ đề (số 1, 2, 3, 4, 6): 2 chỗ tên riêng, 3 chỗ con số, 2 chỗ độ dài dòng, 1 chỗ viết hoa, 1 chỗ dấu câu. Ba phụ đề số 5, 7, 8 không đổi.

## 4. Kiểm độ dài dòng

| Phụ đề số | Số ký tự từng dòng trước | Số ký tự từng dòng sau |
|---|---|---|
| 1 | 58 | 25 và 32 |
| 2 | 27 và 18 | 27 và 18 |
| 3 | 23 và 28 | 23 và 28 |
| 4 | 69 | 33 và 35 |
| 5 | 31 và 16 | 31 và 16 |
| 6 | 24 và 23 | 24 và 22 |
| 7 | 13 và 16 | 13 và 16 |
| 8 | 21 và 14 | 21 và 14 |

Sau khi sửa, dòng dài nhất là 35 ký tự (phụ đề số 4, dòng 2). Không dòng nào vượt 42 ký tự, không phụ đề nào quá 2 dòng.

## 5. Mục còn nghi

- Phụ đề số 2: "25 tuổi" không có trong danh sách đúng. Giữ nguyên, anh chị nghe lại.
- Phụ đề số 4: "6 công đoạn" và "15 ngày" không có trong danh sách đúng. Giữ nguyên, anh chị nghe lại.
- Phụ đề số 3 trong tệp gốc ghi "21 thợ", danh sách đúng ghi 12. Hai số này dễ bị phần mềm nghe nhầm; đã sửa theo danh sách.
- Phụ đề số 1 và số 6: năm 1989 và 12 tháng đã sửa thành 1998 và 24 tháng theo danh sách. Nếu người nói trong video thật sự nói 1989 hoặc 12 tháng thì phụ đề sẽ khác lời nói; khi đó anh chị cần hỏi lại khách, vì lỗi nằm ở lời nói chứ không phải ở phụ đề.

## 6. Cần anh chị kiểm lại

- Kỹ năng không nghe được tiếng của video. Mọi chỗ sửa tên và số dựa trên danh sách khách đã xác nhận.
- Phụ đề số 7 giữ nguyên dấu hai chấm sau "Anh Khải nói"; quy cách anh chị đưa không nói về dấu hai chấm và dấu ngoặc kép cho lời trích.
- Phụ đề số 5 có dấu phẩy ở cuối dòng 1; kỹ năng giữ nguyên vì quy cách chỉ nêu dấu chấm cuối phụ đề.
- THIẾU tỉ lệ khung hình của video. Nếu là video dọc, 42 ký tự mỗi dòng có thể còn dài; anh chị báo giới hạn mới để ngắt lại.
