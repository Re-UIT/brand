![Re:UIT — Bộ nhận diện thương hiệu](./banners/brand-readme-banner.png)

<div align="center">
  <h1>Re:UIT<br>Bộ nhận diện thương hiệu</h1>

  <p>
    Kho lưu trữ tập trung bộ nhận diện thương hiệu của dự án <strong>Re:UIT</strong> — gồm logo các biến thể (SVG/PNG nền trong suốt), avatar tổ chức, icon ứng dụng, bảng màu, typography và quy tắc sử dụng thống nhất trên web, ứng dụng và ấn phẩm truyền thông.
  </p>

  <p>
    <a href="#quy-ước-đặt-tên">Quy ước đặt tên</a> ·
    <a href="#hệ-thống-logo">Logo</a> ·
    <a href="#quy-tắc-sử-dụng">Quy tắc</a> ·
    <a href="#tài-nguyên-bên-thứ-ba">Bên thứ ba</a> ·
    <a href="#bản-quyền-và-phạm-vi-sử-dụng">Bản quyền</a>
  </p>
</div>

> **Lưu ý:** **Re:UIT** là dự án do sinh viên phát triển nhằm làm mới giao diện, cải thiện trải nghiệm người dùng cho hệ sinh thái web của Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM (UIT). Đây **không phải** ứng dụng hay kênh truyền thông chính thức của Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM.

---

## Quy ước đặt tên

| Ngữ cảnh                     | Cách viết chuẩn        | Ghi chú                                                                                               |
| :--------------------------- | :--------------------- | :---------------------------------------------------------------------------------------------------- |
| **Văn bản, tiêu đề, UI**     | `Re:UIT`               | Viết liền, không thêm khoảng trắng sau dấu hai chấm (`:`).                                            |
| **URL, repo, package, slug** | `re-uit` hoặc `reuit`  | Không dùng dấu `:` để tránh lỗi đường dẫn và hệ thống tệp.                                            |
| **Hashtag truyền thông**     | `#ReUIT`               | Viết hoa chữ đầu để dễ đọc.                                                                           |
| **Tên file trong `logos/`**  | `kebab-case` + màu nét | Hậu tố `black` / `white` chỉ **màu của chính nét logo** (không phải màu nền tích hợp sẵn trong file). |

---

## Hệ thống logo

Logo chính của **Re:UIT** thuộc dạng _wordmark_ hình học đơn sắc cắt nét (_stencil_), gồm 2 biến thể bố cục:

| Biến thể         | Bố cục                                                                  | SVG (gốc)                                                                                               | PNG (nền trong suốt)                                                                                    | Nơi sử dụng phù hợp                                                    |
| :--------------- | :---------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------- |
| **`horizontal`** | `R` xếp trên `e`, dấu `:` ở giữa, cạnh khối `UIT`                       | [`black`](./logos/svg/re-uit-horizontal-black.svg) · [`white`](./logos/svg/re-uit-horizontal-white.svg) | [`black`](./logos/png/re-uit-horizontal-black.png) · [`white`](./logos/png/re-uit-horizontal-white.png) | Navbar web, header/footer, banner README, bìa slide, tài liệu          |
| **`stacked`**    | `Re:` dàn ngang phía trên, `UIT` xếp ngay bên dưới thành khối gần vuông | [`black`](./logos/svg/re-uit-stacked-black.svg) · [`white`](./logos/svg/re-uit-stacked-white.svg)       | [`black`](./logos/png/re-uit-stacked-black.png) · [`white`](./logos/png/re-uit-stacked-white.png)       | Avatar GitHub/Discord, icon ứng dụng Electron, sticker, huy hiệu vuông |

Tất cả các file trong `logos/` đều **không có lớp nền (trong suốt)**.

**Chọn cách dùng phù hợp:**

- **Dùng `.svg` trong `logos/svg/`** cho web, tài liệu vector, Figma/Illustrator, Markdown (`<img>`/`<picture>`) hoặc in ấn để giữ độ sắc nét ở mọi kích thước.
- **Nhúng SVG trực tiếp trong mã nguồn (`re-uit`):** Có thể đổi thuộc tính màu sang `fill="currentColor"` để điều khiển linh hoạt bằng CSS thay vì import song song cả hai bản `black` và `white`.
- **Dùng `.png` trong `logos/png/`** cho Google Slides, bài đăng mạng xã hội hoặc các công cụ không hỗ trợ chèn SVG trực tiếp.
- **Dùng file trong `app-icons/`** khi cần đặt avatar vuông/tròn hoặc đóng gói bộ cài ứng dụng — không dùng thẳng file trong suốt trong `logos/` làm avatar để tránh bị mất nét hoặc xén góc chữ.

---

## Quy tắc sử dụng

### Nên làm

- Giữ nguyên tỉ lệ gốc khi phóng to hoặc thu nhỏ logo.
- Đảm bảo độ tương phản rõ ràng: dùng bản `black` trên nền sáng và bản `white` trên nền tối hoặc nền xanh đậm.
- Chừa vùng đệm trống (_clear space_) đủ thoáng quanh logo, đặc biệt khi đặt bản `stacked` vào khung bo tròn.
- Khi hiển thị ở kích thước nhỏ cho người dùng mới, nên đặt kèm tên văn bản **`Re:UIT`** hoặc mô tả ngắn để dễ nhận diện do các nét _stencil_ cách điệu.

### Không được phép

- Không kéo giãn, bóp méo, xoay nghiêng hoặc thay đổi khoảng cách giữa các ký tự bên trong logo.
- Không tự ý thêm dấu cách thành `Re: UIT` trong tiêu đề hoặc tên sản phẩm.
- Không đặt bản `white` lên nền sáng hoặc `black` lên nền tối.
- Không tự ý thêm viền (`stroke`), đổ bóng (`drop shadow`), gradient hay hiệu ứng làm mờ lên file logo gốc.
- Không ghép logo **Re:UIT** với logo chính thức của UIT theo cách dễ gây hiểu nhầm đây là sản phẩm do nhà trường phát hành.

---

## Tài nguyên bên thứ ba

Thư mục [`./third-party/`](./third-party/) lưu tài nguyên **không thuộc bộ nhận diện gốc của Re:UIT**, được tách riêng để rõ ràng về quyền sở hữu và giấy phép. Thư mục này chỉ giữ **1 file SVG** đã hiệu chỉnh (không tạo thêm các biến thể đen/trắng tùy tiện).

### `third-party/uit-logo-compact.svg`

- **Mô tả:** Logo rút gọn của Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM (UIT).
- **Quyền sở hữu:** Thiết kế logo gốc thuộc về UIT. File này chỉ được lưu giữ để tham khảo và minh họa trong phạm vi dự án sinh viên **Re:UIT**, không mang hàm ý được nhà trường bảo trợ hay phát hành chính thức.
- **Nguồn gốc bản vector:** Chỉnh sửa từ [`Logo_UIT_updated.svg`](https://vi.wikipedia.org/wiki/T%E1%BA%ADp_tin:Logo_UIT_updated.svg) trên Wikipedia / Wikimedia Commons (tạo ngày 12/05/2021, tác giả ghi nhận: `HannaUIT`, phiên bản cập nhật 14/03/2023 bởi `ABAL1412`; nguồn dẫn trên Wikipedia: [`haitrieu.com`](https://haitrieu.com/blogs/vector-logo-truong-dai-hoc-cong-nghe-thong-tin-dhqg-tp-hcm-uit/)).
- **Thay đổi đã thực hiện:** Điều chỉnh lại tỉ lệ kích thước bằng AI và hiệu chỉnh lại màu sắc để khớp hơn với bộ nhận diện chính thức của trường (do bộ nhận diện chính thức không cung cấp sẵn file `.svg`).
- **Giấy phép bản vector:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Theo điều khoản _ShareAlike_, bản SVG đã chỉnh sửa này tiếp tục được chia sẻ theo giấy phép **CC BY-SA 4.0** (chỉ áp dụng riêng cho file trong `third-party/`, không áp dụng cho logo hay tài sản riêng của Re:UIT).

Chi tiết xem tại [`./third-party/README.md`](./third-party/README.md).

---

## Bản quyền và phạm vi sử dụng

- **Tài nguyên riêng của Re:UIT** (`logos/`, `app-icons/` và nội dung hướng dẫn này) thuộc quyền quản lý của dự án **Re:UIT** và không phát hành theo giấy phép mã nguồn mở (như MIT).
  - **Được phép:** Sử dụng để giới thiệu, viết bài, làm tài liệu, thuyết trình hoặc liên kết tới dự án Re:UIT (giữ nguyên tỉ lệ và đúng quy tắc ở trên).
  - **Không được phép:** Tự ý chỉnh sửa logo để phân phối sản phẩm khác hoặc sử dụng gây nhầm lẫn là ấn phẩm chính thức của UIT hay của nhóm phát triển Re:UIT.
- **Tài nguyên bên thứ ba** (`third-party/`) tuân theo điều khoản riêng ghi tại [`./third-party/README.md`](./third-party/README.md).

---

## Liên kết

- **Tổ chức GitHub:** `https://github.com/re-uit`
- **Mã nguồn chính:** `https://github.com/re-uit/re-uit` _(cập nhật nếu đổi tên repo)_
- **Trang chủ / Tải ứng dụng:** `https://re-uit.github.io` _(cập nhật khi triển khai)_
- **Báo lỗi & góp ý tài nguyên:** [Mở Issue tại repo này](../../issues)
