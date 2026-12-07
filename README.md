# Triển khai Hệ thống Odoo ERP – Cửa hàng Điện máy Tám Sĩ (Electronics Retail ERP Implementation)

> **Vai trò:** Business Analyst / ERP Implementation Analyst
>
> **Nền tảng & Công cụ:** Odoo ERP (PostgreSQL, Web-based), Draw.io, BPMN 2.0

## 1. Tổng quan Dự án & Bài toán Nghiệp vụ

Dự án thực hiện khảo sát hiện trạng, tái cấu trúc quy trình bằng chuẩn **BPMN 2.0** và triển khai thử nghiệm hệ thống **Odoo ERP** nhằm chuyển đổi số toàn diện hoạt động quản lý và phân phối cho **Cửa hàng Điện máy Tám Sĩ** (mô hình bán lẻ & phân phối tinh gọn gồm 4 nhân sự vận hành).

### Vấn đề hiện trạng:

* **Dữ liệu rời rạc & độ trễ thông tin:** Kho và Kế toán quản lý độc lập trên sổ sách/Excel, dẫn đến chênh lệch tồn kho thực tế và tồn kho sổ sách.

* **Rủi ro quản lý hàng giá trị cao:** Thiếu công cụ kiểm soát chặt chẽ mã định danh (**Serial/IMEI**) từ khâu nhập đến xuất, gây khó khăn khi truy xuất nguồn gốc, đối chiếu bảo hành và phòng chống thất thoát.

* **Quy trình thủ công, thiếu tính chủ động:** Mua hàng dựa trên cảm tính thay vì so sánh báo giá minh bạch; thiếu cơ chế chăm sóc khách hàng tiềm năng và theo dõi công nợ đa tầng.

### Mục tiêu triển khai:

* Tạo lập luồng dữ liệu khép kín và đồng bộ thời gian thực giữa **Mua hàng – Kho vận – Bán hàng/CRM – Kế toán**.

* Kiểm soát 100% thiết bị điện máy theo **Serial/IMEI** kết hợp kiểm tra chất lượng (QC) đầu vào.

* Chuẩn hóa quy trình xuất hóa đơn, tự động hóa định khoản thuế GTGT và quản trị dòng tiền/công nợ (AR/AP).

## 2. Phạm vi Dự án & Yêu cầu Hệ thống

### Phạm vi triển khai:

* **CRM & Bán hàng (Sales):** Quản lý Lead/Cơ hội, tư vấn, báo giá, chốt đơn hàng (SO) cho cả khách lẻ (**B2C**) và khách doanh nghiệp (**B2B**).

* **Mua hàng (Purchase):** Quản lý nhà cung cấp, quy trình Yêu cầu báo giá (**RFQ**) đa nhà cung cấp, so sánh giá và phát hành Đơn mua hàng (**PO**).

* **Kho vận (Inventory):** Quản lý Nhập – Xuất – Tồn đa kho, kiểm soát chất lượng (**QC**), quản lý bắt buộc theo **Serial/IMEI**, điều chuyển kho nội bộ và kiểm kê định kỳ.

* **Tài chính – Kế toán (Accounting & Invoicing):** Phát hành hóa đơn bán hàng/mua hàng, đối soát thanh toán tiền mặt/ngân hàng, quản lý công nợ phải thu (AR) và phải trả (AP).

### Phạm vi loại trừ:

* Thương mại điện tử (**eCommerce/Website**): Doanh nghiệp tập trung kênh bán trực tiếp (Offline).

* Sản xuất (**Manufacturing/MRP**): Hoạt động thương mại thuần túy, không có lắp ráp/sản xuất.

* Nhân sự chuyên sâu (**HRM/Payroll**): Quy mô nhân sự nhỏ (4 người), chưa cần tự động hóa chấm công/tính lương.

### Yêu cầu Hệ thống cốt lõi:

* **Chức năng:** Lưu trữ chi tiết thông số kỹ thuật sản phẩm điện máy; hỗ trợ định khoản kế toán tự động và tách bạch tiền hàng – thuế GTGT; tra cứu nhanh lịch sử mua hàng & bảo hành qua Serial/IMEI.

* **Phi chức năng:** Giao diện hỗ trợ hoàn toàn **Tiếng Việt** thân thiện với nhân viên kho/bán hàng; vận hành trên nền tảng **Web-based** giúp Quản lý theo dõi báo cáo từ xa.

## 3. Quy mô Dữ liệu Master Data trên Odoo

Hệ thống đã được chuẩn hóa và import bộ dữ liệu thực tế phục vụ chạy mô phỏng toàn trình:

* **Đối tác (Contacts):** `1.009` khách hàng và `1.001` nhà cung cấp.

* **Sản phẩm (Products):** `527` mã sản phẩm điện máy, phân loại theo `26` danh mục (Product Categories).

* **Hệ thống Kho vận (Warehouses & Locations):** `4` kho (*Kho Tổng Bạc Liêu, Kho Tổng TP.HCM, Cửa hàng Điện máy Tám Sĩ, Kho trung chuyển Hóc Môn*) chia thành `48` vị trí lưu trữ chi tiết đến từng kệ/quầy.

## 4. Hệ thống Sơ đồ Quy trình Nghiệp vụ (BPMN 2.0)

Toàn bộ nghiệp vụ được mô hình hóa chi tiết trong tệp `BPMN.pdf` và đặc tả kèm Data Dictionary & minh họa thao tác trên Odoo trong `ElectricsStore_ERP_Report.docx`:

| Phân hệ | Quy trình nghiệp vụ (BPMN) | Quy tắc nghiệp vụ (Business Rules) nổi bật | 
| ----- | ----- | ----- | 
| **Tổng thể** | **Mô hình tổng thể (End-to-End)** | Liên kết 4 luồng chính: *Bán hàng (B2C/B2B)*, *Mua hàng – Nhập kho – Công nợ NCC*, *Kiểm kê cuối tháng*, *Điều chuyển cân đối kho*. | 
| **CRM & Sales** | **Quy trình Bán hàng** | Áp dụng *Event-based Gateway*: tự động lên lịch gọi chăm sóc nếu khách chưa phản hồi báo giá sau **2 ngày**. Xác nhận SO tự động sinh lệnh xuất kho. | 
| **Purchase** | **Quy trình Mua hàng (RFQ → PO)** | Gửi RFQ đồng loạt cho nhiều NCC, nhập giá so sánh trực tiếp trên Odoo để chọn NCC tối ưu trước khi xác nhận PO và tạo phiếu nhập kho. | 
| **Inventory** | **Quy trình Nhập kho (Receipt)** | Bắt buộc qua bước **QC** (không đạt → báo Quản lý lập phiếu trả hàng; đạt → bắt buộc quét/nhập **Serial/IMEI** và xếp đúng kệ từ `Input` vào `Stock`). | 
| **Inventory** | **Quy trình Xuất kho (Delivery Order)** | Tự động rẽ nhánh khi thiếu hàng tại kho hiện tại: Quản lý kiểm tra tồn kho hệ thống để kích hoạt sub-process **Điều chuyển kho** hoặc **Mua hàng**. | 
| **Inventory** | **Quy trình Điều chuyển kho** | Kiểm soát 2 đầu độc lập (*Validate* xuất tại kho nguồn và *Validate* nhập tại kho đích) kèm đối chiếu Serial/IMEI. | 
| **Inventory** | **Quy trình Kiểm kê kho** | Kích hoạt định kỳ bằng *Timer Event* vào ngày cuối tháng. Có chênh lệch bắt buộc trình Quản lý phê duyệt điều chỉnh tồn kho hoặc yêu cầu đếm lại. | 
| **Accounting** | **Thu tiền & Xuất hóa đơn (B2C)** | Áp dụng điều khoản *Immediate*, ghi nhận Payment và thực hiện đối soát két tiền mặt/ngân hàng (`IN PAYMENT` → `PAID`), tự động gửi biên lai. | 
| **Accounting** | **Xử lý công nợ khách hàng (B2B)** | Áp dụng điều khoản *30 Days*. Quá hạn 30 ngày: `< 3 lần` tự động gửi Email nhắc nợ và lặp lại vòng chờ; `≥ 3 lần` Kế toán gọi điện trực tiếp rồi chuyển Quản lý xử lý nợ xấu. | 
| **Accounting** | **Xử lý công nợ NCC (AP)** | Rà soát định kỳ → Kế toán trích xuất báo cáo công nợ đến hạn → Quản lý đối chiếu dòng tiền & duyệt kế hoạch trả nợ → Lập lệnh chi, thanh toán và gạch nợ. | 
| **Hậu mãi** *(Mở rộng)* | **Quy trình Bảo hành** | Tra cứu Serial/IMEI xác định thời hạn & lỗi NSX; phân luồng xử lý giữa *Hàng điện tử* (chuyển thông tin TTBH Hãng) và *Hàng gia dụng* (nhận & gửi về Hãng). | 

## 5. Hiệu quả Cải thiện

### Giá trị cải thiện mang lại cho doanh nghiệp:

* **Kho vận:** Loại bỏ tình trạng tồn kho ảo nhờ đồng bộ thời gian thực giữa Kho – Kế toán; truy xuất nguồn gốc từng thiết bị theo Serial/IMEI chỉ trong vài giây.

* **Mua hàng:** Chuyển từ mua hàng cảm tính sang đấu thầu/so sánh giá minh bạch qua RFQ và tự động cảnh báo bổ sung hàng hóa.

* **Bán hàng & Kế toán:** Khép kín luồng từ CRM → Sales → Delivery → Invoice; kiểm soát chặt chẽ dòng tiền thông qua báo cáo tuổi nợ (Aged Receivable/Payable) và cơ chế nhắc nợ tự động.

## 6. Cấu trúc Tài liệu trong Kho lưu trữ

* `BPMN.pdf`: Bộ sơ đồ quy trình nghiệp vụ chuẩn BPMN 2.0 (tổng thể và chi tiết các phân hệ).

* `BPMN_Specifications.md`: Đặc tả BPMN.
