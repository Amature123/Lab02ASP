

**Lab02 \- MVC Foundations**

## **Câu 1**

Hãy thực hiện lại toàn bộ theo bài Lab02 hướng dẫn này trên một ứng dụng khác có mức độ tương đương với **Mini Inventory Product Catalog MVC**.  
Sinh viên được tự chọn một trong các hướng như:  
· Mini Student Course Catalog MVC  
· Mini Medical Supplies Catalog MVC  
· Mini Stationery Store Catalog MVC  
· Mini Equipment Inventory MVC  
· Mini Bookstore Catalog MVC  
· Mini Training Center Course Catalog MVC

## **Yêu cầu**

Vẫn thực hiện đầy đủ các bước như trong bài hướng dẫn:  
· kiểm tra môi trường .NET SDK và Git  
· tạo solution và project ASP.NET Core MVC  
· tạo cấu trúc project rõ ràng  
· tạo dữ liệu mẫu trong bộ nhớ  
· tạo Model phù hợp với bài toán  
· tạo Service xử lý dữ liệu mẫu  
· tạo ViewModel cho từng nhu cầu hiển thị  
· tạo Controller và các Action cơ bản  
· cấu hình Program.cs  
· thiết lập MVC routing  
· tạo View hiển thị danh sách dữ liệu  
· tạo View hiển thị chi tiết một đối tượng  
· tạo View hiển thị thống kê tổng quan  
· dùng Razor Syntax: @model, @Model, @foreach, @if, @{ }  
· chạy chương trình bằng dotnet run  
· quản lý source code bằng Git và đưa project lên GitHub

## **Ứng dụng mới phải có**

Ứng dụng MVC mới phải có ít nhất:  
· 1 trang chủ giới thiệu bài toán, ví dụ: /  
· 1 trang hiển thị danh sách dữ liệu, ví dụ: /Courses, /Supplies, /Equipments, /Books  
· 1 trang xem chi tiết một đối tượng, ví dụ: /Courses/Detail/1  
· 1 trang thống kê tổng quan, ví dụ: /Courses/Stats  
· 1 Action trả về text bằng Content()  
· 1 Action trả về JSON bằng Json()  
· 1 Action chuyển hướng bằng RedirectToAction()  
· 1 Action xử lý trường hợp không tìm thấy dữ liệu bằng NotFound()  
· 1 cách phân loại trạng thái theo điều kiện nghiệp vụ  
· ít nhất 3 ViewModel:  
· ViewModel cho danh sách  
· ViewModel cho chi tiết  
· ViewModel cho thống kê

## **Sinh viên phải đổi toàn bộ**

Sinh viên phải đổi toàn bộ các thành phần sau cho phù hợp với bài toán mới:  
· tên solution  
· tên project  
· tên model  
· tên service  
· tên controller  
· tên ViewModel  
· tên folder View nếu cần  
· dữ liệu mẫu  
· nội dung hiển thị trên giao diện  
· tên route/action  
· nội dung thống kê  
· trạng thái nghiệp vụ  
· commit message  
Không được giữ nguyên bài mẫu Product, ProductService, ProductsController, ProductListItemViewModel nếu đã chọn bài toán khác.

## **Ví dụ** 

Nếu chọn **Mini Medical Supplies Catalog MVC**, hệ thống có thể quản lý:  
· mã vật tư  
· tên vật tư  
· nhóm vật tư  
· nhà cung cấp  
· đơn giá  
· số lượng tồn kho  
· mức tồn tối thiểu  
· ngày cập nhật gần nhất  
Trạng thái vật tư:  
· Còn hàng  
· Cần nhập thêm  
· Hết hàng  
Thống kê có thể gồm:  
· tổng số loại vật tư  
· tổng số lượng vật tư  
· tổng giá trị tồn kho  
· số vật tư đã hết  
· số vật tư cần nhập thêm  
Route gợi ý:  
· GET /Supplies  
· GET /Supplies/Detail/1  
· GET /Supplies/Stats  
· GET /Supplies/SupplyJson  
· GET /Supplies/Force404  
**Câu 2 :** Hãy trả lời câu hỏi **Problem Solving** sau:  
Một hệ thống MVC thực tế như quản lý khóa học, quản lý vật tư, quản lý thiết bị, quản lý sách hoặc quản lý cửa hàng không chỉ cần hiển thị danh sách dữ liệu, mà còn phải tổ chức code rõ ràng để dễ mở rộng, dễ bảo trì và tránh lỗi khi giao diện thay đổi.  
Dựa trên ứng dụng mà em đã xây dựng ở Câu 1, hãy phân tích và đề xuất hướng giải quyết cho các vấn đề sau:

1. Vì sao không nên đưa toàn bộ dữ liệu và logic xử lý trực tiếp vào Controller? Trong bài của em, Service đang giúp tách trách nhiệm như thế nào?   
2. Vì sao không nên truyền trực tiếp Model gốc sang View trong mọi trường hợp? ViewModel trong bài của em đang giải quyết vấn đề gì?   
3. Trong trang danh sách, em đã xử lý trạng thái nghiệp vụ như “Còn hàng / Hết hàng”, “Còn chỗ / Đã đầy”, hoặc trạng thái tương tự ở đâu? Vì sao không nên viết quá nhiều logic này trong View?   
4. Nếu người dùng truy cập một Id không tồn tại, ví dụ /Courses/Detail/999, hệ thống của em xử lý thế nào? Vì sao nên dùng NotFound()?   
5. Nếu dữ liệu ngày càng nhiều, việc lưu dữ liệu bằng List hard-code trong Service sẽ gặp hạn chế gì?   
6. Nếu muốn phát triển bài này thành hệ thống thật ở các tuần sau, theo em nên ưu tiên mở rộng phần nào trước: CRUD, tìm kiếm, phân trang, validation, authentication/authorization hay kết nối database? Hãy giải thích lý do.   
7. Theo em, trong bài toán em chọn, thống kê nào là quan trọng nhất để người dùng ra quyết định? Vì sao?   
8. Nếu View bị lỗi do sai kiểu dữ liệu, ví dụ Controller gửi List\<CourseViewModel\> nhưng View khai báo @model CourseViewModel, em sẽ kiểm tra và sửa theo thứ tự nào? 

## **Yêu cầu trả lời**

· Trình bày ngắn gọn nhưng có lập luận.  
· Gắn trực tiếp với ứng dụng mà em đã chọn ở Câu 1\.  
· Không trả lời chung chung.  
· Phải có ví dụ minh họa theo bài toán của mình.  
**Ghi chú:**   
Bài thực hành : ASP Lab02  
Tiêu đề Email : MSSV\_HoTenSinhVien\_ ASP\_Lab02  
Gửi mail : [tuantran261083course@gmail.com](mailto:tuantran261083course@gmail.com)   
Nội Dung Email :   
\- Ghi đã làm đầy đủ hay thiếu bài gì, chức năng gì   
\- Ghi có làm thêm được gì hay không (khuyến khích làm thêm để cộng điểm)  
\- Nếu nộp trễ ghi lý do nộp trễ   
Dealine : 22/05/2026   
File nộp : File MSSV\_HoTenSinhVien\_ ASP\_Lab02.pdf chụp hình kết quả chạy \- diễn giải nội dung trả lời câu hỏi (không cần gửi code)  
