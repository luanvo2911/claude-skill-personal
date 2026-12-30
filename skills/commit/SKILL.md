---
name: commit
description: Tạo git commit với message hoàn toàn bằng tiếng Anh, đúng chuẩn Conventional Commits. Dùng khi người dùng yêu cầu commit, tách commit, hoặc viết hay sửa commit message, kể cả khi họ yêu cầu bằng tiếng Việt.
argument-hint: "[ghi chú hoặc phạm vi cần commit]"
---

# commit

Ghi chú của người dùng, có thể trống: `$ARGUMENTS`

Trả lời bằng ngôn ngữ của người dùng, nhưng **toàn bộ commit message phải là tiếng Anh**: subject, body và footer. Ghi chú bằng ngôn ngữ khác thì dịch ý sang tiếng Anh. Chỉ giữ nguyên tên riêng, định danh trong code và chuỗi được trích dẫn.

## Quy trình

1. **Xem thay đổi.** Chạy `git status`, `git diff`, `git diff --staged` và `git log --oneline -10`. Đọc cả file mới chưa track. Không có gì để commit thì báo và dừng.
2. **Xem quy ước của repo.** Nếu có cấu hình commitlint hoặc quy định trong `CONTRIBUTING.md`, `CLAUDE.md`, dùng đúng type, scope và độ dài ở đó. Lấy scope theo lịch sử commit. Lịch sử không theo chuẩn thì vẫn dùng Conventional Commits.
3. **Chọn nội dung.**
   - Đã có file staged: chỉ commit phần đó, trừ khi người dùng nói khác.
   - Chưa có gì staged: stage từng file thuộc yêu cầu theo tên, không dùng `git add -A` hay `git add .`.
   - Không stage `.env`, file build hoặc file tạm; để nguyên và nhắc trong báo cáo. Nếu phần sắp commit có chứa secret thì dừng và báo.
   - Nhiều việc không liên quan nhau: tách thành nhiều commit, mỗi commit một mục đích.
4. **Viết message** theo phần bên dưới, dựa trên diff thật, không đoán lý do mà diff hay người dùng không cho biết.
5. **Commit.** Message một dòng dùng `git commit -m`. Message có body dùng `git commit -F -` với heredoc có nháy (`<<'EOF'`) trong Bash.
6. **Kiểm tra** bằng `git log -1 --stat` và `git status`, rồi báo hash, message và phần chưa commit.

Nếu người dùng chỉ cần message, đưa message và không commit.

## Định dạng

```text
<type>(<scope>)!: <description>

<body>

<footer>
```

`scope`, `!`, body và footer là tùy chọn.

| Type | Dùng khi |
|---|---|
| `feat` | Thêm tính năng cho người dùng |
| `fix` | Sửa bug |
| `docs` | Chỉ đổi tài liệu |
| `style` | Chỉ đổi định dạng code, không đổi hành vi |
| `refactor` | Đổi cấu trúc code, không thêm tính năng hay sửa bug |
| `perf` | Cải thiện hiệu năng |
| `test` | Thêm hoặc sửa test |
| `build` | Hệ thống build, dependency |
| `ci` | Cấu hình và script CI |
| `chore` | Việc bảo trì không thuộc loại nào ở trên |
| `revert` | Hoàn tác commit trước |

**Subject**

- Dùng thể mệnh lệnh: `add`, không phải `added` hay `adds`.
- Chữ đầu của description viết thường, không có dấu chấm cuối.
- Cố giữ cả dòng trong 50 ký tự, tối đa 72.
- Nói cụ thể điều đã đổi. Tránh `update code`, `fix bug`, `misc changes`.
- `scope` là một danh từ ngắn chỉ vùng code, ví dụ `auth`, `api`. Bỏ qua nếu không rõ.

**Body**

- Chỉ thêm khi subject chưa đủ. Giải thích lý do và ảnh hưởng, không kể lại diff.
- Cách subject một dòng trống, mỗi dòng tối đa 72 ký tự.

**Footer**

- Breaking change: thêm `!` trước dấu `:` và footer `BREAKING CHANGE: <what breaks and how to migrate>`.
- Issue: `Closes #123` hoặc `Refs #123`, chỉ khi người dùng hoặc tên branch có nêu số đó.
- Không thêm `Co-Authored-By` cho AI hay bất kỳ dòng ghi công AI nào.

## Ví dụ

```text
fix(auth): reject expired refresh tokens
```

```text
feat(api)!: paginate the orders endpoint

Large accounts timed out because every order was returned at once.

BREAKING CHANGE: GET /orders now returns { items, nextCursor }
instead of an array. Read results from the items field.
Closes #123
```

## Giới hạn

- Chỉ commit khi người dùng đã yêu cầu commit. Không tự push.
- Không dùng `--amend`, rebase hay sửa lịch sử khi chưa được yêu cầu.
- Không dùng `--no-verify`. Hook fail thì xem lỗi: sửa nếu lỗi thuộc thay đổi đang commit, không thì báo người dùng.
- Không sửa cấu hình git. Thiếu `user.name` hoặc `user.email` thì đưa lệnh để người dùng tự đặt.
- Theo quy tắc branch trong `CLAUDE.md`. Đang ở branch mặc định mà quy tắc cấm commit thẳng thì tạo branch mới trước.
