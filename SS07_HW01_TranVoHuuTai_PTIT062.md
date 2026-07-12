# BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

## 1. Đáp án lựa chọn
**Phương án tối ưu nhất là Phương án B**.

## 2. Phân tích chi tiết lý do chọn Phương án B
Phương án B tuân thủ hoàn hảo các cấu phần kỹ thuật của một Prompt chuẩn mực và áp dụng được kỹ thuật Chain-of-Thought (CoT) hiệu quả:

*   **Role (Vai trò)**: Đặt AI vào vị trí "Java Tech Lead", thiết lập tư duy ở mức chuyên gia, chú trọng vào chất lượng code và best practices.
*   **Task & Context (Nhiệm vụ & Ngữ cảnh)**: Định nghĩa rõ ràng Input (Chuỗi XML với các nút `<id>, <amount>, <status>`) và Output (trả về đối tượng `List<TransactionDTO>`). Việc khai báo rõ `TransactionDTO` là Java record giúp AI sinh code hiện đại (Java 14+), ngắn gọn thay vì class POJO truyền thống lồng kềnh.
*   **Constraints (Ràng buộc logic)**: Bắt buộc sử dụng công nghệ cụ thể (DOM/SAX), quy định rất rõ điều kiện biên (`amount > 0`, `id` không null/rỗng) và hành động khi vi phạm (ném `InvalidTransactionException`, xử lý `XMLStreamException`). Điều này loại bỏ hoàn toàn suy đoán của AI.
*   **Kỹ thuật Dry-run CoT**: Bằng cách yêu cầu AI "Đừng viết code ngay lập tức" mà phải phác thảo (Pseudocode) và "Chạy thử bằng tay" (Dry-run) một lỗi điển hình (thiếu thẻ `</id>`), chúng ta ép mô hình ngôn ngữ phải lập luận qua các bước xử lý lỗi trước khi sinh code. Điều này ngăn chặn tình trạng "nhắm mắt viết code" sinh ra bẫy logic (hallucination).

## 3. Phân tích lý do loại trừ các phương án còn lại
*   **Phương án A**: Quá sơ sài và vắn tắt. Prompt không mô tả cấu trúc input/output, không nhắc đến quy tắc kiểm duyệt (amount, id), không chỉ định loại Exception. Khi thực thi, AI sẽ tự bịa ra (hallucinate) các thẻ XML, tự định nghĩa cấu trúc dữ liệu theo ý muốn, và cách bắt lỗi sẽ rất chung chung, không sát với yêu cầu thực tế của dự án tài chính.
*   **Phương án C**: Vi phạm nguyên tắc tập trung vào mục tiêu (Over-engineering). Đề bài chỉ yêu cầu viết hàm phân tích chuỗi, nhưng prompt lại đưa vào những công nghệ không cần thiết và phức tạp hóa (Java Stream API song song, Spring XML, lưu thẳng database). Điều này không chỉ dẫn AI đi chệch hướng bài toán mà còn tiềm ẩn rủi ro về thread-safety và performance khi dùng stream song song với dữ liệu nhỏ/XML parsing.

## 4. Mã nguồn Java hoàn chỉnh
*(Dựa trên kết quả do AI sinh ra từ Phương án B)*

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    // Định nghĩa Record như yêu cầu
    public record TransactionDTO(String id, double amount, String status) {}

    // Ngoại lệ tùy chỉnh
    public static class InvalidTransactionException extends RuntimeException {
        public InvalidTransactionException(String message) {
            super(message);
        }
        
        public InvalidTransactionException(String message, Throwable cause) {
            super(message, cause);
        }
    }

    public List<TransactionDTO> parseTransactions(String xmlData) {
        List<TransactionDTO> transactions = new ArrayList<>();
        
        if (xmlData == null || xmlData.trim().isEmpty()) {
            return transactions;
        }

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            // Ngăn chặn các cuộc tấn công XXE (XML External Entity)
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            
            DocumentBuilder builder = factory.newDocumentBuilder();
            Document document = builder.parse(new InputSource(new StringReader(xmlData)));
            document.getDocumentElement().normalize();

            NodeList nList = document.getElementsByTagName("transaction");

            for (int i = 0; i < nList.getLength(); i++) {
                Node node = nList.item(i);
                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element element = (Element) node;

                    // Lấy dữ liệu an toàn
                    String id = getTagValue("id", element);
                    String amountStr = getTagValue("amount", element);
                    String status = getTagValue("status", element);

                    // 1. Kiểm duyệt dữ liệu biên: ID không được null hoặc rỗng
                    if (id == null || id.trim().isEmpty()) {
                        throw new InvalidTransactionException("Validation failed: Transaction 'id' is null or empty.");
                    }

                    // 2. Kiểm duyệt dữ liệu biên: Amount phải lớn hơn 0
                    double amount;
                    try {
                        amount = Double.parseDouble(amountStr);
                    } catch (NumberFormatException | NullPointerException e) {
                        throw new InvalidTransactionException("Validation failed: Invalid format for 'amount'. ID: " + id);
                    }

                    if (amount <= 0) {
                        throw new InvalidTransactionException("Validation failed: 'amount' must be greater than 0. ID: " + id);
                    }

                    // Mapping thành công
                    transactions.add(new TransactionDTO(id, amount, status));
                }
            }
        } catch (InvalidTransactionException e) {
            throw e; // Ném lại các lỗi nghiệp vụ đã bắt ở trên
        } catch (Exception e) {
            // Xử lý bắt các lỗi cấu hình, cú pháp XML (như thiếu thẻ đóng </id>)
            throw new InvalidTransactionException("XML format error: Failed to parse XML stream securely.", e);
        }
        
        return transactions;
    }

    private String getTagValue(String tag, Element element) {
        NodeList nodeList = element.getElementsByTagName(tag);
        if (nodeList != null && nodeList.getLength() > 0) {
            Node node = nodeList.item(0).getChildNodes().item(0);
            return node != null ? node.getNodeValue() : null;
        }
        return null;
    }
}
```
