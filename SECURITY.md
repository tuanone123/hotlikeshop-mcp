# Security Policy / Chính sách Bảo mật

> **English first, Tiếng Việt bên dưới.**
> This document describes how HOTLIKESHOP protects its platform and how to report a security issue. It is intentionally high‑level — it states *what* we do, not the exact internal configuration, so that it informs users without giving attackers a map.

---

## 🇬🇧 English

### Reporting a vulnerability

If you believe you have found a security vulnerability in HOTLIKESHOP (the website, the public API, or the MCP server), please report it privately **before** any public disclosure:

- **Telegram:** https://t.me/hotlikesp
- **Support:** https://hotlikeshop.com/support

Please include enough detail to reproduce the issue (affected URL/endpoint, steps, impact). We aim to acknowledge reports quickly and to fix verified issues as fast as is safely possible. We ask that you:

- Do **not** access, modify, or delete data that is not yours.
- Do **not** run denial‑of‑service, spam, or mass‑automation against the platform.
- Do **not** publicly disclose the issue until a fix has shipped.

Good‑faith research reported this way is welcome, and we are happy to credit reporters who wish to be named.

### How we protect the platform

HOTLIKESHOP is built defense‑in‑depth: no single control is trusted to be perfect, so several independent layers each have to fail before data is at risk.

**Network & edge**
- All traffic is served over HTTPS (modern TLS only) with HSTS.
- The site sits behind a CDN/WAF; the origin server does not accept direct public web traffic.
- A web application firewall, bot challenges, and rate limiting filter abusive traffic at the edge.
- The host firewall is default‑deny; management and database ports are not exposed to the public internet.

**Accounts & access**
- Passwords are stored only as salted one‑way hashes — never in plaintext.
- Two‑factor authentication (TOTP) is **mandatory** for every staff and admin account.
- Login and password‑reset forms are protected by human‑verification and aggressive lockout on repeated failures.
- Staff accounts follow least‑privilege: each role can touch only what its job requires.
- Administrative areas are further restricted and continuously monitored.

**Secrets & data**
- API keys, tokens, and provider credentials are stored encrypted, masked everywhere they are displayed, and never embedded in source code.
- Credentials are rotated periodically and whenever exposure is suspected.
- Databases are backed up daily with retention; privileged actions are written to an append‑only audit log that captures the real client IP.
- Security‑relevant events trigger real‑time alerts to the operations team.

**API & MCP**
- The public API and MCP server enforce strict request‑size and batch limits plus per‑client rate budgets.
- Outbound requests triggered by user input are filtered to prevent server‑side request forgery (SSRF).
- Error responses are generic by design and never leak internal details or stack traces.

### What we ask of our users

- Use a **strong, unique** password and enable **2FA** on your account.
- Keep your API key secret; rotate it immediately if you think it leaked.
- Never share one‑time codes or reset links with anyone — our staff will never ask for them.

---

## 🇻🇳 Tiếng Việt

### Báo cáo lỗ hổng bảo mật

Nếu bạn phát hiện lỗ hổng bảo mật ở HOTLIKESHOP (website, API công khai, hoặc máy chủ MCP), vui lòng báo riêng cho chúng tôi **trước khi** công bố ở bất kỳ đâu:

- **Telegram:** https://t.me/hotlikesp
- **Hỗ trợ:** https://hotlikeshop.com/support

Hãy mô tả đủ chi tiết để tái hiện lỗi (URL/endpoint liên quan, các bước, mức độ ảnh hưởng). Chúng tôi cố gắng phản hồi nhanh và vá các lỗi đã xác minh sớm nhất có thể một cách an toàn. Mong bạn:

- **Không** truy cập, sửa, hoặc xoá dữ liệu không thuộc về bạn.
- **Không** tấn công từ chối dịch vụ, spam, hay chạy tự động hàng loạt lên hệ thống.
- **Không** công bố lỗ hổng cho tới khi đã có bản vá.

Chúng tôi hoan nghênh nghiên cứu thiện chí được báo cáo theo cách này, và sẵn lòng ghi nhận công khai người báo cáo nếu họ muốn.

### Cách chúng tôi bảo vệ hệ thống

HOTLIKESHOP được xây theo nguyên tắc phòng thủ nhiều lớp (defense‑in‑depth): không tin tưởng tuyệt đối vào một lớp nào, nhiều lớp độc lập phải cùng thất bại thì dữ liệu mới gặp rủi ro.

**Mạng & biên (edge)**
- Toàn bộ lưu lượng đi qua HTTPS (chỉ TLS đời mới) kèm HSTS.
- Website đứng sau CDN/WAF; máy chủ gốc **không** nhận truy cập web công khai trực tiếp.
- Tường lửa ứng dụng web, thử thách chống bot và giới hạn tần suất lọc lưu lượng xấu ngay tại biên.
- Tường lửa máy chủ mặc định chặn tất cả; cổng quản trị và cơ sở dữ liệu không mở ra Internet.

**Tài khoản & quyền truy cập**
- Mật khẩu chỉ lưu dưới dạng băm một chiều có salt — **không bao giờ** lưu dạng thô.
- Xác thực hai lớp (2FA/TOTP) là **bắt buộc** với mọi tài khoản nhân viên và quản trị.
- Form đăng nhập và đặt lại mật khẩu có xác minh con người và tự khoá khi sai nhiều lần.
- Tài khoản nhân viên theo nguyên tắc tối thiểu quyền: mỗi vai trò chỉ chạm được đúng phần việc của mình.
- Khu vực quản trị được giới hạn thêm và giám sát liên tục.

**Bí mật & dữ liệu**
- Khoá API, token và thông tin đăng nhập nhà cung cấp được lưu **mã hoá**, che (mask) ở mọi nơi hiển thị, và không nhúng trong mã nguồn.
- Thông tin bí mật được xoay định kỳ và ngay khi nghi ngờ bị lộ.
- Cơ sở dữ liệu được sao lưu hằng ngày và giữ nhiều bản; các thao tác đặc quyền được ghi vào nhật ký chỉ‑ghi‑thêm (append‑only) có lưu IP thật của client.
- Sự kiện liên quan bảo mật kích hoạt cảnh báo thời gian thực tới đội vận hành.

**API & MCP**
- API công khai và máy chủ MCP áp giới hạn chặt về kích thước yêu cầu, số lệnh trong một lô (batch) và ngân sách tần suất theo từng client.
- Các yêu cầu đi ra do người dùng kích hoạt được lọc để chống giả mạo yêu cầu phía máy chủ (SSRF).
- Thông báo lỗi được thiết kế chung chung, không bao giờ để lộ chi tiết nội bộ hay stack trace.

### Điều chúng tôi mong ở người dùng

- Dùng mật khẩu **mạnh, không trùng** và bật **2FA** cho tài khoản.
- Giữ kín khoá API; xoay lại ngay nếu nghi bị lộ.
- Không chia sẻ mã OTP hay link đặt lại mật khẩu cho bất kỳ ai — nhân viên của chúng tôi không bao giờ hỏi những thứ đó.

---

_Last updated: 2026‑11‑21 · HOTLIKESHOP — https://hotlikeshop.com_
