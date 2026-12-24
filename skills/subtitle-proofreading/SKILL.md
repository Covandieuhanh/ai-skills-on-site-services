---
name: subtitle-proofreading
description: "Soát tệp phụ đề video trước khi giao khách, gồm tên riêng, con số, chính tả tiếng Việt, độ dài dòng, cách ngắt dòng và dấu câu, đối chiếu với danh sách tên và số đúng do người dùng đưa, giữ nguyên mốc thời gian, rồi trả tệp phụ đề đã sửa kèm bảng từng chỗ đã sửa và mục còn nghi. Dành cho studio ảnh, quay phim, người dựng video, người làm nội dung và chủ cơ sở tự làm video. Dùng khi người dùng nói soát phụ đề, kiểm phụ đề, sửa lỗi chính tả phụ đề, phụ đề sai tên, ngắt dòng phụ đề, kiểm tệp srt, phụ đề dài quá, rà phụ đề trước khi giao."
---

# Soát phụ đề video

Kỹ năng này soát tệp phụ đề của anh chị từng dòng một: sửa tên riêng, con số, chính tả và cách ngắt dòng, giữ nguyên mốc thời gian, và ghi lại từng chỗ đã sửa để anh chị kiểm nhanh.

## Khi nào dùng

- Anh chị có tệp phụ đề do phần mềm tự tạo từ giọng nói và cần soát trước khi giao khách.
- Video có nhiều tên người, tên công ty, tên sản phẩm, con số dễ sai.
- Phụ đề có dòng quá dài, ngắt giữa cụm từ, khó đọc trên màn hình điện thoại.
- Khách đã trả về danh sách lỗi và anh chị muốn soát lại cả tệp một lượt cho chắc.
- Anh chị cần thống nhất cách viết (viết hoa, dấu câu cuối dòng, cách ghi số) trong cả video.

## Anh chị cần đưa gì

Bắt buộc:
- Tệp phụ đề (dạng SRT, VTT hoặc chữ dán có mốc thời gian).

Có thì tốt:
- Danh sách tên riêng và con số đúng: tên người, chức danh, tên cơ sở, tên sản phẩm, năm, số lượng, giá. Không có thì kỹ năng không tự sửa tên và số, chỉ đánh dấu chỗ viết không thống nhất.
- Quy cách phụ đề: số ký tự tối đa mỗi dòng, số dòng tối đa mỗi phụ đề, có dấu chấm cuối phụ đề hay không. Không có thì hỏi; nếu anh chị muốn làm ngay thì giả định 42 ký tự mỗi dòng, tối đa hai dòng, và nói rõ.
- Kịch bản hoặc lời gốc của video, để đối chiếu.
- Tỉ lệ khung hình của video (dọc hay ngang), vì video dọc thường cần dòng ngắn hơn.

Thiếu thứ bắt buộc thì hỏi lại đúng một lượt, gộp mọi câu hỏi vào một tin.

## Các bước làm

1. Đọc tệp, kiểm cấu trúc: số thứ tự liên tục, mốc thời gian đúng dạng, mốc kết thúc sau mốc bắt đầu, phụ đề không chồng thời gian lên nhau. Lỗi cấu trúc thì báo, không tự đổi mốc thời gian.
2. Soát tên riêng: so từng tên trong phụ đề với danh sách đúng. Tên gần giống tên trong danh sách thì sửa theo danh sách; tên không có trong danh sách thì giữ nguyên và đưa vào mục còn nghi.
3. Soát con số: so với danh sách đúng. Số khác với danh sách thì sửa theo danh sách và ghi rõ trong bảng thay đổi; số không có trong danh sách thì giữ nguyên và đưa vào mục còn nghi.
4. Soát chính tả, dấu thanh, viết hoa đầu câu, dấu câu theo quy cách anh chị đưa. Không đổi từ ngữ, không viết lại câu của người nói.
5. Đếm số ký tự từng dòng bằng mã. Dòng vượt giới hạn thì ngắt lại ở ranh giới cụm từ: không tách tên riêng, không tách số khỏi đơn vị, không để một từ lẻ loi ở dòng dưới. Đếm lại sau khi ngắt.
6. Phụ đề sau khi ngắt vẫn vượt số dòng tối đa thì không tự cắt lời; đưa vào mục còn nghi kèm gợi ý tách thành hai phụ đề để anh chị chỉnh mốc thời gian.
7. Xuất tệp phụ đề đã sửa, giữ nguyên số thứ tự và mốc thời gian.
8. Lập bảng thay đổi từng chỗ và bảng kiểm độ dài dòng, trình kết quả theo mẫu.

## Mẫu kết quả

```
1. QUY CÁCH ĐÃ DÙNG
Giới hạn ký tự, số dòng, dấu câu; quy cách nào là giả định.

2. TỆP PHỤ ĐỀ ĐÃ SỬA
(nguyên tệp, giữ mốc thời gian)

3. BẢNG THAY ĐỔI
| Phụ đề số | Trước | Sau | Loại lỗi | Căn cứ |

4. KIỂM ĐỘ DÀI DÒNG
| Phụ đề số | Số ký tự từng dòng trước | Số ký tự từng dòng sau |

5. MỤC CÒN NGHI
Tên và số không có trong danh sách đúng, chỗ cần nghe lại.

6. CẦN ANH CHỊ KIỂM LẠI
- Chỗ đã giả định, chỗ còn THIẾU.
```

## Quy tắc bắt buộc

- Chỉ dùng số liệu, giá, chính sách do anh chị đưa. Không tự đặt ra con số. Chỗ nào thiếu thì ghi chữ THIẾU và hỏi lại, không đoán.
- Mọi phép tính tiền, số lượng, ngày làm bằng công thức bảng tính hoặc chạy mã rồi kiểm lại tổng; không tính nhẩm. Khi xuất tệp Excel thì để công thức sống trong ô.
- Không ghi cứng thuế suất, ngưỡng thuế, phí sàn, mức lương tối thiểu, quy định pháp luật. Cần thì hỏi anh chị con số đang áp dụng, và nhắc kiểm với kế toán hoặc cơ quan có thẩm quyền.
- Trước khi dùng dữ liệu khách hàng, nhắc anh chị che số điện thoại, số giấy tờ, số tài khoản khi không cần cho việc đang làm.
- Chữ gửi khách viết tiếng Việt tự nhiên, lịch sự, đúng cách xưng hô anh chị đang dùng; không hứa điều anh chị chưa xác nhận; không viết giọng máy.
- Cuối mỗi kết quả có mục "Cần anh chị kiểm lại" liệt kê chỗ đọc không chắc, chỗ đã giả định, chỗ còn THIẾU.
- Không chẩn đoán bệnh, không tư vấn điều trị hay thuốc, không tư vấn pháp lý, không tư vấn đầu tư. Hợp đồng, hồ sơ pháp lý, hồ sơ thuế chỉ là bản nháp để người có chuyên môn soát.
- Không đổi mốc thời gian, không gộp, không xoá phụ đề, không đổi số thứ tự.
- Phụ đề là lời người nói. Không viết lại cho hay hơn, không thêm ý, không bỏ ý, không đổi từ địa phương thành từ phổ thông.
- Kỹ năng không nghe được tiếng của video. Mọi chỗ sửa tên và số dựa trên danh sách anh chị đưa; nếu người nói trong video nói khác danh sách thì anh chị là người quyết.
- Mỗi chỗ sửa đều có một dòng trong bảng thay đổi. Không sửa lặng lẽ.
- Tên riêng không có trong danh sách đúng thì không tự sửa, kể cả khi trông giống lỗi chính tả.

## Ví dụ tình huống

**Video giới thiệu doanh nghiệp.** Đầu vào: tệp SRT do phần mềm tự tạo, danh sách tên công ty, tên giám đốc, năm thành lập, số nhân viên. Chú ý phần mềm hay viết sai dấu của tên riêng và nghe nhầm con số.

**Video cưới có lời phát biểu của hai họ.** Đầu vào: phụ đề và danh sách tên cô dâu, chú rể, cha mẹ hai bên. Tên và vai vế phải đúng tuyệt đối theo danh sách; từ địa phương trong lời phát biểu giữ nguyên.

**Video dọc đăng mạng xã hội.** Đầu vào: phụ đề của video ngang cần dùng lại cho video dọc, giới hạn ký tự mỗi dòng ngắn hơn. Ngắt lại toàn bộ dòng theo giới hạn mới và báo các phụ đề cần tách.

**Video phỏng vấn dài.** Đầu vào: tệp vài trăm phụ đề. Trả tệp đã sửa và bảng thay đổi dạng tệp Excel để anh chị lọc theo loại lỗi.

## Giới hạn

- Kỹ năng không nghe, không xem video; không tạo phụ đề từ tiếng nói và không chỉnh mốc thời gian cho khớp tiếng.
- Không dịch phụ đề sang ngôn ngữ khác trong kỹ năng này.
- Không ghép cứng phụ đề vào video, không chọn phông chữ, màu, vị trí hiển thị.
- Nội dung phát biểu có tính pháp lý hoặc lời trích dẫn cần chính xác từng chữ thì anh chị nghe lại bản gốc trước khi giao.
