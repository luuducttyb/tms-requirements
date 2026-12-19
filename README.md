# TMS - Hệ thống Quản lý Đào tạo (ICTU)
## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)
## Cấu trúc quản lý yêu cầu
### Phân cấp yêu cầu
- **NEED** → Milestone (vd: NEED-01: Tự động hóa đăng ký môn)
- **FEAT** → Label `feature` + Epic issue
- **UC** → Issue với label `use-case`
- **SUPL** → Issue với label `non-functional`
  
 ### Trạng thái yêu cầu
| Cột Projects | Ý nghĩa |
|-------------|---------|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có acceptance criteria |
| In Development | Developer đang code |
| In Review | QA đang test |
| Done | Đã hoàn thành, đã merge |
### Traceability
- Mỗi UC issue chứa task list liên kết đến FEAT và NEED tương ứng.
- Mỗi PR (Pull Request) phải mention ít nhất 1 issue.
### Liên kết nhanh
- [Kanban Board](https://github.com/.../projects/1)
- [Issue Templates](https://github.com/.../issues/new/choose)
