| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351px |
| Bề rộng khung đặt lịch tính đến viền | 1012px | 351px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012px | 370,5px |
| Có phải kéo ngang mới đọc hết trang | Có | không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30px/30px | 30px/37,5px |

1. Vì sao khung rộng 100% mà vẫn bị tràn?
Mặc định CSS chỉ tính width: 100% cho phần nội dung bên trong, chưa tính padding và border. Khi cộng thêm phần đệm và viền ở hai bên, tổng chiều rộng thực tế sẽ lớn hơn 100% nên khung bị tràn ra ngoài.

2. Vì sao đệm và viền giữ px vẫn ổn khi chữ lớn?
Khi người dùng tăng cỡ chữ trong cài đặt, điều họ cần là chữ to cho dễ đọc, chứ không phải viền dày lên hay khoảng trắng phình ra. Giữ px cố định cho đệm và viền giúp khung không bị thô kệch, không chiếm hết chỗ hiển thị của chữ mà giao diện vẫn gọn gàng.
