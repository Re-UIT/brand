# Tài nguyên bên thứ ba (Third-Party Assets)

Thư mục này lưu trữ các tài nguyên **không thuộc bộ nhận diện gốc của Re:UIT**. Toàn bộ tệp tại đây được tách riêng khỏi `logos/`, `app-icons/` và `banners/` nhằm đảm bảo minh bạch về quyền sở hữu, nguồn gốc và tránh nhầm lẫn phạm vi giấy phép với tài sản riêng của dự án.

> **Lưu ý miễn trừ:** **Re:UIT** là dự án cộng đồng do sinh viên phát triển, **không phải** ứng dụng hay kênh truyền thông chính thức của Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM (UIT), hệ thống Wecode hay bất kỳ bên thứ ba nào được liệt kê tại đây. Việc lưu trữ và hiển thị tài nguyên tại đây chỉ phục vụ mục đích tham khảo, đối chiếu và minh họa trong phạm vi dự án, không mang hàm ý được chủ sở hữu bảo trợ hoặc ủy quyền chính thức.

---

## Danh sách tài nguyên

### `uit-logo-compact.svg`

<img src="./uit-logo-compact.svg" alt="Logo rút gọn UIT" width="160">

| Mục | Thông tin |
| :--- | :--- |
| **Mô tả** | Logo rút gọn của Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM (UIT) — chỉ lưu **1 bản** (không tự tạo thêm các biến thể đen/trắng trong kho này). |
| **Quyền sở hữu thiết kế** | Thiết kế logo gốc thuộc về **Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM (UIT)**. |
| **Tệp nguồn** | [`Logo_UIT_updated.svg`](https://vi.wikipedia.org/wiki/T%E1%BA%ADp_tin:Logo_UIT_updated.svg) trên Wikipedia / Wikimedia Commons (kích thước gốc trên danh nghĩa `869×702`, khoảng 7 kB). |
| **Tác giả ghi nhận** | `HannaUIT` (tạo ngày 12/05/2021; phiên bản hiện tại cập nhật ngày 14/03/2023 bởi `ABAL1412`). |
| **Nguồn vector được dẫn trên Wikipedia** | [`haitrieu.com`](https://haitrieu.com/blogs/vector-logo-truong-dai-hoc-cong-nghe-thong-tin-dhqg-tp-hcm-uit/) *(nguồn bên thứ ba, không phải kho tài nguyên chính thức của UIT)*. |
| **Giấy phép bản vector** | [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). |

#### Thay đổi đã thực hiện

- Do bộ nhận diện thương hiệu chính thức của trường không cung cấp sẵn tệp `.svg` và bản `Logo_UIT_updated.svg` trên Wikipedia có sai lệch so với bản chuẩn, tệp `uit-logo-compact.svg` đã được **chỉnh sửa lại tỉ lệ kích thước bằng công cụ AI** và **hiệu chỉnh lại màu sắc** để khớp hơn với bộ nhận diện chính thức của trường.
- Tệp gốc trên Wikimedia Commons không được giữ nguyên trạng mà thay bằng bản đã hiệu chỉnh tỉ lệ và màu sắc này.

#### Phạm vi giấy phép (*ShareAlike*)

- Theo điều kiện **Ghi công – Chia sẻ tương tự** của giấy phép **CC BY-SA 4.0**, bản tệp `uit-logo-compact.svg` đã chỉnh sửa này tiếp tục được chia sẻ theo giấy phép **CC BY-SA 4.0** (vui lòng giữ nguyên thông tin tác giả, nguồn gốc, đường dẫn giấy phép và mô tả thay đổi nếu phân phối lại).
- Điều khoản này **chỉ áp dụng riêng cho tệp `uit-logo-compact.svg` trong thư mục `third-party/`**, không áp dụng cho tài nguyên bên thứ ba khác, bộ nhận diện riêng của **Re:UIT** (`logos/`, `app-icons/`, `banners/`) hay mã nguồn ở các repository khác của tổ chức.
- Nếu sử dụng lại tệp này, bạn vẫn cần lưu ý tôn trọng quyền sở hữu/nhận diện của Trường Đại học Công nghệ Thông tin – ĐHQG TP.HCM đối với thiết kế logo gốc.

---

### `wecode-logo.svg`

<img src="./wecode-logo.svg" alt="Logo Wecode (bản vẽ lại dạng vector)" width="160">

| Mục | Thông tin |
| :--- | :--- |
| **Mô tả** | Biểu tượng (*monogram*) hệ thống chấm bài lập trình tự động Wecode — lồng ghép hai chữ **`WE`** và **`CODE`** (phục vụ nhận diện mục Wecode trong giao diện **Re:UIT**). |
| **Quyền sở hữu thiết kế** | Tác giả / đơn vị vận hành Wecode — kho mã nguồn [`truongan/wecode-judge`](https://github.com/truongan/wecode-judge) (`TrườngAn PhạmNguyễn`), *fork* từ [`mjnaderi/Sharif-Judge`](https://github.com/mjnaderi/Sharif-Judge) *(chưa xác minh riêng tác giả thiết kế logo)*. |
| **Mã nguồn & tệp gốc** | Commit `3837ace` tại [`truongan/wecode-judge`](https://github.com/truongan/wecode-judge) (ảnh gốc PNG độ phân giải thấp lấy từ giao diện web). |
| **Giấy phép kho mã nguồn** | Kho mã nguồn có hai tệp giấy phép nguyên bản: **`GPL-3.0`** (`LICENSE`) và **`OSL-3.0`** (`CI_LICENSE`, khả năng cao đi kèm framework CodeIgniter), không kèm danh sách phân tách tệp áp dụng. Chưa xác minh giấy phép riêng cho tệp ảnh logo gốc. |
| **Phạm vi đối với tệp logo** | Tách riêng tại `third-party/` để tham khảo và hiển thị trong **Re:UIT** — **không** phát hành lại theo `MIT` hay `CC BY-SA 4.0`. Lưu ý Mục 4 của `OSL-3.0` loại trừ rõ việc cấp quyền nhãn hiệu (*trademark*). |
| **Ngày vẽ lại / chỉnh sửa** | — *`31/12/2026`* |

#### Thay đổi đã thực hiện

- Do giao diện web gốc chỉ có tệp PNG độ phân giải thấp (phối 2 màu: cụm `W` xám nhạt xếp chồng trước `DE` trắng, kèm thanh ngang và dòng chữ `WE CODE` / `WeCode`), tệp `wecode-logo.svg` được **vẽ lại hoàn toàn dạng vector (*redrawn*)** từ phần *monogram* chính để hiển thị sắc nét hơn.
- **Đơn giản hóa và điều chỉnh so với bản gốc:** chuyển về **1 màu phẳng (đơn sắc)** để đồng bộ trên giao diện sáng/tối, lược bỏ thanh ngang và dòng chữ đi kèm, thêm khe tách giữa `W` và `D`, khấc nhấn chữ `O` quanh khoảng trống hình thoi và điều chỉnh lại tỉ lệ thanh ngang chữ `E`.

#### Phạm vi sử dụng & lưu ý bản quyền

- Tệp này chỉ được lưu giữ để hiển thị và tham khảo trong phạm vi dự án cộng đồng **Re:UIT**, không mang hàm ý được tác giả hoặc đơn vị vận hành Wecode bảo trợ hoặc ủy quyền chính thức.
- Không tự gắn nhãn giấy phép `GPL-3.0`, `OSL-3.0`, `MIT` hay `CC BY-SA 4.0` lên tệp khi chưa xác minh rõ giấy phép áp dụng cho ảnh gốc; các thông tin nguồn gốc và chỉnh sửa được ghi lại tại đây để giữ minh bạch (theo tinh thần ghi nhận sửa đổi của `GPL-3.0` Mục 5(a)–(b) và `OSL-3.0` Mục 6).
- Nếu chủ sở hữu cung cấp tệp vector chính thức hoặc có yêu cầu điều chỉnh/gỡ bỏ, tệp này sẽ được cập nhật hoặc xóa bỏ tương ứng.

---

## Quy tắc khi bổ sung tài nguyên mới

Khi thêm hoặc cập nhật bất kỳ tệp bên thứ ba nào vào thư mục này:

1. **Ghi rõ đầy đủ xuất xứ:** Tên tệp, chủ sở hữu gốc, đường dẫn nguồn, tác giả (nếu có), giấy phép áp dụng và mọi thay đổi đã thực hiện.
2. **Hạn chế tự tạo biến thể tùy tiện:** Ưu tiên giữ đúng một bản phù hợp nhất; chỉ tách thêm phiên bản đen/trắng khi giao diện thực tế thực sự cần để hiển thị rõ trên cả hai nền sáng và tối.
3. **Ưu tiên nguồn chính thức:** Nếu sau này chủ sở hữu gốc công bố tệp vector chính thức (`.svg`, `.pdf`, `.ai` hoặc `.eps`) và cho phép sử dụng, hãy thay thế bản chỉnh sửa này và cập nhật lại thông tin nguồn tương ứng.

---

Quay lại [hướng dẫn bộ nhận diện Re:UIT](../README.md).
