# MISRA C:2012 cho firmware • 21 Directive và 200 Rule

Phạm vi gồm các sửa đổi AMD1–AMD4, kể cả tính năng C11. Đây là ghi chú học tập tự diễn giải theo mã mục. Tra bản MISRA được dự án chọn để xác định phân loại, ngoại lệ và quy trình deviation. Không có bộ MISRA riêng áp dụng đồng nhất cho mọi MCU.

[Danh mục kiểm tra của MathWorks](https://www.mathworks.com/help/bugfinder/misra-c-2012-reference.html) liệt kê các mục Polyspace hỗ trợ. D3.1 và D4.2 cần xem hồ sơ dự án. Tra mã bằng Ctrl+F. Mandatory phải tuân thủ, Required cần deviation được duyệt nếu vi phạm, Advisory xử lý theo kế hoạch tuân thủ.

Mỗi dòng minh họa riêng một ý. Dấu → chỉ cách sửa. Đoạn bên trái và ví dụ ghi “tránh” có thể sai cú pháp hoặc gây hành vi không xác định. Các biến đã được khai báo theo ngữ cảnh, u8/u16/u32 là số nguyên không dấu tương ứng 8/16/32 bit. Ví dụ chưa chạy Polyspace.


## Chỉ dẫn về quy trình và thiết kế

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **D1.1** | Ghi lại hành vi phụ thuộc compiler | `Ghi rõ char có dấu hay không nếu bộ giải mã phụ thuộc vào đó` |
| **D2.1** | Biên dịch mọi tệp không lỗi | `Build cả driver chỉ bật trong bản sản xuất` |
| **D3.1** | Truy vết mã đến yêu cầu | `REQ-07 ↔ Motor_Stop() ↔ test dừng khi quá nhiệt` |
| **D4.1** | Giảm nguy cơ lỗi runtime | `Kiểm tra mẫu khác 0 trước phép chia` |
| **D4.2** | Mô tả mã assembly | `Ghi thanh ghi bị thay đổi và tác động lên cờ CPU của lệnh asm` |
| **D4.3** | Cô lập assembly | `Gói lệnh ngủ CPU trong Cpu_Sleep()` |
| **D4.4** | Bỏ mã đã biến thành chú thích | `Xóa /* old_driver(); */ và giữ lịch sử trong Git` |
| **D4.5** | Chọn tên dễ phân biệt | `Đổi IO0 và I00 thành led_pin và fan_pin` |
| **D4.6** | Thể hiện độ rộng và dấu bằng typedef | `unsigned short → uint16_t khi cần đúng 16 bit` |
| **D4.7** | Kiểm tra kết quả báo lỗi | `if (Spi_Send() != SPI_OK) { Fault_Set(); }` |
| **D4.8** | Ẩn cấu trúc chỉ dùng qua con trỏ | `Header chỉ công bố struct Device; và API nhận struct Device *` |
| **D4.9** | Ưu tiên hàm khi thay được macro | `Thay SQUARE(x) bằng hàm static inline có kiểu rõ ràng` |
| **D4.10** | Chặn include lặp | `Bao header bằng #ifndef UART_H, #define UART_H và #endif` |
| **D4.11** | Kiểm tra đầu vào hàm thư viện | `Xác nhận x >= 0.0F trước sqrtf(x)` |
| **D4.12** | Tránh cấp phát động | `Dùng hàng đợi có bộ đệm tĩnh 32 phần tử` |
| **D4.13** | Tuân thủ thứ tự sử dụng tài nguyên | `Khởi tạo SPI → truyền → đóng` |
| **D4.14** | Xác thực dữ liệu bên ngoài | `Kiểm tra độ dài gói UART trước khi chép payload` |
| **D4.15** | Phát hiện NaN và vô cực | `Kiểm tra isfinite(result) sau phép tính và xử lý lỗi` |
| **D5.1** | Ngăn tranh chấp dữ liệu giữa luồng | `Bảo vệ cả đọc và ghi bộ đếm chung bằng cùng mutex` |
| **D5.2** | Ngăn deadlock | `Mọi task đều khóa A trước B` |
| **D5.3** | Tránh tạo luồng động | `Xác định sẵn tập task trong cấu hình RTOS` |

## 1. Ngôn ngữ C

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **1.1** | Cú pháp và giới hạn dịch hợp lệ | `Không khai báo hai thành viên cùng tên trong struct` |
| **1.2** | Tránh phần mở rộng compiler | `Thay typeof của GNU bằng typedef chuẩn` |
| **1.3** | Loại hành vi không xác định hoặc không được chỉ rõ ở mức nghiêm trọng | `Chặn tràn số nguyên có dấu trước khi cộng` |
| **1.4** | Tránh tính năng mới thuộc diện MISRA hạn chế | `Rà soát _Generic theo phiên bản và AMD được chọn trước khi dùng` |
| **1.5** | Tránh tính năng lỗi thời | `Thay định nghĩa hàm kiểu K&R bằng prototype` |

## 2. Mã thừa

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **2.1** | Không để mã không thể chạy tới | `Bỏ Led_On() ngay sau return` |
| **2.2** | Bỏ phép tính không tác động kết quả | `Bỏ x = 1U nếu luôn ghi đè bằng 2U trước lần đọc đầu` |
| **2.3** | Bỏ typedef không dùng | `Xóa typedef uint8_t OldMode;` |
| **2.4** | Bỏ tag không dùng | `Xóa khai báo trước struct Legacy; bị bỏ quên` |
| **2.5** | Bỏ macro không dùng | `Xóa #define OLD_PIN 3U` |
| **2.6** | Bỏ nhãn không dùng | `Xóa nhãn retry: nếu không còn goto tới đó` |
| **2.7** | Tránh tham số thừa | `Bỏ debug khỏi API nội bộ nếu không dùng` |
| **2.8** | Bỏ định nghĩa đối tượng không dùng | `Xóa static uint8_t spare; nếu không ai truy cập` |

## 3. Chú thích

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **3.1** | Không lồng ký hiệu mở chú thích | `Tránh /* A /* B */` |
| **3.2** | Không nối dòng chú thích // | `Không kết thúc dòng // bằng dấu gạch chéo ngược` |

## 4. Ký tự

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **4.1** | Tách rõ phần cuối escape bát phân hoặc hex | `Viết "\x41" "B" để B không thành chữ số hex` |
| **4.2** | Tránh trigraph | `Không viết chuỗi ??/ trong mã C cũ` |

## 5. Định danh

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **5.1** | Tên external phải phân biệt trong giới hạn toolchain | `Đặt RX/TX ở đầu hai tên dài giống nhau` |
| **5.2** | Phân biệt tên cùng phạm vi và không gian tên | `Hai biến cục bộ dài cần khác nhau trước giới hạn ký tự có nghĩa` |
| **5.3** | Không che tên bên ngoài | `Đổi biến cục bộ trùng global state thành next_state` |
| **5.4** | Phân biệt tên macro | `Không chỉ đổi hậu tố ngoài giới hạn tên macro` |
| **5.5** | Tách tên biến và macro | `Không đặt biến trùng tên macro RESET` |
| **5.6** | Tên typedef duy nhất | `Không dùng Mode_t làm tên biến ở module khác` |
| **5.7** | Tên tag duy nhất | `Không dùng cùng tag Frame cho hai struct khác nhau` |
| **5.8** | Tên định nghĩa external duy nhất | `Không đặt biến nội bộ trùng tên biến toàn cục có liên kết ngoài` |
| **5.9** | Tên định nghĩa internal nên duy nhất | `Đổi hai hàm static Init thành Spi_Init và Adc_Init` |

## 6. Bit-field

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **6.1** | Chọn kiểu bit-field hợp lệ | `unsigned int ready : 1;` |
| **6.2** | Bit-field có dấu cần ít nhất hai bit có tên | `signed int x : 1 → signed int x : 2` |
| **6.3** | Không đặt bit-field trực tiếp trong union | `Dùng uint32_t và mặt nạ bit` |

## 7. Hằng

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **7.1** | Tránh hằng bát phân | `010 → 8 nếu muốn giá trị tám` |
| **7.2** | Ghi U khi hằng nguyên có kiểu unsigned | `0xFFFFFFFFU trên máy int 32 bit` |
| **7.3** | Không dùng chữ l thường làm hậu tố | `10l → 10L` |
| **7.4** | Trỏ đến chuỗi literal qua const | `const char *msg = "OK";` |
| **7.5** | Đối số macro hằng nguyên đúng dạng | `UINT32_C(42), tránh UINT32_C(40 + 2)` |
| **7.6** | Tránh macro hằng độ rộng nhỏ | `Thay UINT8_C(5) bằng 5U khi phù hợp` |

## 8. Khai báo và liên kết

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **8.1** | Ghi kiểu rõ ràng | `static count; → static uint16_t count;` |
| **8.2** | Prototype đầy đủ với tên tham số | `void Set(uint8_t level); và void Init(void);` |
| **8.3** | Thống nhất tên và qualifier giữa các khai báo | `Dùng level cả trong .h và .c` |
| **8.4** | Cho định nghĩa external thấy khai báo tương thích | `Include uart.h trong uart.c trước định nghĩa Uart_Init` |
| **8.5** | Khai báo external tại một nơi | `Đặt extern uint8_t mode; trong một header dùng chung` |
| **8.6** | Mỗi tên external có đúng một định nghĩa | `Chỉ một file .c chứa uint8_t mode = 0U;` |
| **8.7** | Giới hạn liên kết nếu chỉ dùng trong một file | `static void Poll(void)` |
| **8.8** | Ghi static nhất quán cho liên kết nội bộ | `Ghi static ở cả prototype và định nghĩa Poll` |
| **8.9** | Thu hẹp phạm vi biến nếu chỉ một hàm dùng | `Đưa static uint32_t ticks; vào hàm duy nhất sử dụng` |
| **8.10** | Dùng static cho hàm inline | `static inline bool Ready(void)` |
| **8.11** | Ghi kích thước mảng external | `extern uint8_t rx[64];` |
| **8.12** | Tránh giá trị enum ngầm định bị trùng | `enum E { A=1, B=0, C=2 }; ghi rõ C thay vì để C tự tăng thành 1` |
| **8.13** | Dùng con trỏ tới const nếu chỉ đọc | `uint8_t Read(const uint8_t *p)` |
| **8.14** | Không dùng restrict | `Bỏ restrict khỏi tham số buffer` |
| **8.15** | Thống nhất căn chỉnh | `Dùng cùng _Alignas(8) ở khai báo và định nghĩa` |
| **8.16** | Bỏ căn chỉnh bằng 0 | `Bỏ _Alignas(0)` |
| **8.17** | Chỉ định căn chỉnh tối đa một lần | `Giữ một _Alignas(8) thay cho hai chỉ định 4 và 8` |

## 9. Khởi tạo

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **9.1** | Gán trước khi đọc biến tự động | `int a; switch (a) → int a = ReadMode(); switch (a)` |
| **9.2** | Dùng ngoặc cho từng nhóm dữ liệu con | `int a[2][2] = {{1,2},{3,4}};` |
| **9.3** | Tránh khởi tạo mảng một phần | `uint8_t a[4] = {0U}; dùng dạng khởi tạo toàn bộ về 0` |
| **9.4** | Không khởi tạo một phần tử hai lần | `Tránh {[0]=1, [0]=2}` |
| **9.5** | Ghi kích thước mảng dùng designated initializer | `int a[4] = {[3]=7};` |
| **9.6** | Khi chỉ định lồng nhau hãy chỉ định nhất quán | `{.p.x=1, .p.y=2} thay vì {.p.x=1, 2}` |
| **9.7** | Khởi tạo atomic trước truy cập | `atomic_init(&count, 0U); trước khi chạy task` |

## 10. Kiểu dữ liệu thiết yếu

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **10.1** | Chọn toán hạng đúng nhóm kiểu | `Dùng u32 >> 1U thay cho dịch phải số có dấu âm` |
| **10.2** | Chỉ dùng ký tự trong phép cộng trừ có nghĩa | `char digit = '0' + 3; tránh cộng hai ký tự` |
| **10.3** | Tránh gán thu hẹp hoặc đổi nhóm kiểu | `Kiểm tra u16 <= UINT8_MAX trước u8 = (uint8_t)u16;` |
| **10.4** | Đồng nhất nhóm kiểu khi cân bằng toán hạng | `So sánh u32 với 10U thay vì 10` |
| **10.5** | Tránh ép kiểu thiết yếu không thích hợp | `Dùng flag = (u8 != 0U); thay ép sang bool` |
| **10.6** | Không gán biểu thức phức hợp sang kiểu rộng hơn | `u32 = (uint32_t)a16 + (uint32_t)b16;` |
| **10.7** | Không ghép biểu thức phức hợp hẹp với toán hạng rộng hơn | `Thay (a16+b16)+u32 bằng ((uint32_t)a16+(uint32_t)b16)+u32` |
| **10.8** | Không ép kết quả phức hợp sang nhóm khác hoặc rộng hơn | `Thay (uint32_t)(a16*b16) bằng (uint32_t)a16 * (uint32_t)b16` |

## 11. Chuyển đổi con trỏ

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **11.1** | Giữ đúng kiểu con trỏ hàm | `Dùng wrapper đúng chữ ký callback thay cast` |
| **11.2** | Không đổi con trỏ kiểu chưa hoàn chỉnh sang kiểu đối tượng khác | `Giữ struct Dev * thay ép sang uint32_t *` |
| **11.3** | Tránh ép giữa con trỏ đối tượng khác kiểu | `Giải mã byte bằng dịch và OR thay đọc qua uint16_t *` |
| **11.4** | Tránh đổi số nguyên và con trỏ đối tượng | `Cô lập ánh xạ địa chỉ MMIO trong HAL và xét deviation` |
| **11.5** | Tránh chuyển void * sang con trỏ đối tượng | `Thiết kế API trả Sensor * thay vì void *` |
| **11.6** | Không cast void * với kiểu số học | `Tránh (void *)42U` |
| **11.7** | Không ép con trỏ đối tượng với số học ngoài số nguyên | `Không chuyển địa chỉ sang float` |
| **11.8** | Giữ const, volatile và _Atomic | `Không ép volatile uint32_t * thành uint32_t *` |
| **11.9** | Dùng NULL cho hằng con trỏ rỗng dạng số nguyên | `if (p == NULL)` |
| **11.10** | Không áp _Atomic lên void | `Phân biệt void * _Atomic với _Atomic void *` |

## 12. Biểu thức

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **12.1** | Làm rõ độ ưu tiên | `if ((reg & MASK) != 0U)` |
| **12.2** | Số bit dịch nằm trong độ rộng kiểu thiết yếu | `Kiểm tra n < 32U trước khi dịch u32 << n` |
| **12.3** | Tránh toán tử phẩy | `Tách i++, j++ thành hai câu lệnh` |
| **12.4** | Tránh wrap khi tính hằng unsigned | `Không dùng 0U - 1U để tạo UINT_MAX` |
| **12.5** | Không lấy sizeof tham số dạng mảng | `Truyền thêm size_t len cho hàm nhận uint8_t buf[]` |
| **12.6** | Không truy cập trực tiếp trường struct/union atomic | `atomic_load toàn struct ra bản cục bộ rồi đọc trường` |

## 13. Tác dụng phụ

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **13.1** | Không đặt tác dụng phụ kéo dài trong danh sách khởi tạo | `Tách i++ khỏi int a[] = {i++, 2};` |
| **13.2** | Kết quả độc lập với thứ tự đánh giá | `Đọc thanh ghi volatile một lần rồi dùng bản sao cho cả hai toán hạng` |
| **13.3** | Tách tăng giảm khỏi tác dụng phụ khác | `a[i++] = v; → a[i] = v; rồi i++;` |
| **13.4** | Không dùng kết quả phép gán | `Tách if ((x = Read()) != 0U) thành gán rồi so sánh` |
| **13.5** | Không để tác dụng phụ kéo dài ở vế phải && hoặc  | `\|\|Nếu ready thì gọi Pop() trong khối if riêng` |
| **13.6** | Không đặt tác dụng phụ tiềm ẩn trong sizeof | `sizeof(i++) → sizeof(i)` |

## 14. Vòng lặp và điều kiện

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **14.1** | Không đếm vòng bằng số thực | `Đếm 10 bước bằng uint32_t rồi tính giá trị thực` |
| **14.2** | Tổ chức for với bộ đếm rõ ràng | `for (i = 0U; i < 8U; ++i) và không sửa i trong thân` |
| **14.3** | Tránh điều kiện bất biến ngoài ngoại lệ | `Bỏ if (u8 >= 0U) vì luôn đúng` |
| **14.4** | Dùng điều kiện kiểu Boolean | `if (flags != 0U) thay if (flags)` |

## 15. Luồng điều khiển

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **15.1** | Tránh goto | `Dùng vòng lặp thử lại có giới hạn` |
| **15.2** | Nếu dùng goto chỉ nhảy tới trước trong cùng hàm | `Đặt cleanup: sau goto cleanup;` |
| **15.3** | Không nhảy vào khối con hoặc khối ngang hàng | `Đặt cleanup: ở khối bao ngoài` |
| **15.4** | Tối đa một break hoặc goto để thoát mỗi vòng | `Gộp hai điều kiện dừng vào một if trước break` |
| **15.5** | Ưu tiên một điểm trả về cuối hàm | `Gán status trong các nhánh rồi return status;` |
| **15.6** | Bao thân lệnh điều kiện và vòng lặp bằng ngoặc | `if (ok) { Start(); }` |
| **15.7** | Kết thúc chuỗi if/else if bằng else | `else { Fault_Set(); } khi trạng thái ngoài dự kiến` |

## 16. Switch

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **16.1** | Dùng cấu trúc switch hợp lệ | `Bắt đầu thân bằng case, không đặt Init(); trước case đầu` |
| **16.2** | Đặt nhãn trực tiếp trong khối switch | `Không đặt case 2: bên trong if` |
| **16.3** | Kết thúc mỗi nhánh bằng break vô điều kiện | `case 1U: Start(); break;` |
| **16.4** | Luôn có default | `default: Fault_Set(); break;` |
| **16.5** | Đặt default đầu hoặc cuối | `Đặt sau case cuối cùng` |
| **16.6** | Có ít nhất hai nhánh | `Dùng case 10: và default: như main.c` |
| **16.7** | Không switch trên Boolean | `Dùng if (ready) thay switch (ready)` |

## 17. Hàm

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **17.1** | Tránh stdarg.h | `Thay hàm log biến số đối số bằng LogCode(uint16_t code)` |
| **17.2** | Không đệ quy trực tiếp hoặc gián tiếp | `Thay A → B → A bằng máy trạng thái` |
| **17.3** | Không gọi hàm khi chưa có khai báo | `Include adc.h trước Adc_Read()` |
| **17.4** | Mọi đường thoát hàm có giá trị đều trả kết quả | `Khởi tạo rc = ERR rồi return rc; cuối hàm` |
| **17.5** | Đối số mảng phải đủ phần tử | `Không truyền mảng 4 byte cho tham số uint8_t a[8]` |
| **17.6** | Không ghi static trong ngoặc vuông tham số mảng | `uint8_t a[static 8] → uint8_t a[8]` |
| **17.7** | Dùng giá trị trả về của hàm khác void | `Lưu số byte nhận được từ Uart_Read và kiểm tra` |
| **17.8** | Tránh sửa tham số | `Dùng biến cục bộ remaining thay vì giảm len` |
| **17.9** | Hàm _Noreturn không được quay lại | `Hàm Fatal kết thúc bằng vòng lặp vô hạn có chủ đích` |
| **17.10** | Hàm _Noreturn trả kiểu void | `_Noreturn void Fatal(void);` |
| **17.11** | Đánh dấu hàm không bao giờ trở về | `Thêm _Noreturn cho hàm dừng vĩnh viễn` |
| **17.12** | Tên hàm nên đi với & hoặc lời gọi | `cb = &OnRx; hoặc OnRx();` |
| **17.13** | Không thêm qualifier cho kiểu hàm | `Với typedef void Fn(void); tránh const Fn f;` |

## 18. Con trỏ và mảng

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **18.1** | Giữ con trỏ trong mảng hoặc ngay sau cuối | `Với a[8] có thể tạo &a[8] nhưng không đọc a[8]` |
| **18.2** | Chỉ trừ con trỏ cùng mảng | `&a[5] - &a[1] thay vì &a[5] - &b[1]` |
| **18.3** | So sánh thứ tự con trỏ trong cùng mảng theo quy định | `Không dùng p < q để xếp hai buffer độc lập` |
| **18.4** | Tránh cộng trừ trực tiếp trên con trỏ | `p[i] thay *(p + i)` |
| **18.5** | Tối đa hai mức con trỏ | `Thay uint8_t *** bằng cấu trúc mô tả buffer` |
| **18.6** | Không để địa chỉ biến tự động hoặc cục bộ luồng tồn tại quá vòng đời | `Không return &local;` |
| **18.7** | Không dùng thành viên mảng linh hoạt | `Khai báo uint8_t data[64]; thay data[];` |
| **18.8** | Không dùng mảng độ dài biến đổi | `Thay uint8_t buf[n]; bằng mảng dung lượng cố định và kiểm tra n` |
| **18.9** | Không lấy con trỏ từ mảng thuộc đối tượng tạm | `Lưu Frame f = GetFrame(); rồi truyền f.data` |
| **18.10** | Không dùng con trỏ tới kiểu mảng biến đổi | `Tránh int (*p)[n] với n lúc chạy` |

## 19. Vùng nhớ chồng lấn

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **19.1** | Tránh chép giữa vùng chồng lấn trái phép | `Dùng memmove(&a[1], &a[0], 7U) cho mảng 8 byte thay memcpy` |
| **19.2** | Tránh union | `Giải mã thanh ghi bằng mask và shift` |

## 20. Tiền xử lý

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **20.1** | Đặt include trước mã C | `Đưa #include <stdint.h> lên trước typedef` |
| **20.2** | Tránh ký tự bị cấm trong tên header | `Dùng "hal/spi.h" với dấu gạch chéo xuôi` |
| **20.3** | Chỉ dùng dạng include hợp lệ | `#include "adc.h" thay #include adc.h` |
| **20.4** | Không dùng từ khóa làm tên macro | `Tránh #define inline` |
| **20.5** | Tránh undef | `Chọn tên riêng thay #undef DEBUG` |
| **20.6** | Không đặt chỉ thị trong đối số macro | `Chuyển #if ra ngoài lời gọi LOG(...)` |
| **20.7** | Đặt ngoặc quanh biểu thức thay tham số macro | `#define DOUBLE_U(x) ((x) * 2U)` |
| **20.8** | Điều kiện #if và #elif cho giá trị 0 hoặc 1 | `#if CHANNELS > 0 thay #if CHANNELS khi CHANNELS là 4` |
| **20.9** | Định nghĩa tên trước khi kiểm tra giá trị | `Kiểm tra #ifdef FEATURE trước #if FEATURE` |
| **20.10** | Tránh toán tử tạo chuỗi và ghép token | `Dùng hằng tên chân rõ ràng thay PIN ## n` |
| **20.11** | Không ghép tiếp tham số vừa được tạo chuỗi | `Tránh #define F(x,y) #x ## y` |
| **20.12** | Không dùng lẫn dạng mở rộng và dạng thô khi đối số cũng là macro | `Tránh F(ID) với F(x) tạo cả #x và x khi ID là macro` |
| **20.13** | Dòng mở đầu bằng # phải hợp lệ | `Sửa #incldue thành #include` |
| **20.14** | Ghép cặp điều kiện trong cùng tệp | `Không mở #if ở .c rồi đóng trong .h` |

## 21. Thư viện chuẩn

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **21.1** | Không định nghĩa hoặc hủy macro trên tên dành riêng | `Tránh #undef NULL` |
| **21.2** | Không khai báo lại tên dành riêng | `Không tự định nghĩa hàm strlen` |
| **21.3** | Không dùng hàm cấp phát và giải phóng chuẩn | `Thay malloc/free bằng buffer tĩnh` |
| **21.4** | Không dùng setjmp.h | `Truyền mã lỗi qua return` |
| **21.5** | Không dùng signal.h | `Dùng cơ chế sự kiện của nền tảng` |
| **21.6** | Không dùng I/O chuẩn | `Dùng driver UART thay printf` |
| **21.7** | Không dùng nhóm chuyển đổi atoi, atof, atol, atoll | `Phân tích chuỗi số có kiểm tra lỗi và miền giá trị` |
| **21.8** | Không dùng hàm kết thúc chương trình của stdlib | `Thay exit bằng chuyển sang trạng thái lỗi đã thiết kế` |
| **21.9** | Không dùng bsearch hoặc qsort | `Duyệt bảng 8 phần tử bằng for có giới hạn` |
| **21.10** | Không dùng hàm thời gian và ngày chuẩn | `Lấy tick từ timer MCU thay time()` |
| **21.11** | Tránh tgmath.h | `Dùng sqrtf cho float trong math.h` |
| **21.12** | Không dùng fenv.h | `Không gọi fesetround` |
| **21.13** | Đối số ctype phải biểu diễn được bằng unsigned char hoặc là EOF | `Với char c dùng isdigit((unsigned char)c)` |
| **21.14** | Không so sánh chuỗi kết thúc NUL bằng memcmp | `Dùng strcmp sau khi xác nhận cả hai chuỗi hợp lệ` |
| **21.15** | Hai con trỏ của memcpy, memmove, memcmp cần kiểu tương thích | `Chép giữa hai mảng uint16_t cùng kích thước` |
| **21.16** | Giới hạn kiểu phần tử khi dùng memcmp | `So sánh struct theo từng trường để bỏ qua padding` |
| **21.17** | Không để hàm chuỗi đọc hoặc ghi vượt biên | `Kiểm tra có NUL trong buffer trước strlen` |
| **21.18** | Truyền số byte hợp lệ cho hàm string.h | `Với hai mảng bằng nhau dùng memcpy(dst, src, sizeof dst)` |
| **21.19** | Xem kết quả localeconv, getenv, setlocale, strerror như dữ liệu const | `const char *s = strerror(err);` |
| **21.20** | Không tái dùng kết quả trỏ vào vùng nội bộ sau lần gọi kế tiếp cùng hàm | `Sao chép chuỗi lỗi trước lần strerror tiếp theo` |
| **21.21** | Không dùng system | `Gọi API thiết bị trực tiếp` |
| **21.22** | Đúng nhóm kiểu cho toán hạng macro tgmath | `Nếu rà mã cũ, tránh sqrt(true)` |
| **21.23** | Thống nhất kiểu chuẩn cho macro tgmath nhiều đối số | `Thay pow(x_float, y_double) bằng powf với hai đầu vào float phù hợp` |
| **21.24** | Không dùng bộ sinh số ngẫu nhiên stdlib | `Dùng dữ liệu kiểm thử cố định thay rand()` |
| **21.25** | Đồng bộ atomic theo thứ tự tuần tự nhất quán | `Dùng memory_order_seq_cst thay memory_order_relaxed` |
| **21.26** | Chỉ khóa có timeout trên mutex phù hợp | `Khởi tạo với mtx_timed trước mtx_timedlock` |

## 22. Tài nguyên, lỗi và luồng

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **22.1** | Giải phóng tài nguyên thư viện đã nhận trên mọi đường đi | `Nếu mở tệp thành công thì đóng cả trên nhánh lỗi` |
| **22.2** | Chỉ free vùng đã cấp phát hợp lệ | `Không free mảng cục bộ hoặc free lần hai` |
| **22.3** | Không mở cùng tệp đồng thời để đọc và ghi qua các stream khác nhau | `Đóng stream ghi trước khi mở stream đọc` |
| **22.4** | Không ghi vào stream chỉ đọc | `Không gọi fputs trên tệp mở bằng "r"` |
| **22.5** | Không giải tham chiếu FILE * | `Không đọc trường nội bộ qua fp->` |
| **22.6** | Không dùng lại con trỏ tệp sau khi đóng | `Sau fclose(fp) gán fp = NULL; trước khi dùng lại biến` |
| **22.7** | So EOF với giá trị trả về chưa biến đổi | `Giữ int c = fgetc(fp); rồi so c != EOF` |
| **22.8** | Xóa errno trước hàm có thể đặt lỗi | `errno = 0; trước strtol` |
| **22.9** | Kiểm tra errno sau hàm có thể đặt lỗi | `if (errno != 0) ngay sau strtol` |
| **22.10** | Chỉ kiểm tra errno khi hàm gần nhất có thể đặt nó | `Không chen Log() giữa strtol và kiểm tra errno` |
| **22.11** | Mỗi luồng chỉ join hoặc detach một lần | `Không gọi thrd_join sau thrd_detach` |
| **22.12** | Truy cập đối tượng luồng, đồng bộ và TLS qua API phù hợp | `Không sửa trường nội bộ của mtx_t` |
| **22.13** | Đảm bảo thời gian lưu trữ đủ dài cho đối tượng luồng, đồng bộ và TLS | `Đặt mutex dùng chung ở vùng static` |
| **22.14** | Khởi tạo đối tượng đồng bộ trước khi dùng | `Kiểm tra mtx_init thành công trước mtx_lock` |
| **22.15** | Chỉ hủy đồng bộ và khóa TLS sau khi các luồng sử dụng đã kết thúc | `Join worker trước mtx_destroy` |
| **22.16** | Luồng khóa phải tự mở khóa tường minh | `Task A mở khóa trước khi kết thúc` |
| **22.17** | Chỉ unlock hoặc chờ điều kiện khi đang sở hữu mutex | `Khóa thành công trước cnd_wait` |
| **22.18** | Không khóa lặp mutex không đệ quy | `Hàm con không khóa lại mtx_plain mà hàm cha đang giữ` |
| **22.19** | Một biến điều kiện gắn tối đa một mutex | `Mọi cnd_wait cho ready_cv đều dùng queue_lock` |
| **22.20** | Tạo khóa TLS trước khi dùng | `Kiểm tra tss_create thành công trước tss_set` |

## 23. Lựa chọn kiểu với _Generic trong C11

| Mã | Ý chính | Ví dụ hoặc cách xử lý |
|---|---|---|
| **23.1** | Ưu tiên đặt _Generic trong macro | `#define PICK(x) _Generic((x), int: 1, default: 0)` |
| **23.2** | Ngoài macro tránh tác dụng phụ tiềm ẩn ở biểu thức điều khiển | `Thay _Generic(i++, int: 1) bằng _Generic(i, int: 1)` |
| **23.3** | Có ít nhất một nhánh kiểu cụ thể | `Thêm int: 1 thay vì chỉ có default` |
| **23.4** | Dùng kiểu phù hợp cho nhánh | `Chọn int thay vì const int khi qualifier bị loại qua chuyển đổi` |
| **23.5** | Không dựa vào chuyển đổi con trỏ ngầm | `Truyền con trỏ đúng kiểu int * vào macro chọn int *` |
| **23.6** | Kiểu thiết yếu của biểu thức điều khiển phải khớp kiểu C | `Dùng biến uint8_t rõ kiểu thay cho biểu thức u8 + u8 bị promote` |
| **23.7** | Macro chỉ đánh giá đối số một lần | `Chọn hàm bằng _Generic rồi gọi hàm đã chọn với (x) một lần` |
| **23.8** | Đặt default đầu hoặc cuối | `_Generic((x), int: 1, float: 2, default: 0)` |
