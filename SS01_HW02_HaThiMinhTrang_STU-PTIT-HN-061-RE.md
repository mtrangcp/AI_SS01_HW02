# BÀI TẬP 2:

## 1. Nội dung Prompt sau khi tối ưu

"Hãy phân tích ngắn gọn logic hoạt động, các điều kiện rẽ nhánh và ý nghĩa kết quả đầu ra của hàm Java `checkLevel` dưới đây:"
[Chèn đoạn code Java vào sau prompt này]

## 2. Minh chứng cuộc hội thoại với AI (Text Block)

[Người dùng]:
Hãy phân tích ngắn gọn logic hoạt động, các điều kiện rẽ nhánh và ý nghĩa kết quả đầu ra của hàm Java `checkLevel` dưới đây:

public class MemberCheck {
public static String checkLevel(int points) {
if (points >= 1000) {
return "VIP";
}
return "Standard";
}
}

[AI]:
Hàm `checkLevel` nhận vào tham số `points` (điểm tích lũy) và trả về hạng thành viên dạng chuỗi (String) với logic rẽ nhánh như sau:

- Điều kiện 1: Nếu `points` từ 1000 trở lên (points >= 1000), hàm lập tức trả về kết quả là "VIP".
- Điều kiện 2 (Mặc định): Nếu `points` nhỏ hơn 1000, hàm sẽ bỏ qua câu lệnh if và trả về kết quả là "Standard".
