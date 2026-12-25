# HSK — Mạng từ 4 chiều

Ứng dụng học từ vựng HSK dạng **mạng lưới 4 chiều** (cùng chủ đề · từ ghép · lượng từ & cụm từ · trái nghĩa), chạy hoàn toàn trong trình duyệt từ một tệp `index.html`.

## Tính năng chính

- Xem mạng lưới 4 chiều của từng từ, nghe phát âm tiếng Trung (Web Speech API).
- Lọc theo cấp HSK / chủ đề, chuyển thẻ trước – sau (nút, phím ← →, hoặc vuốt ngang trên điện thoại).
- **Tìm kiếm thông minh**: gõ chữ Hán, pinyin (không cần dấu) hoặc nghĩa tiếng Việt đều có gợi ý.
- Thêm / sửa từ, nạp bộ thẻ `.csv .txt .tsv`, xuất cho Anki, sao lưu – khôi phục `.json`.
- **Khoá chỉnh sửa bằng mật khẩu** (xem bên dưới).
- **Cài đặt hiển thị** được lưu lại trên thiết bị.
- Hiển thị tốt trên điện thoại, máy tính bảng và máy tính; cài được như ứng dụng (PWA) và xem được khi mất mạng.

## Khoá chỉnh sửa (mật khẩu)

Trang là trang công khai nên **mọi thao tác thay đổi nội dung đều yêu cầu mật khẩu**:

| Thao tác | Cần mật khẩu |
| --- | --- |
| Xem, nghe, tìm kiếm, lọc, chuyển thẻ | Không |
| Xuất Anki, sao lưu `.json`, tải tệp mẫu | Không |
| Thêm từ mới, Sửa từ, Bỏ thay đổi | **Có** |
| Nạp bộ thẻ (`.csv/.txt/.tsv`), Khôi phục bản sao lưu | **Có** |
| Lưu một từ trong biểu mẫu sửa | **Có** |

- Mật khẩu hiện tại: `********`.
- Bấm nút **🔒 Chỉ xem** trên thanh trên cùng (hoặc phím `L`) để mở khoá. Có thể chọn *Ghi nhớ trên thiết bị này 7 ngày*.
- Mở khoá chỉ có hiệu lực trong tab hiện tại (mặc định) và **tự khoá lại sau 30 phút** không thao tác.
- Sai 5 lần sẽ tạm khoá nhập trong 30 giây.
- Khi chưa mở khoá: các nút sửa hiện 🔒 và bấm vào sẽ hỏi mật khẩu; biểu mẫu sửa không mở được; ô nạp tệp không mở được hộp chọn tệp.

### Đổi mật khẩu

Mật khẩu không lưu dạng chữ thường mà lưu dạng băm (FNV‑1a 64 bit, muối `tu4c::`). Trong `index.html`, tìm `PH='e3d7e70b8fc7190c'` (trong khối “BỔ SUNG A”) và thay bằng giá trị băm của mật khẩu mới:

```js
function hash(s){
  var h1=0x811c9dc5,h2=0x1b873593,i,c;
  s='tu4c::'+String(s);
  for(i=0;i<s.length;i++){c=s.charCodeAt(i);h1^=c;h1=Math.imul(h1,16777619)>>>0;h2=(Math.imul(h2^c,2654435761)+i)>>>0}
  return ('0000000'+h1.toString(16)).slice(-8)+('0000000'+h2.toString(16)).slice(-8);
}
hash('mat-khau-moi'); // dán kết quả vào PH
```

> **Lưu ý bảo mật**: đây là trang tĩnh (GitHub Pages), không có máy chủ. Việc chặn chỉnh sửa chạy ở trình duyệt nên chỉ ngăn người dùng thông thường, không chống được người cố tình sửa mã nguồn. Dữ liệu sửa đổi cũng chỉ nằm trên máy từng người (localStorage/IndexedDB). Muốn bảo vệ thật sự cần máy chủ xác thực và lưu dữ liệu dùng chung.

## Cài đặt hiển thị (nút ⚙️ trên thanh trên cùng)

| Cài đặt | Ý nghĩa |
| --- | --- |
| Giao diện | Theo hệ thống / Sáng / Tối |
| Cỡ chữ | 80% – 140% |
| Hiện pinyin | Bỏ chọn để tự luyện đọc chữ Hán |
| Ẩn nghĩa tiếng Việt | Tự kiểm tra: nghĩa bị che, rê/chạm vào từ để xem |
| Tự đọc khi chọn từ | Bật/tắt tự phát âm |
| Tốc độ đọc | 0.6× – 1.15× |
| Khung rộng trên máy tính | Nới nội dung tới 1180px, nhiều cột hơn |
| Ghim thanh công cụ khi cuộn | Bật/tắt thanh trên cùng dạng dính |
| Ghi nhớ từ đang xem | Mở lại đúng từ đã xem lần trước |
| Cấp HSK khi mở trang | Cấp mặc định khi vào trang |

- Cài đặt **áp dụng ngay** và được lưu tự động (`localStorage` + `IndexedDB`, khóa `tu4c_set_v1`), giữ nguyên sau khi tải lại trang.
- **💾 Lưu cấu hình** ghi lại ngay và báo xác nhận; **⭳ Xuất cấu hình** tải tệp `cau_hinh_hsk.json`; **⭱ Nhập cấu hình** đọc tệp đó trên thiết bị khác; **↺ Mặc định** trả về mặc định.
- Cấu hình cũng nằm trong tệp **Sao lưu** (`tu_cua_toi.json` dạng `{app, v, at, settings, edits}`) và được khôi phục khi **Khôi phục** tệp đó. Bản sao lưu kiểu cũ (chỉ có danh sách từ) vẫn đọc được.
- Cấu hình chỉ nằm trên máy người dùng, không ảnh hưởng nội dung dùng chung.

## Trên điện thoại và máy tính

- `viewport-fit=cover`; bố cục co theo màn hình (1 cột dưới 700px, lưới 4 ô dưới 900px, rộng hơn trên máy tính).
- **Thanh điều hướng dính ở đáy** (≤ 760px): ◀ · 🔊 · ⚙️ · 🔒 · ▶, chừa vùng an toàn cho máy tai thỏ.
- **Vuốt ngang** để chuyển thẻ; vùng nhập liệu không kích hoạt vuốt.
- Nút và ô nhập tối thiểu 42–48px khi dùng cảm ứng; ô nhập dùng cỡ chữ 16px để iOS không tự phóng to.
- Nút thao tác nhanh trong bảng thông tin: 🔊 đọc từ, 🔊 đọc ví dụ, 📋 chép, ↗ chia sẻ (Web Share), 🖨 in thẻ.
- Giao diện tối theo `prefers-color-scheme` hoặc chọn tay; tôn trọng `prefers-reduced-motion`; có kiểu in riêng.
- Phím tắt máy tính: `←` `→` chuyển thẻ, `F` hoặc `/` tìm kiếm, `R` đọc từ, `E` sửa từ, `A` thêm từ, `L` khoá/mở khoá, `,` hoặc `?` cài đặt, `Esc` đóng hộp thoại.
- **Cài như ứng dụng**: `manifest.webmanifest` + `icon.svg`; nút 📲 hiện khi trình duyệt cho cài.
- **Xem offline**: `sw.js` (service worker) ưu tiên mạng cho trang chính, mất mạng thì dùng bản đã lưu. Chỉ hoạt động khi chạy qua `http(s)` (GitHub Pages); mở bằng `file://` thì tự bỏ qua.

## Tệp trong kho

| Tệp | Vai trò |
| --- | --- |
| `index.html` | Toàn bộ ứng dụng (giao diện, dữ liệu ~11.000 từ, logic) |
| `manifest.webmanifest` | Thông tin cài ứng dụng (tên, màu, biểu tượng) |
| `icon.svg` | Biểu tượng ứng dụng |
| `sw.js` | Service worker cho chế độ offline |

## Ghi chú kỹ thuật

- Toàn bộ CSS/JS bổ sung nằm ở **cuối** khối `<style>` và `<script>`, chỉ ghi đè theo thứ tự tầng (cascade), không sửa vào dòng dữ liệu lớn ở giữa tệp.
- Dữ liệu nạp từ tệp / IndexedDB / localStorage đều được kiểm tra lại (`sanitize`, `full`) trước khi dùng nên tệp lỗi không làm hỏng trang.
- Đã kiểm thử tự động bằng jsdom: khoá/mở khoá bằng mật khẩu, chặn sửa khi chưa mở khoá, thêm – bỏ thay đổi từ, cài đặt áp dụng và lưu lại, tìm theo pinyin, phím tắt, chuyển thẻ, sao lưu.
