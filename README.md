# 🎮 Game Nối Từ Tiếng Việt (Word Chain Game)

![Python](https://img.shields.io/badge/Python-3.6%2B-blue?logo=python&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-TCP%20Socket-green)
![Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library%20Only-brightgreen)

**Đồ án môn học:** Lập Trình Ứng Dụng Mạng (LTM)  
**Tên / Mã dự án:** `UDM_00 – Lập trình game nối từ`  
**Thực hiện:** Nhóm 5

---

## 📋 Mục lục

- [Giới thiệu](#-giới-thiệu)
- [Thành viên Nhóm 5](#-thành-viên-nhóm-5)
- [Tính năng hiện có](#-tính-năng-hiện-có)
- [Kiến trúc & Giao thức](#-kiến-trúc--giao-thức)
- [Luật chơi](#-luật-chơi)
- [Cấu trúc thư mục](#-cấu-trúc-thư-mục)
- [Hướng dẫn cài đặt và chạy](#-hướng-dẫn-cài-đặt-và-chạy)
- [Kiểm thử](#-kiểm-thử)
- [Định hướng phát triển](#-định-hướng-phát-triển)

---

## 📖 Giới thiệu

**Game Nối Từ Tiếng Việt** là ứng dụng trò chơi nối từ đối kháng **1v1 theo lượt**, xây dựng theo mô hình **Client–Server** sử dụng **TCP Socket** và **đa luồng (`threading`)** bằng ngôn ngữ Python.

Dự án tập trung áp dụng các kiến thức cốt lõi của môn Lập trình Ứng dụng Mạng:
- Thiết kế và giao tiếp qua **TCP Socket** (`AF_INET`, `SOCK_STREAM`).
- Xử lý nhiều kết nối đồng thời theo mô hình **Thread-per-Client** và đảm bảo **thread-safe** bằng `threading.Lock()` và `queue.Queue`.
- Xây dựng giao thức trao đổi dữ liệu **JSON UTF-8** theo dòng (`newline-delimited JSON`).
- Xác thực dữ liệu phía Server và chuẩn hóa **Unicode tiếng Việt (NFC)**.

Xem thêm tài liệu đề xuất ban đầu tại [Proposal_Nhóm 5.pdf](./Proposal_Nh%C3%B3m%205.pdf).

---

## 👥 Thành viên Nhóm 5

| STT | MSSV | Họ và tên |
| :-: | :--- | :--- |
| 1 | `040206024687` | Nguyễn Xuân Ka |
| 2 | `066206000266` | Lê Quốc Khánh |
| 3 | `060206013982` | Lê Xuân Bình |
| 4 | `064206014055` | Nguyễn Đức Thuận |
| 5 | `060206013477` | Nguyễn Hiệp Hòa |
| 6 | `092206002101` | Nguyễn Hoàng Khang |

---

## ✨ Tính năng hiện có

### Server (`Code/word_chain_server.py` – `WordChainServerV3`)
- Lắng nghe kết nối TCP tại `localhost:5000`, hỗ trợ nhiều client đồng thời bằng daemon thread riêng cho mỗi người chơi.
- **Ghép trận tự động 1v1 (Immediate Matchmaking):** Người chơi mới kết nối được đưa vào hàng đợi (`waiting_queue`); ngay khi đủ 2 người, server tự động ghép cặp thành một trận đấu (`Match`), chọn ngẫu nhiên cụm từ khởi đầu từ từ điển và chọn ngẫu nhiên người đi trước.
- **Đồng bộ dữ liệu an toàn:** Sử dụng `threading.Lock()` riêng cho hàng đợi (`queue_lock`), danh sách trận đấu (`matches_lock`) và trạng thái từng trận (`game_lock`).
- **Xác thực phía Server:** Kiểm tra đúng lượt chơi, độ dài tối thiểu, quy tắc nối từ, sự tồn tại trong từ điển và chống lặp từ đã dùng.
- **Xử lý ngắt kết nối:** Tự động dọn dẹp phiên chơi và gửi thông báo `opponent_disconnected` cho đối thủ nếu một bên thoát đột ngột.

### Client (`Code/word_chain_client.py` – `WordChainClientV3`)
- Giao diện dòng lệnh (**CLI**) gọn nhẹ, kết nối TCP tới server và đăng ký tên người chơi.
- Tách luồng nhận tin nhắn (`receive_messages`, daemon thread) giao tiếp với luồng chính qua `queue.Queue` để cập nhật trạng thái không bị nghẽn.
- Hiển thị cụm từ khởi đầu, lịch sử lượt đi, ký tự bắt buộc cho lượt tiếp theo và hỗ trợ gõ `quit` để rời trận.

### Kiểm tra & Từ điển (`Code/word_validation.py`, `Code/vietnamese_dictionary.txt`)
- Chuẩn hóa chuỗi tiếng Việt về dạng **Unicode NFC** kết hợp chữ thường (`normalize_vietnamese`) nhằm tránh lỗi lệch mã dấu thanh/dấu mũ.
- Tra cứu từ điển với độ phức tạp **O(1)** bằng cấu trúc `set`.
- Bộ từ điển `vietnamese_dictionary.txt` gồm **355 dòng (348 cụm từ duy nhất)** thuộc nhiều chủ đề (đời sống, thiên nhiên, ẩm thực, gia đình, giáo dục, sức khỏe...).
- Kiểm tra tên người chơi hợp lệ (không rỗng, tối đa 30 ký tự).

---

## 🏗️ Kiến trúc & Giao thức

### Sơ đồ hệ thống

```text
┌───────────────────┐                            ┌─────────────────────────────┐
│     Client 1      │◄──── TCP JSON (UTF-8) ────►│       WordChainServerV3     │
│ (CLI + Receiver   │                            │       (localhost:5000)      │
│  Thread + Queue)  │                            │                             │
└───────────────────┘                            │  • Waiting Queue (1v1)      │
                                                 │  • Active Matches (Lock)    │
┌───────────────────┐                            │  • Word Validation (NFC)    │
│     Client 2      │◄──── TCP JSON (UTF-8) ────►│  • Dictionary Set (O(1))    │
│ (CLI + Receiver   │                            └─────────────────────────────┘
│  Thread + Queue)  │
└───────────────────┘
```

### Giao thức bản tin (JSON phân tách bằng `\n`)

| Hướng | `type` | Nội dung chính | Mô tả |
| :--- | :--- | :--- | :--- |
| Client → Server | `name` | `{"type": "name", "value": "TenNguoiChoi"}` | Gửi tên người chơi khi kết nối |
| Client → Server | `word` | `{"type": "word", "value": "cum tu"}` | Gửi cụm từ trong lượt chơi |
| Server → Client | `game_start` | `opponent_name`, `current_word`, `next_letter`, `your_turn` | Bắt đầu trận đấu khi ghép đủ 2 người |
| Server → Client | `word_accepted` | `word`, `player`, `next_letter`, `your_turn` | Xác nhận từ hợp lệ và chuyển lượt |
| Server → Client | `error` | `message`, `your_turn` | Thông báo tên/từ không hợp lệ hoặc sai lượt |
| Server → Client | `opponent_disconnected` | `message` | Thông báo đối thủ đã ngắt kết nối |

---

## 📜 Luật chơi

1. Hai người chơi kết nối vào server để tự động ghép thành một trận đấu 1v1.
2. Server chọn ngẫu nhiên một cụm từ khởi đầu từ `vietnamese_dictionary.txt` và chọn ngẫu nhiên người đi trước.
3. Đến lượt mình, người chơi nhập một cụm từ tiếng Việt thỏa mãn:
   - Có độ dài tối thiểu **2 ký tự**.
   - Bắt đầu bằng **chữ cái cuối cùng** của cụm từ trước đó (sau chuẩn hóa Unicode NFC, không phân biệt hoa/thường).
   - Tồn tại trong từ điển `vietnamese_dictionary.txt`.
   - Chưa từng được sử dụng trong trận đấu hiện tại.
4. Nếu nhập sai luật, server trả về thông báo lỗi và giữ nguyên lượt để người chơi nhập lại.
5. Nhập `quit` bất kỳ lúc nào đến lượt để kết thúc phiên chơi.

---

## 📁 Cấu trúc thư mục

```text
Nhom5_LTM_GAME-NOI-TU/
├── Code/
│   ├── word_chain_server.py        # TCP Server ghép trận 1v1 và xử lý logic trò chơi
│   ├── word_chain_client.py        # Client dòng lệnh (CLI) kết nối tới server
│   ├── word_validation.py          # Module chuẩn hóa Unicode NFC và kiểm tra luật nối từ
│   ├── vietnamese_dictionary.txt   # Bộ từ điển cụm từ tiếng Việt (348 cụm từ duy nhất)
│   └── README.md                   # Ghi chú kỹ thuật trong thư mục mã nguồn
├── DOCX/                           # Thư mục lưu báo cáo đồ án (.docx)
├── PPTX/                           # Thư mục lưu slide thuyết trình (.pptx)
├── Extra/                          # Thư mục tài liệu bổ sung
├── Proposal_Nhóm 5.pdf             # Đề xuất đề tài Nhóm 5
├── .gitignore
└── README.md
```

---

## 🚀 Hướng dẫn cài đặt và chạy

### Yêu cầu hệ thống
- **Python 3.6** trở lên.
- **Không cần cài đặt thư viện bên thứ ba** (chỉ dùng thư viện chuẩn: `socket`, `threading`, `json`, `queue`, `time`, `random`, `unicodedata`, `re`).

### Bước 1: Tải mã nguồn và di chuyển vào thư mục `Code`

```bash
git clone https://github.com/WYNDEN2809/Nhom5_LTM_GAME-NOI-TU.git
cd Nhom5_LTM_GAME-NOI-TU/Code
```

> **Lưu ý:** Cần đứng tại thư mục `Code/` khi khởi chạy để server tìm đúng file từ điển `vietnamese_dictionary.txt`.

### Bước 2: Khởi động Server

```bash
python word_chain_server.py
```

Khi chạy thành công, terminal sẽ hiển thị:
```text
[SERVER] Loaded 348 words from dictionary
[SERVER] Started on localhost:5000
[SERVER] Waiting for player connections...
```

### Bước 3: Khởi động 2 Client để ghép trận

Mở **2 cửa sổ terminal riêng** tại thư mục `Code/` và chạy lệnh sau ở mỗi cửa sổ:

```bash
python word_chain_client.py
```

Nhập tên người chơi cho từng client. Ngay khi người chơi thứ 2 kết nối, trận đấu sẽ tự động bắt đầu.

---

## 🧪 Kiểm thử

Chạy bộ test tích hợp sẵn trong module kiểm tra tiếng Việt và luật nối từ:

```bash
cd Code
python word_validation.py
```

Module sẽ tự động kiểm thử:
1. Chuẩn hóa Unicode NFC tiếng Việt.
2. Quy tắc nối chữ cái đầu – cuối.
3. Xác định chữ cái bắt buộc cho lượt kế tiếp.
4. Kiểm tra tính hợp lệ của tên người chơi.

---

## 🗺️ Định hướng phát triển

Theo đề xuất trong [Proposal_Nhóm 5.pdf](./Proposal_Nh%C3%B3m%205.pdf), các hạng mục có thể tiếp tục hoàn thiện:
- [ ] Xây dựng giao diện đồ họa (**GUI**) cho Client (Tkinter / PyQt).
- [ ] Kích hoạt bộ đếm ngược thời gian mỗi lượt (`turn_timeout = 10s` đã khai báo sẵn trong `Match`) và xử lý thua khi hết giờ.
- [ ] Hỗ trợ cấu hình địa chỉ IP/Port để chơi qua mạng nội bộ (**LAN**).
- [ ] Mở rộng bộ từ điển tiếng Việt và hỗ trợ chế độ nối theo **từ/tiếng** (tiếng đầu của cụm mới trùng tiếng cuối của cụm cũ).
- [ ] Bổ sung hệ thống tính điểm, phòng chơi nhiều người và lưu lịch sử trận đấu.
