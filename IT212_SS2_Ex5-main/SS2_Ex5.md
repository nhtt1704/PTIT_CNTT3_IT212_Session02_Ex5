# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

### 1. Ý đồ thiết kế quy trình 2 bước

Thiết kế quy trình 2 bước này áp dụng mô hình **"Maker - Checker" (Người tạo - Người duyệt)** nhằm khắc phục triệt để "Thiên kiến xác nhận" (Confirmation Bias) của AI. 
* **Bước 1 (Maker):** AI tập trung vào việc hiện thực hóa logic nghiệp vụ, đảm bảo code chạy được và đáp ứng các yêu cầu bề mặt. Tuy nhiên, AI ở bước này thường có xu hướng "lạc quan", bỏ qua các tình huống ngoại lệ phức tạp ở môi trường thực tế.
* **Bước 2 (Checker/Auditor):** AI bị ép vào một "nhân cách" khác – một kỹ sư bảo mật khó tính. Mục tiêu lúc này không phải là viết code, mà là "bẻ gãy" (break) đoạn code vừa viết để tìm ra lỗ hổng về bộ nhớ, múi giờ, hay định dạng. Việc tách bạch 2 luồng Prompt giúp hệ thống vận hành an toàn, sát thực tế chuẩn công nghiệp nhất.

---

### 2. Thiết kế Prompt

**Prompt sinh mã nguồn (Bước 1):**
> "Bạn là một Kỹ sư phần mềm Java (Java Backend Developer). Hãy viết cho tôi lớp `TicketValidator` có chứa phương thức `isValidTicket(String ticketCode)` để kiểm tra tính hợp lệ của vé xe khách. 
> Quy tắc:
> 1. Bắt đầu bằng 'BUS-'.
> 2. Theo sau là 2 ký tự chữ in hoa đại diện tỉnh thành.
> 3. Tiếp theo là dấu '-' và 6 chữ số theo định dạng 'YYMMDD'.
> 4. Ngày đi không được nằm trong quá khứ (phải >= ngày hiện tại).
> Yêu cầu: Viết code ngắn gọn. Xử lý các lỗi cơ bản như vé null, chuỗi rỗng, định dạng ngày sai (vd: 32/13). Trả về boolean."

**Prompt kiểm chứng độc lập (Bước 2):**
> "Bây giờ, hãy đóng vai trò là một Kỹ sư Kiểm thử phần mềm và Chuyên gia Bảo mật (QA & Security Auditor) cực kỳ khó tính. Dưới đây là mã nguồn `TicketValidator` vừa được sinh ra. 
> Nhiệm vụ của bạn là TÌM RA LỖ HỔNG. Hãy rà soát và phản biện mã nguồn này dựa trên các tiêu chí sau:
> 1. Xử lý chuỗi: Có nguy cơ xảy ra `StringIndexOutOfBoundsException` hay `NullPointerException` nếu cắt chuỗi không cẩn thận không?
> 2. Múi giờ (Timezone): Hệ thống vé xe hoạt động tại Việt Nam (GMT+7), nếu dùng ngày giờ mặc định của Server (có thể đặt tại Mỹ/Châu Âu) thì logic so sánh ngày (quá khứ/hiện tại) có bị sai lệch không?
> 3. Tính nghiêm ngặt (Strictness): Trình phân tích ngày tháng hiện tại có cho phép ngày 29/02 vào năm không nhuận (chế độ Lenient) trôi qua không?
> 
> Yêu cầu đầu ra: Chỉ ra các lỗi logic tiềm ẩn, giải thích tại sao nó nguy hiểm. Sau đó, viết lại toàn bộ mã nguồn Java tối ưu nhất, khắc phục tất cả các lỗi trên (Bắt buộc sử dụng `java.time.LocalDate` và ép múi giờ chuẩn)."

---

### 3. Minh chứng thực tế (Mô phỏng hội thoại với AI)

Dưới đây là biên bản chạy thử nghiệm quy trình 2 bước với AI:

**[USER - PROMPT BƯỚC 1]**
*(Gửi nội dung Prompt sinh mã nguồn)*

**[AI - PHẢN HỒI LẦN 1: MÃ NGUỒN CƠ BẢN]**
```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class TicketValidator {
    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        // Kiểm tra định dạng cơ bản bằng Regex
        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        // Lấy 6 số cuối làm ngày tháng
        String datePart = ticketCode.substring(ticketCode.length() - 6);
        
        try {
            DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyMMdd");
            LocalDate travelDate = LocalDate.parse(datePart, formatter);
            LocalDate currentDate = LocalDate.now();

            // Kiểm tra ngày đi không nằm trong quá khứ
            return !travelDate.isBefore(currentDate);
        } catch (DateTimeParseException e) {
            return false; // Lỗi ngày tháng không tồn tại
        }
    }
}

[AI - PHẢN HỒI LẦN 2: BÁO CÁO KIỂM TOÁN & MÃ NGUỒN TỐI ƯU]
Báo cáo kiểm duyệt lỗi (Auditing Report):

Lỗ hổng Múi giờ (Timezone Bug): Phương thức LocalDate.now() đang lấy múi giờ mặc định của hệ điều hành máy chủ (Server). Nếu server đặt tại Mỹ (chậm hơn VN nửa ngày), một mã vé hợp lệ xuất phát vào ngày hôm nay tại Việt Nam có thể bị đánh giá sai thành "vé của ngày mai" hoặc ngược lại (vé hôm qua bị xem là hôm nay). Điều này là tối kỵ trong thương mại điện tử.

Lỗ hổng Định dạng ngày (Lenient Parsing Bug): DateTimeFormatter.ofPattern("yyMMdd") mặc định chạy ở chế độ SMART. Nó có thể tự động làm tròn các ngày không hợp lệ ở biên, dẫn đến lọt lưới một số mã vé sai cấu trúc logic nếu không set ResolverStyle.STRICT.

Mã nguồn Tối ưu (Final Refactored Code):

Java
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;

public class TicketValidator {
    
    // Ép cứng định dạng nghiêm ngặt (STRICT) để chặn các ngày ảo như 29/02 năm không nhuận
    private static final DateTimeFormatter STRICT_FORMATTER = DateTimeFormatter
            .ofPattern("uuMMdd") // 'uu' chuẩn hơn 'yy' trong ResolverStyle.STRICT
            .withResolverStyle(ResolverStyle.STRICT);

    // Xác định rõ múi giờ nghiệp vụ (Việt Nam) thay vì phụ thuộc vào Server
    private static final ZoneId VN_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");

    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        // Regex đảm bảo tuyệt đối cấu trúc chuỗi trước khi cắt
        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        String datePart = ticketCode.substring(ticketCode.length() - 6);
        
        try {
            LocalDate travelDate = LocalDate.parse(datePart, STRICT_FORMATTER);
            LocalDate currentDate = LocalDate.now(VN_ZONE); // Lấy ngày chuẩn theo VN

            // Ngày đi >= Ngày hiện tại
            return !travelDate.isBefore(currentDate);
        } catch (DateTimeParseException e) {
            return false;
        }
    }
}