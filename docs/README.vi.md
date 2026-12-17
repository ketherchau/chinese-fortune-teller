<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">Thầy Bói Trung Hoa</h1>

<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center"><b>Luận giải hằng ngày và cả đời bằng Kỳ Môn Độn Giáp (奇門遁甲) và Bát Tự (八字), dành cho trợ lý AI của bạn.</b></p>

<p align="center">Lá số được tính ngay trên máy của bạn. Trợ lý AI viết phần luận giải.</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/C%C3%A0i_%C4%91%E1%BA%B7t_skill-12172A?style=for-the-badge" height="40" alt="Cài đặt skill"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/M%E1%BB%9F_ParallelU_tr%C3%AAn_web-2E7D66?style=for-the-badge" height="40" alt="Mở ParallelU trên web"></a>
</p>

<p align="center">
  <a href="#quick-start">Bắt đầu nhanh</a> ·
  <a href="#what-you-can-ask">Bạn có thể hỏi gì</a> ·
  <a href="#how-it-works">Cách hoạt động</a> ·
  <a href="#privacy-and-limits">Quyền riêng tư</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="Hỏi về ngày hôm nay: bàn cửu cung được điền đầy và các hướng tốt nhất sáng lên"></a>
</p>

<p align="center"><sub>Lá số trong hình là kết quả thật của mã lệnh cho 09:00 ngày 16/12/2026. Câu trả lời là ví dụ rút gọn.</sub></p>

Hãy hỏi trợ lý về hôm nay, một quyết định, lá số trọn đời hoặc một giấc mơ. Một đoạn mã Python nhỏ lập bàn Kỳ Môn, rồi trợ lý luận giải theo các mẫu trong [`references/`](../references). Không cần tài khoản, máy chủ hay khóa API nào thêm.

## Các cách sử dụng

| | Phù hợp với | Bắt đầu |
|---|---|---|
| **Trợ lý lập trình** | Claude Code, Codex, Cursor và các trợ lý hỗ trợ skill | `npx skills add ketherchau/chinese-fortune-teller` |
| **Plugin Claude Code** | Quản lý bằng `/plugin` | [Lệnh plugin](#quick-start) |
| **Trang trực quan** | Bàn cửu cung, thẻ và bảng trong artifact, canvas hoặc trình duyệt | `python3 scripts/render.py --out chart.html` |
| **Chỉ dùng mã lệnh** | Lấy lá số dạng JSON | `python3 scripts/reading.py` |
| **ParallelU trên web** | Không cần cài đặt (cần đăng nhập) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## Bạn có thể hỏi gì

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Bình minh trên núi và chiếc la bàn" width="100%"><br><b>Hôm nay</b><br><sub>"Hôm nay của tôi thế nào?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Ngã rẽ được hai chiếc đèn lồng soi sáng" width="100%"><br><b>Một quyết định</b><br><sub>"Tuần này tôi có nên nhận lời mời làm việc?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Hai con cá chép bơi quanh nhau" width="100%"><br><b>Hợp tuổi</b><br><sub>"Chúng tôi có hợp nhau không?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Trăng lưỡi liềm trên con sóng" width="100%"><br><b>Giải mộng</b><br><sub>"Tôi mơ thấy lũ lụt"</sub></td>
  </tr>
</table>

| Loại luận giải | Hãy thử nói | Cần cung cấp |
|---|---|---|
| Hôm nay hoặc hai giờ tới | "Hôm nay của tôi thế nào?" | không cần gì |
| Một quyết định | "Tuần này tôi có nên nhận lời mời làm việc?" | câu hỏi của bạn |
| Lá số trọn đời (終身盤) | "Xem lá số trọn đời: sinh 14:30 ngày 15/5/1990, nữ." | ngày, giờ sinh, giới tính |
| Người bạn đời lý tưởng | "Tôi hợp với kiểu người nào?" | thông tin ngày sinh |
| Tình duyên theo năm | "Những năm nào tốt cho tình duyên?" | thông tin ngày sinh |
| Hợp tuổi | "Chúng tôi có hợp nhau không?" | giờ sinh của cả hai |
| Giải mộng | "Đêm qua tôi mơ thấy lũ lụt." | nội dung giấc mơ |
| Câu hỏi tự chiêm nghiệm | "Cho tôi một bài luận giải ngắn để tự chiêm nghiệm." | câu trả lời của bạn |

Phần luận giải dùng ngôn ngữ của bạn. Mẫu có tiếng Trung và tiếng Anh; với ngôn ngữ khác, trợ lý dựa vào mẫu tiếng Anh và viết bằng ngôn ngữ của bạn.

<a id="quick-start"></a>

## Bắt đầu nhanh

**1. Cài đặt skill.** Bằng dòng lệnh [skills](https://skills.sh):

```bash
npx skills add ketherchau/chinese-fortune-teller
```

Dưới dạng plugin Claude Code:

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

Hoặc clone vào thư mục skill của trợ lý (với Codex, dùng `~/.codex/skills/`):

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. Thêm thư viện duy nhất.** Cần Python 3.10 trở lên.

```bash
pip install sxtwl==2.0.7
```

`sxtwl` không có gói dựng sẵn cho một số hệ thống, gồm cả Mac Apple Silicon, nên pip sẽ tự biên dịch. Bạn cần trình biên dịch C++ (trên Mac: `xcode-select --install`).

**3. Đặt câu hỏi.** Ví dụ: _Hôm nay của tôi thế nào?_

Nếu agent của bạn tạo được ứng dụng hoặc space, khi cài đặt nó sẽ đề nghị tạo space tương tác 奇門算命師: lá số, phương hướng và lời giải theo từng tab, kèm hộp thư 問事 để bạn hỏi ngay trong space và câu trả lời hiện ở đó. Muốn yêu cầu trực tiếp, hãy nói: _Xem xét và cài đặt skill này, rồi tạo space tương tác cho nó._

Để kiểm tra cài đặt, chạy lệnh sau trong thư mục skill:

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## Cách hoạt động

```mermaid
flowchart LR
  A["Bạn hỏi"] --> B["reading.py<br>lập lá số"]
  B --> C["Trợ lý chọn mẫu<br>trong references/"]
  C --> D["Luận giải bằng ngôn ngữ của bạn"]
```

Tự chạy mã lệnh để xem những gì trợ lý nhìn thấy:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Kết quả JSON gồm tứ trụ (八字), bàn cửu cung, điểm và chú giải cách cục (格局) cho từng hướng, quẻ Mai Hoa và, khi có `--gender`, các đại vận. Bỏ `--at` để dùng thời điểm hiện tại.

## Vì sao chọn skill này

- **Tính toán, không đoán mò.** Trợ lý được yêu cầu chỉ dùng các ký hiệu có trong kết quả của mã lệnh.
- **Cảnh báo được coi trọng.** Hướng điểm cao nhưng mang cách cục rất xấu, như 六儀擊刑, được nêu là điều cần tránh chứ không phải gợi ý.
- **Tính ngay trên máy bạn.** Mã lệnh không gửi yêu cầu mạng nào.
- **Tự do sử dụng lại.** MIT-0, không cần ghi nguồn.

<a id="privacy-and-limits"></a>

## Quyền riêng tư và giới hạn

- Nhà cung cấp mô hình của trợ lý vẫn thấy nội dung bạn nhập và lá số, như mọi cuộc trò chuyện.
- Giờ được tính theo giờ đồng hồ tại nơi sinh; không hiệu chỉnh giờ mặt trời thực.
- Điểm các hướng chỉ là xếp hạng tương đối.
- Luận giải chỉ để chiêm nghiệm và giải trí, không phải tư vấn y tế, pháp lý hay tài chính.

## Giấy phép

[MIT-0](../LICENSE): dùng tùy ý.

---

<p align="center">Từ <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Tranh minh họa và nền đầu trang tạo bằng Google Gemini; hoạt ảnh đầu trang làm bằng HyperFrames.</sub></p>
