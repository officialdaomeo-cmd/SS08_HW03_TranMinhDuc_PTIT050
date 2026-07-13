1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu
1. Naming không rõ nghĩa

Các tên biến quá ngắn và khó hiểu:

public double calc(List<Account> list, String branch, boolean activeOnly)
calc → không thể hiện rõ mục đích.
list → không mô tả nội dung.
a → tên biến quá ngắn.

Nên đổi thành:

calculateTotalBalance(...)
accounts
account
2. Deep Nested If (Arrow Code)

Code chứa nhiều tầng if lồng nhau:

if (list != null) {
    if (a != null) {
        if (a.getBranch().equals(branch)) {
            if (activeOnly) {
                if (a.getStatus().equals("ACTIVE")) {
                    ...
                }
            }
        }
    }
}

Vi phạm nguyên tắc:

Clean Code
KISS
Readability

Nên dùng:

Guard Clauses
Return Early
3. Magic String
"ACTIVE"

Hard-code trực tiếp.

Nên:

private static final String ACTIVE_STATUS = "ACTIVE";

hoặc dùng Enum.

4. Không tận dụng Java 17

Đang dùng vòng lặp truyền thống:

for (...)

Trong Java 17 nên dùng:

Stream API
5. Không Logging

Không có log:

log.info(...)
log.warn(...)
log.error(...)

Khó giám sát khi chạy Production.

6. Không thể hiện ý đồ Spring Service

Nếu chạy trong Spring Boot:

@Transactional(readOnly = true)

nên được sử dụng.

2. Refinement Chain
Vòng 1 — Robustness & Clean Code
Prompt 1
[Role]
Bạn là Senior Java Clean Code Reviewer.

[Task]
Refactor đoạn mã Java sau theo nguyên tắc Clean Code.

[Requirements]

1. Đổi tên biến và phương thức rõ nghĩa.
2. Loại bỏ cấu trúc if-else lồng nhau sâu.
3. Áp dụng Guard Clauses hoặc Return Early.
4. Giữ nguyên nghiệp vụ.
5. Không dùng Stream API ở bước này.
6. Giải thích các thay đổi.

[Code]

<dán mã nguồn LedgerBalanceCalculator hiện tại>

[Output Format]

### Clean Code Issues

### Refactored Code

### Explanation
Vòng 2 — Maintainability & OOP
Prompt 2
[Role]
Bạn là Java 17 Refactoring Specialist.

[Context]

Đây là phiên bản đã được refactor ở vòng 1.

[Task]

Tiếp tục cải tiến mã nguồn.

[Requirements]

1. Chuyển vòng lặp sang Java 17 Stream API.
2. Tối ưu khả năng bảo trì.
3. Tách điều kiện lọc rõ ràng.
4. Nếu class thuộc Spring Boot:
   - thêm @Service
   - thêm @Transactional(readOnly = true)
5. Không thêm logging ở bước này.
6. Giải thích lý do tối ưu.

[Output Format]

### Stream API Refactor

### Benefits

### Improved Code
Vòng 3 — Logging & Context Tuning
Prompt 3
[Role]
Bạn là Java Production Readiness Expert.

[Context]

Đây là phiên bản sau vòng 2.

[Task]

Nâng cấp mã nguồn lên mức Production-ready.

[Requirements]

1. Sử dụng Lombok @Slf4j.
2. Ghi log.info:
   - số lượng account được xử lý
   - tổng balance tính được
3. Giữ nguyên Stream API.
4. Giữ nguyên @Transactional(readOnly = true).
5. Tuân thủ Java 17.
6. Trả về mã nguồn hoàn chỉnh cuối cùng.

[Output Format]

### Production Improvements

### Final Production Code

### Logging Example
3. Minh chứng chạy thực tế (Kết quả cuối cùng sau vòng 3)
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateTotalBalance(
            List<Account> accounts,
            String branch,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("No accounts found for branch={}", branch);
            return 0;
        }

        long processedAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .count();

        double totalBalance = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> branch.equals(account.getBranch()))
                .filter(account -> account.getBalance() > 0)
                .filter(account ->
                        !activeOnly ||
                        ACTIVE_STATUS.equals(account.getStatus()))
                .mapToDouble(Account::getBalance)
                .sum();

        log.info(
                "Processed {} accounts for branch={}, totalBalance={}",
                processedAccounts,
                branch,
                totalBalance
        );

        return totalBalance;
    }
}
Ví dụ log khi chạy
INFO  LedgerBalanceCalculator
Processed 125 accounts for branch=HCM,
totalBalance=1850000000.0
