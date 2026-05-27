# BT3 - PathVariable và RequestParam trong Spring Boot

## 1. Bối cảnh

Ứng dụng streaming phim cần xây dựng 2 chức năng:

1. Xem chi tiết một bộ phim theo ID cụ thể.
2. Lọc danh sách phim theo thể loại.

---

## 2. So sánh @PathVariable và @RequestParam

| Tiêu chí | @PathVariable | @RequestParam |
|---|---|---|
| Vị trí trên URL | Nằm trực tiếp trong path của URL | Nằm sau dấu `?` trên URL |
| Mục đích | Xác định một tài nguyên cụ thể | Truyền tiêu chí lọc, tìm kiếm, sắp xếp |
| Thường dùng cho | ID, username, slug | genre, keyword, page, size, sort |
| Ví dụ URL | `/api/v1/movies/M001` | `/api/v1/movies?genre=Sci-Fi` |
| Ví dụ annotation | `@PathVariable String movieId` | `@RequestParam String genre` |

---

## 3. Khi nào dùng @PathVariable?

Dùng `@PathVariable` khi giá trị là một phần định danh của tài nguyên.

Ví dụ:

```http
GET /api/v1/movies/M001
```

Ý nghĩa:

- Truy cập trực tiếp một tài nguyên cụ thể.
- `M001` là `movieId`.
- Client muốn lấy chi tiết đúng một bộ phim.

Vì vậy endpoint phù hợp là:

```java
@GetMapping("/{movieId}")
public Movie getMovieById(@PathVariable String movieId)
```

---

## 4. Khi nào dùng @RequestParam?

Dùng `@RequestParam` khi giá trị là tiêu chí lọc, tìm kiếm hoặc tuỳ chọn truy vấn.

Ví dụ:

```http
GET /api/v1/movies?genre=Sci-Fi
```

Ý nghĩa:

- Client vẫn đang truy cập collection `/movies`.
- `genre=Sci-Fi` chỉ là điều kiện lọc danh sách phim.
- Kết quả có thể gồm nhiều phim.

Vì vậy endpoint phù hợp là:

```java
@GetMapping
public List<Movie> getMoviesByGenre(@RequestParam String genre)
```

---

## 5. Tại sao không nên hoán đổi cho nhau?

Không nên dùng:

```http
GET /api/v1/movies?movieId=M001
```

cho việc xem chi tiết phim, vì `movieId` là định danh tài nguyên, nên nên đặt trong path.

Cũng không nên dùng:

```http
GET /api/v1/movies/genre/Sci-Fi
```

cho việc lọc đơn giản, vì `genre` không đại diện cho một tài nguyên cụ thể mà chỉ là điều kiện truy vấn.

---

## 6. Thiết kế RESTful chuẩn hơn

### Xem chi tiết phim

```http
GET /api/v1/movies/M001
```

Dùng `@PathVariable`.

### Lọc phim theo thể loại

```http
GET /api/v1/movies?genre=Sci-Fi
```

Dùng `@RequestParam`.

---

## 7. Kết luận

- `@PathVariable` dùng cho định danh tài nguyên.
- `@RequestParam` dùng cho lọc, tìm kiếm, phân trang, sắp xếp.
- Với bài này:
    - Tình huống A dùng `@PathVariable`.
    - Tình huống B dùng `@RequestParam`.