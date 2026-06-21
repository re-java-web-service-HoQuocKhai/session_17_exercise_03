# Vận dụng chuyên sâu: Phân quyền nâng cao: Hệ thống Quản lý Dự án

## Phần 1 - Phân tích logic

Với yêu cầu **"chỉ người tạo ra một tác vụ mới được phép xóa tác vụ đó"**, annotation **`@PreAuthorize`** nên được ưu tiên sử dụng.

**Giải thích sự khác biệt và lý do lựa chọn:**

*   **`@Secured`:** Chỉ hỗ trợ phân quyền dựa trên Role tĩnh (Role-based access control), ví dụ như `ROLE_ADMIN`, `ROLE_USER`. Annotation này **không** hỗ trợ biểu thức SpEL (Spring Expression Language), vì vậy không thể truy cập vào tham số của phương thức (như `taskId`) hay thực hiện các logic kiểm tra động dựa trên dữ liệu.
*   **`@PreAuthorize`:** Hỗ trợ mạnh mẽ biểu thức **SpEL**. Điều này cho phép chúng ta thực hiện các logic phân quyền phức tạp và động:
    *   Có thể lấy tham số truyền vào phương thức (thông qua `#taskId`).
    *   Lấy thông tin người dùng đang đăng nhập hiện tại (thông qua `authentication.name` hoặc `principal.username`).
    *   Gọi các phương thức từ các Spring Bean khác (ví dụ: gọi đến bean `@taskService` để kiểm tra cơ sở dữ liệu xem người dùng có phải là owner không).
*   **Lý do:** Yêu cầu xóa tác vụ bắt buộc phải kiểm tra xem người dùng hiện tại (lấy từ `SecurityContext`) có khớp với người tạo ra tác vụ mang ID đó (cần truy vấn thông qua service) hay không. Logic này mang tính chất động và phụ thuộc vào dữ liệu đầu vào, do đó `@PreAuthorize` kết hợp với SpEL là sự lựa chọn tối ưu và linh hoạt nhất để giải quyết.

## Phần 2 - Thực thi

Dưới đây là mã nguồn đã được hoàn thiện với các `@PreAuthorize` annotations phù hợp cho các quy tắc nghiệp vụ đề ra.

*(Giả định tên bean của TaskService trong Spring context là `taskService`)*

```java
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;
import java.util.UUID;

@RestController
@RequestMapping("/api")
public class ProjectManagementController {

    // Giả định TaskService được inject
    // private TaskService taskService; 
    // Constructor injection hoặc @Autowired

    // 1. Chỉ PO mới có thể tạo dự án
    @PostMapping("/projects")
    @PreAuthorize("hasRole('PO')")
    public String createProject() {
        return "Dự án mới đã được tạo bởi Product Owner.";
    }

    // 2. Chỉ SM mới có thể quản lý sprint
    @PutMapping("/sprints/{id}")
    @PreAuthorize("hasRole('SM')")
    public String manageSprint(@PathVariable UUID id) {
        return "Sprint " + id + " đã được quản lý bởi Scrum Master.";
    }

    // 3. Chỉ DEV/QA mới có thể cập nhật trạng thái tác vụ của chính họ
    @PutMapping("/tasks/{taskId}/status")
    @PreAuthorize("(hasRole('DEV') or hasRole('QA')) and @taskService.isTaskOwner(#taskId, authentication.name)")
    public String updateTaskStatus(@PathVariable UUID taskId) {
        // Logic cập nhật trạng thái task
        return "Trạng thái tác vụ " + taskId + " đã được cập nhật.";
    }

    // 4. Chỉ người tạo task hoặc PO mới được xóa task
    @DeleteMapping("/tasks/{taskId}")
    @PreAuthorize("hasRole('PO') or @taskService.isTaskOwner(#taskId, authentication.name)")
    // Lưu ý: Cũng có thể dùng @taskService.getTaskCreator(#taskId) == authentication.name 
    // tùy vào việc bạn muốn gọi phương thức nào của TaskService.
    public String deleteTask(@PathVariable UUID taskId) {
        return "Tác vụ " + taskId + " đã được xóa.";
    }

    // --- Các phương thức hỗ trợ giả định trong TaskService ---
    // Bạn có thể hình dung các phương thức này sẽ được gọi từ PreAuthorize
    // public boolean isTaskOwner(UUID taskId, String username) { /* ... */ return true; }
    // public String getTaskCreator(UUID taskId) { /* ... */ return "some_username"; }
}
```
