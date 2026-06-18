1. Nguyên lý sinh lỗi ảo giác (Hallucination) của AI
Cơ chế hoạt động: AI hoạt động dựa trên mô hình xác suất từ ngữ (LLM). Khi nhận được một câu hỏi có tính định hướng sẵn ("mớm mồi"), AI sẽ ưu tiên tối ưu hóa việc trả lời theo mong muốn của người dùng thay vì kiểm tra tính xác thực.

Nguyên nhân sinh lỗi: Khi kỹ sư khẳng định phương thức StringUtils.hasSpecialCharacters() tồn tại, AI bị rơi vào bẫy "bảo sao nghe vậy". Nó sẽ tự động suy diễn cú pháp, bịa ra logic xung quanh phương thức không có thật này để khớp với ngữ cảnh được yêu cầu, dẫn đến sinh mã nguồn lỗi (Compile Error).

2. Thiết kế Prompt tối ưu mới
Hãy đóng vai trò là một chuyên gia lập trình Java. Tôi cần bạn viết một hàm kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không. 

Yêu cầu nghiêm ngặt:
1. Chỉ sử dụng các API chính thức, đã được kiểm chứng của thư viện chuẩn Java (như Regex/Pattern) hoặc thư viện phổ biến (như Apache Commons Lang). 
2. Tuyệt đối không tự bịa ra các hàm không tồn tại.
3. Hãy giải thích ngắn gọn cơ sở hoặc dẫn nguồn tài liệu chính thống (tên lớp, phiên bản thư viện hoặc cơ chế) để chứng minh giải pháp của bạn thực sự tồn tại và hoạt động được.

3. Đoạn mã nguồn Java (Sinh bởi Prompt tối ưu)
import java.util.regex.Pattern;

public class StringUtils {

    // Định nghĩa Pattern chứa các ký tự đặc biệt (Regex loại trừ chữ cái và chữ số)
    private static final Pattern SPECIAL_CHAR_PATTERN = Pattern.getPattern("[^a-zA-Z0-9 ]");

    /**
     * Kiểm tra chuỗi có chứa ký tự đặc biệt hay không.
     * Cơ sở chứng minh: Sử dụng bộ thư viện chuẩn java.util.regex (Thư viện JDK chính thức).
     */
    public static boolean hasSpecialCharacters(String text) {
        if (text == null || text.isEmpty()) {
            return false;
        }
        // Matcher sẽ tìm kiếm xem có bất kỳ ký tự nào khớp với Pattern regex hay không
        return SPECIAL_CHAR_PATTERN.matcher(text).find();
    }
}