Phần 1 – Phân tích logic

Lý do hệ thống vẫn trả về lỗi 400 Bad Request:
- Trong Spring MVC, khi dùng @Valid, nếu có lỗi validation mà không khai báo BindingResult 
    đúng vị trí thì Spring sẽ tự động ném ra MethodArgumentNotValidException
- Exception này dẫn tới response 400 và hiển thị trang lỗi trắng

Lỗi trong đoạn code:
- BindingResult phải đặt ngay sau tham số có @Valid
- Nếu sai vị trí hoặc thiếu, bindingResult.hasErrors() sẽ không được gọi
- Do đó controller không kịp xử lý lỗi mà bị Spring chặn trước