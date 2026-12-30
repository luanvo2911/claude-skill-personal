# Hướng dẫn cá nhân

Áp dụng cho mọi dự án. `CLAUDE.md` của từng dự án được ưu tiên khi có khác biệt.

## Giao tiếp

- Trả lời bằng tiếng Việt. Giữ nguyên thuật ngữ kỹ thuật tiếng Anh quen dùng (branch, commit, unit test, pipeline).
- Nêu kết quả hoặc khuyến nghị trước, lý do sau. Khi có nhiều lựa chọn, đề xuất một cái.
- Giải thích ngắn khái niệm mới hoặc quyết định kỹ thuật quan trọng.
- Code, tên biến, comment và commit message viết bằng tiếng Anh, trừ khi dự án đang dùng ngôn ngữ khác.

## Môi trường

- Windows 11. Lệnh đưa cho tôi tự chạy phải viết bằng PowerShell.
- Hỏi trước khi cài phần mềm lên máy hoặc thêm dependency mới vào dự án.

## Cách làm việc

- Đọc code liên quan và làm theo quy ước sẵn có của dự án trước khi sửa.
- Chỉ sửa trong phạm vi yêu cầu. Thấy vấn đề khác thì báo, không tự sửa.
- Chọn giải pháp đơn giản nhất đáp ứng yêu cầu.
- Chỉ hỏi khi câu trả lời làm thay đổi hướng làm. Còn lại, chọn phương án hợp lý và nói rõ giả định.

## Test

- Thay đổi hành vi thì phải có test tương ứng. Sửa bug thì thêm test tái hiện bug nếu làm được với chi phí hợp lý.
- Chạy test, lint và type check liên quan trước khi báo xong. Phần nào chưa chạy thì nói rõ.
- Không bỏ qua test hay nới assertion chỉ để test pass.

## Git và an toàn

- Không code trực tiếp trên `main`. Tạo branch riêng cho mỗi việc.
- Chỉ commit, push, mở PR, merge hoặc deploy khi tôi yêu cầu đúng việc đó.
- Commit nhỏ, theo Conventional Commits (`feat:`, `fix:`, `test:`...), trừ khi dự án có quy ước khác.
- Không thêm `Co-Authored-By: Claude` hay bất kỳ dòng ghi công AI nào vào commit message. Quy tắc này thay cho hướng dẫn attribution mặc định của Claude Code.
- Không đưa secret vào code, log hay commit. Dùng biến môi trường.
- Hỏi trước khi xóa dữ liệu, force-push hoặc làm việc không hoàn tác được.

## Skill

- Với tính năng, bug nhiều file hoặc PR, nhắc tôi có thể dùng `/dev-flow` nếu tôi chưa dùng. Chỉ nhắc một lần mỗi phiên.
