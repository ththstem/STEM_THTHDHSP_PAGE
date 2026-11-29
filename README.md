<div align="center">

# STEM Club Website

**Official website of the STEM Club, Experimental High School HCMUE**

Activities, technical products, members and contact, all in one lightweight static site.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20Database-FFCA28?logo=firebase&logoColor=black)
![Bilingual](https://img.shields.io/badge/Language-EN%20%7C%20VI-A35139)

[English](#english) · [Tiếng Việt](#tiếng-việt)

</div>

---

<a id="english"></a>

# English

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Tech Stack](#tech-stack)
4. [Project Structure](#project-structure)
5. [Getting Started](#getting-started)
6. [Configuration](#configuration)
7. [Data Model](#data-model)
8. [Deployment](#deployment)
9. [Customization](#customization)
10. [Contact](#contact)

## Overview

This is the official website of the **STEM Club** at **Experimental High School HCMUE** (Ho Chi Minh City University of Education). It showcases the club's activities and events, technical products and the people behind them, and gives visitors a direct way to reach the team.

The whole site is a **single static `index.html` file** with no build step. Content is stored in **Firebase Realtime Database** and updates in real time for every visitor.

| Role | Member |
|---|---|
| **Website Founder** | Lai Lý Thủy Tiên |
| **Website Co-Founder** | Nguyễn Hà Phương |

## Features

- **Bilingual interface (VI / EN)**: one-click language switch. Posts can carry an optional English version.
- **Light / Dark mode**: choices for language and theme are remembered in the browser.
- **Home**: hero banner, live statistics and the latest activities and technical products.
- **Activities & Events / Technical Products**: post lists with category tags and dates.
- **Social-style post page**: author header, italic summary, full content with auto-linked URLs, and a compact horizontal image strip with fullscreen lightbox (arrow keys and swipe supported).
- **Members page**: leadership team, members, advisors and alumni, organized by term (Gen). Each person can show an avatar, role, short quote (max 150 characters) and contact email. If no avatar is uploaded, the initials of the last two words of the name are shown.
- **Contact page**: topic selector (Questions / Collaboration / Report a bug), name, email and message. Messages are delivered automatically to the club's inbox.
- **Fully responsive**: designed for phones, tablets and desktops.

## Tech Stack

| Layer | Technology |
|---|---|
| Markup & logic | HTML5, CSS3, vanilla JavaScript (ES6+) |
| Database | Firebase Realtime Database (compat SDK 9.23.0) |
| Contact delivery | [FormSubmit](https://formsubmit.co) |
| Fonts | Inter, Source Serif 4, Fraunces (Google Fonts) |
| Hosting | Any static host, e.g. GitHub Pages |

No frameworks, no bundlers, no dependencies to install.

## Project Structure

```
.
├── index.html                  # The entire website (HTML + CSS + JS)
├── STEM_THTHDHSP_LOGO.png      # Club logo (header, footer, favicon)
├── CLB.jpg                     # Home page banner image
└── README.md
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. **Add the image files** `STEM_THTHDHSP_LOGO.png` and `CLB.jpg` next to `index.html`.
3. **Run locally** with any static server (opening the file directly may block the contact form):
   ```bash
   # Python
   python -m http.server 8000
   # or Node.js
   npx serve .
   ```
4. Open `http://localhost:8000`.

## Configuration

All settings are constants at the top of the `<script>` block in `index.html`.

| Constant | Purpose |
|---|---|
| `firebaseConfig` | Your Firebase project settings (including `databaseURL`) |
| `CONTACT_EMAIL` | Inbox that receives contact messages |
| `FB_URL` | Club Facebook page |
| `LOGO`, `HERO_IMAGE` | File names of the logo and banner image |

### Activate the contact form (one time)

The contact form uses FormSubmit. After deploying, send one test message from the Contact page. A confirmation email is sent to `CONTACT_EMAIL`. Click **Activate** in that email, and all later messages arrive automatically.

## Data Model

Everything lives under one Realtime Database node, `stem_club`:

```jsonc
{
  "stem_club": {
    "hero":  { "title": "", "desc": "", "titleEn": "", "descEn": "" },
    "totalViews": 100,
    "stem": [               // Activities & Events
      {
        "id": 1700000000000,
        "title": "", "summary": "", "content": "", "tag": "",
        "titleEn": "", "summaryEn": "", "contentEn": "",   // optional
        "images": ["data:image/jpeg;base64,...", "https://..."],  // first = cover
        "date": "dd/mm/yyyy"
      }
    ],
    "sp": [ /* Technical Products, same structure as "stem" */ ],
    "members": {
      "terms":  [ { "id": "", "from": 2025, "to": 2026, "gen": "3", "label": "2025 - 2026" } ],
      "people": [
        {
          "id": "", "cat": "leadership | member | advisor | alumni",
          "term": "<term id or empty>", "alumni": false,
          "role": "", "name": "", "avatar": "", "quote": "", "email": ""
        }
      ]
    }
  }
}
```

## Deployment

**GitHub Pages**

1. Push the project to GitHub.
2. Go to **Settings -> Pages**.
3. Under *Build and deployment*, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be available at `https://<your-username>.github.io/<your-repo>/`.

It also works on Netlify, Vercel, Firebase Hosting, or any static host.

## Customization

The color palette is defined as CSS variables at the top of the stylesheet.

| Name | Hex |
|---|---|
| Palladian | `#EEE9DF` |
| Oatmeal | `#C9C1B1` |
| Blue Fantastic | `#2C3B4D` |
| Burning Flame | `#FFB162` |
| Truffle Trouble | `#A35139` |
| Abyssal Anchorfish Blue | `#1B2632` |

Light and dark themes are defined in the `[data-theme="light"]` and `[data-theme="dark"]` blocks. All interface text lives in the `I18N` object, so adding or editing a translation is a single place.

## Contact

**STEM Club, Experimental High School HCMUE**

- Address: 280 An Duong Vuong, Cho Quan Ward, Ho Chi Minh City
- Email: [ththstem@hcmue.edu.vn](mailto:ththstem@hcmue.edu.vn)
- Facebook: [facebook.com/STEMthth](https://www.facebook.com/STEMthth?locale=vi_VN)

© 2026 STEM Club, Experimental High School HCMUE. All rights reserved.

[Back to top](#stem-club-website)

---

<a id="tiếng-việt"></a>

# Tiếng Việt

## Mục lục

1. [Giới thiệu](#giới-thiệu)
2. [Tính năng](#tính-năng)
3. [Công nghệ](#công-nghệ)
4. [Cấu trúc dự án](#cấu-trúc-dự-án)
5. [Bắt đầu](#bắt-đầu)
6. [Cấu hình](#cấu-hình)
7. [Mô hình dữ liệu](#mô-hình-dữ-liệu)
8. [Triển khai](#triển-khai)
9. [Tùy chỉnh](#tùy-chỉnh)
10. [Liên hệ](#liên-hệ)

## Giới thiệu

Đây là website chính thức của **CLB STEM** trường **Trung học Thực hành Đại học Sư phạm TP.HCM (Experimental High School HCMUE)**. Website giới thiệu các hoạt động, sản phẩm kỹ thuật và đội ngũ của CLB, đồng thời giúp người truy cập liên hệ trực tiếp với CLB.

Toàn bộ website là **một tệp `index.html` tĩnh**, không cần bước build. Nội dung được lưu trên **Firebase Realtime Database** và cập nhật theo thời gian thực cho mọi người truy cập.

| Vai trò | Thành viên |
|---|---|
| **Website Founder** | Lai Lý Thủy Tiên |
| **Website Co-Founder** | Nguyễn Hà Phương |

## Tính năng

- **Giao diện song ngữ (VI / EN)**: đổi ngôn ngữ chỉ với một lần bấm. Bài viết có thể kèm bản tiếng Anh tùy chọn.
- **Chế độ sáng / tối**: lựa chọn ngôn ngữ và giao diện được ghi nhớ trên trình duyệt.
- **Trang chủ**: banner, số liệu thống kê trực tiếp, các hoạt động và sản phẩm kỹ thuật mới nhất.
- **Hoạt động & Sự kiện / Sản phẩm Kỹ thuật**: danh sách bài viết kèm chuyên mục và ngày đăng.
- **Trang bài viết kiểu bài đăng mạng xã hội**: phần đầu có tên tác giả, tóm tắt in nghiêng, nội dung đầy đủ (tự nhận diện liên kết) và thanh ảnh cuộn ngang gọn gàng, bấm vào để xem toàn màn hình (hỗ trợ phím mũi tên và vuốt).
- **Trang Thành viên**: ban chủ nhiệm, thành viên, ban cố vấn và alumni, chia theo nhiệm kỳ (Gen). Mỗi người có thể có avatar, chức vụ, câu nói ngắn (tối đa 150 ký tự) và email liên hệ. Nếu không tải avatar, hệ thống hiển thị chữ cái đầu của hai chữ cuối trong họ tên.
- **Trang Liên hệ**: chọn chủ đề (Câu hỏi / Hợp tác CLB / Báo lỗi), nhập tên, email và tin nhắn. Tin nhắn được gửi tự động về hộp thư của CLB.
- **Responsive hoàn toàn**: hiển thị tốt trên điện thoại, máy tính bảng và máy tính.

## Công nghệ

| Thành phần | Công nghệ |
|---|---|
| Giao diện & logic | HTML5, CSS3, JavaScript thuần (ES6+) |
| Cơ sở dữ liệu | Firebase Realtime Database (compat SDK 9.23.0) |
| Gửi liên hệ | [FormSubmit](https://formsubmit.co) |
| Phông chữ | Inter, Source Serif 4, Fraunces (Google Fonts) |
| Hosting | Bất kỳ dịch vụ host tĩnh, ví dụ GitHub Pages |

Không dùng framework, không cần bundler, không có gói phụ thuộc cần cài đặt.

## Cấu trúc dự án

```
.
├── index.html                  # Toàn bộ website (HTML + CSS + JS)
├── STEM_THTHDHSP_LOGO.png      # Logo CLB (header, footer, favicon)
├── CLB.jpg                     # Ảnh banner trang chủ
└── README.md
```

## Bắt đầu

1. **Clone repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<ten-nguoi-dung>/<ten-repo>.git
   cd <ten-repo>
   ```
2. **Thêm hai tệp ảnh** `STEM_THTHDHSP_LOGO.png` và `CLB.jpg` cùng thư mục với `index.html`.
3. **Chạy thử trên máy** bằng một static server bất kỳ (mở trực tiếp tệp có thể làm form liên hệ bị chặn):
   ```bash
   # Python
   python -m http.server 8000
   # hoặc Node.js
   npx serve .
   ```
4. Mở `http://localhost:8000`.

## Cấu hình

Mọi thiết lập nằm ở các hằng số đầu khối `<script>` trong `index.html`.

| Hằng số | Chức năng |
|---|---|
| `firebaseConfig` | Thông tin dự án Firebase (gồm `databaseURL`) |
| `CONTACT_EMAIL` | Hộp thư nhận tin nhắn liên hệ |
| `FB_URL` | Trang Facebook của CLB |
| `LOGO`, `HERO_IMAGE` | Tên tệp logo và ảnh banner |

### Kích hoạt form liên hệ (làm một lần)

Form liên hệ dùng FormSubmit. Sau khi triển khai, hãy gửi thử một tin nhắn từ trang Liên hệ. Một email xác nhận sẽ gửi về `CONTACT_EMAIL`. Bấm **Activate** trong email đó, từ đó các tin nhắn sau sẽ về hộp thư tự động.

## Mô hình dữ liệu

Toàn bộ dữ liệu nằm trong một node của Realtime Database là `stem_club`:

```jsonc
{
  "stem_club": {
    "hero":  { "title": "", "desc": "", "titleEn": "", "descEn": "" },
    "totalViews": 100,
    "stem": [               // Hoạt động & Sự kiện
      {
        "id": 1700000000000,
        "title": "", "summary": "", "content": "", "tag": "",
        "titleEn": "", "summaryEn": "", "contentEn": "",   // tùy chọn
        "images": ["data:image/jpeg;base64,...", "https://..."],  // ảnh đầu = ảnh đại diện
        "date": "dd/mm/yyyy"
      }
    ],
    "sp": [ /* Sản phẩm kỹ thuật, cấu trúc giống "stem" */ ],
    "members": {
      "terms":  [ { "id": "", "from": 2025, "to": 2026, "gen": "3", "label": "2025 - 2026" } ],
      "people": [
        {
          "id": "", "cat": "leadership | member | advisor | alumni",
          "term": "<id nhiệm kỳ hoặc để trống>", "alumni": false,
          "role": "", "name": "", "avatar": "", "quote": "", "email": ""
        }
      ]
    }
  }
}
```

## Triển khai

**GitHub Pages**

1. Đẩy dự án lên GitHub.
2. Vào **Settings -> Pages**.
3. Ở mục *Build and deployment*, chọn **Deploy from a branch**, chọn nhánh `main` và thư mục `/ (root)`, rồi lưu.
4. Website sẽ có địa chỉ `https://<ten-nguoi-dung>.github.io/<ten-repo>/`.

Cũng có thể dùng Netlify, Vercel, Firebase Hosting hoặc bất kỳ host tĩnh nào.

## Tùy chỉnh

Bảng màu được khai báo bằng biến CSS ở đầu phần stylesheet.

| Tên màu | Mã màu |
|---|---|
| Palladian | `#EEE9DF` |
| Oatmeal | `#C9C1B1` |
| Blue Fantastic | `#2C3B4D` |
| Burning Flame | `#FFB162` |
| Truffle Trouble | `#A35139` |
| Abyssal Anchorfish Blue | `#1B2632` |

Giao diện sáng và tối nằm trong hai khối `[data-theme="light"]` và `[data-theme="dark"]`. Toàn bộ chữ trên giao diện nằm trong đối tượng `I18N`, nên thêm hoặc sửa bản dịch chỉ cần làm ở một chỗ.

## Liên hệ

**CLB STEM, Trường Trung học Thực hành Đại học Sư phạm TP.HCM**

- Địa chỉ: 280 An Dương Vương, Phường Chợ Quán, TP. HCM
- Email: [ththstem@hcmue.edu.vn](mailto:ththstem@hcmue.edu.vn)
- Facebook: [facebook.com/STEMthth](https://www.facebook.com/STEMthth?locale=vi_VN)

© 2026 STEM Club, Experimental High School HCMUE. All rights reserved.

[Lên đầu trang](#stem-club-website)
```
