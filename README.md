# Ôn thi kiểm tra giám sát QTDND

Web ôn thi trắc nghiệm nghiệp vụ kiểm tra, giám sát quỹ tín dụng nhân dân, với hơn 5.300 câu hỏi.

- `index.html`: giao diện làm bài (không cần cài đặt, chạy trực tiếp trên trình duyệt).
- `questions.json`: ngân hàng câu hỏi.

Tiến độ làm bài được lưu riêng trên trình duyệt của từng người (localStorage), không gửi về máy chủ.

## Chạy trên máy

Vì trang tải `questions.json` bằng `fetch`, cần mở qua một máy chủ web tĩnh, ví dụ:

```
python3 -m http.server 8000
```

rồi vào http://localhost:8000.

## Triển khai

Đây là web tĩnh, có thể triển khai lên Vercel, Netlify hoặc GitHub Pages mà không cần bước build.

Mọi người có thể góp ý, báo câu sai hoặc gửi pull request để bổ sung câu hỏi.
