# [Vận dụng cơ bản 1] Bộ Sưu Tập Phim Của Tôi Ở Đâu?

## Phần 1 – Phân tích logic

Khi client gọi API `GET /movies`, server trả về:

```text
[Movie@3a1b2c3d, Movie@4f2e1a0b]
```

thay vì JSON hợp lệ.

Nguyên nhân là do trong phương thức `getMovies()` đang dùng:

```java
return movies.toString();
```

`movies` là một `List<Movie>`. Khi gọi `toString()`, Java sẽ gọi `toString()` của từng object `Movie`.

Tuy nhiên class `Movie` chưa ghi đè (`override`) phương thức `toString()`, nên Java dùng `toString()` mặc định của class `Object` và trả về dạng:

```text
TênClass@địa_chỉ_bộ_nhớ
```

Ví dụ:

```text
Movie@3a1b2c3d
```

Vì controller đang trả về kiểu `String`, Spring Boot hiểu đây là dữ liệu text thông thường nên gửi nguyên chuỗi đó cho client.

Do đó frontend không thể parse thành JSON để hiển thị dữ liệu.

Cách xử lý đúng là trả về `List<Movie>` thay vì `String`.

Khi đó Spring Boot sẽ dùng Jackson để tự động chuyển danh sách `Movie` thành JSON.

Ví dụ kết quả đúng:

```json
[
  {
    "movieId": "M001",
    "title": "Inception",
    "genre": "Sci-Fi",
    "rating": 8.8
  },
  {
    "movieId": "M002",
    "title": "Parasite",
    "genre": "Drama",
    "rating": 8.6
  }
]
```

Kết luận: lỗi xảy ra vì dùng `movies.toString()` và trả về `String`, nên Spring không chuyển object sang JSON cho client.