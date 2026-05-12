1. Tại sao Hibernate bắt buộc phải có @Id?
   Trong cơ sở dữ liệu quan hệ (Relational Database), mỗi một bảng bắt buộc phải có một Khóa chính (Primary Key) để phân biệt các dòng dữ liệu với nhau (không có 2 loại thuốc nào trùng mã ID).
   Vì Hibernate làm nhiệm vụ chuyển đổi giữa Object (Java) và Table (Database), nó cần biết chính xác thuộc tính nào trong Class đóng vai trò là Khóa chính để có thể tìm kiếm, cập nhật hay xóa đúng dòng dữ liệu đó. Annotation @Id chính là "bảng tên" để chỉ định vai trò này. Nếu thiếu @Id, Hibernate sẽ "mù đường" và báo lỗi "No identifier specified for entity" ngay lập tức.

2. Cách cấu hình để tên bảng trong DB khác với tên Class?
   Theo mặc định, Hibernate sẽ lấy chính tên của Class (viết hoa chữ cái đầu) làm tên bảng trong Database (ở đây là Medicine).
   Tuy nhiên, trong thực tế, các DBA (người quản trị CSDL) thường quy định tên bảng phải viết thường và ở số nhiều. Để ép Hibernate tạo bảng theo ý muốn, chúng ta sử dụng Annotation @Table(name = "tên_bảng") đặt ngay phía dưới @Entity.