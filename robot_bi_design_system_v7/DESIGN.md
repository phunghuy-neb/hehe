---
name: Robot Bi Design System v7
colors:
  surface: '#faf8ff'
  surface-dim: '#d9d9e5'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3fe'
  surface-container: '#ededf9'
  surface-container-high: '#e7e7f3'
  surface-container-highest: '#e1e2ed'
  on-surface: '#191b23'
  on-surface-variant: '#434655'
  inverse-surface: '#2e3039'
  inverse-on-surface: '#f0f0fb'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#faf8ff'
  on-background: '#191b23'
  surface-variant: '#e1e2ed'
  primary-dark: '#1D4ED8'
  primary-soft: '#DBEAFE'
  bg-light: '#F3F7FF'
  bg-dark: '#0F172A'
  card-light: '#FFFFFF'
  card-dark: '#1E293B'
  text-primary-light: '#0F172A'
  text-primary-dark: '#F1F5F9'
  text-muted-light: '#64748B'
  text-muted-dark: '#94A3B8'
  border-light: '#E5EEFB'
  border-dark: '#334155'
  success: '#22C55E'
  danger: '#EF4444'
  warning: '#F59E0B'
  section-home: '#2563EB'
  section-monitor: '#0EA5E9'
  section-learn: '#10B981'
  section-journal: '#8B5CF6'
  section-more: '#F59E0B'
  playful-coral: '#FF6B6B'
  playful-sunshine: '#FFD93D'
  playful-mint: '#6BCB77'
  playful-lavender: '#C77DFF'
typography:
  display-hero:
    fontFamily: Nunito
    fontSize: 36px
    fontWeight: '900'
    lineHeight: '1.2'
  headline-h1:
    fontFamily: Nunito
    fontSize: 28px
    fontWeight: '800'
    lineHeight: '1.3'
  headline-h2:
    fontFamily: Nunito
    fontSize: 20px
    fontWeight: '700'
    lineHeight: '1.4'
  headline-h3:
    fontFamily: Nunito
    fontSize: 16px
    fontWeight: '600'
    lineHeight: '1.5'
  body-base:
    fontFamily: Nunito
    fontSize: 15px
    fontWeight: '400'
    lineHeight: '1.6'
  body-small:
    fontFamily: Nunito
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.5'
  caption:
    fontFamily: Nunito
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
  label-caps:
    fontFamily: Nunito
    fontSize: 11px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.8px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  sidebar-w: 240px
  sidebar-collapsed: 64px
  header-h: 64px
  bottom-nav-h: 68px
---

# Robot Bi — Google Stitch Design Prompt

> **Mục đích:** Prompt đầy đủ để Google Stitch sinh toàn bộ hệ thống UI/UX cho **Robot Bi Parent App** — ứng dụng quản lý robot AI đồng hành cho trẻ em 5–12 tuổi, dành cho phụ huynh sử dụng.

---

## 1. TỔNG QUAN SẢN PHẨM

**Robot Bi** là robot hình cầu thông minh kết hợp gia sư AI, người bạn đồng hành và thiết bị an ninh cho trẻ em 5–12 tuổi. Robot hoạt động 100% offline (không cloud), phụ huynh quản lý toàn bộ qua web app này qua mạng LAN nội bộ.

**Đối tượng dùng app:** Phụ huynh Việt Nam, 25–45 tuổi, dùng điện thoại hoặc laptop.

**Tông cảm xúc:** Thân thiện, đáng tin cậy, hiện đại nhưng không lạnh lẽo. Cảm giác "công nghệ cao nhưng gần gũi gia đình". App phải vừa **đáng yêu, tươi sáng** đủ để trẻ em 5–12 tuổi thấy thích thú khi nhìn qua vai bố mẹ, vừa **chuyên nghiệp, rõ ràng** đủ để phụ huynh tin tưởng và thao tác nhanh trong đêm khuya. Tránh hoàn toàn phong cách "corporate dashboard" lạnh lẽo hoặc "game mobile" quá ồn ào.

**🛠 CÔNG NGHỆ BẮT BUỘC — AI PHẢI TUÂN THỦ:**
> Code xuất ra **phải là React components** (functional components + hooks), sử dụng **Tailwind CSS** để styling (không dùng CSS-in-JS, không dùng Bootstrap, không dùng plain CSS), và **Lucide React** cho toàn bộ iconography (import từ `lucide-react`). Không dùng emoji làm icon chức năng trong code — emoji chỉ dùng cho nội dung text/label. State management dùng `useState`/`useContext` thuần, không cần Redux.

---

## 2. DESIGN TOKENS — BẮT BUỘC NHẤT QUÁN TOÀN BỘ HỆ THỐNG

### 2.1 Màu sắc

```
Primary:        #2563EB   (Blue-600) — CTA chính, nav active, link
Primary Dark:   #1D4ED8   (Blue-700) — hover state
Primary Soft:   #DBEAFE   (Blue-100) — background badge, highlight nhẹ
Background:     #F3F7FF   — nền toàn trang
Card:           #FFFFFF   — nền card, modal
Text Primary:   #0F172A   — tiêu đề, nội dung chính
Text Muted:     #64748B   — label, placeholder, subtitle
Border:         #E5EEFB   — đường kẻ, outline card
Success:        #22C55E   — trạng thái tốt, hoàn thành
Danger:         #EF4444   — lỗi, cảnh báo nguy hiểm, nút xóa
Warning:        #F59E0B   — cảnh báo vừa, pin yếu, nhắc nhở
Purple:         #8B5CF6   — giải trí, kể chuyện, sáng tạo
Teal:           #14B8A6   — học tập, từ vựng
```

**Màu sắc Section — mỗi tab có màu nhận diện riêng:**
```
Tab Trang chủ:   #2563EB  Blue    — tin cậy, tổng quan
Tab Giám sát:    #0EA5E9  Sky     — quan sát, an toàn
Tab Học tập:     #10B981  Emerald — phát triển, tích cực
Tab Nhật ký:     #8B5CF6  Violet  — kỷ niệm, lưu trữ
Tab Thêm:        #F59E0B  Amber   — khám phá, mở rộng
Giải trí:        #EC4899  Pink    — vui chơi, sáng tạo
Cảnh báo/An ninh:#EF4444  Red     — bảo vệ, khẩn cấp
```
Mỗi section dùng màu của mình cho: icon nav active, header accent, badge background, card border highlight. Không trộn màu giữa các section.

**Màu bổ sung cho tính đáng yêu (Playful Palette):**
```
Coral:      #FF6B6B  — reward, achievement, celebration
Sunshine:   #FFD93D  — sao thưởng, gamification, birthday
Mint:       #6BCB77  — hoàn thành, success nhẹ nhàng
Sky Light:  #4ECDC4  — trạng thái online robot
Lavender:   #C77DFF  — kể chuyện, sáng tạo
Peach:      #FFB347  — nhiệm vụ, nhắc nhở
```

**🌙 DARK MODE — BẮT BUỘC HỖ TRỢ:**
> Sử dụng class `dark:` của Tailwind. AI tự động nội suy màu Dark tương ứng đảm bảo độ tương phản WCAG AA. Mapping cơ bản:
```
Light bg #F3F7FF      → dark bg #0F172A
Light card #FFFFFF    → dark card #1E293B
Light border #E5EEFB  → dark border #334155
Light text #0F172A    → dark text #F1F5F9
Light muted #64748B   → dark muted #94A3B8  (đủ contrast trên dark bg)
Primary #2563EB       → giữ nguyên (đã đủ contrast cả 2 mode)
```
Lý do: Phụ huynh thường mở app ban đêm để kiểm tra con — Dark Mode là yêu cầu UX thực tế, không phải tùy chọn.

**Quy tắc màu bất biến:**
- Cùng màu = cùng ý nghĩa hành vi. Không dùng Danger cho thứ gì không phải hành động phá hủy.
- Nút "Dừng khẩn cấp", "Xóa thiết bị", "Đăng xuất tất cả" = Danger (#EF4444), tách biệt về vị trí.
- Không dùng chữ màu xám nhạt (#94A3B8 trở lên) trên nền trắng — vi phạm WCAG AA.
- Section color phải nhất quán: icon, badge, accent của cùng một section dùng cùng một màu section.

### 2.2 Typography

```
Font primary:   'Nunito', 'Poppins', sans-serif  — thân thiện, tròn trịa, dễ đọc cho cả trẻ em lẫn người lớn
Font fallback:  -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif

Font loading strategy (2 môi trường):
  - Prototype/Design: dùng Google Fonts CDN để tiện
    @import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap')
  - Production (offline/LAN): bundle Nunito font files cục bộ vào /public/fonts/
    @font-face { font-family: 'Nunito'; src: url('/fonts/Nunito.woff2'); }
  → KHÔNG phụ thuộc CDN ngoài trong bản production — hệ thống hoạt động 100% offline.
```

Heading 1:      28px / ExtraBold 800 / #0F172A  — trang chủ, tên màn hình chính
Heading 2:      20px / Bold 700   / #0F172A  — tiêu đề section
Heading 3:      16px / SemiBold 600 / #0F172A  — tiêu đề card
Body:           15px / Regular 400 / #0F172A  — nội dung thông thường
Body Small:     13px / Regular 400 / #0F172A  — mô tả phụ
Caption:        12px / Regular 400 / #64748B  — timestamp, meta
Label:          11px / Bold 700   / #64748B / UPPERCASE + letter-spacing 0.8px
Number hero:    36px / ExtraBold 900 / Primary — số sao, % tiến độ, thống kê lớn
```

> **Lý do chọn Nunito:** Bo tròn letterform tạo cảm giác thân thiện phù hợp trẻ em, nhưng vẫn đủ legibility cho phụ huynh đọc text nhỏ. Tránh Inter (quá lạnh), tránh Comic Sans (không chuyên nghiệp).

### 2.3 Spacing & Radius

```
Spacing base:   4px (xs), 8px (sm), 12px (md), 16px (lg), 24px (xl), 32px (2xl)
Card padding:   16px mobile / 24px desktop
Border radius:  22px (card lớn), 16px (card thường), 12px (input, button), 8px (badge, chip)
Shadow card:    0 16px 40px rgba(15,23,42,0.06)
Shadow modal:   0 24px 60px rgba(15,23,42,0.16)
```

### 2.4 Iconography

**Quy tắc icon — BẮT BUỘC TUÂN THỦ:**
- **Functional icons** (navigation, buttons, controls, alerts, settings): dùng **Lucide React** hoàn toàn, không dùng emoji.
- **Emoji** chỉ được dùng trong: friendly text labels, câu động viên, reward messages, empty state caption, nội dung hội thoại. Không bao giờ dùng emoji thay thế icon chức năng trong code.

```
Ví dụ ĐÚNG:  <Camera className="w-5 h-5" /> — icon bật camera
Ví dụ SAI:   📷 — emoji làm icon button
Ví dụ ĐÚNG:  <span>Tuyệt vời! 💙</span> — emoji trong label text
```

**Lucide icon mapping cho các chức năng chính:**
```
Trang chủ:    Home           Giám sát:     Shield
Học tập:      BookOpen       Nhật ký:      BookMarked
Thêm:         MoreHorizontal Cài đặt:      Settings
Camera:       Camera         Tắt camera:   CameraOff
Mic bật:      Mic            Mic tắt:      MicOff
Joystick:     Gamepad2       Dừng robot:   StopCircle
Khóa:         Lock           Mở khóa:      LockOpen
Pin:          Battery        Pin yếu:      BatteryLow
WiFi:         Wifi           Mất mạng:     WifiOff
Cảnh báo:     AlertTriangle  Nguy hiểm:   AlertOctagon
Người lạ:     UserX          Chuyển động:  Activity
Khóc:         Frown          Trò chuyện:   MessageCircle
Sao thưởng:   Star           Trophy:       Trophy
Nhạc:         Music          Kể chuyện:    BookOpen
Nhiệm vụ:     CheckSquare    Lịch:         Calendar
Xuất báo cáo: FileDown       Gọi video:    Video
Robot:        Bot            Logout:       LogOut
```

### 2.5 Illustration & Mascot Style

**Robot Bi mascot xuất hiện tại:**
- Login screen: robot vẫy tay, biểu cảm vui
- Onboarding: mỗi slide một pose/biểu cảm khác nhau
- Dashboard Hero Card: robot animated (breathing idle)
- Empty states: robot với biểu cảm phù hợp (ngủ khi không có data, tò mò khi chờ)
- Error/Offline screen: robot buồn, tay che mặt
- Achievement/Reward: robot nhảy múa, confetti
- Màn hình cài đặt: robot đứng yên, vẻ nghiêm túc nhẹ

**Style illustration:** Flat design, màu sắc từ Playful Palette, outline 2px, không đổ bóng cứng. Nếu không có asset sẵn, dùng emoji 🤖 scale lớn với background circle màu Primary Soft.

**Animation mascot:** Chỉ dùng CSS animation nhẹ — breathing (scale 1→1.03), wave (rotate ±10deg), bounce (translateY -8px). Không dùng Lottie hay heavy library.

### 2.6 Animation & Micro-interaction

**Tông animation: Dual-mode**
- **Playful** (cho reward, achievement, gamification): easing `cubic-bezier(0.34, 1.56, 0.64, 1)` — bouncy overshoot, duration 300–500ms
- **Professional** (cho data, settings, navigation): easing `ease-out`, duration 150–200ms — subtle, không gây xao nhãng

**Quy tắc cụ thể:**
```
Page transition:     fade + slide up 8px, 200ms ease-out
Card hover:          scale(1.01) + shadow tăng, 150ms ease-out
Button press:        scale(0.97), 100ms ease-out → release scale(1), 150ms bouncy
Star earn:           scale 0→1.4→1, 400ms bouncy + color flash #FFD93D
Checkbox complete:   checkmark draw animation + bg fill, 250ms ease-out
Toast appear:        slide down + fade, 200ms ease-out; dismiss slide up, 150ms
Progress fill:       0% → actual%, 600ms ease-out với delay 100ms sau mount
Donut chart:         stroke-dashoffset animate, 800ms ease-out khi trang load
Number count-up:     0 → actual value, 500ms linear (sao, thống kê hero)
Notification badge:  scale bounce khi có notification mới, 300ms bouncy
Robot idle:          breathing scale(1→1.03), 3s ease-in-out infinite
```

**Không dùng animation cho:**
- Thao tác trong giám sát/camera (delay gây hiểu nhầm latency)
- Error messages (cần thấy ngay lập tức)
- Joystick movement (realtime, không lag)

---

## 3. LAYOUT HỆ THỐNG — RESPONSIVE

### Desktop (≥ 1024px)
- Sidebar cố định bên trái: 240px, logo + avatar + navigation + trạng thái robot
- Content area: phần còn lại, max-width 1200px, padding 32px
- Grid: 2–3 cột Bento Grid cho Dashboard

### Tablet (768px – 1023px)
- Sidebar thu gọn: 64px (chỉ icon)
- Content: 1–2 cột
- Bottom navigation ẩn

### Mobile (< 768px)
- Sidebar ẩn hoàn toàn
- Bottom navigation 5 tab cố định: Trang chủ / Giám sát / Học tập / Nhật ký / Thêm
- Single column layout, scroll dọc bình thường
- Touch target tối thiểu 44×44px cho mọi nút

### Breakpoints annotation (ghi trên mỗi màn hình)
```
[BP-SM]  < 768px   — mobile single column
[BP-MD]  768–1023px — tablet 2 col, sidebar icon only
[BP-LG]  ≥ 1024px  — desktop full sidebar
```

### ⛔ QUY TẮC NO-SCROLL — DESKTOP & TABLET LANDSCAPE

> **Ưu tiên cao cho Desktop (≥ 1024px) và Tablet nằm ngang (≥ 768px):**
> Các tab chính — **đặc biệt là Trang chủ và Giám sát** — ưu tiên hiển thị toàn bộ nội dung trong một màn hình (viewport height), hạn chế thanh cuộn dọc trang.
>
> **Viewport thấp (< 760px height, VD: laptop 13" zoom 125%):** cho phép scroll nội bộ từng panel hoặc tự động chuyển sang compact mode — **không được nhồi nội dung làm chữ quá nhỏ hoặc card quá bé**. Readability luôn ưu tiên hơn no-scroll.

**Nguyên tắc:**
- App shell dùng `h-screen overflow-hidden` — toàn bộ chiều cao = 100vh, không tràn ra ngoài.
- Content area dùng `flex-1 overflow-hidden` — nội dung co giãn vừa vặn phần còn lại sau sidebar/header.
- Bento Grid Dashboard tính toán kích thước widget vừa đúng viewport height với `grid-rows`.
- Nếu nội dung một section quá nhiều (VD: danh sách sự kiện, bài học): **scroll nội bộ trong card** (`overflow-y-auto`), không scroll cả trang.
- Sidebar dùng `overflow-y-auto` nội bộ nếu menu dài.

**Áp dụng per-tab:**
```
Tab Trang chủ:  Bento Grid 100vh, widget co giãn — ZERO page scroll (ưu tiên cao nhất)
Tab Giám sát:   Camera + Controls + Events trong 100vh, Events scroll nội bộ
Tab Học tập:    Header + 2 cột, mỗi cột scroll nội bộ độc lập
Tab Nhật ký:    Timeline panel trái scroll nội bộ, detail panel phải scroll nội bộ
Tab Thêm:       Grid card 100vh — không cần scroll
Tab Cài đặt:    Tab bar + content scroll nội bộ trong panel
```

**Ngoại lệ (được phép scroll trang):**
- Mobile `< 768px`: scroll dọc bình thường.
- Viewport height `< 760px`: compact mode, cho phép page scroll.
- Modal/drawer: scroll nội bộ trong modal.
- Sub-page chi tiết (thread hội thoại, FAQ, Onboarding): full page detail view được phép scroll.

**Tailwind implementation guide:**
```jsx
// App shell
<div className="h-screen overflow-hidden flex">
  <Sidebar className="w-60 h-full overflow-y-auto flex-shrink-0" />
  <main className="flex-1 h-full overflow-hidden flex flex-col">
    <Header className="flex-shrink-0" />
    <div className="flex-1 overflow-hidden p-8">
      {/* Tab content — NO overflow here */}
      <DashboardGrid className="h-full grid grid-cols-3 grid-rows-[auto_1fr_1fr] gap-6" />
    </div>
  </main>
</div>

// Card với scroll nội bộ
<div className="bg-bi-card dark:bg-bi-dark-card rounded-2xl p-5 flex flex-col h-full">
  <h3 className="text-bi-text dark:text-bi-dark-text font-bold">Hoạt động gần đây</h3>
  <div className="flex-1 overflow-y-auto mt-3 space-y-2 min-h-0">
    {events.map(e => <EventRow key={e.id} {...e} />)}
  </div>
</div>
```

---

## 4. DANH SÁCH ĐẦY ĐỦ CÁC MÀN HÌNH

---

### NHÓM A — XÁC THỰC (AUTH)

#### A1. Màn hình Đăng nhập

**Layout:** Centered card trên nền gradient xanh (#2563EB → #1E40AF)

**Nội dung:**
- Logo Robot Bi (icon robot + text "Robot Bi") — trên cùng card
- Tiêu đề: "Xin chào! 👋" / Subtitle: "Đăng nhập để quản lý Robot Bi"
- Input: Tên đăng nhập (icon person)
- Input: Mật khẩu (icon lock, toggle show/hide)
- Checkbox: Ghi nhớ đăng nhập
- Button Primary: "Đăng nhập" — full width
- Link: "Chưa có tài khoản? Tạo tài khoản gia đình"
- Link: "Quên mật khẩu?"

**States cần annotation:**
- Default
- Loading (spinner trong button, button disabled)
- Error: "Sai tên đăng nhập hoặc mật khẩu" — text đỏ dưới form
- Rate limited: "Quá nhiều lần thử. Thử lại sau 15 phút" — countdown timer hiển thị
- Success: fade out → redirect

---

#### A2. Màn hình Đăng ký tài khoản gia đình

**Layout:** Centered card, 2 bước (Step indicator 1/2 hoặc 1/3)

**Bước 1 — Thông tin tài khoản:**
- Input: Tên hiển thị (VD: "Gia đình Nguyễn")
- Input: Tên đăng nhập
- Input: Mật khẩu (với strength indicator: Yếu / Trung bình / Mạnh)
- Input: Xác nhận mật khẩu
- Button: "Tiếp theo →"

**Bước 2 — Kết nối Robot:**
- Instruction: "Mở ứng dụng Robot Bi trên máy tính, quét mã QR hoặc nhập địa chỉ IP"
- QR Code placeholder (khung vuông có border dash)
- Hoặc: Input IP address thủ công (VD: 192.168.1.105)
- Button: "Kiểm tra kết nối" → trạng thái: Đang kết nối… / Kết nối thành công ✓ / Thất bại ✗
- Button Primary: "Hoàn tất & Vào ứng dụng" — chỉ active khi kết nối thành công

**States cần annotation:**
- Step indicator active/completed
- IP input validation (chỉ cho phép format x.x.x.x)
- Connection check loading / success / failure

---

#### A3. Màn hình Onboarding (lần đầu đăng nhập)

**Layout:** Full screen, 4 step carousel với dots indicator

**Slide 1:** Illustration robot + "Xin chào! Tôi là Bi 👋" — giới thiệu ngắn
**Slide 2:** "Bi sẽ trông bé giúp bạn" — icon camera + shield
**Slide 3:** "Dạy học và vui chơi" — icon sách + game
**Slide 4:** "Bạn kiểm soát mọi thứ" — icon phone + settings

- Navigation: Nút "Tiếp" và "Bỏ qua" ở mỗi slide
- Slide cuối: Button "Bắt đầu ngay!" → vào Dashboard

---

### NHÓM B — LỖI & TRẠNG THÁI ĐẶC BIỆT

#### B1. Màn hình Robot Offline

**Layout:** Centered trong content area, thay thế toàn bộ content khi robot mất kết nối

**Nội dung:**
- Illustration: Robot với biểu tượng mất kết nối (màu xám, không phải màu xanh)
- Tiêu đề: "Không thể kết nối với Robot Bi"
- Subtitle: "Kiểm tra xem robot và điện thoại có cùng mạng WiFi không"
- Checklist gợi ý: □ Robot đang bật nguồn  □ Cùng mạng WiFi  □ IP chưa thay đổi
- Button: "Thử lại" (retry với spinner)
- Link nhỏ: "Đổi địa chỉ IP"
- Auto-retry countdown: "Tự động thử lại sau 30s"

**States:** Đang kết nối / Thất bại / Đang thử lại

---

#### B2. Màn hình Trợ giúp & FAQ

**Layout:** Full page với accordion sections

**Sections:**
- Bắt đầu sử dụng (3–4 câu hỏi)
- Camera & Giám sát
- Học tập & Nhiệm vụ
- Tài khoản & Bảo mật
- Liên hệ hỗ trợ (email + link)

**Mỗi FAQ item:** Question (bold) → click expand → Answer text

---

### NHÓM C — DASHBOARD (TRANG CHỦ)

#### C1. Dashboard chính

**API endpoints:**
```
GET  /api/status              — trạng thái robot (pin, wifi, mode, uptime)
GET  /api/events?limit=4      — 4 sự kiện gần nhất
GET  /api/tasks/stars         — tổng sao tích lũy
GET  /api/education/summary   — words_learned, subject_progress
GET  /api/emotion/today       — dominant emotion hôm nay
GET  /api/tasks               — danh sách nhiệm vụ hôm nay
GET  /api/analytics/daily     — thống kê ngày
```

> **📌 API Note:** Endpoints trên là routes thực tế của FastAPI backend Robot Bi. Khi sinh React component, dùng đúng path này. Mock data có thể dùng trong development khi chưa có server.

**Mock data shapes (dùng cho dev/prototype):**
```ts
// GET /api/status
type RobotStatus = {
  status: "online" | "processing" | "offline" | "sleeping";
  battery: number;        // 0-100
  wifi: string;           // "Gia đình Bi 5G"
  signal: number;         // 1-5
  ip: string;             // "192.168.1.105"
  temperature: number;    // 32 (Celsius)
  latency_ms: number;     // 28
  total_stars: number;    // 1250
  uptime_hours: number;   // 128.75
};

// GET /api/emotion/today
type EmotionToday = {
  dominant: "happy" | "neutral" | "sad" | "stressed";
  breakdown: { happy: number; neutral: number; sad: number; stressed: number };
  alert: boolean;
  alert_message: string;
};

// GET /api/education/summary
type EducationSummary = {
  streak: number;
  words_learned: number;
  math_solved: number;
  questions_answered: number;
  subject_progress: {
    english: number;  // 0-100 accuracy %
    math: number;
    science: number;
  };
};
```

**Header:** "Xin chào, [Tên]! 👋" + ngày giờ hiện tại + chuông notification badge

**Widget 1 — Hero Card (Robot Status):**
- Illustration robot Bi (animated nếu có thể)
- Badge trạng thái: [CheckCircle icon xanh] Đang hoạt động / [Loader icon vàng] Đang xử lý / [WifiOff icon đỏ] Mất kết nối
- Info inline: Pin 100% [Battery icon] | WiFi Tầng 4 [Wifi icon] | Sao tích lũy [Star icon] 1,250
- 3 Quick Action buttons:
  - [Camera icon] Xem camera
  - [Mic icon] Nói với bé
  - [Volume2 icon] Bi nói thay mẹ

> **📌 Lưu ý cho AI:** Trong toàn bộ tài liệu này, các mô tả dạng `[Tên icon]` là shorthand chỉ Lucide React icon tương ứng. Khi sinh code, **bắt buộc** thay bằng component Lucide đúng tên. Không dùng emoji trong JSX button/control.

**Widget 2 — Cảnh báo:**
- Nếu không có cảnh báo: Background xanh nhạt, icon shield xanh, "Không có cảnh báo hôm nay"
- Nếu có cảnh báo: Background đỏ nhạt, icon cảnh báo, mô tả ngắn + "Xem chi tiết →"

**Widget 3 — Hôm nay (2×2 mini grid):**
- Nhiệm vụ: 3/5 hoàn thành (progress bar 60%)
- Bài học: 2 bài học
- Từ vựng: 12 từ mới hôm nay
- Thời gian tương tác: 1h 25m

**Widget 4 — Hoạt động gần đây (timeline nhỏ):**
- 4–5 sự kiện gần nhất với icon + text + time
- "Xem tất cả →"

**Widget 5 — Sự kiện quan trọng:**
- Sinh nhật sắp tới (nếu có)
- Báo cáo tuần sẵn sàng (nếu có)
- Mục tiêu tuần gần đạt

**Annotation behaviors:**
- [BP-LG] Bento Grid 3 cột: Widget 1 chiếm 2 cột / Widgets 2–5 mỗi cái 1 cột
- [BP-MD] 2 cột, Widget 1 full width
- [BP-SM] Single column, mỗi widget 1 row
- Quick Actions: tap → navigate trực tiếp đến chức năng tương ứng
- Notification badge: số đỏ nổi trên icon chuông, tối đa hiển thị "99+"

---

### NHÓM D — GIÁM SÁT

#### D1. Giám sát — màn hình chính

**API endpoints:**
```
WS   /ws                      — realtime events push
WS   /api/audio/stream        — PCM audio stream từ mic robot
POST /api/webrtc/offer        — WebRTC SDP offer/answer (camera)
GET  /api/camera              — MJPEG fallback stream (?auth=token)
POST /api/mom/start           — bật chế độ mẹ nói
POST /api/mom/stop            — tắt chế độ mẹ nói
POST /api/motor/joystick      — gửi lệnh di chuyển {left, right, vx, vy}
POST /api/motor/stop          — dừng robot khẩn cấp
GET  /api/motor/status        — trạng thái motor
GET  /api/events?limit=20     — feed sự kiện gần đây
GET  /api/status              — pin, vị trí, nhiệt độ, kết nối
```

> **📌 API Note:** Đây là routes FastAPI thực tế. `/api/camera` yêu cầu `?auth=JWT_TOKEN` (MJPEG không gửi được header). WebSocket xác thực qua `?token=JWT_TOKEN`.

**Section 1 — Camera trực tiếp:**
- Video feed 16:9, border-radius 16px, nền #0F172A khi chưa bật
- Badge "[dot đỏ] LIVE" + timer khi đang stream
- Nút [Camera icon] Bật camera → khi đang bật đổi thành [CameraOff icon] Tắt camera (màu Danger)
- Controls overlay khi hover: fullscreen icon, chụp ảnh, quality toggle HD/SD

**Section 2 — Điều khiển âm thanh (2×2 grid):**
- [Volume2 icon] Nghe xung quanh — nghe mic robot
- [Mic icon] Ghi âm — ghi lại âm thanh
- [MessageCircle icon] Nói với bé — bật mic phụ huynh
- [Bell icon] Nhắc nhở — gửi TTS nhanh

**Section 3 — Điều khiển robot:**
- Header: "Điều khiển robot" + badge [Lock/LockOpen icon] "Đã mở khóa / Đã khóa"
- Locked state: [Lock icon] lớn + button "Mở điều khiển" (requires confirm)
- Unlocked state:
  - Joystick canvas tròn (180×180px), drag để điều khiển
  - Speed selector: [Thấp] [Vừa] [Cao] — radio button style
  - Button: [Home icon] Tự về dock sạc
  - Button Danger: [StopCircle icon] Dừng robot — tách biệt, viền đỏ
  - Button: [Lock icon] Khóa điều khiển
- Countdown timer khi đang mở khóa

**Section 4 — Sự kiện gần đây:**
- List 5 sự kiện với icon màu, timestamp, loại sự kiện
- Filter chips: Tất cả / [Frown icon] Khóc / [Activity icon] Chuyển động / [UserX icon] Người lạ

**Section 5 — Trạng thái robot (status bar):**
- 4 thẻ nhỏ: Pin % | Vị trí (phòng) | Nhiệt độ | Kết nối

**Annotation behaviors:**
- Camera toggle: loading spinner 1-2s trước khi stream
- Joystick: touch/drag realtime, visual feedback (glow khi active)
- Dừng robot: Danger button, confirm dialog trước khi gửi lệnh
- [BP-LG] 2 cột: Camera + Controls trái / Events + Status phải
- [BP-SM] Single column, Joystick căn giữa

---

### NHÓM E — HỌC TẬP

#### E1. Học tập — màn hình chính

**API endpoints:**
```
GET  /api/education/summary        — tiến độ tổng, subject_progress, streak
GET  /api/tasks                    — danh sách nhiệm vụ hôm nay
GET  /api/tasks/stars              — tổng sao
POST /api/tasks/{id}/complete      — đánh dấu hoàn thành nhiệm vụ
GET  /api/education/vocabulary     — từ vựng đã học gần đây
GET  /api/education/schedule       — lịch học tuần
GET  /api/conversations/homework   — danh sách bài tập đã đánh dấu
GET  /api/analytics/weekly         — báo cáo tuần
```

**Header:** "Học tập" + badge ⭐ 1,250 sao + ngày hiện tại

**Section 1 — Tổng quan tiến độ tuần:**
- Donut chart lớn: tổng % trung bình, animation fill khi load
- 4 môn con với thanh progress nhỏ: Tiếng Anh 80% / Toán 65% / Kể chuyện 70% / Sáng tạo 85%
- Message động viên từ Bi: "Tuyệt vời! Bi rất tự hào về bé! 💙"

**Section 2 — Bài học hôm nay:**
- List 4 bài với icon môn, tiêu đề, tiến độ (20/30 từ), trạng thái badge:
  - 🟢 Hoàn thành
  - 🔵 Đang học
  - ⏰ Chưa đến giờ
  - 🔒 Bị khóa
- "Xem tất cả bài học →"

**Section 3 — Nhiệm vụ hôm nay:**
- Checklist với checkbox, tên nhiệm vụ, sao thưởng (+20⭐)
- Progress bar tổng: X/Y hoàn thành
- "Xem tất cả nhiệm vụ →"

**Section 4 — Từ vựng đã học gần đây:**
- Grid 4–5 cột: mỗi item = emoji lớn + từ tiếng Anh + nghĩa tiếng Việt
- Click vào từ → Bi phát âm
- Search box lọc từ vựng

**Section 5 — Lịch học tuần:**
- 7 cột T2→CN, mỗi ngày: ngày tháng + icon trạng thái + số môn
- Ngày hiện tại: highlighted với viền Primary
- Click ngày → xem chi tiết bài học ngày đó

**Annotation behaviors:**
- Donut chart: animated fill 0% → actual % khi trang load
- Checkbox nhiệm vụ: click → animation tick + cộng sao + haptic feedback note
- Từ vựng: click → toast "🔊 [word]" + gọi API puppet phát âm

---

#### E2. Sao thưởng & Gamification

**Layout:** Modal hoặc sub-page

**Nội dung:**
- Tổng sao hiện tại (số lớn, animated count-up)
- Progress bar tới mốc thưởng tiếp theo
- Lịch sử nhận sao (timeline nhỏ: ngày + nhiệm vụ + số sao)
- Danh sách phần thưởng (Rewards): item + số sao cần + button "Đổi thưởng"
- Achievement Badges đã đạt: grid icon + tên thành tích

---

#### E3. Mục tiêu học tuần (Weekly Goal)

**Layout:** Card trong tab Học tập hoặc modal

**Nội dung:**
- Goal hiện tại (VD: "Học 50 từ tiếng Anh tuần này")
- Progress: 32/50 từ — progress bar
- Button: "Chỉnh mục tiêu"
- Lịch sử các tuần trước: đạt / không đạt

---

### NHÓM F — NHẬT KÝ

#### F1. Nhật ký — màn hình chính

**API endpoints:**
```
GET  /api/events?limit=20&type=all  — timeline sự kiện
GET  /api/conversations             — danh sách thread hội thoại
GET  /api/conversations/{id}        — chi tiết thread (turns)
GET  /api/memories                  — danh sách trí nhớ Bi
POST /api/memories                  — thêm trí nhớ
PUT  /api/memories/{id}             — sửa trí nhớ
DELETE /api/memories/{id}           — xóa trí nhớ
GET  /api/memories/export           — export JSON
GET  /api/analytics/weekly          — báo cáo tuần
POST /api/events/read_all           — đánh dấu đã đọc tất cả
```

**Filter bar:** Hôm nay / 7 ngày / 30 ngày / Tùy chọn (date picker)
**Search bar:** tìm kiếm nội dung

**Tab filter (scroll ngang):** Tất cả / Trò chuyện / Sự kiện / Bài học / Nhiệm vụ / Ghi âm

**Timeline (dòng sự kiện):**
- Header ngày: "Hôm nay — Thứ Sáu, 09/05/2025"
- Mỗi sự kiện: icon màu bên trái | timestamp | tiêu đề + mô tả ngắn | badge loại | action icon (play/arrow)
- Click sự kiện → panel chi tiết bên phải (desktop) hoặc modal (mobile)

**Panel chi tiết sự kiện (khi click):**
- Tiêu đề + timestamp đầy đủ
- Nội dung chi tiết (text hội thoại / clip player / ảnh)
- Audio player nếu có ghi âm (waveform, play/pause, download)
- Field "Ghi chú của phụ huynh" — editable text area + nút Lưu
- Thông tin bổ sung: Thiết bị / Vị trí / Chế độ

**Section — Thống kê nhanh (bottom của trang):**
- 5 thẻ: Hoạt động tổng | Trò chuyện | Bài học | Nhiệm vụ | Ghi âm
- Mỗi thẻ: số + icon + so sánh với tuần trước (▲ +12%)

---

#### F2. Nhật ký hội thoại (Chi tiết thread)

**Layout:** Dạng chat, giống ChatGPT

**Header:** Tiêu đề session + ngày giờ

**Messages:**
- Bé: bubble trái, màu xám nhạt
- Bi: bubble phải, màu Primary soft (#DBEAFE)
- Mỗi message: timestamp nhỏ bên dưới

**Bottom bar:** Search trong thread | Export | "Đánh dấu bài tập"

---

#### F3. Trí nhớ của Bi

**Layout:** List với search

**Mỗi memory item:**
- Icon nguồn: [MessageCircle icon] (từ hội thoại) / [Users icon] (phụ huynh thêm)
- Nội dung fact
- Timestamp
- Nút sửa [Pencil icon] + xóa [Trash2 icon]

**Bottom button:** "+ Thêm trí nhớ" + "[FileDown icon] Export JSON"

---

#### F4. Báo cáo tuần

**Layout:** Dashboard nhỏ trong tab Nhật ký

**Nội dung:**
- Thời gian hoạt động tổng tuần
- Số từ học được
- Số câu chuyện nghe
- Số nhiệm vụ hoàn thành
- Biểu đồ cảm xúc 7 ngày (bar chart: happy/sad/stressed/neutral theo %)
- Biểu đồ hoạt động theo giờ trong ngày (activity heatmap nhỏ)
- Button: "[FileDown icon] Xuất báo cáo PDF" — date range picker

---

### NHÓM G — THÊM (TAB MỞ RỘNG)

#### G1. Tab Thêm — màn hình chính

**Layout:** Grid 2×3 cards (desktop) hoặc list (mobile)

**6 card nhóm chức năng:**
1. [Music icon] **Giải trí** — Nhạc, kể chuyện, trò chơi, radio
2. [Wifi icon] **Mạng & Kết nối** — WiFi, trạng thái mạng, IP
3. [Settings icon] **Cài đặt Robot** — Tên, giọng nói, tính cách, âm lượng, thời gian
4. [User icon] **Tài khoản** — Thông tin, đổi mật khẩu, thiết bị liên kết
5. [Terminal icon] **Chế độ kỹ thuật** — Badge "Nâng cao", màu nền đỏ nhạt
6. [HelpCircle icon] **Trung tâm hỗ trợ** — FAQ, hướng dẫn sử dụng

---

#### G2. Giải trí

**Sub-sections:**
- [Music icon] Nhạc thiếu nhi: player với playlist, play/pause/next/prev, volume slider, nút Nhạc ru ngủ
- [BookOpen icon] Kể chuyện: danh sách truyện với category (Cổ tích / Khoa học / Tự sáng tác), nút phát
- [Gamepad2 icon] Trò chơi: cards [Đố vui tiếng Anh] [Đố chữ] [Đố giọng nói]
- [Radio icon] Radio: placeholder "Sắp ra mắt" badge
- [Play icon] Học qua video: placeholder "Sắp ra mắt" badge

---

#### G3. Mạng & Kết nối

**Nội dung:**
- Trạng thái kết nối hiện tại: tên WiFi + tín hiệu bars (màu xanh/vàng/đỏ)
- Địa chỉ IP robot + độ trễ (ms)
- Danh sách WiFi đã lưu (SSID list)
- Button: "+ Thêm mạng WiFi mới" (SSID + password form)
- Button: "Kiểm tra tốc độ mạng"
- Thông tin IP + DNS + MAC address (expandable)

---

#### G4. Cài đặt Robot

**Tab bar bên trong:** Thiết bị | Tên & Giọng | Tính cách | Âm lượng & Thời gian | Thông báo

**Tab Thiết bị Robot Bi:**
- Illustration robot + tên + ID thiết bị
- Phiên bản phần mềm + badge "Mới nhất ✓" hoặc "Cập nhật khả dụng"
- Ngày kích hoạt + Thời gian hoạt động tổng
- Status grid: Pin % | Bộ nhớ GB | Nhiệt độ | Kết nối
- Nút quản lý:
  - [RefreshCw icon] Khởi động lại thiết bị
  - [HardDrive icon] Sao lưu dữ liệu
  - [RotateCcw icon] Đặt lại thiết bị
  - [Trash2 icon] Xóa khỏi tài khoản (danger)

**Tab Tài khoản & Bảo mật:**
- Thông tin: Username, Family name
- Button: "Đổi mật khẩu"
- JWT sessions: danh sách thiết bị đang đăng nhập + "Đăng xuất tất cả" (danger)
- Lịch sử đăng nhập (5 lần gần nhất: IP + thời gian)

**Tab Quản lý người dùng:**
- Danh sách thành viên gia đình (avatar + tên + role: Admin / Viewer)
- Button: "+ Thêm thành viên"
- Mỗi member: nút sửa quyền (Admin / Viewer / Trẻ em) + nút xóa (danger)

**Tab Quyền truy cập:**
- Toggle per-member: Xem camera / Điều khiển robot / Xem nhật ký / Cài đặt

**Tab Thông báo & Âm thanh:**
- Toggle per-type với Lucide icon + mô tả:
  - [Frown icon] Tiếng khóc — ON/OFF
  - [UserX icon] Người lạ — ON/OFF
  - [BatteryLow icon] Pin yếu — ON/OFF
  - [BookOpen icon] Bài tập xong — ON/OFF
  - [WifiOff icon] Mất kết nối — ON/OFF
- Slider: Âm lượng loa robot (0–100%)
- Slider: Âm lượng thông báo app (0–100%)

**Tab Tính năng Robot Bi (Feature Toggles):**
- Toggle list:
  - Wake-word "Bi ơi" — ON/OFF
  - Chế độ giám sát an ninh — ON/OFF
  - Kể chuyện — ON/OFF
  - Trò chơi — ON/OFF
  - Nhạc — ON/OFF
  - Nhắc nhở nhiệm vụ — ON/OFF

---

#### G5. Cài đặt Tên & Giọng & Tính cách

**Tên robot:**
- Input text: tên hiển thị (mặc định "Bi")
- Radio giới tính: Trai / Gái / Trung tính (text label, không dùng emoji)

**Giọng nói:**
- Dropdown: Giọng Bắc (Hoài My) / Giọng Nam (Nam Minh) / Giọng trẻ em
- Button: [Volume2 icon] Nghe thử

**Tính cách:**
- Slider: Nghịch ngợm ←→ Ngoan ngoãn
- Slider: Hướng ngoại ←→ Hướng nội
- Slider: Năng động ←→ Bình tĩnh
- Preview box: "Bi sẽ trả lời: '[câu ví dụ tự động thay đổi theo slider]'"

**Chế độ Puppet:**
- Textarea: nhập câu muốn Bi đọc
- Quick template chips: "Đi ngủ nào!" / "Ăn cơm thôi!" / "Học bài đi con"
- Button Primary: [Megaphone icon] Gửi cho Bi đọc

---

#### G6. Giới hạn & Bộ lọc (Safety Controls)

**Giới hạn thời gian:**
- Toggle: Bật giới hạn thời gian tương tác
- Time picker: Tối đa X phút/ngày (slider 15–180 phút)
- Hiển thị đã dùng hôm nay: 45/60 phút (progress bar)

**Chế độ Không làm phiền:**
- Toggle: Bật chế độ DND
- Time range picker: Từ [21:00] đến [07:00]
- Preview: "Bi sẽ không trò chuyện từ 21:00 đến 07:00"

**Chế độ Tập trung (Focus Mode):**
- Toggle: Chỉ hỗ trợ bài học, tắt chơi game & trò chuyện tự do
- Dùng cho: giờ làm bài tập

**Bộ lọc nội dung:**
- Input + button thêm từ: danh sách từ cấm
- Toggle: Thông báo khi bé dùng từ trong danh sách

---

#### G7. Chế độ kỹ thuật (Advanced — cho người dùng nâng cao)

**Warning banner:** "⚠️ Các tính năng này dành cho người dùng nâng cao. Vui lòng cẩn thận."

**Nội dung:**
- Điều khiển nâng cao (motor raw commands)
- Cập nhật firmware: version hiện tại + button check + button update
- Nhật ký hệ thống: text log scroll, filter level (INFO/WARNING/ERROR), button copy
- Sao lưu & Khôi phục: button Backup → download JSON / button Restore → upload file
- Khởi động lại Robot (confirm dialog)

---

#### G8. Gọi video

**Layout:** Contact list + call modal

**Contact list:**
- Mỗi contact: avatar (initials) + tên + trạng thái (online/offline)
- Button: "+ Thêm liên hệ"
- Click contact → Call modal

**Call modal (khi đang gọi):**
- Video feed lớn (remote) + video nhỏ (local, corner)
- Tên người đang gọi + timer hh:mm:ss
- Controls:
  - [MicOff icon] Tắt mic (toggle)
  - [CameraOff icon] Tắt camera (toggle)
  - [PhoneOff icon] Kết thúc — danger, button lớn nhất, màu đỏ

---

### NHÓM H — CHỨC NĂNG PHỤ TRỒNG XUYÊN SUỐT

#### H1. Nhật ký cảm xúc bé

**Có thể truy cập từ:** Dashboard (widget) hoặc Nhật ký (filter "Cảm xúc")

**Nội dung:**
- Bar chart hoặc line chart 7 ngày: mỗi ngày có stack 4 màu (happy/sad/stressed/neutral)
- Dominant emotion hôm nay: icon lớn + nhãn
- Alert nếu streak buồn/căng thẳng ≥ 3 ngày: banner vàng "Bé có vẻ buồn 3 ngày liên tiếp 💙 Hãy dành thêm thời gian cho bé"
- Nhật ký chi tiết: mỗi ngày, mỗi emotion event có câu trích dẫn bé nói

---

#### H2. Đăng ký khuôn mặt thành viên

**Có thể truy cập từ:** Cài đặt → Quản lý người dùng

**Flow:**
- Danh sách khuôn mặt đã đăng ký (avatar + tên + số ảnh)
- Click "+ Thêm khuôn mặt": input tên + button upload ảnh (hoặc chụp từ camera robot)
- Preview ảnh đã upload
- Button: "Đăng ký" → loading → success toast
- Nút xóa khuôn mặt (confirm dialog)

---

#### H3. Lịch phát TTS theo giờ

**Có thể truy cập từ:** Thêm → Cài đặt Robot → Âm lượng & Thời gian

**Nội dung:**
- Danh sách lịch đã đặt: giờ + nội dung + ON/OFF toggle
- Button: "+ Thêm lịch mới"
  - Time picker
  - Textarea nội dung câu TTS
  - Repeat: Hàng ngày / Ngày trong tuần / Cuối tuần / Một lần
- Nút xóa lịch (swipe hoặc button)

---

#### H4. Sinh nhật thành viên

**Có thể truy cập từ:** Cài đặt → Quản lý người dùng (mỗi member có thêm field ngày sinh)

**Behavior annotation:**
- Nếu hôm nay là sinh nhật: Dashboard hiển thị banner vàng "🎂 Hôm nay là sinh nhật [tên]!"
- Robot display tự trigger birthday animation
- Push notification sáng sớm ngày sinh nhật

---

#### H5. Daily Check-in (Câu hỏi cuối ngày)

**Có thể truy cập từ:** Nhật ký → filter "Check-in"

**Nội dung:**
- Toggle bật/tắt tính năng + time picker (mặc định 20:00)
- Danh sách check-in đã ghi (ngày + câu trả lời của bé)
- Mỗi check-in: click để xem đầy đủ

---

## 5. LUỒNG ĐIỀU HƯỚNG (NAVIGATION FLOW)

```
[Login] → [Onboarding 4 steps] → [Dashboard]
                                       ↓
          ┌────────────────────────────┤
          ↓         ↓         ↓       ↓        ↓
      [Giám sát] [Học tập] [Nhật ký] [Thêm]  [Cài đặt]
          ↓         ↓         ↓       ↓
      [Camera]  [Bài học] [Thread] [Giải trí]
      [Joystick][Nhiệm vụ][Memory] [Mạng]
      [Events]  [Từ vựng] [Báo cáo][Robot Settings]
                [Lịch]             [Tài khoản]
                                   [Kỹ thuật]
                                   [Gọi video]
```

**Modal system** (không navigate, overlay):
- Puppet modal (từ Dashboard quick action hoặc Cài đặt)
- Confirm dialog (Xóa, Dừng robot, Đăng xuất tất cả)
- Toast notifications (4s auto-dismiss, top-right desktop / top-center mobile)
- Notification banner (slide down, 5s auto-dismiss, có màu theo loại sự kiện)

---

## 6. COMPONENT LIBRARY — CÁC THÀNH PHẦN TÁI SỬ DỤNG

> **Quy tắc code:** Dùng token class names, không hardcode hex. Ví dụ: `bg-primary` thay vì `bg-[#2563EB]`, `bg-bi-card dark:bg-bi-dark-card` thay vì `bg-white`.

### Semantic Tokens

Đã khai báo flat trong `tailwind.config.js` (xem section 11). Dùng trực tiếp:
```
bg-success   text-success   border-success   → #22C55E
bg-danger    text-danger    border-danger    → #EF4444
bg-warning   text-warning   border-warning   → #F59E0B
bg-info      text-info      border-info      → #0EA5E9
```
Kết hợp với opacity modifier khi cần background nhạt: `bg-danger/10`, `bg-warning/10`.

### Buttons
```
Primary:   bg-primary hover:bg-primary-dark text-white rounded-xl px-5 py-3 font-bold
           dark: bg-primary hover:bg-primary-dark (không đổi — đủ contrast cả 2 mode)

Secondary: bg-bi-card dark:bg-bi-dark-card text-primary border border-primary/30
           hover:bg-primary-soft dark:hover:bg-primary/10 rounded-xl px-5 py-3 font-bold

Danger:    bg-red-500 hover:bg-red-600 text-white rounded-xl px-5 py-3 font-bold
           dark: bg-red-600 hover:bg-red-700

Ghost:     bg-transparent text-primary hover:bg-primary-soft dark:hover:bg-primary/10
           rounded-xl px-5 py-3 font-semibold

Disabled:  opacity-40 cursor-not-allowed pointer-events-none
Loading:   opacity-70 cursor-wait — spinner thay text, button không disable hoàn toàn
```

**Bắt buộc:** Mọi button phải có visual feedback ngay khi click (`active:scale-95 transition-transform`).

### Cards
```
Standard:  bg-bi-card dark:bg-bi-dark-card rounded-2xl p-5 shadow-card
           border border-bi-border dark:border-bi-dark-border

Highlight: border-2 border-primary bg-primary-soft dark:bg-primary/10 rounded-2xl p-5

Warning:   border-2 border-amber-400 bg-amber-50 dark:bg-amber-900/20 rounded-2xl p-5

Danger:    border-2 border-red-400 bg-red-50 dark:bg-red-900/20 rounded-2xl p-5
```

### Status Badges
```
Online:   bg-green-100 text-green-700 dark:bg-green-900/30 dark:text-green-400
          — dot: bg-green-500 animate-pulse

Offline:  bg-slate-100 text-slate-500 dark:bg-slate-800 dark:text-slate-400
          — dot: bg-slate-400

Warning:  bg-amber-100 text-amber-700 dark:bg-amber-900/30 dark:text-amber-400
          — dot: bg-amber-500

Danger:   bg-red-100 text-red-600 dark:bg-red-900/30 dark:text-red-400
          — dot: bg-red-500 animate-pulse
```

### Form Inputs
```
Height:   h-12 (48px — đảm bảo 44px touch target)
Base:     border-2 border-bi-border dark:border-bi-dark-border rounded-xl
          bg-bi-card dark:bg-bi-dark-card text-bi-text dark:text-bi-dark-text
          px-4 py-3 w-full font-sans

Focus:    focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none

Error:    border-red-400 focus:border-red-500 focus:ring-red-200
          — error text: text-red-500 text-sm mt-1

Disabled: opacity-50 cursor-not-allowed bg-slate-50 dark:bg-slate-800
```

### Empty States
Mỗi màn hình cần annotation empty state riêng:
```
- Icon minh họa (emoji lớn hoặc illustration nhỏ)
- Tiêu đề: "Chưa có [nội dung]"
- Subtitle: hướng dẫn hành động tiếp theo
- Button CTA (nếu có hành động)
```

---

## 7. CÁC BEHAVIOR & STATES BẮT BUỘC ANNOTATION

### Streaming States (Camera & Audio — LAN Real-time)

> Ứng dụng hoạt động qua WebSocket LAN nội bộ, không phải CDN. Các component streaming phải có thiết kế riêng cho từng trạng thái mạng:

**Camera Feed States:**
```
idle (chưa bật):
  → Nền #0F172A, icon Camera (Lucide) ở giữa màu #475569
  → Text: "Nhấn 'Bật camera' để xem trực tiếp"

connecting (đang kết nối WebSocket):
  → Skeleton loading: animated gradient sweep trên nền tối
  → Spinner nhỏ góc trên phải + text "Đang kết nối..."
  → Timeout 10s → chuyển sang error state

streaming (active):
  → Video feed chiếm toàn bộ container
  → Badge "🔴 LIVE" + timer nhấp nháy góc trên trái
  → Overlay controls ẩn, hiện khi hover/tap

buffering (mất gói tin tạm thời, < 3s):
  → Overlay mờ 40% trên video + spinner nhỏ ở giữa
  → Video frame cuối giữ nguyên làm nền (không đen màn hình)
  → Không hiện error, tự recover

frame_loss (rớt frame liên tục > 3s):
  → Static noise effect (CSS: background noise pattern hoặc grain filter)
  → HOẶC: nền đen + icon Camera gạch chéo (Lucide CameraOff) màu #EF4444
  → Text: "Tín hiệu yếu — Kiểm tra kết nối WiFi"
  → Auto-retry button: "Thử lại"

disconnected (WebSocket đóng):
  → Nền #0F172A + icon CameraOff lớn màu #64748B
  → Text đỏ: "Mất kết nối với robot"
  → Button: "Kết nối lại"
```

**Audio Monitor States:**
```
idle:         Icon Mic (Lucide), nền xám nhạt
connecting:   Spinner + "Đang kết nối mic..."
active:       Waveform bars animation (5 bars, height thay đổi theo amplitude)
              Màu waveform = Tab Giám sát (#0EA5E9)
muted:        Waveform tĩnh + icon MicOff
error:        Icon MicOff đỏ + "Không thể kết nối mic"
```

**Joystick Real-time:**
```
locked:       Overlay mờ + icon Lock, không nhận input
unlocked:     Glow ring Primary khi active, no animation delay
sending:      Không có loading indicator — lệnh motor phải instant
disconnected: Joystick disabled + toast "Mất kết nối — lệnh không được gửi"
```
- **Spinner:** dùng cho action button sau khi click
- **Progress bar:** dùng cho upload file, kết nối lần đầu

### Error States
- API lỗi: inline error message bên trong card (không dùng alert() của browser)
- Network timeout: toast "Mất kết nối, đang thử lại…"
- Validation: error text đỏ ngay dưới input liên quan

### Success States
- Form submit: toast xanh "✅ Đã lưu thành công"
- Action completed: button brief disabled + check icon trước khi reset
- Robot action sent: toast "📡 Đã gửi lệnh đến Bi"

### Confirmation Dialogs (bắt buộc cho hành động phá hủy)
```
Title:  "Xác nhận [hành động]?"
Body:   Mô tả hậu quả không thể hoàn tác
Buttons: [Hủy] (secondary) + [Xác nhận] (danger)
```
Danh sách hành động BẮT BUỘC có confirm dialog:
- Xóa thiết bị khỏi tài khoản
- Đặt lại thiết bị (factory reset)
- Dừng robot khẩn cấp
- Đăng xuất tất cả thiết bị
- Xóa thành viên gia đình
- Xóa trí nhớ

---

## 8. ACCESSIBILITY — WCAG AA BẮT BUỘC

- Contrast ratio text/nền: tối thiểu 4.5:1 cho body text, 3:1 cho heading lớn
- Touch target: tối thiểu 44×44px — đặc biệt quan trọng cho Joystick controls
- Focus indicator: visible ring khi navigate bằng keyboard (outline 2px Primary)
- Không dùng màu đơn độc để truyền đạt thông tin — luôn kết hợp icon hoặc text
- Error messages: không chỉ đổi màu đỏ — phải có text mô tả lỗi
- Loading: aria-label cho spinner
- Modal: focus trap + ESC để đóng

---

## 9. ANNOTATION FORMAT CHO MỖI MÀN HÌNH

Mỗi màn hình Stitch tạo ra phải có:

```
[SCREEN NAME]
├── Breakpoints: [BP-SM] [BP-MD] [BP-LG] layout description
├── States: Default | Loading | Empty | Error | Success
├── Interactions:
│   ├── [Element]: hover → [visual change]
│   ├── [Element]: click → [action / navigate to]
│   └── [Element]: long-press → [action] (mobile only)
├── Data: API endpoint feeding this component
└── Notes: edge cases, constraints
```

---

## 10. ĐẦU RA YÊU CẦU TỪ STITCH

> ### ⚠️ LƯU Ý QUAN TRỌNG CHO AI — ĐỌC TRƯỚC KHI LÀM BẤT CỨ ĐIỀU GÌ
>
> Hãy đọc và ghi nhớ **toàn bộ** Design System trong tài liệu này: Design Tokens, Typography, Color System, Layout Rules, Animation Style, Component Library và tất cả Behavior States.
>
> **KHÔNG code toàn bộ ứng dụng ngay lập tức.** Tài liệu này là **Master Design Document** — dùng để AI học thuộc lòng phong cách, không phải lệnh để sinh code hết một lúc.
>
> Sau khi đọc xong, chỉ cần trả lời: **"Đã hiểu và ghi nhớ Design System Robot Bi."**
>
> Tôi sẽ yêu cầu từng màn hình cụ thể trong các câu lệnh tiếp theo. Mỗi lần chỉ làm **1 màn hình** hoặc **1 nhóm component** để đảm bảo chất lượng cao nhất.
>
> **Thứ tự ưu tiên implement khi được yêu cầu:**
> 1. Design Tokens file (`tokens.ts` hoặc `tailwind.config.js` extension)
> 2. Auth screens (Login → Register → Onboarding)
> 3. Dashboard
> 4. Giám sát (Camera + Controls)
> 5. Học tập
> 6. Nhật ký
> 7. Tab Thêm + sub-screens
> 8. Offline/Error screens

**Yêu cầu kỹ thuật cho mỗi màn hình được yêu cầu:**

1. **React component** — functional, TypeScript-friendly props interface
2. **Tailwind classes** — không inline style, không CSS file riêng
3. **Lucide React icons** — import đúng tên, không dùng emoji làm icon chức năng
4. **Dark mode** — mọi class màu phải có cặp `dark:` tương ứng
5. **Responsive** — mobile-first, breakpoint `md:` và `lg:` cho layout thay đổi
6. **States** — component phải handle đủ: loading, empty, error, success
7. **Annotation comment** — comment JSX giải thích behavior quan trọng
8. **Design tokens** — dùng Tailwind custom colors từ config, không hardcode hex

**Handoff checklist mỗi màn hình:**
- [ ] Tất cả interactive element có hover + active state
- [ ] Tất cả text đạt contrast WCAG AA
- [ ] Touch target ≥ 44px cho mọi button
- [ ] Dark mode không bị vỡ layout
- [ ] Streaming states đủ cho Camera/Audio component
- [ ] Empty state có mascot Robot Bi

---

---

## 11. TAILWIND CONFIG — DESIGN TOKENS MAPPING

Đây là phần mở rộng `tailwind.config.js` để AI generate đúng class names:

```js
// tailwind.config.js
module.exports = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: '#2563EB',
          dark:    '#1D4ED8',
          soft:    '#DBEAFE',
        },
        section: {
          home:    '#2563EB',
          monitor: '#0EA5E9',
          learn:   '#10B981',
          journal: '#8B5CF6',
          more:    '#F59E0B',
        },
        playful: {
          coral:     '#FF6B6B',
          sunshine:  '#FFD93D',
          mint:      '#6BCB77',
          sky:       '#4ECDC4',
          lavender:  '#C77DFF',
          peach:     '#FFB347',
        },
        // Light mode tokens
        bi: {
          bg:      '#F3F7FF',
          card:    '#FFFFFF',
          border:  '#E5EEFB',
          text:    '#0F172A',
          muted:   '#64748B',
        },
        // Dark mode tokens — dùng cặp với dark: prefix
        // bg-bi-bg dark:bg-bi-dark-bg
        // text-bi-text dark:text-bi-dark-text
        'bi-dark': {
          bg:      '#0F172A',
          card:    '#1E293B',
          border:  '#334155',
          text:    '#F1F5F9',
          muted:   '#94A3B8',
        },
        // Semantic tokens — dùng trực tiếp: bg-danger, text-success, border-warning
        success: '#22C55E',
        danger:  '#EF4444',
        warning: '#F59E0B',
        info:    '#0EA5E9',
      },
      fontFamily: {
        sans: ['Nunito', 'Poppins', 'system-ui', 'sans-serif'],
      },
      borderRadius: {
        'xl':  '16px',
        '2xl': '22px',
      },
      boxShadow: {
        card:  '0 16px 40px rgba(15,23,42,0.06)',
        modal: '0 24px 60px rgba(15,23,42,0.16)',
      },
      animation: {
        'bounce-soft': 'bounce-soft 3s ease-in-out infinite',
        'count-up':    'count-up 0.5s linear',
      },
    },
  },
  plugins: [],
}
```

> **⚠️ Quy tắc code quan trọng:** Trong React components, **KHÔNG dùng arbitrary hex** như `bg-[#2563EB]` hay `text-[#0F172A]`. Chỉ dùng token class names: `bg-primary`, `text-bi-text`, `bg-bi-dark-card`, v.v. Mục đích: đảm bảo design system nhất quán và dark mode hoạt động đúng.

---

---

### NHÓM I — APP SHELL

#### I1. App Shell Layout — Khung chung toàn ứng dụng

> Đây là màn hình **nên thiết kế đầu tiên** trước tất cả các tab, vì mọi màn hình khác đều nằm bên trong shell này.

**Desktop (≥ 1024px) — Sidebar layout:**
```
┌─────────────────────────────────────────────────────────┐
│ Sidebar 240px fixed  │  Header (greeting + notif + dark) │
│                      ├───────────────────────────────────┤
│  [Bot icon] Robot Bi │                                   │
│  ─────────────────   │       Content Area                │
│  [Home]  Trang chủ ← │       (flex-1 overflow-hidden)    │
│  [Shield] Giám sát   │                                   │
│  [Book]  Học tập     │                                   │
│  [BookM] Nhật ký     │                                   │
│  [More]  Thêm        │                                   │
│  ─────────────────   │                                   │
│  Robot status card   │                                   │
│  🟢 Online | Pin 87% │                                   │
│  ─────────────────   │                                   │
│  Avatar + Username   │                                   │
│  [LogOut] Đăng xuất  │                                   │
└─────────────────────────────────────────────────────────┘
```

**Tablet (768–1023px) — Collapsed sidebar:**
```
┌────────────────────────────────────────────────┐
│ 64px │  Header                                  │
│ [Home] ├──────────────────────────────────────┤
│ [Shield]│                                      │
│ [Book] │       Content Area (2 col)            │
│ [BookM]│                                      │
│ [More] │                                      │
│  [Bot] │                                      │
└────────────────────────────────────────────────┘
```
- Hover sidebar item → tooltip tên tab bên phải
- Active tab: background `section-[tab]` color, icon màu trắng

**Mobile (< 768px) — Bottom navigation:**
```
┌──────────────────────────────┐
│  Header (greeting + notif)   │
├──────────────────────────────┤
│                              │
│   Content Area               │
│   (scroll tự nhiên)          │
│                              │
├──────────────────────────────┤
│ [Home][Shield][Book][BookM][More] │
│  Trang  Giám   Học   Nhật  Thêm  │
│  chủ   sát    tập   ký          │
└──────────────────────────────┘
```
- Bottom nav: `fixed bottom-0 left-0 right-0 z-50 bg-bi-card dark:bg-bi-dark-card border-t`
- Content area: `pb-[calc(68px+env(safe-area-inset-bottom))]` — tránh bị nav che
- Active tab: icon + label đổi màu `section-[tab]`, dot indicator nhỏ phía trên icon

**Header component (mọi breakpoint):**
- Desktop: "Xin chào, [Tên]! 👋" text + ngày/giờ phải + [Bell icon] notification badge + [Moon/Sun icon] dark mode toggle
- Mobile: Logo "Bi" nhỏ bên trái + [Bell icon] + [Moon/Sun icon] bên phải
- Notification dropdown: slide down, max-h-80 scroll nội bộ, mỗi item có icon màu + text + time + "Đánh dấu đã đọc"

**Active nav state:**

> ⚠️ Tailwind không hỗ trợ class động như `text-section-[tab]`. Khi code React, phải map tab sang class cụ thể bằng object:

```ts
const sectionClasses = {
  home:    "text-section-home    bg-section-home/10    border-section-home",
  monitor: "text-section-monitor bg-section-monitor/10 border-section-monitor",
  learn:   "text-section-learn   bg-section-learn/10   border-section-learn",
  journal: "text-section-journal bg-section-journal/10 border-section-journal",
  more:    "text-section-more    bg-section-more/10    border-section-more",
};

// Dùng:
<NavItem className={sectionClasses[activeTab]} />
```

- Sidebar desktop active: `bg-section-*/10 text-section-* border-r-2 border-section-*`
- Sidebar tablet (collapsed) active: `bg-section-* text-white rounded-xl` cho icon
- Bottom mobile active: icon + label `text-section-*`, dot `bg-section-*` animate-bounce khi có notification

**Robot status mini-card (sidebar bottom, desktop only):**
- Dot trạng thái animate-pulse + text ngắn "Robot đang online" / "Mất kết nối"
- Pin % với color: xanh ≥50%, vàng 20–49%, đỏ <20%
- Click → navigate đến tab Giám sát

---

## 12. MVP IMPLEMENTATION PRIORITY

> Stitch chỉ cần thiết kế các màn hình trong danh sách **Phase 1 — MVP** trước. Các màn hình Phase 2 chỉ cần placeholder/coming-soon screen.

### Phase 1 — MVP (Thiết kế ngay)
1. **App Shell** (I1) — Sidebar, Bottom Nav, Header — **thiết kế đầu tiên**
2. **Auth:** Login (A1), Register (A2), Onboarding (A3)
3. **Dashboard** (C1) — no-scroll desktop, Bento Grid
4. **Giám sát** (D1) — Camera, Joystick, Events
5. **Học tập** (E1) — Progress, Tasks, Vocabulary, Schedule
6. **Nhật ký** (F1, F2, F3, F4) — Timeline, Thread, Memory, Report
7. **Tab Thêm** (G1–G7) — Giải trí, Mạng, Robot Settings, Account, Advanced
8. **Offline/Error** (B1, B2)

### Phase 2 — Future (Chỉ cần placeholder screen)
- Gọi video (G8) — "Sắp ra mắt"
- Đăng ký khuôn mặt (H2) — "Sắp ra mắt"
- Birthday Automation (H4) — UI nhỏ trong Settings
- Scheduled TTS (H3) — UI nhỏ trong Settings
- Weekly PDF Report Export — button trong F4
- Advanced Firmware Update — màn hình trong G7

---

## 13. DO / DON'T — BẮT BUỘC AI GHI NHỚ

### ✅ DO
- Dùng soft shadow, card bo tròn, màu sắc tươi sáng thân thiện.
- Tách rõ hành động nguy hiểm (danger button cách xa các button thường).
- Dùng Lucide React cho mọi icon chức năng.
- Ưu tiên readability và whitespace — không nhồi nhét thông tin.
- Mỗi section có màu nhận diện riêng, nhất quán icon + badge + accent.
- Mascot Robot Bi xuất hiện ở empty state, error, onboarding, reward.
- Dark mode luôn đi kèm mọi class màu (`text-bi-text dark:text-bi-dark-text`).
- Desktop/tablet dùng no-scroll page, content scroll nội bộ trong card.
- Animation playful cho reward/gamification, animation subtle cho data/settings.

### ❌ DON'T
- **Không** tạo UI kiểu "corporate admin dashboard" lạnh lẽo, màu xám/trắng thuần túy.
- **Không** tạo UI kiểu "game mobile neon" quá ồn ào, gradient neon trên nền tối.
- **Không** dùng emoji làm functional icon trong JSX (`<button>📷</button>` → SAI).
- **Không** hardcode hex trong React component (`bg-[#2563EB]` → SAI, dùng `bg-primary`).
- **Không** để desktop/tablet có thanh scroll dọc trang trên các tab chính.
- **Không** dùng Inter font (quá lạnh), Comic Sans (không chuyên nghiệp).
- **Không** code nhiều màn hình cùng lúc khi chưa được yêu cầu — mỗi lần 1 màn hình.
- **Không** bỏ qua dark mode class — mọi component phải có đủ `dark:` variant.
- **Không** để touch target < 44px cho bất kỳ button/control nào.

---

## 14. MOCK DATA SHAPES — D1 / E1 / F1

> Dùng cho development/prototype khi chưa có server thật. Kết hợp với mock data Dashboard ở phần trên.

```ts
// D1 — Giám sát
type RobotEvent = {
  id: string;
  type: "cry" | "motion" | "stranger" | "known_face" | "system" | "homework" | "offline";
  message: string;
  timestamp: string;        // ISO 8601
  severity: "info" | "warning" | "danger";
  clip_path: string | null; // đường dẫn clip MP4 nếu có
  read: boolean;
};

type MotorStatus = {
  mode: "simulation" | "connected" | "disconnected";
  speed: "low" | "medium" | "high";
  is_moving: boolean;
  last_command_at: string | null;
};

// E1 — Học tập
type LessonItem = {
  id: string;
  subject: "english" | "math" | "science" | "storytelling" | "creative";
  title: string;
  progress: number;         // số đã làm, VD: 20
  total: number;            // tổng cần làm, VD: 30
  unit: string;             // "từ" / "bài" / "phút"
  status: "completed" | "in_progress" | "pending" | "locked";
};

type TaskItem = {
  id: string;
  name: string;
  remind_time: string;      // "19:00"
  completed_today: boolean;
  stars: number;            // sao thưởng khi hoàn thành
};

type VocabWord = {
  emoji: string;
  word: string;             // "CAT"
  meaning: string;          // "Con mèo"
  phonetic: string;         // "/kæt/"
};

// F1 — Nhật ký
type ConversationThread = {
  session_id: string;
  title: string;            // auto-generated title
  started_at: string;
  turn_count: number;
  is_homework: boolean;
  preview: string;          // first 80 chars
};

type MemoryItem = {
  id: string;
  fact: string;             // "Bé thích ăn phở"
  source: "conversation" | "parent";
  timestamp: string;
};

type WeeklyReport = {
  period_days: 7;
  hours: number;            // giờ tương tác tổng
  words: number;            // từ học được
  stories: number;          // số câu chuyện
  tasks_completed: number;
  avg_emotion: "happy" | "neutral" | "sad" | "stressed";
  emotion: {
    breakdown: { happy: number; neutral: number; sad: number; stressed: number };
    alert: boolean;
    alert_message: string;
  };
  daily_activity: Array<{ hour: number; count: number }>;
};
```

---

*Tài liệu này được tạo cho dự án Robot Bi — Phiên bản 7.0 — Tháng 5/2026*
*Cập nhật v7: Fix semantic tokens nhất quán (xóa block semantic{} mâu thuẫn, giữ flat config), fix active nav class động → sectionClasses object với annotation Tailwind*
