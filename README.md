# Neron Play

**Neron Play** là ứng dụng nghe nhạc offline gọn nhẹ, tối ưu cho thiết bị Android, hướng tới trải nghiệm nghe nhạc cục bộ tập trung và kiểm soát sâu: quản lý thư viện theo **cấu trúc thư mục**, đồng hồ **Kim VU 5 kênh** trực quan, bộ chỉnh âm **EQ chi tiết**, hiển thị đầy đủ thông số tệp nhạc và cơ chế **thông báo / tự động cập nhật** ngay trong ứng dụng.

> **Phiên bản hiện hành:** `v1.3.0` (Build code: `5`)  
> **Trọng tâm bản cập nhật:** Cải tiến hệ thống thông báo trong app, hỗ trợ nút/liên kết trực tiếp, tối ưu độ ổn định và khắc phục lỗi tự động cập nhật từ `v1.2.0`.

---

## Tải xuống

**[Tải bản phát hành mới nhất (GitHub Releases)](https://github.com/peregrinusvitaevn/Neron-play-releases/releases/latest)**

> **Lưu ý khi tải:** Tại trang Releases, cuộn xuống mục **Assets** và chọn tải tệp cài đặt **`.apk`** (bỏ qua 2 tệp `Source code (zip)` và `Source code (tar.gz)` do GitHub tự tạo).

---

## Giao diện & tính năng thực tế

<table>
  <tr>
    <td align="center" width="50%">
      <img src="now-playing.jpg" width="240" alt="Đang phát"><br>
      <sub><b>Đang phát &amp; Hi-Res</b> — Bìa album, điều khiển phát &amp; thông số tệp</sub>
    </td>
    <td align="center" width="50%">
      <img src="vu-meters.jpg" width="240" alt="Kim VU"><br>
      <sub><b>Kim VU 5 kênh</b> — Đồng hồ L / R / B / M / T kết hợp EQ</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="sources.jpg" width="240" alt="Nguồn phát"><br>
      <sub><b>Nguồn phát &amp; thư mục</b> — Quản lý thư mục cục bộ &amp; lộ trình mở rộng</sub>
    </td>
    <td align="center" width="50%">
      <img src="playlist-search.jpg" width="240" alt="Danh sách"><br>
      <sub><b>Danh sách &amp; tìm kiếm</b> — Duyệt theo thư mục &amp; lọc nhanh</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="track-info.jpg" width="240" alt="Chi tiết"><br>
      <sub><b>Chi tiết bản nhạc</b> — Định dạng, tần số lấy mẫu (kHz), bitrate, đường dẫn</sub>
    </td>
    <td align="center" width="50%">
      <img src="update-notice.jpg" width="240" alt="Cập nhật"><br>
      <sub><b>Thông báo &amp; cập nhật</b> — Popup thông báo phiên bản v1.3.0 kèm nút tải</sub>
    </td>
  </tr>
</table>

---

## Tính năng nổi bật

* **Quét thư viện theo thư mục (Folder-based Scanning):** Chủ động chỉ định các thư mục chứa nhạc thay vì quét lan man toàn bộ bộ nhớ thiết bị, giữ danh sách phát gọn gàng và tránh lẫn file ghi âm/âm thanh hệ thống.
* **Trình phát & thông tin chi tiết (Metadata):** Hiển thị rõ ràng tên bài hát, nghệ sĩ, album, thời lượng, ảnh bìa cùng các thông số kỹ thuật của tệp (định dạng, bit depth, kHz, bitrate, đường dẫn tệp) và hỗ trợ tìm kiếm nhanh.
* **Bộ xử lý & hiển thị âm thanh trực quan:**
  * Đồng hồ **Kim VU 5 kênh** (L/R/B/M/T) phản hồi theo thời gian thực.
  * Tích hợp **EQ** bật/tắt linh hoạt, các thiết lập preset và thanh gạt tinh chỉnh chi tiết theo gu nghe.
* **Thông báo & cập nhật trực tiếp trong app:** Tự động kiểm tra bản phát hành mới từ GitHub, hiển thị popup/tab thông báo kèm nút tải xuống và cài đè nhanh.

---

## Yêu cầu hệ thống

* **Hệ điều hành:** Android **13** trở lên (`minSdk 33`).
* **Quyền truy cập:** Quyền đọc tệp âm thanh / thư mục nhạc được người dùng chọn và quyền cài đặt ứng dụng từ nguồn không xác định (khi cập nhật APK trực tiếp).
* **Kết nối mạng:** Không bắt buộc khi nghe nhạc offline; chỉ cần mạng khi kiểm tra thông báo và tải bản cập nhật mới.

---

## Lịch sử thay đổi gần đây

* **v1.3.0 (Hiện tại):**
  * Cải thiện giao diện hiển thị thông báo và bổ sung hỗ trợ liên kết/nút bấm trực tiếp.
  * Khắc phục triệt để lỗi luồng tự động cập nhật tồn đọng từ bản trước.
* **v1.2.0:**
  * Phát hành bản cập nhật nền tảng xử lý lỗi cập nhật từ `v1.1.1`.
* **v1.1.1:**
  * Hoàn thiện trình phát cơ bản, quét thư mục và đồng hồ VU / EQ.

---

## Lộ trình phát triển

* **v1.3.x:** Tiếp tục tinh chỉnh độ ổn định khi phát nền, tối ưu hiệu ứng Kim VU, hoàn thiện giao diện thông báo và luồng cài đè APK.
* **v2.0.0 (Dự kiến):** Mở rộng nguồn phát từ **Google Drive** (và các hướng lưu trữ ngoài đã lên khung trong mục *Chọn nguồn phát*) sau khi hoàn thiện trọn vẹn nền tảng phát offline.
* **Các bản tiếp theo:** Bổ sung tùy chỉnh giao diện (Sáng / Tối / Chủ đề theo mùa lễ hội).

---

## Hướng dẫn cài đặt & cập nhật

1. Truy cập trang **[GitHub Releases mới nhất](https://github.com/peregrinusvitaevn/Neron-play-releases/releases/latest)** và tải tệp `.apk` trong mục **Assets**.
2. Chạm vào tệp `.apk` vừa tải để tiến hành cài đặt. Nếu thiết bị hiển thị cảnh báo bảo mật, hãy bật quyền **Cài đặt ứng dụng không xác định** cho trình duyệt hoặc trình quản lý tệp bạn đang dùng.
3. Đối với người dùng từ **v1.2.0** trở lên: bạn có thể cập nhật trực tiếp ngay trong ứng dụng thông qua thông báo khi có bản mới — **cài đè giữ nguyên dữ liệu** mà không làm mất thư viện đã quét.

---

## Câu hỏi thường gặp (FAQ)

* **Cài đè bản mới có bị mất danh sách nhạc không?**  
  Không. Miễn là bạn không gỡ cài đặt bản cũ trước đó, dữ liệu thư mục và cấu hình sẽ được giữ nguyên.
* **Tại sao bấm tải nhạc hoặc quét không thấy file?**  
  Hãy kiểm tra lại xem bạn đã cấp quyền truy cập bộ nhớ/thư mục chứa nhạc trong phần *Chọn nguồn phát* chưa. Neron Play chỉ quét các thư mục do bạn chủ động thêm vào.
* **Ứng dụng có thu thập file nhạc hay dữ liệu cá nhân không?**  
  Không. Neron Play hoạt động offline hoàn toàn đối với thư viện nhạc của bạn.

---

## Hỗ trợ & quyền riêng tư

* **Quyền riêng tư:** Để phục vụ thống kê phiên bản và hỗ trợ cập nhật, ứng dụng chỉ ghi nhận thông tin kỹ thuật tối thiểu (ID thiết bị đã được băm phía máy khách, tên thiết bị, phiên bản Android, phiên bản ứng dụng và mốc cập nhật). Ứng dụng **không** thu thập dữ liệu cá nhân hay tải lên tệp nhạc của người dùng.
* **Liên hệ góp ý & báo lỗi:** Bạn có thể gửi email trực tiếp [tại đây](mailto:peregrinus.vitae.vn@gmail.com?subject=Neron%20Play%20v1.3.0%20-%20G%C3%B3p%20%C3%BD%20%2F%20B%C3%A1o%20l%E1%BB%97i) (tự động mở ứng dụng Mail mặc định) hoặc [mở Gmail trên trình duyệt](https://mail.google.com/mail/?view=cm&fs=1&to=peregrinus.vitae.vn@gmail.com&su=Neron%20Play%20v1.3.0%20-%20G%C3%B3p%20%C3%BD%20%2F%20B%C3%A1o%20l%E1%BB%97i) (`peregrinus.vitae.vn@gmail.com`).
  * *Khi báo lỗi, vui lòng đính kèm dòng máy, phiên bản Android, phiên bản Neron Play và mô tả ngắn cách lỗi xảy ra để được hỗ trợ nhanh nhất.*
