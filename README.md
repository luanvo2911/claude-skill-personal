# Claude Code cá nhân

Cấu hình, skill và danh sách plugin tôi dùng với Claude Code trên Windows.

| File | Nội dung |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Hướng dẫn cá nhân áp dụng cho mọi dự án |
| [skills/dev-flow/SKILL.md](skills/dev-flow/SKILL.md) | Skill `/dev-flow`: điều phối thiết kế, code, test, review, CI/CD và PR |
| [skills/commit/SKILL.md](skills/commit/SKILL.md) | Skill `/commit`: tạo commit bằng tiếng Anh theo Conventional Commits |

## Cài đặt

Cần có sẵn Git và Claude Code (app desktop hoặc CLI). Các lệnh `powershell` chạy trong PowerShell, các lệnh `/plugin` gõ trong Claude Code.

### 1. Phần mềm

```powershell
winget install -e --id OpenJS.NodeJS.LTS
winget install -e --id GitHub.cli
```

Mở terminal mới rồi đăng nhập GitHub:

```powershell
gh auth login
```

Thoát hẳn và mở lại Claude Code để nhận Node.js.

### 2. CLAUDE.md và skill

Các lệnh `Copy-Item` ghi đè `CLAUDE.md` cá nhân và hai skill `dev-flow`, `commit` đang có trên máy.

```powershell
git clone https://github.com/luanvo2911/claude-skill-personal.git
cd claude-skill-personal
New-Item -ItemType Directory -Force "$HOME\.claude\skills\dev-flow", "$HOME\.claude\skills\commit" | Out-Null
Copy-Item .\CLAUDE.md "$HOME\.claude\CLAUDE.md" -Force
Copy-Item .\skills\dev-flow\SKILL.md "$HOME\.claude\skills\dev-flow\SKILL.md" -Force
Copy-Item .\skills\commit\SKILL.md "$HOME\.claude\skills\commit\SKILL.md" -Force
```

Cài thêm hai skill GitHub từ nguồn gốc, cần đã chạy `gh auth login`:

```powershell
gh skill install cli/cli skills/gh --agent claude-code --scope user
gh skill install github/awesome-copilot skills/github-release --agent claude-code --scope user
```

### 3. Plugin

Gõ từng lệnh. `anthropic-plugin-directory` có sẵn nên không cần thêm marketplace.

```text
/plugin marketplace add cursor/plugins
/plugin marketplace add neondatabase/agent-skills
/plugin marketplace add firebase/agent-skills
/plugin marketplace add mankidev/antialgorithm

/plugin install pstack@cursor-plugins
/plugin install pr-review-toolkit@anthropic-plugin-directory
/plugin install playwright@anthropic-plugin-directory
/plugin install platform-ci-cd@anthropic-plugin-directory
/plugin install frontend-design@anthropic-plugin-directory
/plugin install design@anthropic-plugin-directory
/plugin install antialgorithm@antialgorithm
/plugin install neon-postgres@neon
/plugin install firebase@firebase

/plugin disable neon-postgres@neon
/plugin disable firebase@firebase
```

Hai lệnh cuối tắt Neon và Firebase ở cấp toàn máy để đỡ tốn token. Xem [cách bật trong từng dự án](#bật-neon-hoặc-firebase-trong-một-dự-án).

Nếu dùng CLI, có thể chạy trong terminal bằng cách thay `/plugin` bằng `claude plugin`.

### 4. Tắt dòng ghi công của Claude

Thêm khối `attribution` vào object ngoài cùng của `~/.claude/settings.json`, giữ nguyên các mục đang có:

```json
{
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  }
}
```

- `commit`, `pr`: bỏ dòng ghi công trong commit và mô tả PR.
- `sessionUrl`: bỏ link phiên claude.ai khi dùng phiên web hoặc Remote Control.

Phiên cloud không đọc file này. Nếu dùng cloud, thêm cùng khối vào `.claude/settings.json` trong repo của dự án.

### 5. Kiểm tra

Mở phiên mới, gõ `/dev-flow` và `/commit`, xem hai lệnh có hiện trong danh sách gợi ý không. Figma cần đăng nhập ở lần dùng đầu.

## Dùng `/dev-flow`

Đặt lệnh ở đầu tin nhắn, viết yêu cầu ngay sau đó:

```text
/dev-flow build thêm chức năng đăng nhập bằng Google

- Dùng thư viện auth đang có
- Có integration test cho trường hợp token hết hạn
```

| Lệnh | Việc |
|---|---|
| `/dev-flow <yêu cầu>` | Cả quy trình |
| `/dev-flow plan <yêu cầu>` | Thiết kế, không sửa code |
| `/dev-flow build <yêu cầu>` | Thiết kế, code và test |
| `/dev-flow test <yêu cầu>` | Unit, integration, E2E test |
| `/dev-flow review` | Review, chỉ báo cáo |
| `/dev-flow ci` | Tạo hoặc sửa pipeline |
| `/dev-flow pr` | Review, sửa lỗi rồi chuẩn bị PR |

Skill chỉ chạy khi gõ lệnh, và chỉ commit, push hoặc mở PR khi được yêu cầu.

## Dùng `/commit`

```text
/commit
/commit chỉ commit phần đăng nhập
```

Message luôn bằng tiếng Anh, kể cả khi yêu cầu bằng tiếng Việt. Claude cũng tự dùng skill này khi được yêu cầu commit. Skill không tự push.

## Skill GitHub

Hai skill này không lưu trong repo. Cả hai cần GitHub CLI đã đăng nhập.

| Skill | Vai trò | Cách dùng |
|---|---|---|
| [gh](https://github.com/cli/cli/tree/trunk/skills/gh) | Issue, PR, tìm kiếm, discussion, GitHub API | Yêu cầu bình thường, ví dụ "liệt kê issue đang mở" |
| [github-release](https://github.com/github/awesome-copilot/tree/main/skills/github-release) | Chọn version, viết changelog, mở PR release | Gõ `/github-release` trong repo cần phát hành |

`github-release` hỏi duyệt version và changelog, sau đó tự push branch và mở PR. Tạo tag và publish release vẫn làm bằng tay.

Cập nhật bằng `gh skill update`.

## Plugin đang dùng

Cập nhật: 2026-12-31.

| Plugin | Vai trò | `/dev-flow` dùng | Cần thêm |
|---|---|---|---|
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) | Thiết kế, sửa bug, TDD, review sâu | Có | |
| [pr-review-toolkit](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit) | Agent review test, xử lý lỗi, kiểu dữ liệu, comment | Có | |
| [playwright](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/playwright) | Điều khiển trình duyệt, kiểm tra luồng web | Có | Node.js |
| [platform-ci-cd](https://github.com/nitinjain999/platform-skills) | Viết, debug và kiểm tra bảo mật GitHub Actions, GitLab CI | Có | |
| [frontend-design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) | Định hướng thẩm mỹ, màu, font và bố cục khi dựng giao diện | Có | |
| [design](https://github.com/anthropics/knowledge-work-plugins/tree/main/design) | Góp ý thiết kế, kiểm tra accessibility, microcopy, design system | Có | |
| [antialgorithm](https://github.com/mankidev/antialgorithm) | Tránh ý tưởng rập khuôn khi đặt tên, viết slogan, làm poster, landing page | Không | Python 3; kiểm tra SVG cần thêm Pillow và CairoSVG |
| [neon-postgres](https://github.com/neondatabase/agent-skills) | Postgres, auth, storage, functions trên Neon | Không | Bật theo dự án, đăng nhập Neon |
| [firebase](https://github.com/firebase/agent-skills) | Auth, Firestore, Hosting và các dịch vụ Firebase | Không | Bật theo dự án, Node.js, đăng nhập Firebase |

`design` khai báo sẵn MCP server cho Slack, Linear, Asana, Atlassian, Intercom và vài dịch vụ khác. Các skill chạy được mà không cần đăng nhập chúng. Hai server Gmail và Google Calendar luôn báo lỗi kết nối vì plugin để trống địa chỉ, có thể bỏ qua.

Với app và trang quản trị, dùng `frontend-design`. `antialgorithm` cố tình tránh bố cục quen thuộc nên hợp hơn với landing page, thương hiệu và poster.

Plugin đồng bộ từ tài khoản claude.ai, bật ở phần cài đặt plugin của claude.ai thay vì bằng lệnh:

- **figma**: đọc và tạo thiết kế Figma, chuyển thiết kế thành code. Cần đăng nhập Figma.
- **game-ui-design**: thiết kế giao diện game.

Mỗi plugin đang bật đều tốn thêm token ở mọi phiên, nên chỉ bật ở cấp toàn máy những plugin dùng thường xuyên.

### Bật Neon hoặc Firebase trong một dự án

Thêm vào `.claude/settings.local.json` của dự án, chỉ giữ dòng cần dùng, rồi mở phiên mới:

```json
{
  "enabledPlugins": {
    "neon-postgres@neon": true,
    "firebase@firebase": true
  }
}
```

Nếu file đã có nội dung, gộp thêm phần `enabledPlugins`, không ghi đè.

### Quản lý plugin

Chạy trong terminal, cần Claude Code CLI:

```text
claude plugin update <plugin>@<marketplace>
claude plugin disable <plugin>@<marketplace>
claude plugin uninstall <plugin>@<marketplace>
```

## Cập nhật repo

Claude Code đọc bản trong `~/.claude`, không đọc trực tiếp repo này, và hai bên không tự đồng bộ.

- **Sửa trong repo:** chạy lại các lệnh `Copy-Item` ở bước 2 để áp dụng.
- **Sửa trong `~/.claude`:** chép ngược về repo rồi commit:

```powershell
Copy-Item "$HOME\.claude\CLAUDE.md" .\CLAUDE.md -Force
Copy-Item "$HOME\.claude\skills\dev-flow\SKILL.md" .\skills\dev-flow\SKILL.md -Force
Copy-Item "$HOME\.claude\skills\commit\SKILL.md" .\skills\commit\SKILL.md -Force
```

Repo này công khai: không đưa secret hoặc thông tin riêng tư vào các file.
