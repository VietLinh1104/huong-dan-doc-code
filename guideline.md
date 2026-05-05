# Hướng dẫn đọc hiểu mã nguồn

Tài liệu này được viết theo cách dễ hiểu nhất, loại bỏ các thuật ngữ phức tạp để giúp bạn (dù chưa từng lập trình React) cũng có thể hiểu được hệ thống được tổ chức như thế nào, tìm file ở đâu khi muốn sửa giao diện.

---

## 1. Các khái niệm cốt lõi (Cần biết trước khi đọc code)

Nếu bạn mở một file `.js` trong dự án này ra, bạn sẽ thấy nó trông giống như HTML trộn lẫn với JavaScript. Đừng hoảng! Đó là đặc trưng của React.

- **Component (Mảnh ghép)**: Trong React, giao diện web được chia nhỏ thành các "mảnh ghép" gọi là Component. Một cái nút bấm là 1 Component, một ô nhập liệu là 1 Component, và cả một màn hình to cũng là 1 Component chứa nhiều Component nhỏ hơn bên trong. Mỗi file `.js` thường chứa một Component.
- **JSX**: Là cách viết HTML bên trong file JavaScript. Nó giúp bạn vừa code giao diện (HTML), vừa nhét các biến dữ liệu vào trong giao diện đó một cách dễ dàng.
- **Routing (Điều hướng đường dẫn)**: Là bản đồ của trang web. Khi người dùng gõ đường dẫn (Ví dụ: `dieuhanh.com/khach-hang`), hệ thống cần một "Bản đồ" để biết sẽ phải hiển thị Component nào ra màn hình.
- **State (Trạng thái)**: Là một bộ nhớ tạm thời của một màn hình. Ví dụ: Khi bạn bấm nút "Mở Popup", State sẽ chuyển từ `false` (Đóng) sang `true` (Mở), và giao diện sẽ vẽ lại để hiện cái Popup đó ra.

---

## 2. Các file "Cửa ngõ" của dự án

Khi dự án khởi động, đây là những file đầu tiên được chạy:

- `src/index.js`: Điểm xuất phát của mọi thứ. File này gắp toàn bộ ứng dụng React và "nhét" vào trong trình duyệt web.
- `src/App.js`: **Đây là "Bản đồ đường đi" của cả hệ thống.** Mọi đường dẫn (URL) đều được định nghĩa ở đây. Nếu bạn tự hỏi: *"Làm sao để biết link `/admin/staff` nó gọi file code nào?"* -> Mở `App.js` ra bạn sẽ thấy ngay sự liên kết.
- `src/App.css`: **Đây là "Kho sơn và cọ vẽ".** Tất cả các định dạng màu sắc, kích thước, hiệu ứng bo góc, đổ bóng đều nằm chung ở đây. Khi bạn thấy một thẻ có `className="btn-primary"`, hệ thống sẽ vào file này để biết nút đó màu xanh hay đỏ.

---

## 3. Ý nghĩa chi tiết từng thư mục trong `src/`

Mọi mã nguồn quan trọng đều nằm trong thư mục `src`. Dưới đây là giải phẫu chi tiết:

### Thư mục `components/` (Những mảnh ghép dùng chung)
Những thứ dùng đi dùng lại trên mọi màn hình sẽ được vứt vào đây.
- `Layout.js`: Bộ khung bao ngoài mọi trang web. Nó chứa Menu bên trái và Header bên trên. Phần rỗng ở giữa sẽ được lấp đầy bằng các màn hình khác nhau tùy theo URL.
- `Sidebar.js`: Thanh Menu dọc nằm bên tay trái.
- `Header.js`: Thanh menu ngang nằm trên cùng màn hình.

### Thư mục `context/` (Quản lý trạng thái hệ thống)
- `AuthContext.js`: Chứa thông tin về người đang đăng nhập. Ví dụ: Dùng file này để biết người hiện tại là "Ông A", chức vụ "Sales" để từ đó cho phép ông A xem trang nào và giấu trang nào đi.

### Thư mục `data/` (Kho dữ liệu giả lập)
Do hệ thống chưa cắm với Backend thực tế, chúng ta cần dữ liệu mồi (dummy data) để làm giao diện.
- `mockCustomers.js`: Chứa mảng dữ liệu danh sách khách hàng mẫu (tên, sđt, công ty...).

### Thư mục `pages/` (Các màn hình chính) - QUAN TRỌNG NHẤT
Thư mục này được chia thành các thư mục con tương ứng với **Vai trò (Role)** của nhân sự công ty.

#### 1. `pages/sales/` (Dành cho Nhân viên kinh doanh)
- `dashboard/Overview.js`: Màn hình tổng quan thống kê các yêu cầu (Request) mà bạn sales này đã tạo.
- `request/RequestsList.js`: Màn hình hiển thị danh sách các "Yêu cầu tour" dưới dạng bảng.
- `request/RequestForm.js`: Màn hình nhập form điền thông tin để tạo yêu cầu mới.
- `input-data/`: Chứa màn hình nhập dữ liệu thô (có thể mở rộng sau này).

#### 2. `pages/operation/` (Dành cho Nhân viên Điều hành Tour)
- `dashboard/OverviewOperation.js`: Thống kê tổng số tour đang chờ xử lý, đang làm.
- `work-queue/WorkQueue.js`: Màn hình hiển thị hàng đợi các Yêu cầu tour từ bộ phận Sales đổ sang. Điều hành sẽ vào đây để nhận việc.
- `workspace/Workspace.js`: **Màn hình làm việc chính!** Giao diện chia 2 cột: cột trái là dữ liệu AI / Yêu cầu, cột phải là lịch trình ngày/đêm dạng kéo thả để thiết kế tour.

#### 3. `pages/manager/` (Dành cho Cấp Quản lý)
- `dashboard/OverviewManager.js`: Màn hình báo cáo tổng quan.
- `financial/FinancialAnalysis.js`: Màn hình phân tích tài chính, lãi lỗ.
- `staff/StaffList.js`: Màn hình theo dõi hiệu suất làm việc của các nhân sự cấp dưới.

#### 4. `pages/admin/` (Dành cho Quản trị viên IT)
- `dashboard/AdminDashboard.js`: Màn hình theo dõi sức khỏe server, lỗi hệ thống, chi phí API của AI.
- `ai/`: Cụm tính năng cấu hình Trí tuệ nhân tạo.
  - `AdminAIConfig.js`: Nơi cài đặt Prompt, tham số của AI.
  - `AdminAILogs.js`: Lịch sử chat và tương tác với AI.
  - `AdminKnowledge.js`: Nơi tải tài liệu (Word, PDF) lên để dạy cho AI kiến thức nội bộ công ty.
- `logs/AdminSystemLogs.js`: Nhật ký ghi lại toàn bộ hoạt động (ai vừa đăng nhập, ai vừa xóa cái gì).
- `reference/`: Quản lý các danh mục lõi.
  - `AdminReferenceData.js`: Danh sách các danh mục (Vd: Tỉnh thành, loại xe, loại phòng).
  - `AdminReferenceForm.js`: Form thêm sửa danh mục.
- `staff/`: Quản lý phân quyền tài khoản toàn hệ thống.
  - `AdminStaffList.js`: Bảng danh sách user.
  - `AdminStaffForm.js`: Form tạo user mới, cấp quyền.

#### 5. `pages/login/` (Khu vực công cộng)
- `LoginPage.js`: Màn hình đăng nhập hệ thống.

---

## 4. Hướng dẫn cách "Bắt bệnh" khi bạn muốn sửa Code

Giả sử: Sếp bảo bạn **"Đổi chữ 'Khởi tạo Yêu cầu Tour' thành 'Tạo Yêu cầu Mới' và đổi nút thành màu xanh"**. Bạn sẽ làm như sau:

**Bước 1: Tìm xem màn hình đó là file nào.**
1. Mở trình duyệt web lên, bấm vào cái trang có chữ cần sửa. Nhìn lên thanh địa chỉ (URL) xem nó là đường dẫn gì? (Ví dụ: `http://localhost:3000/requests/create`).
2. Mở file `src/App.js`, gõ `Ctrl + F` tìm chữ `requests/create`.
3. Bạn sẽ thấy dòng code: `<Route path="requests/create" element={<RequestForm />} />`. 
4. Nhìn lên phía trên đầu file `App.js` để xem `RequestForm` được nhập (import) từ đâu. Bạn sẽ thấy nó báo là ở `src/pages/sales/request/RequestForm.js`.

**Bước 2: Chỉnh sửa chữ (Text).**
1. Mở file `RequestForm.js` lên.
2. Gõ `Ctrl + F` tìm chữ "Khởi tạo Yêu cầu Tour".
3. Thay chữ đó bằng "Tạo Yêu cầu Mới".
4. Bấm Lưu (Ctrl + S), màn hình trên trình duyệt sẽ lập tức thay đổi.

**Bước 3: Chỉnh sửa màu sắc (CSS).**
1. Nhìn vào cái nút (button) cần đổi màu trong code HTML của `RequestForm.js`, bạn sẽ thấy nó được gán class, ví dụ: `<button className="btn-primary">`.
2. Mở file `src/App.css`.
3. Tìm chữ `.btn-primary`.
4. Thay đổi giá trị `background-color` thành mã màu xanh bạn muốn. Lưu lại và xem kết quả.

**Quy tắc chung:** Mọi chữ hiển thị trên web đều nằm trong các file `.js` ở thư mục `pages/`. Mọi màu sắc, bố cục ngang dọc đều được quy định bởi file `App.css`.
