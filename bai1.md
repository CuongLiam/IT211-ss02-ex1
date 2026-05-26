# BTTH1: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

## Bài tập 1: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

### Mục tiêu

Ôn lại khái niệm Web Service, sự khác biệt giữa SOAP và REST, so sánh JSON và XML.

---

## Câu 1. Trình bày khái niệm Web Service. Cho ví dụ thực tế.

**Web Service** là một dịch vụ phần mềm cho phép các ứng dụng khác nhau giao tiếp, trao đổi dữ liệu với nhau thông qua mạng Internet hoặc mạng nội bộ.

Web Service thường hoạt động theo mô hình:

- Ứng dụng client gửi request đến server.
- Server xử lý request.
- Server trả response về cho client.

Dữ liệu trao đổi thường ở các định dạng như **JSON** hoặc **XML**.

### Ví dụ thực tế

Một ứng dụng bán hàng có thể sử dụng Web Service để lấy danh sách sản phẩm.

Ví dụ:

- Frontend gửi yêu cầu đến API:

```http
GET /api/products
```

- Server trả về danh sách sản phẩm dạng JSON:

```json
[
  {
    "id": 1,
    "name": "Áo thun",
    "price": 150000
  },
  {
    "id": 2,
    "name": "Giày thể thao",
    "price": 500000
  }
]
```

Nhờ Web Service, ứng dụng web, ứng dụng mobile hoặc hệ thống khác đều có thể lấy và sử dụng chung dữ liệu sản phẩm.

---

## Câu 2. Hoàn thành bảng so sánh giữa SOAP và REST

| Tiêu chí | SOAP | REST |
|---|---|---|
| Giao thức truyền tải | Chủ yếu sử dụng HTTP, SMTP, TCP | Chủ yếu sử dụng HTTP |
| Định dạng dữ liệu chính | XML | JSON, XML, Text, HTML |
| Trạng thái | Có thể stateful hoặc stateless | Thường là stateless |
| Tính dễ dàng triển khai | Khó triển khai hơn vì quy tắc chặt chẽ, cấu trúc phức tạp | Dễ triển khai hơn, đơn giản và linh hoạt |
| Hiệu năng | Thường chậm hơn do XML dài và nặng | Thường nhanh hơn do JSON nhẹ hơn |
| Tính bảo mật | Hỗ trợ chuẩn WS-Security mạnh | Thường dùng HTTPS, JWT, OAuth |
| Mức độ linh hoạt | Ít linh hoạt hơn vì tuân theo chuẩn nghiêm ngặt | Linh hoạt hơn, phù hợp với web và mobile |

---

## Câu 3. Chuyển đổi dữ liệu JSON sang XML

### Dữ liệu JSON ban đầu

```json
{
  "sinhvien": {
    "maso": "SV001",
    "hoten": "Nguyễn Văn A",
    "diem": [8.5, 7.0, 9.0]
  }
}
```

### Dữ liệu XML tương ứng

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>
    <diem>8.5</diem>
    <diem>7.0</diem>
    <diem>9.0</diem>
</sinhvien>
```

Giải thích: Trong JSON, thuộc tính `diem` là một mảng gồm 3 giá trị. Khi chuyển sang XML, mỗi giá trị điểm được biểu diễn bằng một thẻ `<diem>` riêng.

---

## Câu 4. Nêu ưu điểm của JSON so với XML trong truyền tải dữ liệu qua Web Service

JSON có một số ưu điểm nổi bật so với XML khi truyền tải dữ liệu qua Web Service:

### 1. Cú pháp ngắn gọn, dễ đọc

JSON sử dụng cấu trúc key-value đơn giản, ít ký tự hơn XML.

Ví dụ JSON:

```json
{
  "maso": "SV001",
  "hoten": "Nguyễn Văn A"
}
```

Trong khi XML phải dùng cả thẻ mở và thẻ đóng:

```xml
<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>
</sinhvien>
```

Vì vậy, JSON thường dễ đọc và dễ viết hơn.

### 2. Dung lượng nhẹ hơn XML

JSON không cần nhiều thẻ đóng/mở như XML nên dữ liệu truyền đi thường ngắn hơn. Điều này giúp giảm dung lượng request/response và tăng tốc độ truyền dữ liệu.

### 3. Dễ xử lý trong JavaScript và các ngôn ngữ lập trình hiện đại

JSON có cấu trúc gần giống object trong JavaScript nên rất dễ parse và sử dụng trong frontend.

Ví dụ:

```javascript
const sinhvien = {
  maso: "SV001",
  hoten: "Nguyễn Văn A"
};

console.log(sinhvien.hoten);
```

### 4. Phù hợp với REST API

Hiện nay, phần lớn REST API sử dụng JSON làm định dạng dữ liệu chính vì JSON đơn giản, nhẹ và dễ tích hợp với web, mobile app, backend service.

---

## Kết luận

Web Service là thành phần quan trọng giúp các hệ thống phần mềm giao tiếp với nhau. SOAP phù hợp với các hệ thống yêu cầu chuẩn nghiêm ngặt và bảo mật cao, trong khi REST đơn giản, linh hoạt và phổ biến hơn trong phát triển web hiện đại. JSON thường được ưu tiên hơn XML vì nhẹ, dễ đọc và dễ xử lý hơn.
