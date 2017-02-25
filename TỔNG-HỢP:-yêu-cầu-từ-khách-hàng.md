> Thống nhất cách thực hiện sao cho hiệu quả

### Cách bước thực hiện
#### 1. Init git (hoặc clone từ .git đã tổng hợp trước đó)
#### 2. Commit theo từng tính năng càng chi tiết càng tốt
 - gom những file liên quan 
 - message ghi chú trong commit chính là tóm lượt tính năng
 - lưu ý cái commitId để tiện trao đổi sau này

#### 3. sau khi commit đầy đủ, push lên github hoặc gitlab 
 - quy định: `/ten-du-an/Tasks.git`, ví dụ https://gitlab.com/eic-document/Tasks.git
 - chia sẻ cho bạn BA khác để bổ sung tiếp, quay lại bước 1

#### 4. Tạo Issue cho từng tính năng
   - mô tả càng chi tiết đầy đủ càng tốt 
   - đính kèm commitId bên trên để tiện truy cập  tài liệu  khách hàng gửi, 
   - hoặc thông tin đã ghi chú lại khi khảo sát
- có thể liên kết các issues tính năng liên quan, hoặc gom lại nhiều issues thành tính năng lớn hơn
- Nếu sau này yêu cầu cho tính năng bị thay đổi, thì commit lên bản khác, và cập nhật commitID  
vào issue này.

#### 5. Thông báo cho (Project) Manager về các tính năng đã tổng hợp

- Lặp lại quá trình này khi có yêu cầu bổ sung hoặc điều chỉnh