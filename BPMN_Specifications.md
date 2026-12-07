# Đặc tả Quy trình Nghiệp vụ

**Dự án:** Ứng dụng Odoo ERP tối ưu quy trình quản lý & phân phối – Cửa hàng Điện máy Tám Sĩ

Tài liệu này mô tả chi tiết từng bước thực hiện, đối tượng tham gia (Pool/Lane) và các quy tắc rẽ nhánh (Gateway/Event) cho **9 quy trình nghiệp vụ cốt lõi**, tương ứng với bộ sơ đồ trong tệp `BPMN.pdf`.

## 1. Quy trình Bán hàng (Sales & CRM)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Nhân viên bán hàng | Nhận yêu cầu báo giá | Nhân viên bán hàng nhận yêu cầu tư vấn/báo giá từ khách hàng. | 
| 2 | Nhân viên bán hàng | Tạo Lead | Nhân viên bán hàng truy cập vào Odoo, tạo Lead mới trong module CRM. | 
| 3 | Nhân viên bán hàng | Tư vấn hàng | Nhân viên bán hàng trao đổi, tư vấn với khách hàng để chọn ra sản phẩm phù hợp. | 
| 4 | Nhân viên bán hàng | Tạo và gửi báo giá | Sau khi tư vấn, nhân viên bán hàng truy cập vào module Sales để tạo báo giá theo nhu cầu của khách hàng và tiến hành gửi báo giá. | 
| 5 | Nhân viên bán hàng | Xử lý phản hồi / Gọi điện chăm sóc | \- Nếu khách phản hồi: chuyển sang bước xử lý tiếp theo.  \- Nếu sau khi gửi báo giá **2 ngày** mà chưa có hồi đáp từ khách hàng: nhân viên bán hàng tiến hành gọi điện chăm sóc khách hàng.  \- Nếu khách hàng đồng ý: chuyển sang bước xác nhận.  \- Nếu khách hàng không đồng ý: hủy Lead và kết thúc quy trình. | 
| 6 | Nhân viên bán hàng | Xác nhận đơn hàng | Khi khách hàng chốt mua, nhân viên xác nhận báo giá trên hệ thống để chuyển thành Đơn hàng (Sale Order), đồng thời hệ thống tự động tạo phiếu yêu cầu xuất kho gửi sang bộ phận kho. | 
| 7 | Nhân viên kho | Xuất kho & Giao hàng | Nhân viên kho thực hiện quy trình xuất kho (lấy hàng, đóng gói). Sau đó tiến hành giao hàng cho khách và cập nhật trạng thái “Đã giao hàng” lên hệ thống. | 
| 8 | Hệ thống | Thông báo giao hàng | Hệ thống tự động gửi thông báo đã giao hàng thành công đến bộ phận kế toán. | 
| 9 | Kế toán | Xử lý thanh toán & hóa đơn | \- Nếu là khách hàng **B2C**: thực hiện thu tiền ngay và xuất hóa đơn bán lẻ.  \- Nếu là khách hàng **B2B**: tạo hóa đơn và ghi nhận công nợ cho khách hàng. | 

## 2. Quy trình Mua hàng (Purchase - RFQ)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Quản lý | Tạo Yêu cầu Báo giá (RFQ) | Tạo yêu cầu mua sắm cho các mặt hàng/dịch vụ cần mua. | 
| 2 | Quản lý | Gửi RFQ cho nhiều NCC | Gửi yêu cầu báo giá đến danh sách các nhà cung cấp tiềm năng để lấy giá. | 
| 3 | Nhà cung cấp | NCC Phản hồi báo giá | Các nhà cung cấp gửi lại bảng báo giá chi tiết. | 
| 4 | Quản lý | Cập nhật & So sánh giá | Nhập giá từ các nhà cung cấp vào hệ thống Odoo để so sánh. | 
| 5 | Quản lý | Chọn NCC tốt nhất | Duyệt chọn nhà cung cấp có giá và điều kiện tốt nhất. Hủy các RFQ còn lại (nếu không có NCC thích hợp thì kết thúc quy trình). | 
| 6 | Quản lý | Gửi PO chính thức | Xác nhận chuyển thành Đơn mua hàng (PO), gửi thông báo cho NCC trúng thầu để tiến hành giao hàng và hệ thống tự động tạo phiếu nhập kho. | 
| 7 | Nhà cung cấp | NCC Giao hàng | Nhà cung cấp tiến hành giao hàng hóa/dịch vụ đến địa điểm chỉ định (chuyển sang bước Nhân viên kho nhận hàng & Kế toán xác nhận hóa đơn NCC). | 

## 3. Quy trình Nhập kho (Inventory - Receipt)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Nhà cung cấp | Giao hàng tới | Nhà cung cấp vận chuyển hàng hóa đến cửa hàng điện máy theo đơn đặt hàng đã xác nhận trước đó. | 
| 2 | Nhân viên kho | Kiểm tra Phiếu nhập kho (Receipt) | Nhân viên tìm kiếm và truy cập vào phiếu nhập kho trên hệ thống để xem thông tin chi tiết và trạng thái của phiếu. | 
| 3 | Nhân viên kho | Nhận hàng | Nếu chứng từ hợp lệ, nhân viên kho tiến hành nhận hàng từ nhà cung cấp, chuyển hàng vào khu kiểm tra. | 
| 4 | Nhân viên kho | Kiểm tra chất lượng (QC) | Nhân viên kho thực hiện kiểm tra ngoại quan và chất lượng sản phẩm: seal hộp, tình trạng vật lý, phụ kiện, Serial/IMEI đúng model. Có 2 trường hợp: **Đạt** hoặc **Không đạt**. | 
| 5 | Nhân viên kho | Báo cho quản lý | Nếu phát sinh lỗi, thiếu hàng, hoặc sản phẩm không đúng yêu cầu (Không đạt), nhân viên kho báo cáo cho Quản lý xử lý. | 
| 6 | Quản lý | Liên hệ NCC để trả hàng | Quản lý chủ động liên hệ nhà cung cấp để thông báo lỗi và yêu cầu trả hàng hoặc đổi hàng. | 
| 7 | Quản lý | Tạo phiếu trả hàng | Quản lý lập phiếu trả hàng trên hệ thống, ghi rõ lý do trả và kết thúc nhánh quy trình. | 
| 8 | Nhân viên kho | Quét / Nhập mã IMEI | Nếu chất lượng Đạt, nhân viên kho tiến hành quét mã vạch hoặc nhập thủ công IMEI/Serial vào hệ thống để ghi nhận hàng hóa vào kho. | 
| 9 | Nhân viên kho | Xác nhận Phiếu nhập kho | Sau khi xác nhận IMEI/Serial và số lượng đúng, nhân viên kho thực hiện xác nhận (Validate) Phiếu nhập kho trên hệ thống để hoàn tất việc nhập kho. | 

## 4. Quy trình Xuất kho (Inventory - Delivery Order)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Nhân viên kho | Nhận Phiếu xuất kho (Delivery Order) | Nhân viên kho nhận phiếu yêu cầu xuất hàng từ hệ thống (được tạo sau khi khách hàng hoặc bộ phận bán hàng xác nhận đơn). | 
| 2 | Nhân viên kho | Kiểm tra tồn kho | Nhân viên kho đối chiếu số lượng hàng trong Phiếu xuất kho với tồn kho thực tế để xác định có đủ hàng hay không. Có 2 trường hợp: **Có đủ hàng** hoặc **Không đủ hàng**. | 
| 3 | Nhân viên kho | Báo cáo cho quản lý | Nếu không có đủ hàng, nhân viên kho báo cáo cho Quản lý để xử lý tiếp theo. | 
| 4 | Quản lý | Đánh giá khả năng điều chuyển | Quản lý kiểm tra tồn kho của các kho khác để quyết định có thể điều chuyển hàng về hay không. Có 2 trường hợp: **Kho khác có đủ hàng** hoặc **Kho khác không đủ**. | 
| 5 | Quản lý | Kích hoạt Quy trình điều chuyển kho | Nếu kho khác có đủ hàng, quản lý yêu cầu kích hoạt quy trình điều chuyển kho để bổ sung hàng về kho hiện tại. | 
| 6 | Quản lý | Kích hoạt Quy trình mua hàng | Nếu kho khác không có đủ hàng, quản lý kích hoạt quy trình mua hàng để đặt thêm từ nhà cung cấp. | 
| 7 | Nhân viên kho | Soạn hàng | Nếu đủ hàng, nhân viên kho tiến hành soạn hàng theo Phiếu xuất kho: lấy đúng model – đúng Serial/IMEI – đúng số lượng và chuyển tới khu vực đóng gói/giao hàng. | 
| 8 | Nhân viên kho | Validate phiếu xuất kho | Sau khi soạn hàng đầy đủ, nhân viên kho thực hiện “Validate” trên hệ thống để xác nhận xuất hàng khỏi kho. Tồn kho sẽ giảm tương ứng. | 

## 5. Quy trình Kiểm kê kho (Inventory Adjustment)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Quản lý | Tạo Phiếu kiểm kê (Inventory Adjustment) | Vào ngày cuối cùng trong tháng, quản lý tạo Phiếu kiểm kê trên hệ thống để bắt đầu quy trình kiểm kê tồn kho định kỳ. Phiếu kiểm kê sẽ liệt kê các sản phẩm cần kiểm đếm. | 
| 2 | Nhân viên kho | Đếm số lượng thực tế | Nhân viên kho dựa trên Phiếu kiểm kê để tiến hành đếm số lượng thực tế của từng mặt hàng trong kho. | 
| 3 | Nhân viên kho | Nhập số lượng thực tế | Sau khi đếm, nhân viên kho nhập số lượng thực tế vào hệ thống để ghi nhận kết quả kiểm kê. | 
| 4 | Hệ thống | Tính toán chênh lệch | Hệ thống thực hiện đối chiếu giữa số lượng thực tế và số lượng trên hệ thống để xác định chênh lệch. Có 2 trường hợp: **Có chênh lệch** hoặc **Không có chênh lệch**. | 
| 5 | Nhân viên kho | Validate Phiếu kiểm kê | Nếu không có chênh lệch, nhân viên kho tiến hành “Validate” Phiếu kiểm kê để hoàn tất kiểm kê tháng. | 
| 6 | Nhân viên kho | Báo cáo chênh lệch | Nếu có chênh lệch, nhân viên kho gửi báo cáo cho quản lý để xem xét nguyên nhân và chờ hướng xử lý. | 
| 7 | Quản lý | Xem xét chênh lệch | Quản lý kiểm tra nguyên nhân lệch kho (do lỗi nhập liệu, thất lạc, hỏng hóc, kiểm đếm sai…) và đưa ra quyết định: **Chấp nhận chênh lệch** hoặc **Không chấp nhận**. | 
| 8 | Quản lý | Yêu cầu đếm lại | Nếu chênh lệch vô lý / không chấp nhận, quản lý yêu cầu nhân viên kho tiến hành đếm lại hoặc kiểm tra lại chứng từ/hàng hóa. Quy trình quay về bước kiểm đếm (Bước 2). | 
| 9 | Quản lý | Validate chênh lệch | Nếu chênh lệch hợp lý, quản lý xác nhận thông tin chênh lệch và cho phép cập nhật vào hệ thống. | 
| 10 | Hệ thống | Điều chỉnh tồn kho | Hệ thống tự động điều chỉnh tăng/giảm tồn kho theo số lượng thực tế sau kiểm kê. Quy trình kiểm kê kết thúc. | 

## 6. Quy trình Điều chuyển kho (Internal Transfer)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Quản lý | Kiểm tra tồn kho trên hệ thống | Quản lý kiểm tra số lượng tồn kho của các kho nội bộ để xác định kho nguồn có đủ hàng để điều chuyển sang kho đang thiếu. | 
| 2 | Quản lý | Tạo & Xác nhận phiếu điều chuyển (Internal Transfer) | Quản lý tạo phiếu điều chuyển trên hệ thống, chọn kho nguồn, kho đích và danh sách sản phẩm điều chuyển. Sau đó xác nhận để phiếu chuyển sang bộ phận kho xử lý. | 
| 3 | Nhân viên kho xuất hàng | In phiếu điều chuyển | Nhân viên kho tại kho nguồn in phiếu điều chuyển để chuẩn bị quá trình soạn hàng và đóng gói. | 
| 4 | Nhân viên kho xuất hàng | Soạn hàng | Nhân viên kho tiến hành soạn hàng theo danh sách trên phiếu điều chuyển: lấy đúng model – đúng Serial/IMEI – đúng số lượng. | 
| 5 | Nhân viên kho xuất hàng | Xác nhận xuất kho (Validate) | Sau khi soạn hàng đầy đủ, nhân viên kho thực hiện lệnh “Validate” để xác nhận xuất hàng khỏi kho nguồn. Tồn kho kho nguồn giảm tương ứng. | 
| 6 | Nhân viên kho nhập hàng | Kiểm đếm & Nhận hàng | Khi hàng được vận chuyển đến kho đích, nhân viên kho nhập tiến hành kiểm đếm lại số lượng, model và IMEI/Serial. Nếu đúng, chuyển sang bước xác nhận. | 
| 7 | Nhân viên kho nhập hàng | Xác nhận nhập kho (Validate) | Nhân viên kho nhập thực hiện “Validate” để xác nhận nhập kho. Tồn kho tại kho đích sẽ tăng theo số lượng điều chuyển. | 

## 7. Quy trình Thu tiền và Xuất hóa đơn (B2C)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Kế toán | Tạo hóa đơn bán hàng | Sau khi nhận được thông báo giao hàng thành công từ hệ thống, kế toán vào hệ thống và tạo một hóa đơn bán lẻ (Payment Terms: *Immediate*). | 
| 2 | Kế toán | Xuất hóa đơn và gửi khách hàng | Khi đã tạo xong, hệ thống tự động in hoặc gửi hóa đơn qua email cho khách hàng. | 
| 3 | Kế toán | Nhận thông báo thanh toán | Kế toán chờ nhận được tín hiệu/thông báo từ khách hàng là đã thực hiện thanh toán. | 
| 4 | Kế toán | Kiểm tra thanh toán | Kế toán kiểm tra thanh toán trên app ngân hàng (nếu chuyển khoản) hoặc thu đủ tiền mặt (nếu thanh toán tiền mặt). | 
| 5 | Kế toán | Xác nhận thanh toán | Kế toán lên hệ thống tạo Payment, thực hiện đối soát và xác nhận hóa đơn của khách hàng là đã thanh toán (`PAID`). | 
| 6 | Hệ thống | Xuất biên lai và gửi khách hàng | Sau khi xác nhận thanh toán, hệ thống tự động in hoặc gửi biên lai qua email cho khách hàng và kết thúc quy trình. | 

## 8. Quy trình Tạo hóa đơn và Xử lý công nợ Khách hàng (B2B)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Kế toán | Tạo hóa đơn bán hàng | Sau khi nhận được thông báo giao hàng thành công, kế toán vào hệ thống và tạo hóa đơn bán hàng cho khách B2B (Payment Terms: *30 Days*). | 
| 2 | Kế toán | Xuất hóa đơn và gửi khách hàng | Kế toán xác nhận xuất hóa đơn. Hệ thống gửi email đính kèm hóa đơn công nợ đến khách hàng. | 
| 3 | Hệ thống | Theo dõi thanh toán | Hệ thống chuyển sang trạng thái chờ một trong hai sự kiện xảy ra (Event-based Gateway):  \- Khách hàng thanh toán.  \- Hết hạn thanh toán (**sau 30 ngày**). | 
| 4 | Kế toán | Kiểm tra & Xác nhận thanh toán | *(Trường hợp khách thanh toán):* Kế toán kiểm tra tiền về tài khoản và xác nhận "Đã thanh toán" trên hệ thống để gạch nợ. | 
| 5 | Hệ thống | Xuất biên lai | Ngay sau khi xác nhận thanh toán, hệ thống tự động gửi biên lai xác nhận cho khách hàng và kết thúc quy trình. | 
| 6 | Hệ thống | Nhắc nợ tự động (Email) | *(Trường hợp quá hạn 30 ngày – dưới 3 lần):* Nếu quá 30 ngày chưa thanh toán và số lần nhắc nhở `< 3 lần`, hệ thống tự động gửi Email nhắc nợ và quay lại trạng thái chờ. | 
| 7 | Kế toán | Gọi điện nhắc nợ | *(Trường hợp quá hạn 30 ngày – từ lần 3 trở đi):* Nếu đã nhắc nhở qua Email đủ `3 lần trở lên` mà khách vẫn chưa trả, Kế toán thực hiện gọi điện trực tiếp để đòi nợ. | 
| 8 | Quản lý | Xử lý nợ xấu | Sau khi kế toán gọi điện nhưng không thu hồi được công nợ, hồ sơ được chuyển lên Quản lý để thực hiện quy trình xử lý nợ xấu (xóa nợ, khởi kiện, hoặc khoanh nợ...). | 

## 9. Quy trình Xử lý công nợ Nhà cung cấp (Accounts Payable)

| STT | Đối tượng thực hiện | Hành động | Đặc tả chi tiết | 
| ----- | ----- | ----- | ----- | 
| 1 | Kế toán | Rà soát công nợ định kỳ | Quy trình được kích hoạt định kỳ (Timer Event) vào cuối tháng để rà soát các khoản nợ đến hạn phải trả. | 
| 2 | Kế toán | Trích xuất báo cáo công nợ | Kế toán truy cập hệ thống, trích xuất "Báo cáo tuổi nợ" hoặc danh sách các hóa đơn nhà cung cấp đến hạn thanh toán. | 
| 3 | Kế toán | Gửi báo cáo cho quản lý | Kế toán gửi danh sách/báo cáo đã trích xuất cho Quản lý thông qua email, tin nhắn nội bộ hoặc văn bản giấy. | 
| 4 | Quản lý | Kiểm tra dòng tiền & Lập kế hoạch | Quản lý xem xét báo cáo công nợ, đối chiếu với dòng tiền hiện có của cửa hàng để quyết định sẽ trả khoản nào trước, khoản nào sau. | 
| 5 | Quản lý | Phê duyệt & Gửi kế hoạch | Sau khi chốt danh sách các khoản sẽ trả, Quản lý phê duyệt kế hoạch và gửi lại danh sách này cho Kế toán thực hiện. | 
| 6 | Kế toán | Lập lệnh chi | Dựa trên kế hoạch đã được duyệt, Kế toán tạo các Lệnh chi (Payment Voucher) tương ứng trên hệ thống Odoo. | 
| 7 | Kế toán | Thực hiện thanh toán | Kế toán thực hiện thao tác chuyển khoản ngân hàng (Banking) hoặc chi tiền mặt thực tế để trả cho Nhà cung cấp. | 
| 8 | Hệ thống | Gửi email xác nhận | Ngay sau khi lệnh chi được xử lý, hệ thống tự động gửi email thông báo thanh toán (Remittance Advice) đến địa chỉ email của Nhà cung cấp. | 
| 9 | Kế toán | Xác nhận thanh toán | Kế toán thực hiện thao tác "Ghi sổ/Vào sổ" (Register Payment) và đối soát trên hệ thống để gạch nợ hóa đơn, cập nhật trạng thái công nợ về 0. | 
