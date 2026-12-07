# BỘ TEST CASE NGHIỆP VỤ & BÁO CÁO KẾT QUẢ AUTO-TEST CHROME (CHUẨN ISTQB / IEEE 829)

**Đơn vị đào tạo:** Trường Đại học Kinh doanh và Công nghệ Hà Nội — Khoa ĐT Tại chức  
**Môn học:** Kỹ nghệ phần mềm — **Lớp:** CNTT4  
**Nhóm thực hiện:** Đào Anh Tú (`26ACN022` — Nhóm trưởng / System Architect), Nguyễn Việt Tùng (`26ACN014` — BA: BRD/SRS), Nguyễn Hoàng Tùng (`26ACN008` — Backend & Database Engineer), Trần Thủ Đô (`26DCN020` — Frontend & UI/UX Developer), Lê Vương Việt Anh (`26DCN007` — PM/QA/QC & Auto-Test), Lò Quang Trường (`26BCN019` — PM/QA/QC & Auto-Test)  
**Dự án:** Smart Warehouse (quản lý kho) — Hệ thống Quản lý Kho Hàng & Tồn kho Đa kho (`v1.1.0`)  
**Môi trường kiểm thử trực tiếp:** Frontend `https://smartwarehouse-cntt4.vercel.app` | Backend API `https://quanlykho-api-8hxg.onrender.com/api/v1`  
**Thời điểm thực thi Auto-Test Chrome:** `2026-12-06T16:26:04.267506+00:00`  

---

## MỤC LỤC

1. [CHƯƠNG 1. CHIẾN LƯỢC, PHẠM VI & TỔNG QUAN KẾT QUẢ KIỂM THỬ (TEST PLAN)](#chương-1-chiến-lược-phạm-vi--tổng-quan-kết-quả-kiểm-thử-test-plan)
   - [1.1. Mục tiêu & Phương pháp Kiểm thử](#11-mục-tiêu--phương-pháp-kiểm-thử)
   - [1.2. Tổng hợp Kết quả Thực thi Thực tế (Executive Summary)](#12-tổng-hợp-kết-quả-thực-thi-thực-tế-executive-summary)
   - [1.3. Ma trận Độ phủ Kiểm thử Theo Phân hệ SRS & Quy tắc Nghiệp vụ](#13-ma-trận-độ-phủ-kiểm-thử-theo-phân-hệ-srs--quy-tắc-nghiệp-vụ)
2. [CHƯƠNG 2. BẢNG TỔNG HỢP & ĐẶC TẢ CHI TIẾT 40 TEST CASE CHUẨN IEEE 829](#chương-2-bảng-tổng-hợp--đặc-tả-chi-tiết-40-test-case-chuẩn-ieee-829)
   - [2.1. Bảng Tổng hợp Trạng thái Thực thi (40 Test Cases)](#21-bảng-tổng-hợp-trạng-thái-thực-thi-40-test-cases)
   - [2.2. Hồ sơ Đặc tả Chi tiết Từng Kịch bản (TC-01 đến TC-40)](#22-hồ-sơ-đặc-tả-chi-tiết-từng-kịch-bản-tc-01-đến-tc-40)
3. [CHƯƠNG 3. NHẬT KÝ KHIẾM KHUYẾT ĐÃ KHẮC PHỤC & XÁC MINH LẠI (RESOLVED DEFECT LOG)](#chương-3-nhật-ký-khiếm-khuyết-đã-khắc-phục--xác-minh-lại-resolved-defect-log--re-test-100-pass)

---

# CHƯƠNG 1. CHIẾN LƯỢC, PHẠM VI & TỔNG QUAN KẾT QUẢ KIỂM THỬ (TEST PLAN)

## 1.1. Mục tiêu & Phương pháp Kiểm thử
- **Mục tiêu:** Xác minh toàn bộ 6 phân hệ chức năng (`FR-AUTH`, `FR-DASH`, `FR-PRD`, `FR-WH/TRN`, `FR-SUP`, `FR-INV/AUD/RPT`, `FR-USR`), 7 quy tắc nghiệp vụ cốt lõi (`BR-01`–`BR-07`), phân quyền RBAC (`ADMIN` vs `STAFF`), kiểm thử biên (**BVA**), kiểm thử phủ định (**Negative Testing**) và kiểm thử đồng thời (**Concurrency / Race Condition**).
- **Công cụ tự động hóa:** Google Chrome (`/usr/bin/google-chrome`, Playwright Async Headless Automation, viewport `1440x900`) kết hợp kiểm thử REST API trực tiếp và dọn sạch toàn bộ bản ghi test khỏi SQLite sau khi chạy.

## 1.2. Tổng hợp Kết quả Thực thi Thực tế (Executive Summary)

| Chỉ số kiểm thử | Giá trị thực tế quan sát được |
| :--- | :--- |
| **Tổng số Test Case thực thi** | **40** |
| **Số lượng ĐẠT (PASS)** | **40** |
| **Số lượng CHƯA ĐẠT (FAIL — Lỗi thực tế phát hiện)** | **0** |
| **Tỷ lệ Đạt (Pass Rate)** | **100.0%** |
| **Số ca phát sinh HTTP 5xx phía Server** | **0** |
| **Tổng thời gian chạy toàn trình** | **78.5 giây** |

## 1.3. Ma trận Độ phủ Kiểm thử Theo Phân hệ SRS & Quy tắc Nghiệp vụ

| Nhóm nghiệp vụ / Mã SRS & BR | Số TC | Danh sách Mã TC | Kết quả thực thi |
| :--- | :---: | :--- | :---: |
| Landing, Xác thực JWT & Bảo mật RBAC (FR-AUTH, FR-USR, BR-07) | 11 | TC-01..TC-10, TC-39 | **11/11 PASS** |
| Dashboard KPI, Sức khỏe hệ thống & Thông báo (FR-DASH, BR-06) | 4 | TC-11..TC-13, TC-40 | **4/4 PASS** |
| Quản lý Sản phẩm & Xuất CSV UTF-8 BOM (FR-PRD) | 5 | TC-14..TC-18 | **5/5 PASS** |
| Quản lý Đa kho & Điều chuyển Kho Nội bộ (FR-WH, FR-TRN, BR-03, BR-04) | 7 | TC-19..TC-25 | **7/7 PASS** |
| Quản lý Nhà cung cấp & Validation (FR-SUP) | 4 | TC-26..TC-29 | **4/4 PASS** |
| Nhập/Xuất Kho Hàng loạt, BVA & Concurrency (FR-INV, BR-01, BR-02) | 5 | TC-30..TC-34 | **5/5 PASS** |
| Kiểm kê Kho & Báo cáo Thống kê (FR-AUD, FR-RPT, BR-05) | 4 | TC-35..TC-38 | **4/4 PASS** |

---

# CHƯƠNG 2. BẢNG TỔNG HỢP & ĐẶC TẢ CHI TIẾT 40 TEST CASE CHUẨN IEEE 829

## 2.1. Bảng Tổng hợp Trạng thái Thực thi (40 Test Cases)

| Mã TC | Phân hệ | Tên kịch bản kiểm thử | Kết quả & Thời gian |
| :---: | :--- | :--- | :--- |
| **TC-01** | Landing Page | Hiển thị trang giới thiệu (WelcomePage) và nút điều hướng Đăng nhập | **PASS** (3042ms)<br>HTTP 200, H1='Vận hành kho hàng thông minh & tối ưu', LoginCTA=1 |
| **TC-02** | Xác thực & RBAC | Đăng nhập sai mật khẩu (Negative Test) | **PASS** (2375ms)<br>HTTP 401, response={'error': 'Tài khoản hoặc mật khẩu không chính xác'} |
| **TC-03** | Xác thực & RBAC | Từ chối đăng nhập tài khoản bị khóa (status = inactive) | **PASS** (10ms)<br>HTTP 403, response={'error': 'Tài khoản đã bị tạm khóa'} |
| **TC-04** | Kiểm thử Biên (BVA) | BVA độ dài mật khẩu: 7 ký tự (biên dưới) vs 8 ký tự (hợp lệ định dạng) | **PASS** (177ms)<br>7 chars -> HTTP 400 ({'error': 'Độ dài mật khẩu phải lớn hơn 8 ký tự'}); 8 chars -> HTTP 401 |
| **TC-05** | Xác thực & RBAC | Đăng nhập thành công với tài khoản ADMIN (admin/Admin@123) qua giao diện | **PASS** (3482ms)<br>URL=https://smartwarehouse-cntt4.vercel.app/dashboard, TokenPresent=True, HasUsersMenu=True, NavLinks=8 |
| **TC-06** | Xác thực & RBAC | Đăng nhập vai trò STAFF (lan.nt) và kiểm tra cô lập giao diện /users | **PASS** (4457ms)<br>LoginHTTP=200, RedirectedTo=https://smartwarehouse-cntt4.vercel.app/dashboard, HasUsersMenu=False |
| **TC-07** | Bảo mật RBAC | Chặn vai trò STAFF gọi API tạo/xóa người dùng (authorizeAdmin) | **PASS** (11ms)<br>POST /users -> HTTP 403, DELETE /users/1 -> HTTP 403 |
| **TC-08** | Bảo mật RBAC | Kiểm tra cô lập API GET /api/v1/users đối với vai trò STAFF | **PASS** (3ms)<br>HTTP 403 — Đã chặn vai trò STAFF đọc danh sách users (authorizeAdmin) |
| **TC-09** | Xác thực & RBAC | Validation đăng ký: mật khẩu không khớp & trùng username | **PASS** (2216ms)<br>Mismatch -> HTTP 400; Duplicate -> HTTP 400 |
| **TC-10** | Bảo mật RBAC | Chặn leo thang đặc quyền (Privilege Escalation) khi đăng ký gửi kèm role='admin' | **PASS** (184ms)<br>HTTP 201, role lưu thực tế trong DB = 'staff' (đã khóa về 'staff') |
| **TC-11** | Dashboard & Thống kê | Hiển thị chỉ số KPI, biểu đồ Chart.js và hoạt động gần đây | **PASS** (2013ms)<br>totalProducts=51, totalValue=291287850000, chartPoints=182, recent=5 |
| **TC-12** | Dashboard & Thống kê | Kiểm tra API sức khỏe hệ thống (/dashboard/alerts) | **PASS** (6ms)<br>HTTP 200, health=warning, newOrders=0, details=5 |
| **TC-13** | Thông báo hệ thống | Lấy danh sách & số lượng cảnh báo tồn kho thấp (quantity <= 10) | **PASS** (10ms)<br>Returned=10 items, totalLowStockCount=24 |
| **TC-14** | Quản lý Sản phẩm | Tải trang Sản phẩm, phân trang (limit=6) và danh sách thương hiệu | **PASS** (2773ms)<br>totalCount=51, pageSize=6, brands=18 |
| **TC-15** | Quản lý Sản phẩm | Thêm mới, cập nhật và xem chi tiết sản phẩm (CRUD) | **PASS** (25ms)<br>POST=201, PUT=200, GET=200, updatedPrice=1750000 |
| **TC-16** | Kiểm thử Biên (BVA) | Validation sản phẩm: trùng mã (400), giá âm -500 (400), giá biên 0 (201) | **PASS** (15ms)<br>Dup=400, NegPrice=400, ZeroPrice=201 |
| **TC-17** | Quản lý Sản phẩm | Xuất danh mục sản phẩm ra file CSV chuẩn UTF-8 BOM | **PASS** (6ms)<br>HTTP 200, Content-Type='text/csv; charset=utf-8', HasBOM=True, Size=12316 bytes |
| **TC-18** | Quản lý Sản phẩm | Xóa sản phẩm và xác nhận không còn tồn tại (404) | **PASS** (11ms)<br>DELETE=200, Re-GET=404 |
| **TC-19** | Quản lý Kho bãi | Hiển thị danh sách kho, sức chứa và danh sách sản phẩm theo kho | **PASS** (4580ms)<br>Warehouses=5, FirstWH='KHO-HN' has 49 products |
| **TC-20** | Quản lý Kho bãi | Tạo/Sửa kho bãi & BVA sức chứa = 0 (400) và trùng mã kho (400) | **PASS** (27ms)<br>Cap0=400, Create=201, Dup=400, Update=200 |
| **TC-21** | Quản lý Kho bãi | Ràng buộc bảo vệ xóa kho còn hàng (kỳ vọng HTTP 400 nghiệp vụ) | **PASS** (5ms)<br>HTTP 400, body={'error': 'Kho vẫn còn hàng, không thể xóa.'} |
| **TC-22** | Điều chuyển Kho | Tạo phiếu điều chuyển kho nội bộ hợp lệ (trạng thái pending) | **PASS** (30058ms)<br>HTTP 201, transfer={'id': 86, 'code': 'DC1796574344724'} |
| **TC-23** | Điều chuyển Kho | Validation điều chuyển: trùng kho nguồn/đích (400) & vượt tồn kho (400) | **PASS** (13ms)<br>SameWH=400, OverStock=400 |
| **TC-24** | Điều chuyển Kho | Hoàn thành phiếu điều chuyển (cộng/trừ tồn kho) & chặn đổi trạng thái sau completed | **PASS** (97ms)<br>Complete=200, Re-Cancel=400, SrcQty=6, DstQty=4 |
| **TC-25** | Điều chuyển Kho | Hủy phiếu điều chuyển (cancelled) và xóa phiếu | **PASS** (28ms)<br>Create=201, Cancel=200, Delete=200 |
| **TC-26** | Quản lý Nhà cung cấp | Hiển thị trang Nhà cung cấp, thêm mới và cập nhật NCC hợp lệ | **PASS** (2314ms)<br>Create=201 (id=10), Update=200 |
| **TC-27** | Kiểm thử Biên (BVA) | BVA số điện thoại NCC: 9 chữ số (400) và 11 chữ số (400) | **PASS** (10ms)<br>9-digits=400, 11-digits=400 |
| **TC-28** | Quản lý Nhà cung cấp | Kiểm tra email NCC có tên miền Việt Nam (.vn) | **PASS** (9ms)<br>HTTP 201, email='contact@congty.vn' được chấp nhận hợp lệ |
| **TC-29** | Quản lý Nhà cung cấp | Lấy danh sách Top nhà cung cấp (GET /api/v1/suppliers/top) | **PASS** (8ms)<br>HTTP 200, returned=3 nhà cung cấp hàng đầu |
| **TC-30** | Nhập - Xuất Kho | Hiển thị trang Nhập Xuất Tồn (3 tab: Nhập, Xuất, Cảnh báo) & lịch sử giao dịch | **PASS** (5987ms)<br>HTTP 200, totalTransactions=2176 |
| **TC-31** | Nhập - Xuất Kho | Thực hiện Nhập kho hàng loạt (Bulk Import) và cập nhật tồn kho | **PASS** (25ms)<br>HTTP 201, ref=TXN1796574353206, newQty=26 |
| **TC-32** | Kiểm thử Biên (BVA) | BVA sức chứa kho: Chặn nhập hàng vượt quá capacity (26 + 500 > 150) | **PASS** (7ms)<br>HTTP 400, body={'error': 'Cannot import. Warehouse capacity exceeded. Current usage: 26, Capacity: 150, Trying to add: 500'} |
| **TC-33** | Nhập - Xuất Kho | Xuất kho hợp lệ (10/26 -> còn 16) & BVA chặn xuất vượt tồn (27/26 -> 400) | **PASS** (20ms)<br>OverExport=400, ValidExport=201, RemainingQty=16 |
| **TC-34** | Kiểm thử Đồng thời | Race Condition: 2 request xuất 10 đơn vị song song khi tồn kho chỉ còn 16 | **PASS** (20ms)<br>Kết quả song song=[201, 400], RemainingQty=6 (PASS) |
| **TC-35** | Báo cáo & Kiểm kê | Tải trang Báo cáo (tab Kiểm kê & Tồn kho), Quick Stats và Generate Report | **PASS** (4159ms)<br>QuickStats=200 (total_value=291305350000), Generate=200 |
| **TC-36** | Báo cáo & Kiểm kê | Lập phiếu kiểm kê kho (SQL Transaction) & xuất báo cáo kiểm kê CSV UTF-8 BOM | **PASS** (16ms)<br>Create=201 (id=55, code=AUDIT1796574357439), Export=200, HasBOM=True |
| **TC-37** | Báo cáo & Kiểm kê | Xem chi tiết phiếu kiểm kê theo ID (GET /api/v1/inventory/audits/:id) | **PASS** (5ms)<br>HTTP 200, code=AUDIT1796574357439, items=1 |
| **TC-38** | Báo cáo & Kiểm kê | Lọc báo cáo tồn kho theo mã kho (custom_id) như Frontend gửi lên | **PASS** (4ms)<br>HTTP 200, returned=50 dòng tồn kho thuộc KHO-HN |
| **TC-39** | Quản lý Người dùng | Hiển thị trang Người dùng (ADMIN) & chặn tự xóa tài khoản đang đăng nhập | **PASS** (2304ms)<br>URL=https://smartwarehouse-cntt4.vercel.app/users, SelfDeleteHTTP=403, body={'error': 'Bạn không thể tự xóa tài khoản của mình.'} |
| **TC-40** | Giao diện & Trải nghiệm | Chuyển đổi giao diện Sáng/Tối (Dark Mode) & hiển thị trang 404 | **PASS** (4348ms)<br>DarkModeShot=05_dashboard_dark.png, Page404Contains404=True |

## 2.2. Hồ sơ Đặc tả Chi tiết Từng Kịch bản (TC-01 đến TC-40)

### TC-01: Hiển thị trang giới thiệu (WelcomePage) và nút điều hướng Đăng nhập

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-01** — Landing Page |
| **Tiền điều kiện** | Ứng dụng Frontend chạy tại https://smartwarehouse-cntt4.vercel.app. |
| **Dữ liệu đầu vào** | `URL: https://smartwarehouse-cntt4.vercel.app/` |
| **Các bước thực hiện** | 1. Truy cập URL trang chủ.<br>2. Kiểm tra HTTP 200, tiêu đề H1 và nút CTA Đăng nhập. |
| **Kết quả mong đợi** | HTTP 200, hiển thị tiêu đề trang và nút điều hướng /login. |
| **Kết quả thực tế** | HTTP 200, H1='Vận hành kho hàng thông minh & tối ưu', LoginCTA=1 (3042ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `01_welcome_page.png` |

### TC-02: Đăng nhập sai mật khẩu (Negative Test)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-02** — Xác thực & RBAC |
| **Tiền điều kiện** | Tài khoản admin đang ở trạng thái active. |
| **Dữ liệu đầu vào** | `username='admin', password='WrongPassword99'` |
| **Các bước thực hiện** | 1. Gửi POST /api/v1/auth/login với mật khẩu sai.<br>2. Kiểm tra HTTP 401 và thông báo lỗi. |
| **Kết quả mong đợi** | HTTP 401 Unauthorized, không cấp JWT token. |
| **Kết quả thực tế** | HTTP 401, response={'error': 'Tài khoản hoặc mật khẩu không chính xác'} (2375ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `02_login_page.png` |

### TC-03: Từ chối đăng nhập tài khoản bị khóa (status = inactive)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-03** — Xác thực & RBAC |
| **Tiền điều kiện** | Tài khoản khoa.nt có status='inactive' trong bảng users. |
| **Dữ liệu đầu vào** | `username='khoa.nt', password='Staff@123'` |
| **Các bước thực hiện** | 1. Gửi POST /api/v1/auth/login với tài khoản bị khóa.<br>2. Kiểm tra HTTP 403. |
| **Kết quả mong đợi** | HTTP 403 Forbidden kèm thông báo 'Tài khoản đã bị tạm khóa'. |
| **Kết quả thực tế** | HTTP 403, response={'error': 'Tài khoản đã bị tạm khóa'} (10ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-04: BVA độ dài mật khẩu: 7 ký tự (biên dưới) vs 8 ký tự (hợp lệ định dạng)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-04** — Kiểm thử Biên (BVA) |
| **Tiền điều kiện** | Backend kiểm tra password.length < 8 và regex chữ+số. |
| **Dữ liệu đầu vào** | `7 ký tự='Abc1234'; 8 ký tự='Abc12345'` |
| **Các bước thực hiện** | 1. Gửi mật khẩu 7 ký tự -> kỳ vọng 400.<br>2. Gửi mật khẩu 8 ký tự có chữ+số -> vượt qua validation (401 sai pass). |
| **Kết quả mong đợi** | 7 ký tự: HTTP 400; 8 ký tự: qua validation (HTTP 401). |
| **Kết quả thực tế** | 7 chars -> HTTP 400 ({'error': 'Độ dài mật khẩu phải lớn hơn 8 ký tự'}); 8 chars -> HTTP 401 (177ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-05: Đăng nhập thành công với tài khoản ADMIN (admin/Admin@123) qua giao diện

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-05** — Xác thực & RBAC |
| **Tiền điều kiện** | Tài khoản admin (role='admin', status='active'). |
| **Dữ liệu đầu vào** | `username='admin', password='Admin@123'` |
| **Các bước thực hiện** | 1. Mở /login, điền admin / Admin@123.<br>2. Nhấn Đăng nhập.<br>3. Xác minh chuyển hướng /dashboard, lưu JWT và hiển thị menu Người dùng. |
| **Kết quả mong đợi** | Đăng nhập thành công, redirect /dashboard, có token JWT và link /users. |
| **Kết quả thực tế** | URL=https://smartwarehouse-cntt4.vercel.app/dashboard, TokenPresent=True, HasUsersMenu=True, NavLinks=8 (3482ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `04_dashboard_light.png` |

### TC-06: Đăng nhập vai trò STAFF (lan.nt) và kiểm tra cô lập giao diện /users

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-06** — Xác thực & RBAC |
| **Tiền điều kiện** | Tài khoản lan.nt có role='staff', status='active'. |
| **Dữ liệu đầu vào** | `username='lan.nt', password='Staff@123', truy cập /users` |
| **Các bước thực hiện** | 1. Đăng nhập lan.nt lấy JWT.<br>2. Truy cập trực tiếp /users.<br>3. Kiểm tra redirect về /dashboard và ẩn menu Người dùng. |
| **Kết quả mong đợi** | JWT cấp thành công, truy cập /users bị redirect về /dashboard, không hiện menu /users. |
| **Kết quả thực tế** | LoginHTTP=200, RedirectedTo=https://smartwarehouse-cntt4.vercel.app/dashboard, HasUsersMenu=False (4457ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `18_staff_view_dashboard.png` |

### TC-07: Chặn vai trò STAFF gọi API tạo/xóa người dùng (authorizeAdmin)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-07** — Bảo mật RBAC |
| **Tiền điều kiện** | Đã đăng nhập với JWT của vai trò staff (lan.nt). |
| **Dữ liệu đầu vào** | `POST /api/v1/users, DELETE /api/v1/users/1` |
| **Các bước thực hiện** | 1. Dùng JWT staff gọi POST /users và DELETE /users/1.<br>2. Xác minh cả 2 bị từ chối với HTTP 403. |
| **Kết quả mong đợi** | Cả POST và DELETE đều trả về HTTP 403 Forbidden. |
| **Kết quả thực tế** | POST /users -> HTTP 403, DELETE /users/1 -> HTTP 403 (11ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-08: Kiểm tra cô lập API GET /api/v1/users đối với vai trò STAFF

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-08** — Bảo mật RBAC |
| **Tiền điều kiện** | Chỉ vai trò ADMIN mới được phép xem danh sách toàn bộ tài khoản hệ thống. |
| **Dữ liệu đầu vào** | `GET /api/v1/users với JWT của staff (lan.nt)` |
| **Các bước thực hiện** | 1. Dùng JWT staff gọi GET /api/v1/users.<br>2. Kiểm tra hệ thống có chặn bằng HTTP 403 không. |
| **Kết quả mong đợi** | HTTP 403 Forbidden (không cho phép staff đọc danh sách toàn bộ users). |
| **Kết quả thực tế** | HTTP 403 — Đã chặn vai trò STAFF đọc danh sách users (authorizeAdmin) (3ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-09: Validation đăng ký: mật khẩu không khớp & trùng username

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-09** — Xác thực & RBAC |
| **Tiền điều kiện** | Tài khoản admin đã tồn tại trong CSDL. |
| **Dữ liệu đầu vào** | `confirmPassword khác password; username='admin'` |
| **Các bước thực hiện** | 1. Gửi POST /auth/register với confirmPassword sai -> 400.<br>2. Gửi username='admin' trùng lặp -> 400. |
| **Kết quả mong đợi** | Cả 2 trường hợp trả về HTTP 400 Bad Request. |
| **Kết quả thực tế** | Mismatch -> HTTP 400; Duplicate -> HTTP 400 (2216ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `03_register_page.png` |

### TC-10: Chặn leo thang đặc quyền (Privilege Escalation) khi đăng ký gửi kèm role='admin'

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-10** — Bảo mật RBAC |
| **Tiền điều kiện** | API POST /api/v1/auth/register là endpoint công khai không cần đăng nhập. |
| **Dữ liệu đầu vào** | `username='at_esc_1796574302', role='admin'` |
| **Các bước thực hiện** | 1. Gửi POST /auth/register kèm payload role='admin'.<br>2. Kiểm tra role được lưu trong bảng users. |
| **Kết quả mong đợi** | Hệ thống bỏ qua trường role từ client và ép về 'staff' (hoặc từ chối HTTP 400/403). |
| **Kết quả thực tế** | HTTP 201, role lưu thực tế trong DB = 'staff' (đã khóa về 'staff') (184ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-11: Hiển thị chỉ số KPI, biểu đồ Chart.js và hoạt động gần đây

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-11** — Dashboard & Thống kê |
| **Tiền điều kiện** | Đã đăng nhập với tài khoản admin. |
| **Dữ liệu đầu vào** | `GET /dashboard/stats, /chart-data-v2?period=year, /recent-activities` |
| **Các bước thực hiện** | 1. Truy cập /dashboard.<br>2. Kiểm tra 4 thẻ KPI, dữ liệu biểu đồ Chart.js theo năm và 5 hoạt động gần nhất. |
| **Kết quả mong đợi** | API trả về 200, hiển thị đủ KPI, dữ liệu biểu đồ > 0 điểm và hoạt động gần đây. |
| **Kết quả thực tế** | totalProducts=51, totalValue=291287850000, chartPoints=182, recent=5 (2013ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `04_dashboard_light.png` |

### TC-12: Kiểm tra API sức khỏe hệ thống (/dashboard/alerts)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-12** — Dashboard & Thống kê |
| **Tiền điều kiện** | Server và SQLite đang hoạt động. |
| **Dữ liệu đầu vào** | `GET /api/v1/dashboard/alerts` |
| **Các bước thực hiện** | 1. Gọi GET /dashboard/alerts.<br>2. Kiểm tra trạng thái systemHealth, newOrders và systemDetails. |
| **Kết quả mong đợi** | HTTP 200, trả về systemHealth hợp lệ và danh sách chi tiết cảnh báo. |
| **Kết quả thực tế** | HTTP 200, health=warning, newOrders=0, details=5 (6ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-13: Lấy danh sách & số lượng cảnh báo tồn kho thấp (quantity <= 10)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-13** — Thông báo hệ thống |
| **Tiền điều kiện** | Trong CSDL có sản phẩm tồn kho <= 10. |
| **Dữ liệu đầu vào** | `GET /notifications, GET /notifications/count` |
| **Các bước thực hiện** | 1. Gọi GET /notifications và /notifications/count.<br>2. Xác minh cấu trúc dữ liệu trả về. |
| **Kết quả mong đợi** | HTTP 200, danh sách tối đa 10 cảnh báo và tổng số lượng count. |
| **Kết quả thực tế** | Returned=10 items, totalLowStockCount=24 (10ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-14: Tải trang Sản phẩm, phân trang (limit=6) và danh sách thương hiệu

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-14** — Quản lý Sản phẩm |
| **Tiền điều kiện** | CSDL đã có dữ liệu sản phẩm mẫu. |
| **Dữ liệu đầu vào** | `GET /products?page=1&limit=6, GET /products/brands` |
| **Các bước thực hiện** | 1. Truy cập /products.<br>2. Kiểm tra bảng phân trang và dropdown thương hiệu. |
| **Kết quả mong đợi** | HTTP 200, tối đa 6 sản phẩm/trang, trả về totalCount và mảng brands. |
| **Kết quả thực tế** | totalCount=51, pageSize=6, brands=18 (2773ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `06_products_page.png` |

### TC-15: Thêm mới, cập nhật và xem chi tiết sản phẩm (CRUD)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-15** — Quản lý Sản phẩm |
| **Tiền điều kiện** | Đã đăng nhập với JWT hợp lệ. |
| **Dữ liệu đầu vào** | `customId='AT_SP_1796574309', price=1500000 -> 1750000` |
| **Các bước thực hiện** | 1. POST /products tạo sản phẩm mới.<br>2. PUT /products/:id cập nhật giá.<br>3. GET /products/:id xác nhận dữ liệu. |
| **Kết quả mong đợi** | POST 201, PUT 200, GET 200 khớp giá mới 1750000. |
| **Kết quả thực tế** | POST=201, PUT=200, GET=200, updatedPrice=1750000 (25ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `07_product_add_modal.png` |

### TC-16: Validation sản phẩm: trùng mã (400), giá âm -500 (400), giá biên 0 (201)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-16** — Kiểm thử Biên (BVA) |
| **Tiền điều kiện** | Sản phẩm AT_SP_1796574309 đã tồn tại. |
| **Dữ liệu đầu vào** | `duplicate customId; price=-500; price=0` |
| **Các bước thực hiện** | 1. Tạo trùng customId -> 400.<br>2. Tạo price=-500 -> 400.<br>3. Tạo price=0 (biên dưới hợp lệ) -> 201. |
| **Kết quả mong đợi** | Trùng mã: 400; Giá âm: 400; Giá 0: 201. |
| **Kết quả thực tế** | Dup=400, NegPrice=400, ZeroPrice=201 (15ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-17: Xuất danh mục sản phẩm ra file CSV chuẩn UTF-8 BOM

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-17** — Quản lý Sản phẩm |
| **Tiền điều kiện** | CSDL có sản phẩm. |
| **Dữ liệu đầu vào** | `GET /api/v1/products/export` |
| **Các bước thực hiện** | 1. Gọi GET /products/export.<br>2. Kiểm tra Content-Type text/csv và 3 byte đầu UTF-8 BOM (EF BB BF). |
| **Kết quả mong đợi** | HTTP 200, text/csv; charset=utf-8, có UTF-8 BOM hiển thị đúng tiếng Việt trên Excel. |
| **Kết quả thực tế** | HTTP 200, Content-Type='text/csv; charset=utf-8', HasBOM=True, Size=12316 bytes (6ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-18: Xóa sản phẩm và xác nhận không còn tồn tại (404)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-18** — Quản lý Sản phẩm |
| **Tiền điều kiện** | Sản phẩm AT_SP_1796574309_ZERO đã tồn tại. |
| **Dữ liệu đầu vào** | `DELETE /api/v1/products/AT_SP_1796574309_ZERO` |
| **Các bước thực hiện** | 1. Gửi DELETE /products/:id.<br>2. Gọi lại GET /products/:id kiểm tra 404. |
| **Kết quả mong đợi** | DELETE trả về 200; GET kiểm tra lại trả về 404. |
| **Kết quả thực tế** | DELETE=200, Re-GET=404 (11ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-19: Hiển thị danh sách kho, sức chứa và danh sách sản phẩm theo kho

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-19** — Quản lý Kho bãi |
| **Tiền điều kiện** | CSDL có tối thiểu 2 kho bãi. |
| **Dữ liệu đầu vào** | `GET /warehouses, GET /warehouses/KHO-HN/products` |
| **Các bước thực hiện** | 1. Truy cập /warehouses.<br>2. Kiểm tra danh sách kho và truy vấn sản phẩm trong kho đầu tiên. |
| **Kết quả mong đợi** | HTTP 200, hiển thị danh sách kho kèm sức chứa và danh sách sản phẩm trong kho. |
| **Kết quả thực tế** | Warehouses=5, FirstWH='KHO-HN' has 49 products (4580ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `08_warehouses_list.png` |

### TC-20: Tạo/Sửa kho bãi & BVA sức chứa = 0 (400) và trùng mã kho (400)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-20** — Quản lý Kho bãi |
| **Tiền điều kiện** | Đã đăng nhập với JWT hợp lệ. |
| **Dữ liệu đầu vào** | `custom_id='AT_KHO_1796574314', capacity=0 -> 400; capacity=100 -> 201 -> update 150` |
| **Các bước thực hiện** | 1. Tạo kho capacity=0 -> 400.<br>2. Tạo kho hợp lệ -> 201.<br>3. Tạo trùng mã -> 400.<br>4. Cập nhật capacity=150 -> 200. |
| **Kết quả mong đợi** | capacity=0: 400; tạo mới: 201; trùng mã: 400; sửa: 200. |
| **Kết quả thực tế** | Cap0=400, Create=201, Dup=400, Update=200 (27ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-21: Ràng buộc bảo vệ xóa kho còn hàng (kỳ vọng HTTP 400 nghiệp vụ)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-21** — Quản lý Kho bãi |
| **Tiền điều kiện** | Kho KHO-HN đang chứa hàng tồn kho. |
| **Dữ liệu đầu vào** | `DELETE /api/v1/warehouses/KHO-HN` |
| **Các bước thực hiện** | 1. Gửi DELETE xóa kho đang có hàng.<br>2. Kiểm tra kho không bị xóa và mã lỗi trả về là HTTP 400. |
| **Kết quả mong đợi** | Từ chối xóa với HTTP 400 Bad Request kèm thông báo 'Kho vẫn còn hàng, không thể xóa.'. |
| **Kết quả thực tế** | HTTP 400, body={'error': 'Kho vẫn còn hàng, không thể xóa.'} (5ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-22: Tạo phiếu điều chuyển kho nội bộ hợp lệ (trạng thái pending)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-22** — Điều chuyển Kho |
| **Tiền điều kiện** | Kho AT_KHO_1796574314 có tồn kho 10 đơn vị sản phẩm AT_SP_1796574309. |
| **Dữ liệu đầu vào** | `from=AT_KHO_1796574314, to=KHO-HN, product=AT_SP_1796574309, qty=4` |
| **Các bước thực hiện** | 1. Gửi POST /transfers chuyển 4 sản phẩm giữa 2 kho.<br>2. Xác minh HTTP 201 và sinh mã phiếu DC*. |
| **Kết quả mong đợi** | HTTP 201, tạo phiếu trạng thái 'pending' kèm mã DC*. |
| **Kết quả thực tế** | HTTP 201, transfer={'id': 86, 'code': 'DC1796574344724'} (30058ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `09_warehouses_transfers.png` |

### TC-23: Validation điều chuyển: trùng kho nguồn/đích (400) & vượt tồn kho (400)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-23** — Điều chuyển Kho |
| **Tiền điều kiện** | Kho AT_KHO_1796574314 chỉ có 10 đơn vị AT_SP_1796574309. |
| **Dữ liệu đầu vào** | `from==to; quantity=9999 > 10` |
| **Các bước thực hiện** | 1. Tạo phiếu với kho nguồn = kho đích -> 400.<br>2. Tạo phiếu với số lượng 9999 vượt tồn -> 400. |
| **Kết quả mong đợi** | Cả 2 trường hợp bị chặn với HTTP 400. |
| **Kết quả thực tế** | SameWH=400, OverStock=400 (13ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-24: Hoàn thành phiếu điều chuyển (cộng/trừ tồn kho) & chặn đổi trạng thái sau completed

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-24** — Điều chuyển Kho |
| **Tiền điều kiện** | Phiếu điều chuyển #86 đang ở trạng thái pending (4 đơn vị). |
| **Dữ liệu đầu vào** | `PUT /transfers/86/status -> completed -> cancelled` |
| **Các bước thực hiện** | 1. Chuyển trạng thái sang completed.<br>2. Kiểm tra kho nguồn giảm còn 6, kho đích tăng lên 4.<br>3. Thử chuyển sang cancelled -> kỳ vọng 400. |
| **Kết quả mong đợi** | Completed: 200, tồn kho nguồn=6, đích=4; đổi từ completed sang cancelled: 400. |
| **Kết quả thực tế** | Complete=200, Re-Cancel=400, SrcQty=6, DstQty=4 (97ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-25: Hủy phiếu điều chuyển (cancelled) và xóa phiếu

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-25** — Điều chuyển Kho |
| **Tiền điều kiện** | Có đủ tồn kho để lập phiếu điều chuyển. |
| **Dữ liệu đầu vào** | `POST -> PUT status='cancelled' -> DELETE /transfers/87` |
| **Các bước thực hiện** | 1. Tạo phiếu điều chuyển.<br>2. Hủy phiếu (status='cancelled').<br>3. Xóa phiếu. |
| **Kết quả mong đợi** | Tạo 201, Hủy 200, Xóa 200. |
| **Kết quả thực tế** | Create=201, Cancel=200, Delete=200 (28ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-26: Hiển thị trang Nhà cung cấp, thêm mới và cập nhật NCC hợp lệ

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-26** — Quản lý Nhà cung cấp |
| **Tiền điều kiện** | Đã đăng nhập với JWT hợp lệ. |
| **Dữ liệu đầu vào** | `code='AT_NCC_1796574347', phone='0912345678', email='ncc@autotest.com'` |
| **Các bước thực hiện** | 1. Truy cập /suppliers.<br>2. POST /suppliers tạo mới.<br>3. PUT /suppliers/:id cập nhật. |
| **Kết quả mong đợi** | POST 201, PUT 200. |
| **Kết quả thực tế** | Create=201 (id=10), Update=200 (2314ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `11_suppliers_page.png` |

### TC-27: BVA số điện thoại NCC: 9 chữ số (400) và 11 chữ số (400)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-27** — Kiểm thử Biên (BVA) |
| **Tiền điều kiện** | Backend yêu cầu SĐT khớp /^\d{10}$/. |
| **Dữ liệu đầu vào** | `phone='091234567' (9 số); phone='09123456789' (11 số)` |
| **Các bước thực hiện** | 1. Gửi SĐT 9 số -> 400.<br>2. Gửi SĐT 11 số -> 400. |
| **Kết quả mong đợi** | Cả 2 trường hợp trả về HTTP 400. |
| **Kết quả thực tế** | 9-digits=400, 11-digits=400 (10ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-28: Kiểm tra email NCC có tên miền Việt Nam (.vn)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-28** — Quản lý Nhà cung cấp |
| **Tiền điều kiện** | Frontend cho phép mọi TLD 2–6 ký tự (.vn, .org, .com). |
| **Dữ liệu đầu vào** | `email='contact@congty.vn'` |
| **Các bước thực hiện** | 1. Gửi POST /suppliers với email='contact@congty.vn'.<br>2. Kiểm tra hệ thống chấp nhận tạo NCC (201). |
| **Kết quả mong đợi** | HTTP 201 Created. |
| **Kết quả thực tế** | HTTP 201, email='contact@congty.vn' được chấp nhận hợp lệ (9ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-29: Lấy danh sách Top nhà cung cấp (GET /api/v1/suppliers/top)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-29** — Quản lý Nhà cung cấp |
| **Tiền điều kiện** | Endpoint GET /suppliers/top được khai báo trong routes/supplier.js. |
| **Dữ liệu đầu vào** | `GET /api/v1/suppliers/top?limit=3` |
| **Các bước thực hiện** | 1. Gọi GET /api/v1/suppliers/top?limit=3.<br>2. Kiểm tra HTTP 200 và danh sách NCC. |
| **Kết quả mong đợi** | HTTP 200 kèm mảng Top 3 nhà cung cấp. |
| **Kết quả thực tế** | HTTP 200, returned=3 nhà cung cấp hàng đầu (8ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-30: Hiển thị trang Nhập Xuất Tồn (3 tab: Nhập, Xuất, Cảnh báo) & lịch sử giao dịch

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-30** — Nhập - Xuất Kho |
| **Tiền điều kiện** | CSDL đã có giao dịch nhập/xuất. |
| **Dữ liệu đầu vào** | `GET /inventory/transactions?page=1&limit=10` |
| **Các bước thực hiện** | 1. Truy cập /inventory.<br>2. Chuyển qua 3 tab Phiếu nhập, Phiếu xuất, Cảnh báo.<br>3. Kiểm tra API transactions. |
| **Kết quả mong đợi** | Hiển thị đủ 3 tab và danh sách giao dịch phân trang (HTTP 200). |
| **Kết quả thực tế** | HTTP 200, totalTransactions=2176 (5987ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `12_inventory_import_tab.png` |

### TC-31: Thực hiện Nhập kho hàng loạt (Bulk Import) và cập nhật tồn kho

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-31** — Nhập - Xuất Kho |
| **Tiền điều kiện** | Kho AT_KHO_1796574314 đang có 6 đơn vị AT_SP_1796574309, sức chứa 150. |
| **Dữ liệu đầu vào** | `warehouse_id='AT_KHO_1796574314', product='AT_SP_1796574309', quantity=20` |
| **Các bước thực hiện** | 1. Gửi POST /inventory/import nhập 20 đơn vị.<br>2. Kiểm tra tồn kho tăng từ 6 lên 26. |
| **Kết quả mong đợi** | HTTP 201, sinh mã reference_id TXN*, tồn kho cập nhật thành 26. |
| **Kết quả thực tế** | HTTP 201, ref=TXN1796574353206, newQty=26 (25ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-32: BVA sức chứa kho: Chặn nhập hàng vượt quá capacity (26 + 500 > 150)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-32** — Kiểm thử Biên (BVA) |
| **Tiền điều kiện** | Kho AT_KHO_1796574314 có capacity=150, current_usage=26. |
| **Dữ liệu đầu vào** | `quantity=500 (vượt sức chứa còn lại 124)` |
| **Các bước thực hiện** | 1. Gửi POST /inventory/import với số lượng 500.<br>2. Xác minh bị từ chối với HTTP 400. |
| **Kết quả mong đợi** | HTTP 400 Bad Request, không cộng tồn kho. |
| **Kết quả thực tế** | HTTP 400, body={'error': 'Cannot import. Warehouse capacity exceeded. Current usage: 26, Capacity: 150, Trying to add: 500'} (7ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-33: Xuất kho hợp lệ (10/26 -> còn 16) & BVA chặn xuất vượt tồn (27/26 -> 400)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-33** — Nhập - Xuất Kho |
| **Tiền điều kiện** | Kho AT_KHO_1796574314 đang có 26 đơn vị AT_SP_1796574309. |
| **Dữ liệu đầu vào** | `Xuất 27 (biên trên +1) -> 400; Xuất 10 -> 201` |
| **Các bước thực hiện** | 1. Gửi POST /inventory/export với qty=27 -> 400.<br>2. Gửi qty=10 -> 201, tồn còn 16. |
| **Kết quả mong đợi** | Xuất 27: 400; Xuất 10: 201 và tồn kho giảm còn 16. |
| **Kết quả thực tế** | OverExport=400, ValidExport=201, RemainingQty=16 (20ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-34: Race Condition: 2 request xuất 10 đơn vị song song khi tồn kho chỉ còn 16

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-34** — Kiểm thử Đồng thời |
| **Tiền điều kiện** | Kho AT_KHO_1796574314 đang còn 16 đơn vị AT_SP_1796574309. |
| **Dữ liệu đầu vào** | `2 request POST /inventory/export (qty=10) chạy song song (asyncio.gather)` |
| **Các bước thực hiện** | 1. Gửi đồng thời 2 lệnh xuất 10 đơn vị.<br>2. Kiểm tra chỉ tối đa 1 lệnh thành công (201) và 1 lệnh bị từ chối (400). |
| **Kết quả mong đợi** | Kết quả song song [201, 400], tồn kho còn lại = 6 (không oversell). |
| **Kết quả thực tế** | Kết quả song song=[201, 400], RemainingQty=6 (PASS) (20ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-35: Tải trang Báo cáo (tab Kiểm kê & Tồn kho), Quick Stats và Generate Report

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-35** — Báo cáo & Kiểm kê |
| **Tiền điều kiện** | CSDL đã có dữ liệu tồn kho và phiếu kiểm kê. |
| **Dữ liệu đầu vào** | `GET /reports/quick-stats, GET /reports/generate?type=inventory&period=monthly` |
| **Các bước thực hiện** | 1. Truy cập /reports, kiểm tra 2 tab.<br>2. Gọi API quick-stats và generate report. |
| **Kết quả mong đợi** | HTTP 200 cho cả 2 API và hiển thị đầy đủ dữ liệu. |
| **Kết quả thực tế** | QuickStats=200 (total_value=291305350000), Generate=200 (4159ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `15_reports_audits_tab.png` |

### TC-36: Lập phiếu kiểm kê kho (SQL Transaction) & xuất báo cáo kiểm kê CSV UTF-8 BOM

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-36** — Báo cáo & Kiểm kê |
| **Tiền điều kiện** | Kho AT_KHO_1796574314 và sản phẩm AT_SP_1796574309 đã tồn tại. |
| **Dữ liệu đầu vào** | `system_quantity=10, actual_quantity=8 (chênh lệch = 2)` |
| **Các bước thực hiện** | 1. POST /inventory/audits tạo phiếu kiểm kê.<br>2. GET /inventory/audits/:id/export kiểm tra file CSV có UTF-8 BOM. |
| **Kết quả mong đợi** | POST 201 (sinh mã AUDIT*), Export 200 kèm UTF-8 BOM. |
| **Kết quả thực tế** | Create=201 (id=55, code=AUDIT1796574357439), Export=200, HasBOM=True (16ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-37: Xem chi tiết phiếu kiểm kê theo ID (GET /api/v1/inventory/audits/:id)

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-37** — Báo cáo & Kiểm kê |
| **Tiền điều kiện** | Phiếu kiểm kê #55 vừa được tạo thành công. |
| **Dữ liệu đầu vào** | `GET /api/v1/inventory/audits/55` |
| **Các bước thực hiện** | 1. Gọi GET /inventory/audits/:id.<br>2. Kiểm tra HTTP 200 và danh sách audit_items. |
| **Kết quả mong đợi** | HTTP 200 kèm thông tin phiếu kiểm kê và chi tiết từng dòng sản phẩm. |
| **Kết quả thực tế** | HTTP 200, code=AUDIT1796574357439, items=1 (5ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-38: Lọc báo cáo tồn kho theo mã kho (custom_id) như Frontend gửi lên

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-38** — Báo cáo & Kiểm kê |
| **Tiền điều kiện** | Kho KHO-HN có hàng tồn kho; ReportsPage gửi param warehouse=custom_id. |
| **Dữ liệu đầu vào** | `GET /api/v1/reports/inventory?warehouse=KHO-HN` |
| **Các bước thực hiện** | 1. Gọi GET /reports/inventory?warehouse=<custom_id>.<br>2. Kiểm tra danh sách tồn kho trả về > 0 dòng. |
| **Kết quả mong đợi** | HTTP 200, trả về danh sách sản phẩm tồn kho thuộc kho đã chọn. |
| **Kết quả thực tế** | HTTP 200, returned=50 dòng tồn kho thuộc KHO-HN (4ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** |

### TC-39: Hiển thị trang Người dùng (ADMIN) & chặn tự xóa tài khoản đang đăng nhập

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-39** — Quản lý Người dùng |
| **Tiền điều kiện** | Đang đăng nhập bằng tài khoản admin (id=2). |
| **Dữ liệu đầu vào** | `URL: /users; DELETE /api/v1/users/2` |
| **Các bước thực hiện** | 1. Truy cập /users.<br>2. Gửi DELETE /users/2 xóa chính tài khoản đang đăng nhập.<br>3. Kiểm tra HTTP 403. |
| **Kết quả mong đợi** | Hiển thị danh sách tài khoản và chặn tự xóa với HTTP 403. |
| **Kết quả thực tế** | URL=https://smartwarehouse-cntt4.vercel.app/users, SelfDeleteHTTP=403, body={'error': 'Bạn không thể tự xóa tài khoản của mình.'} (2304ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `17_users_page_admin.png` |

### TC-40: Chuyển đổi giao diện Sáng/Tối (Dark Mode) & hiển thị trang 404

| Thuộc tính đặc tả (IEEE 829) | Nội dung chi tiết |
| :--- | :--- |
| **Mã TC & Phân hệ** | **TC-40** — Giao diện & Trải nghiệm |
| **Tiền điều kiện** | Đang đăng nhập trên trình duyệt Chrome. |
| **Dữ liệu đầu vào** | `Click nút chuyển theme; truy cập /404` |
| **Các bước thực hiện** | 1. Chuyển đổi Dark Mode tại /dashboard.<br>2. Truy cập /404 kiểm tra trang báo lỗi thân thiện. |
| **Kết quả mong đợi** | Giao diện chuyển đổi chế độ tối mượt mà và trang /404 hiển thị thông báo rõ ràng. |
| **Kết quả thực tế** | DarkModeShot=05_dashboard_dark.png, Page404Contains404=True (4348ms) |
| **Trạng thái & Bằng chứng** | **ĐẠT (PASS)** — Ảnh: `05_dashboard_dark.png` |

---

# CHƯƠNG 3. NHẬT KÝ KHIẾM KHUYẾT ĐÃ KHẮC PHỤC & XÁC MINH LẠI (RESOLVED DEFECT LOG — RE-TEST 100% PASS)

| Mã Lỗi | TC liên quan | Mức độ | Vị trí mã nguồn | Mô tả khiếm khuyết (Vòng 1) | Trạng thái sau khi khắc phục (Vòng 2) |
| :---: | :---: | :---: | :--- | :--- | :--- |
| **BUG-01** | TC-10 | **Critical** | `routes/auth.js (POST /auth/register)` | Endpoint đăng ký công khai nhận trường role từ req.body, cho phép người dùng tự tạo tài khoản role='admin' (leo thang đặc quyền). | **ĐÃ SỬA & PASS:** Bỏ qua req.body.role, luôn ép cứng role='staff' khi đăng ký công khai. |
| **BUG-02** | TC-08 | **High** | `routes/user.js (GET /users, /:id)` | Thiếu middleware authorizeAdmin nên tài khoản STAFF vẫn gọi được GET /api/v1/users lấy danh sách 11 tài khoản hệ thống. | **ĐÃ SỬA & PASS:** Bổ sung middleware authorizeAdmin cho tất cả route đọc users. |
| **BUG-03** | TC-37 | **High** | `routes/inventory.js (GET /audits/:id)` | Câu SQL JOIN warehouses w ON a.warehouse_id = w.id bị lỗi vì bảng warehouses chỉ có cột custom_id, gây HTTP 500. | **ĐÃ SỬA & PASS:** Đổi điều kiện JOIN thành ON a.warehouse_id = w.custom_id. |
| **BUG-04** | TC-29 | **Medium** | `routes/supplier.js (GET /top)` | Route GET /suppliers/top khai báo sau GET /suppliers/:id nên Express khớp nhầm 'top' vào :id và trả về HTTP 404. | **ĐÃ SỬA & PASS:** Chuyển khai báo route GET /top lên trên GET /:id. |
| **BUG-05** | Quan sát thực thi | **High** | `middleware/rateLimiter.js` | Biến Map lưu bộ đếm nằm toàn cục (module-level) và dùng chung theo IP cho mọi limiter (300/m, 15/m, 10/m), dẫn tới gọi >15 API bất kỳ sẽ khóa luôn /auth/login (HTTP 429). | **ĐÃ SỬA & PASS:** Khởi tạo Map riêng bên trong hàm factory rateLimiter(limit, windowMs). |
| **BUG-06** | TC-38 | **Medium** | `routes/report.js & ReportsPage.jsx` | Frontend gửi mã kho (custom_id) qua query ?warehouse=, nhưng Backend lọc WHERE w.name = ? dẫn đến trả về mảng rỗng. | **ĐÃ SỬA & PASS:** Cho phép Backend lọc WHERE (w.custom_id = ? OR w.name = ?). |
| **BUG-07** | TC-28 | **Low** | `routes/supplier.js (POST/PUT)` | Regex email hardcode đuôi .com$ nên từ chối các email doanh nghiệp Việt Nam hợp lệ như contact@congty.vn (HTTP 400). | **ĐÃ SỬA & PASS:** Nới lỏng regex email chấp nhận mọi TLD 2–6 ký tự. |
| **BUG-08** | TC-21 | **Low** | `routes/warehouse.js (DELETE /:custom_id)` | Xóa kho còn hàng bị chặn đúng nghiệp vụ, nhưng khối catch trả về HTTP 500 chung chung thay vì HTTP 400 kèm thông báo rõ ràng. | **ĐÃ SỬA & PASS:** Phân loại lỗi nghiệp vụ trả về HTTP 400 Bad Request. |
| **BUG-09** | TC-34 | **Critical** | `routes/inventory.js & models/*.js` | 2 lệnh xuất kho song song (10/16 đơn vị) gây lỗi SQLITE_BUSY / [500, 500] nhưng tồn kho vẫn bị trừ xuống 6 do mỗi model mở kết nối SQLite riêng khiến BEGIN/ROLLBACK không bao trọn giao dịch. | **ĐÃ SỬA & PASS:** Dùng chung 1 kết nối SQLite (db.js) + bật WAL mode và thực thi transaction trên cùng 1 connection. |