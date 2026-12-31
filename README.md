![Re:UIT — Bộ nhận diện thương hiệu](./banners/brand-readme-banner.png)

<div align="center">
  <h1>Re:UIT<br>Bộ nhận diện thương hiệu</h1>

  <p>
    Kho lưu trữ tập trung bộ nhận diện thương hiệu của dự án <strong>Re:UIT</strong> — gồm logo các biến thể (SVG/PNG nền trong suốt), avatar tổ chức, icon ứng dụng, banner và quy tắc sử dụng thống nhất trên web, ứng dụng và ấn phẩm truyền thông.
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
| **`horizontal`** | `R` xếp trên `e`, dấu `:` ở giữa, cạnh khối `UIT`                       | [`black`](./logos/re-uit-horizontal-black.svg) · [`white`](./logos/re-uit-horizontal-white.svg) | [`black`](./logos/exports/re-uit-horizontal-black.png) · [`white`](./logos/exports/re-uit-horizontal-white.png) | Navbar web, header/footer, banner README, bìa slide, tài liệu          |
| **`stacked`**    | `Re:` dàn ngang phía trên, `UIT` xếp ngay bên dưới thành khối gần vuông | [`black`](./logos/re-uit-stacked-black.svg) · [`white`](./logos/re-uit-stacked-white.svg)       | [`black`](./logos/exports/re-uit-stacked-black.png) · [`white`](./logos/exports/re-uit-stacked-white.png)       | Avatar GitHub/Discord, icon ứng dụng Electron, sticker, huy hiệu vuông |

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

Thư mục [`./third-party/`](./third-party/) lưu tài nguyên **không thuộc bộ nhận diện gốc của Re:UIT**, được tách riêng để rõ ràng về quyền sở hữu và giấy phép (không tạo thêm biến thể đen/trắng tùy tiện nếu giao diện thực tế chưa cần).

### `third-party/uit-logo-compact.svg`

- **Mô tả:** Logo rút gọn của Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM (UIT).
- **Quyền sở hữu:** Thiết kế logo gốc thuộc về UIT. File này chỉ được lưu giữ để tham khảo và minh họa trong phạm vi dự án sinh viên **Re:UIT**, không mang hàm ý được nhà trường bảo trợ hay phát hành chính thức.
- **Nguồn gốc bản vector:** Chỉnh sửa từ [`Logo_UIT_updated.svg`](https://vi.wikipedia.org/wiki/T%E1%BA%ADp_tin:Logo_UIT_updated.svg) trên Wikipedia / Wikimedia Commons (tạo ngày 12/05/2021, tác giả ghi nhận: `HannaUIT`, phiên bản cập nhật 14/03/2023 bởi `ABAL1412`; nguồn dẫn trên Wikipedia: [`haitrieu.com`](https://haitrieu.com/blogs/vector-logo-truong-dai-hoc-cong-nghe-thong-tin-dhqg-tp-hcm-uit/)).
- **Thay đổi đã thực hiện:** Điều chỉnh lại tỉ lệ kích thước bằng AI và hiệu chỉnh lại màu sắc để khớp hơn với bộ nhận diện chính thức của trường (do bộ nhận diện chính thức không cung cấp sẵn file `.svg`).
- **Giấy phép bản vector:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Theo điều khoản _ShareAlike_, bản SVG đã chỉnh sửa này tiếp tục được chia sẻ theo giấy phép **CC BY-SA 4.0** (chỉ áp dụng riêng cho `uit-logo-compact.svg`, không áp dụng cho tài nguyên bên thứ ba khác hay logo/tài sản riêng của Re:UIT).

### `third-party/wecode-logo.svg`

- **Mô tả:** Biểu tượng (_monogram_) lồng ghép chữ **`WE`** và **`CODE`** của hệ thống chấm bài tự động Wecode.
- **Quyền sở hữu & nguồn tham khảo:** Thiết kế gốc thuộc về tác giả / đơn vị vận hành Wecode — kho mã nguồn [`truongan/wecode-judge`](https://github.com/truongan/wecode-judge) (`TrườngAn PhạmNguyễn`, _fork_ từ [`mjnaderi/Sharif-Judge`](https://github.com/mjnaderi/Sharif-Judge)), tham khảo tại commit `3837ace`.
- **Thay đổi đã thực hiện:** Vẽ lại hoàn toàn dạng vector từ phần _monogram_ trên ảnh PNG gốc độ phân giải thấp (phối 2 màu xám nhạt/trắng kèm thanh ngang và chữ `WE CODE` / `WeCode`); chuyển về **1 màu phẳng (đơn sắc)**, lược bỏ thanh ngang và dòng chữ đi kèm, thêm khe tách giữa `W`–`D`, khấc nhấn chữ `O` và chỉnh lại tỉ lệ thanh ngang chữ `E`. _(Ngày vẽ lại: —)_
- **Giấy phép & phạm vi:** Kho mã nguồn chứa đồng thời `GPL-3.0` (`LICENSE`) và `OSL-3.0` (`CI_LICENSE`, thường đi kèm CodeIgniter) nhưng không nêu rõ giấy phép áp dụng cho tệp logo gốc. Tệp SVG vẽ lại này **không** được phát hành theo `MIT` hay `CC BY-SA 4.0`; lưu ý Mục 4 của `OSL-3.0` loại trừ rõ việc cấp quyền nhãn hiệu (_trademark_).

Chi tiết xem tại [`./third-party/README.md`](./third-party/README.md).

---

## Bản quyền và phạm vi sử dụng

- **Tài nguyên riêng của Re:UIT** (`logos/`, `app-icons/`, `banners/` và nội dung hướng dẫn này) thuộc quyền quản lý của dự án **Re:UIT** và không phát hành theo giấy phép mã nguồn mở (như MIT).
  - **Được phép:** Sử dụng để giới thiệu, viết bài, làm tài liệu, thuyết trình hoặc liên kết tới dự án Re:UIT (giữ nguyên tỉ lệ và đúng quy tắc ở trên).
  - **Không được phép:** Tự ý chỉnh sửa logo để phân phối sản phẩm khác hoặc sử dụng gây nhầm lẫn là ấn phẩm chính thức của UIT hay của nhóm phát triển Re:UIT.
- **Tài nguyên bên thứ ba** (`third-party/`) tuân theo điều khoản riêng ghi tại [`./third-party/README.md`](./third-party/README.md).

---

## Liên kết

- **Tổ chức GitHub:** `https://github.com/re-uit`
- **Mã nguồn chính:** `https://github.com/re-uit/re-uit` _(cập nhật nếu đổi tên repo)_
- **Trang chủ / Tải ứng dụng:** `https://re-uit.github.io` _(cập nhật khi triển khai)_
- **Báo lỗi & góp ý tài nguyên:** [Mở Issue tại repo này](https://github.com/re-uit/brand/issues)
