<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">Thầy Bói Trung Hoa</h1>

<p align="center"><sub>奇門算命師</sub></p>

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

<p align="center"><b>Không cần app tử vi. Hỏi agent của bạn và nhận lời giải từ một lá số thật.</b></p>

<p align="center">Một skill cho agent về Kỳ Môn Độn Giáp (奇門遁甲) và Bát Tự (八字): ngày của bạn, một quyết định, lá số trọn đời, độ hợp nhau hay một giấc mơ. Lá số được tính trên máy của bạn; agent viết lời giải bằng ngôn ngữ của bạn.</p>

<p align="center">
  <a href="#quick-start">Bắt đầu nhanh</a> ·
  <a href="../SKILL.md">Skill</a> ·
  <a href="#just-talk">Có thể hỏi gì</a> ·
  <a href="#privacy">Quyền riêng tư</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="Khi hỏi về hôm nay, bàn cửu cung lần lượt được điền và các hướng tốt nhất sáng lên"></a></p>

<p align="center"><sub>Lá số trong hình là kết quả của script cho 09:00 ngày 16/12/2026. Câu trả lời là ví dụ rút gọn.</sub></p>

## Vì sao chọn Thầy Bói Trung Hoa?

Nhờ chatbot xem Kỳ Môn, nó chẳng có lá số nào để đọc nên đành lấp chỗ trống bằng phỏng đoán. Skill này đưa cho agent lá số thật trước: một script Python nhỏ tính ra lá số, rồi agent đọc nó bằng các mẫu prompt đã được kiểm thử.

- **Không app, không tài khoản.** Dùng được với Claude, Claude Code, Codex, Cursor và mọi agent hỗ trợ skill.
- **Tính toán, không đoán.** Agent chỉ được dùng các can, sao, môn và thần mà script trả về, và một cảnh báo nặng quan trọng hơn điểm cao.
- **Ở lại trên máy bạn.** Script không gửi yêu cầu mạng nào. Không máy chủ, không khóa API.

<a id="quick-start"></a>
## Bắt đầu nhanh

| Cách | Phù hợp với | Cách bắt đầu |
|---|---|---|
| **Lệnh skills** | Claude Code, Codex, Cursor và các agent hỗ trợ skill khác | `npx skills add ketherchau/chinese-fortune-teller` |
| **Plugin Claude Code** | Quản lý bằng `/plugin` | `/plugin marketplace add ketherchau/chinese-fortune-teller`, rồi `/plugin install chinese-fortune-teller@parallelu` |
| **Thư mục skills** | Mọi agent đọc thư mục skills | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller` (Codex: `~/.codex/skills/`) |
| **Không có agent** | Không cần cài đặt (cần đăng nhập) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **Chỉ một thư viện:** Python 3.10 trở lên, cộng với `pip install sxtwl==2.0.7`. Một số hệ thống, gồm cả Mac Apple Silicon, sẽ biên dịch nó nên cần trình biên dịch C++ (trên Mac: `xcode-select --install`). Agent sẽ hỏi trước khi cài bất cứ thứ gì.

<a id="get-started"></a>
## Bắt đầu từng bước

Mỗi bước đều có thể nói nguyên văn với agent.

1. **Cài skill:** `npx skills add ketherchau/chinese-fortune-teller`
2. **Thêm thư viện:** “Cài những gì skill thầy bói cần.”
3. **Kiểm tra:** “Chạy bài tự kiểm tra của thầy bói.” (`python3 scripts/test_reading.py` trong thư mục skill)
4. **Tạo space:** “Tạo space tương tác 奇門算命師.” Chỉ khi agent tạo được ứng dụng hoặc space.
5. **Hỏi về hôm nay:** “Hôm nay của tôi thế nào?”
6. **Đi sâu hơn:** “Xem lá số trọn đời của tôi: sinh 14:30 ngày 15/5/1990, nữ.”

Hoặc dán đoạn này một lần:

```text
Cài skill chinese-fortune-teller (https://github.com/ketherchau/chinese-fortune-teller), kiểm tra xem nó chạy được không, tạo space tương tác của nó nếu được, rồi cho tôi lời giải hôm nay. Hỏi tôi trước khi cài bất cứ thứ gì.
```

- Hãy cho giờ sinh chính xác nếu bạn biết. Nếu không, hãy nói rõ: lời giải sẽ kém tin cậy hơn nhiều, và agent không bao giờ được đoán giờ thay bạn.
- Giờ sinh là giờ đồng hồ địa phương nơi bạn sinh ra.

<a id="just-talk"></a>
## Chỉ cần trò chuyện với agent

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Bình minh trên núi với chiếc la bàn" width="100%"><br><b>Hôm nay</b><br><sub>“Hôm nay của tôi thế nào?”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Ngã rẽ được hai chiếc đèn lồng soi sáng" width="100%"><br><b>Một quyết định</b><br><sub>“Tuần này tôi có nên nhận lời mời không?”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Hai chú cá koi bơi vòng quanh nhau" width="100%"><br><b>Độ hợp nhau</b><br><sub>“Chúng ta có hợp nhau không?”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Vầng trăng khuyết trên con sóng" width="100%"><br><b>Giấc mơ</b><br><sub>“Tôi mơ thấy lũ lụt. 解夢”</sub></td>
  </tr>
</table>

| Bạn nói | Agent sẽ |
|---|---|
| “Hôm nay của tôi thế nào?” | Lập lá số cho khung hai giờ hiện tại, xếp hạng các hướng và viết dự báo cho bạn |
| “Tuần này tôi có nên nhận lời mời không?” | Lập lá số cho lúc bạn hỏi và đọc theo câu hỏi của bạn |
| “Xem lá số trọn đời của tôi: sinh 14:30 ngày 15/5/1990, nữ.” | Đọc tứ trụ, lá số trọn đời (終身盤) và đại vận của bạn |
| “Người bạn đời nào hợp với tôi?” | Mô tả người bạn đời lý tưởng từ lá số của bạn |
| “Những năm nào tốt cho tình duyên?” | Xem thời điểm tình duyên theo từng năm |
| “Chúng ta có hợp nhau không?” | Lập lá số của cả hai và so sánh; cần giờ sinh của cả hai |
| “Đêm qua tôi mơ thấy lũ lụt. 解夢” | Giải mơ bằng quẻ Mai Hoa Dịch Số |
| “Cho tôi một bài tự soi ngắn.” | Hỏi vài câu chọn một trong hai rồi đọc câu trả lời của bạn |
| “Hiển thị thành trang.” | Vẽ bàn cửu cung, thẻ lời giải và bảng phương hướng |

- **Thẻ, bảng hoặc văn bản.** Khi agent hiển thị được trang (artifact, canvas, trình duyệt), `scripts/render.py` vẽ bàn cửu cung, lời giải dạng thẻ và bảng xếp hạng phương hướng. Trong chat nó dùng bảng Markdown; ở nơi khác là danh sách ngắn.
- **Mọi ngôn ngữ.** Các mẫu có tiếng Trung và tiếng Anh; agent viết bằng ngôn ngữ của bạn và giữ thuật ngữ Kỳ Môn, Bát Tự bằng chữ Hán kèm giải thích ngắn.

### Space tương tác

Nếu agent tạo được ứng dụng hoặc space, nó sẽ đề nghị tạo một space khi cài đặt, và chỉ tạo khi bạn đồng ý.

- **Bốn tab:** 命盤 (lá số), 方位 (phương hướng), 解讀 (lời giải) và 問事 (hỏi), ghi nhãn bằng ngôn ngữ của bạn.
- **Hỏi ngay bên trong:** câu hỏi hiện là 等候解讀中 (đang chờ giải). Agent kiểm tra khoảng 15 phút một lần và đặt câu trả lời ngay chỗ đó, nên không có ngay lập tức.
- **Một space, lời giải thật:** cài lại sẽ cập nhật space bạn đang có, và nó bắt đầu với một lời giải thật, không bao giờ dùng dữ liệu mẫu.

Nếu không hỗ trợ ứng dụng, agent sẽ hiển thị trang trực quan thay thế.

### Lời giải được tạo ra thế nào

```mermaid
flowchart LR
  A["Bạn hỏi"] --> B["reading.py<br>tính lá số"]
  B --> C["Agent chọn một<br>mẫu trong references/"]
  C --> D["Lời giải bằng ngôn ngữ của bạn"]
```

Tự chạy script để xem agent thấy gì:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Nó in JSON gồm tứ trụ (八字), cửu cung, điểm và ghi chú cách cục (格局) cho từng hướng, quẻ Mai Hoa và, khi có `--gender`, các đại vận. Bỏ `--at` để dùng thời điểm hiện tại.

<a id="privacy"></a>
## Quyền riêng tư và giới hạn thẳng thắn

### Những gì ở lại trên máy bạn
- **Lá số:** script chạy ngoại tuyến, không tài khoản, không máy chủ.
- **Trang trực quan:** một tệp độc lập, không chạy script nào và bị chặn tải bất cứ thứ gì từ web.

### Giới hạn thẳng thắn
- **Nhà cung cấp mô hình thấy cuộc trò chuyện** của bạn với agent, gồm cả lá số và thông tin ngày sinh.
- **Space lưu câu hỏi của bạn,** cùng thông tin ngày sinh bạn đưa kèm, trong ứng dụng của agent. Đừng nhập mật khẩu hay bí mật khác.
- **Không hiệu chỉnh giờ mặt trời thực.** Giờ được tính theo giờ đồng hồ địa phương.
- **Điểm chỉ là xếp hạng tương đối.** Cách cục rất xấu như 六儀擊刑 luôn nằm trong phần cảnh báo, dù điểm cao đến đâu.
- **Để suy ngẫm và giải trí,** không phải lời khuyên y tế, pháp lý hay tài chính.

## Giấy phép

[MIT-0](../LICENSE): dùng tùy ý, không cần ghi công.

---

<p align="center">Từ <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Tranh minh họa và nền đầu trang làm bằng <a href="https://gemini.google.com/">Gemini</a>; hoạt ảnh đầu trang làm bằng <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a>.</sub></p>
