# Tổng hợp Chức năng & Hướng dẫn Sử dụng các Plugin đã cài

Tài liệu này tổng hợp đầy đủ tính năng và cách sử dụng **5 plugin** đang được cài đặt trong hệ thống Antigravity (`C:\Users\Manh Luu\.gemini\config\plugins`):

| STT | Plugin | Phiên bản | Tác giả | Vai trò chính |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **`agent-skills`** | `0.6.19` | Addy Osmani | Quy trình kỹ thuật phần mềm chuẩn production (từ lên spec đến ship) + 5 agent chuyên gia |
| 2 | **`superpowers`** | `7.0.2-agy` | Jesse Vincent | Bộ kỹ năng kỷ luật lập trình (brainstorm, lập kế hoạch, TDD, debug hệ thống, subagent) |
| 3 | **`agy-fast`** | `0.3.5` | inkwhite | Tăng tốc độ phản hồi & tiết kiệm token/quota qua MCP gộp lệnh (`batch_search`, `apply_edits`, `run_checks`...) |
| 4 | **`graphify`** | `0.9.130` | Graphify Labs | Biến codebase, tài liệu, PDF, ảnh, video thành Knowledge Graph có thể truy vấn qua CLI & MCP |
| 5 | **`ui-ux-pro-max`** | `2.15.0` | nextlevelbuilder | Hệ thống tư vấn & sinh Design System UI/UX (80 styles, 194 palettes, 74 font pairings, 23 stacks) |

---

## Mục lục

1. [agent-skills — Quy trình kỹ thuật phần mềm toàn diện](#1-agent-skills--quy-trình-kỹ-thuật-phần-mềm-toàn-diện)
2. [superpowers — Kỷ luật lập trình & Điều phối Subagent](#2-superpowers--kỷ-luật-lập-trình--điều-phối-subagent)
3. [agy-fast — Tăng tốc Antigravity & Tiết kiệm Token](#3-agy-fast--tăng-tốc-antigravity--tiết-kiệm-token)
4. [graphify — Knowledge Graph cho Codebase & Tài liệu](#4-graphify--knowledge-graph-cho-codebase--tài-liệu)
5. [ui-ux-pro-max — Thiết kế UI/UX & Sinh Design System](#5-ui-ux-pro-max--thiết-kế-uiux--sinh-design-system)
6. [Mẹo kết hợp các Plugin hiệu quả](#6-mẹo-kết-hợp-các-plugin-hiệu-quả)

---

## 1. `agent-skills` — Quy trình kỹ thuật phần mềm toàn diện

**Mô tả:** Bộ kỹ năng (26 skills), 5 agent chuyên gia (personas) và 7 checklist chuẩn mực giúp AI coding agent tuân thủ quy trình kỹ thuật chuẩn production qua 6 giai đoạn: **Define → Plan → Build → Verify → Review → Ship**.

### 1.1. Danh sách 26 Skills theo từng giai đoạn

| Giai đoạn | Tên Skill | Chức năng chính |
| :--- | :--- | :--- |
| **Meta** | `using-agent-skills` | Định tuyến yêu cầu vào đúng skill phù hợp và áp dụng quy tắc vận hành chung |
| **Define** | `interview-me` | Phỏng vấn từng câu một để khai thác đúng nhu cầu thật (~95% độ tự tin) trước khi code |
| | `idea-refine` | Tư duy phân kỳ/hội tụ để biến ý tưởng mơ hồ thành đề xuất rõ ràng |
| | `spec-driven-development` | Viết PRD/Spec (mục tiêu, cấu trúc, code style, testing, ranh giới) trước khi lập trình |
| | `constraint-driven-development` | Thiết lập thanh chất lượng (`CONSTRAINTS.md`) và ngăn agent lách luật (bỏ test, thêm `@ts-ignore`) |
| **Plan** | `planning-and-task-breakdown` | Chia nhỏ spec thành các task nguyên tử, có tiêu chí nghiệm thu và thứ tự phụ thuộc |
| **Build** | `incremental-implementation` | Triển khai từng lát cắt mỏng (vertical slice): code → test → verify → commit |
| | `test-driven-development` | Quy trình Red-Green-Refactor, tháp test (80/15/5), DAMP over DRY |
| | `context-engineering` | Tối ưu ngữ cảnh cho agent (rules files, context packing, MCP) |
| | `source-driven-development` | Đối chiếu tài liệu chính thức của framework/thư viện trước khi viết code |
| | `doubt-driven-development` | Tự phản biện đối kháng (CLAIM → EXTRACT → DOUBT → RECONCILE) cho quyết định quan trọng |
| | `frontend-ui-engineering` | Kiến trúc component, responsive, quản lý state và WCAG 2.1 AA |
| | `api-and-interface-design` | Thiết kế API theo hợp đồng (contract-first), chuẩn hóa lỗi và validate biên |
| **Verify** | `browser-testing-with-devtools` | Kiểm thử DOM, console, network, hiệu năng qua Chrome DevTools MCP |
| | `debugging-and-error-recovery` | Điều tra lỗi 5 bước: tái hiện → khoanh vùng → thu gọn → sửa → thêm test bảo vệ |
| **Review** | `code-review-and-quality` | Review 5 trục, chia nhỏ thay đổi (~100 dòng), gắn nhãn mức độ nghiêm trọng |
| | `code-simplification` | Giảm độ phức tạp/nesting mà giữ nguyên hành vi (Chesterton's Fence, Rule of 500) |
| | `security-and-hardening` | Phòng chống OWASP Top 10, bảo mật auth, secrets, kiểm tra dependency |
| | `performance-optimization` | Đo trước khi tối ưu: Core Web Vitals, profiling, phân tích bundle, sửa N+1 query |
| | `accessibility-engineering` | Kiểm tra chuẩn WCAG 2.2 AA (axe-core, pa11y, keyboard nav, screen reader) |
| **Ship** | `git-workflow-and-versioning` | Trunk-based development, atomic commit, tách commit sạch sẽ |
| | `ci-cd-and-automation` | Thiết lập CI/CD, quality gates, feature flags |
| | `deprecation-and-migration` | Ngừng hỗ trợ API/code cũ, migration database an toàn (expand/contract) |
| | `documentation-and-adrs` | Viết Architecture Decision Records (ADR), cập nhật docs đồng bộ với code |
| | `observability-and-instrumentation` | Thêm structured logging, RED metrics, OpenTelemetry tracing, cảnh báo |
| | `shipping-and-launch` | Checklist trước khi deploy production, staged rollout, kế hoạch rollback |

### 1.2. 5 Agent Chuyên gia (Subagents)

Có thể được hệ thống gọi tự động hoặc bạn yêu cầu trực tiếp trong prompt:
- **`code-reviewer`**: Senior Staff Engineer review code theo 5 trục (đúng đắn, dễ đọc, kiến trúc, bảo mật, hiệu năng).
- **`test-engineer`**: Chuyên gia QA thiết kế test suite, viết test và đánh giá độ phủ.
- **`security-auditor`**: Kỹ sư bảo mật quét lỗ hổng, threat modeling, kiểm tra OWASP.
- **`web-performance-auditor`**: Chuyên gia hiệu năng web kiểm tra Core Web Vitals (Quick/Deep mode).
- **`accessibility-auditor`**: Kỹ sư Accessibility kiểm tra WCAG 2.2 AA và độ tương phản.

### 1.3. Cách sử dụng

- **Kích hoạt tự động:** Chỉ cần mô tả đúng công việc (ví dụ: *"Review đoạn diff này trước khi merge"*, *"Audit bảo mật cho luồng login"*, *"Viết spec cho tính năng thanh toán"*), agent sẽ tự đọc `SKILL.md` tương ứng.
- **Gọi trực tiếp theo tên skill / yêu cầu:**
  - *"Dùng skill `interview-me` để hỏi rõ yêu cầu tính năng mới."*
  - *"Dùng `code-reviewer` kiểm tra các file vừa sửa."*
  - *"Chạy quy trình `constraint-driven-development` để lập `CONSTRAINTS.md` cho repo."*
  - *"Tách các thay đổi hiện tại thành các atomic commit bằng `git-workflow-and-versioning`."*

---

## 2. `superpowers` — Kỷ luật lập trình & Điều phối Subagent

**Mô tả:** Bộ 15 skills tập trung vào kỷ luật tư duy kỹ thuật, lập kế hoạch chặt chẽ, thực thi song song bằng subagent/worktree và bắt buộc xác minh bằng kết quả thực tế trước khi kết luận hoàn thành.

### 2.1. Danh sách 15 Skills

| Nhóm | Tên Skill | Chức năng chính |
| :--- | :--- | :--- |
| **Khởi tạo** | `using-superpowers` | Quy tắc nền tảng: luôn kiểm tra và kích hoạt skill phù hợp trước mọi phản hồi |
| **Thiết kế & Kế hoạch** | `brainstorming` | Bắt buộc chạy trước khi tạo tính năng/component mới để chốt ý tưởng & thiết kế |
| | `writing-plans` | Viết kế hoạch triển khai chi tiết từng bước trước khi đụng vào code |
| | `executing-plans` | Thực thi kế hoạch từng bước ngay trong phiên hiện tại |
| **Làm việc song song & Git** | `subagent-driven-development` | Giao từng task độc lập trong kế hoạch cho subagent xử lý |
| | `dispatching-parallel-agents` | Điều phối ≥2 tác vụ độc lập chạy song song khi không chia sẻ state |
| | `using-git-worktrees` | Tạo workspace cô lập (git worktree) cho tính năng mới |
| | `finishing-a-development-branch` | Hướng dẫn chốt nhánh sau khi code & test xong (merge, PR, hoặc dọn dẹp) |
| **Chất lượng & Debug** | `test-driven-development` | Viết failing test trước, viết code tối thiểu để pass, rồi refactor |
| | `systematic-debugging` | Điều tra nguyên nhân gốc rễ trước khi đề xuất bản vá |
| | `verification-before-completion` | Bắt buộc chạy lệnh kiểm tra (test/build/typecheck) và đọc output thật trước khi báo "xong" |
| **Code Review** | `requesting-code-review` | Yêu cầu review sau khi hoàn thành task hoặc trước khi merge |
| | `receiving-code-review` | Tiếp nhận góp ý review có phản biện kỹ thuật, kiểm chứng trước khi sửa |
| **Mở rộng & Gỡ lỗi Skill** | `writing-skills` | Hướng dẫn tạo mới hoặc chỉnh sửa `SKILL.md` |
| | `diagnosing-superpowers` | Phân tích nguyên nhân khi một phiên làm việc bị chậm, lặp việc hoặc sót skill |

### 2.2. Cách sử dụng

- **Tự động qua Hook:** Plugin có hook `SessionStart` tự nạp ngữ cảnh kỷ luật ngay khi mở phiên mới.
- **Dùng qua Slash Command (nếu host hỗ trợ) hoặc Prompt:**
  - `/plan` hoặc *"Brainstorm và lập plan cho tính năng X"* → kích hoạt `brainstorming` + `writing-plans`.
  - *"Hãy thực thi kế hoạch này bằng subagent"* → kích hoạt `subagent-driven-development`.
  - *"Kiểm tra lại toàn bộ trước khi hoàn thành"* → kích hoạt `verification-before-completion`.
  - *"Debug lỗi này theo `systematic-debugging`"* → agent sẽ tìm root cause thay vì đoán mò.

---

## 3. `agy-fast` — Tăng tốc Antigravity & Tiết kiệm Token

**Mô tả:** Plugin tối ưu độ trễ, giảm số lượt gọi LLM và tiết kiệm quota cho Antigravity thông qua MCP server cục bộ (`agy-fast_fast`), hook `SessionStart` và bộ quy tắc định tuyến công cụ (`rules/AGENTS.md`). Không chỉnh sửa binary của Antigravity và chạy 100% offline.

### 3.1. Các thành phần & 5 Công cụ MCP (`agy-fast_fast`)

1. **`SessionStart` Hook (`dist/session-start.mjs`)**:
   - Chạy trong ~35–50 ms khi mở phiên mới, tự động nạp snapshot `≤1.5 KB` gồm: cấu trúc thư mục 2 cấp, `package.json` scripts, môi trường/test runner. Giúp agent không tốn 2–3 lượt đầu chỉ để `ls` và đọc cấu hình.
2. **`batch_search`** *(tối đa 20 truy vấn/lần)*:
   - Gộp nhiều truy vấn `text`, `regex`, `symbol`, `related`, `glob`, `fuzzy` và `git` (read-only như `status`, `diff`, `log`, `show`, `blame`) vào 1 lệnh gọi duy nhất (`<70 ms`).
3. **`quick_outline`** *(tối đa 40 file/lần)*:
   - Trích xuất mục lục symbol `[startLine, endLine]` hoặc `mode: "skeleton"` (chỉ chữ ký hàm/class) cho 15+ ngôn ngữ (TS/JS, HTML/Vue/Svelte, CSS, Python, Go, Rust, Java, Markdown, JSON/YAML...) trước khi đọc chi tiết bằng `read_file`.
4. **`read_slices`**:
   - Đọc outline kết hợp các đoạn dòng nhỏ (`≤150` dòng) trong giới hạn `≤8.8 KB` để tránh tràn output ra file tạm.
5. **`apply_edits`** *(tối đa 50 file/lần)*:
   - Sửa nhiều vị trí (hunks) trên nhiều file trong 1 lần gọi atomic (hoặc `bestEffort: true`), giữ nguyên CRLF/LF & BOM, khóa phạm vi ghi trong `cwd`, hỗ trợ `dryRun`, `diff` và chạy kèm lệnh `verify` (ví dụ `npm run typecheck`) ngay sau khi ghi.
6. **`run_checks`** *(tối đa 12 lệnh/lần)*:
   - Chạy song song nhiều lệnh build, lint, test độc lập; mặc định `CI=1` (tránh vitest/jest treo ở watch mode) và chế độ `compact` rút gọn log lỗi (Head-Tail folding) trong `≤8.8 KB`.

### 3.2. Các lệnh CLI quản trị (`agy-fast`)

Chạy trong terminal (PowerShell / Bash):

```powershell
# Kiểm tra sức khỏe plugin (Node, ripgrep, MCP handshake, SessionStart)
node "$env:USERPROFILE\.gemini\config\plugins\agy-fast\scripts\install.mjs" doctor

# Kiểm tra & cập nhật phiên bản mới
node "$env:USERPROFILE\.gemini\config\plugins\agy-fast\scripts\install.mjs" update --check
node "$env:USERPROFILE\.gemini\config\plugins\agy-fast\scripts\install.mjs" update

# Cấu hình chế độ cập nhật (notify [mặc định] | auto | off)
node "$env:USERPROFILE\.gemini\config\plugins\agy-fast\scripts\install.mjs" config --auto-update notify

# Cấu hình chế độ nạp MCP tool (eager | lazy)
node "$env:USERPROFILE\.gemini\config\plugins\agy-fast\scripts\install.mjs" config --tool-loading eager

# Phân tích hiệu quả thực tế trên transcript local (100% offline)
node "$env:USERPROFILE\.gemini\config\plugins\agy-fast\dist\benchmark.mjs" analyze --local --recent 10

# Gỡ cài đặt sạch sẽ
node "$env:USERPROFILE\.gemini\config\plugins\agy-fast\scripts\install.mjs" uninstall
```

### 3.3. Cách sử dụng & Tùy biến

- **Hoạt động hoàn toàn tự động:** Agent tự đọc `rules/AGENTS.md` để ưu tiên dùng `read_file` cho 1–2 file nhỏ (`≤800` dòng) và tự động gom nhóm sang `batch_search`, `quick_outline`, `apply_edits`, `run_checks` khi làm việc với nhiều file/lệnh.
- **Tùy biến cá nhân (`AGENTS.local.md`):** Bạn có thể tạo file `C:\Users\Manh Luu\.gemini\config\plugins\agy-fast\rules\AGENTS.local.md` với frontmatter `trigger: always_on` để ghi đè quy tắc (file này được giữ nguyên khi update).

---

## 4. `graphify` — Knowledge Graph cho Codebase & Tài liệu

**Mô tả:** Phân tích codebase (tree-sitter AST, miễn phí & nhanh), tài liệu Markdown/PDF, hình ảnh và video để xây dựng đồ thị tri thức (Knowledge Graph) lưu tại `graphify-out/`, giúp agent hiểu kiến trúc tổng thể, tìm đường đi giữa các module và phát hiện cụm/vòng lặp import.

### 4.1. Sản phẩm đầu ra khi build graph

Khi chạy `/graphify`, thư mục `graphify-out/` sẽ được tạo với:
- `graph.json`: Dữ liệu đồ thị chuẩn GraphRAG.
- `GRAPH_REPORT.md`: Báo cáo kiến trúc bằng ngôn ngữ tự nhiên (god nodes, communities, bridges).
- Interactive HTML visualization (mặc định) và tùy chọn xuất `.svg`, `.graphml`, Neo4j/FalkorDB Cypher, Obsidian vault hoặc Wiki (`index.md`).

### 4.2. 13 Công cụ MCP (`graphify_graphify`)

Khi `graphify-out/graph.json` đã tồn tại, agent có thể dùng các MCP tools sau để tra cứu chính xác thay vì grep toàn bộ repo:
- **Truy vấn & Khám phá:** `query_graph`, `get_node`, `get_section`, `get_neighbors`, `get_community`, `graph_stats`
- **Phân tích kiến trúc:** `god_nodes` (các node trung tâm), `shortest_path` (đường đi ngắn nhất giữa 2 khái niệm/module), `affected` (tác động khi sửa node), `import_cycles` (vòng lặp import)
- **Phân tích PR:** `list_prs`, `get_pr_impact`, `triage_prs`

### 4.3. Cách sử dụng (Slash commands & CLI)

**Trong khung chat với Antigravity:**
```text
/graphify                                  # Xây dựng knowledge graph cho thư mục hiện tại
/graphify <path>                           # Xây dựng graph cho thư mục chỉ định
/graphify https://github.com/<owner>/<repo> # Clone và dựng graph cho repo GitHub
/graphify --update                         # Cập nhật tăng dần (chỉ quét file mới/thay đổi)
/graphify --watch                          # Theo dõi thư mục và tự động rebuild khi code đổi
/graphify --wiki                           # Tạo wiki dạng Markdown cho agent duyệt
/graphify query "<câu hỏi>"                # Hỏi đáp theo đồ thị (BFS, hoặc thêm --dfs)
/graphify path "AuthModule" "Database"     # Tìm đường kết nối giữa 2 thành phần
/graphify explain "TênNode"                # Giải thích vai trò của một node
```

**Hoặc qua CLI sau khi sửa code:**
- `graphify update .` — Cập nhật lại graph (chỉ chạy AST, không tốn token LLM).
- `graphify def <NAME>`, `graphify callers <NAME>`, `graphify callees <NAME>`, `graphify importers <FILE>`, `graphify outline <FILE>`.

---

## 5. `ui-ux-pro-max` — Thiết kế UI/UX & Sinh Design System

**Mô tả:** Trợ lý thiết kế giao diện (AI Design Intelligence) tích hợp sẵn cơ sở dữ liệu tìm kiếm cục bộ (BM25 + Python script, không gọi mạng) giúp sinh Design System hoàn chỉnh, chọn bảng màu, font chữ, bố cục và kiểm tra anti-pattern trước khi bàn giao UI.

### 5.1. Kho dữ liệu & Tính năng nổi bật

- **Intelligent Design System Generator:** Phân tích loại sản phẩm và sinh bộ thiết kế hoàn chỉnh gồm: *Landing Pattern + UI Style + Color Palette + Typography + Key Effects + Anti-patterns cần tránh + Pre-delivery Checklist*.
- **Kho tri thức tích hợp:**
  - **80 UI Styles** (51 active: Glassmorphism, Claymorphism, Minimalism, Bento Grid, Dark Mode, Soft UI, AI-Native UI...).
  - **194 Color Palettes** & **194 Industry Reasoning Rules** (SaaS, Fintech, Healthcare, E-commerce, Gaming, Beauty/Spa, Web3...).
  - **74 Font Pairings** kèm link Google Fonts.
  - **34 Landing Page Patterns**, **25 Chart Types** cho dashboard/analytics, **105 Icons**, **20 GSAP Presets**.
  - **141 UX Guidelines** (bao gồm responsive text wrapping, compact chips/badges, contrast 4.5:1, `prefers-reduced-motion`, xử lý lỗi form, web maps).
  - **22–23 Tech Stacks:** HTML + Tailwind (mặc định), React, Next.js, shadcn/ui, Vue, Nuxt.js, Nuxt UI, Svelte, Astro, Three.js, Angular, Laravel, SwiftUI, Jetpack Compose, React Native, Flutter, WPF/WinUI 3/Avalonia...

### 5.2. Yêu cầu hệ thống & Cách sử dụng

- **Yêu cầu:** Máy cần có **Python 3.x** để chạy script tìm kiếm cục bộ (chỉ dùng thư viện chuẩn Python).
- **Kích hoạt tự động:** Chỉ cần chat tự nhiên các yêu cầu làm giao diện, ví dụ:
  - *"Thiết kế landing page cho ứng dụng SaaS quản lý tài chính."*
  - *"Tạo dashboard phân tích dữ liệu game MOBA theo phong cách dark mode."*
  - *"Dùng `ui-ux-pro-max` để đổi theme cho app React hiện tại theo phong cách Minimalism & Swiss Style, giữ nguyên cấu trúc component và kiểm tra độ tương phản."*
- **Gọi tường minh:** `/ui-ux-pro-max <mô tả giao diện bạn muốn làm>`.

---

## 6. Mẹo kết hợp các Plugin hiệu quả

1. **Bắt đầu dự án / tính năng mới:**
   Dùng `agent-skills` (`interview-me` → `spec-driven-development`) hoặc `superpowers` (`brainstorming` → `writing-plans`) để chốt rõ thiết kế trước khi viết dòng code đầu tiên.
2. **Hiểu nhanh codebase lớn hoặc mới:**
   Chạy `/graphify` một lần để tạo `graphify-out/graph.json`, sau đó hỏi đáp kiến trúc qua `/graphify query` hoặc các tool MCP của `graphify_graphify`.
3. **Làm giao diện Frontend:**
   Mô tả sản phẩm + stack (ví dụ React + Tailwind) để `ui-ux-pro-max` sinh Design System, kết hợp `frontend-ui-engineering` và `accessibility-engineering` (từ `agent-skills`) để đảm bảo chuẩn WCAG 2.2 AA.
4. **Tối ưu tốc độ & chi phí khi code nhiều file:**
   `agy-fast` sẽ tự động chạy nền để gộp các thao tác tìm kiếm (`batch_search`), sửa nhiều file (`apply_edits`) và chạy kiểm tra (`run_checks`). Khi kết thúc, dùng `verification-before-completion` (`superpowers`) và `code-reviewer` (`agent-skills`) để chốt chất lượng trước khi commit/merge.
