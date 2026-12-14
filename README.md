# onflo-qc-ndt-board

QEHS / QC-NDT display board · Bảng hiển thị QEHS / QC-NDT

One static page (`index.html`). No build step, no server code.
Một trang tĩnh (`index.html`). Không cần build, không cần máy chủ.

## Before you publish · Trước khi đưa lên

- The published page is normally **public**: anyone with the address can see the board frame, the company name and the Power BI report links.
  The data itself still needs a Microsoft sign-in with access to the reports.
- Trang sau khi deploy thường là **công khai**: ai có địa chỉ đều thấy khung trang, tên công ty và link report Power BI.
  Số liệu vẫn cần đăng nhập Microsoft và có quyền xem report.
- Get approval from IT or your manager first. · Nên xin phép IT hoặc quản lý trước.

## 1. Upload · Tải lên GitHub

1. https://github.com/new → Repository name: `onflo-qc-ndt-board` → **Create repository**.
2. Click **uploading an existing file** (or **Add file → Upload files**).
3. Drag **all five files** from this folder into the page → **Commit changes**.

## 2. Deploy with GitHub Pages

1. Repository **Settings → Pages**.
2. **Source**: Deploy from a branch. **Branch**: `main`, folder `/ (root)` → **Save**.
3. Wait 1–3 minutes, then open `https://<account>.github.io/onflo-qc-ndt-board/`.

On a free GitHub account, Pages needs a **public** repository. A private repository needs a paid plan.
Tài khoản GitHub miễn phí chỉ bật Pages được cho repository **public**; repository private cần gói trả phí.

## Or: Azure Static Web Apps · Hoặc dùng Azure

Works with a private repository. Needs an Azure subscription.
Dùng được với repository private, nhưng cần có Azure subscription.

Azure portal → **Create → Static Web App** → Source: GitHub → pick this repository → Build preset: **Custom**, App location: `/`, leave the API and output locations empty.

## On the display PC · Trên máy chiếu

- Sign in to Power BI in the same browser first. · Đăng nhập Power BI trên cùng trình duyệt trước.
- If a frame keeps showing "Sign in", allow third-party cookies for `[*.]powerbi.com` and `[*.]microsoftonline.com`.
  Nếu khung cứ hiện "Sign in", cho phép cookie bên thứ ba cho hai địa chỉ trên.
- Press F11 for full screen; the arrow keys change page. · Bấm F11 để toàn màn hình; phím mũi tên để chuyển trang.

## Tablet (Android / Samsung) · Máy tính bảng

- Tap **FULL SCREEN** at the top of the board. · Bấm **FULL SCREEN** ở đầu trang.
- To open full screen every time: Chrome menu **⋮ → Add to Home screen → Install**, then open the board from the **QEHS Board** icon.
  Để lần nào mở cũng toàn màn hình: menu **⋮** của Chrome → **Thêm vào màn hình chính → Cài đặt**, rồi mở bằng biểu tượng **QEHS Board**.
- Set the screen timeout to a long time in the tablet settings. · Chỉnh thời gian tự tắt màn hình của tablet cho dài.

## Update · Cập nhật

Numbers update by themselves from Power BI. Upload the files again only when the page design changes:
`index.html`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `README.md`.
Số liệu tự cập nhật từ Power BI. Chỉ tải lại các file trên khi đổi giao diện.
