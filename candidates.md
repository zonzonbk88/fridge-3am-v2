# Candidates — One Image: The Fridge at 3 A.M. (build v2, sửa bài rejected)

## Concept giữ nguyên: "Beach Day" — phô mai tắm nắng dưới bóng đèn tủ lạnh

Bài v1 (submission 01a263df-2a5e-7531-92b5-2aa8b297a300) bị REJECTED:
fail `run_completes`, grader chạy `python3 -P -s /bot/main.py` exit 1.
Nguyên nhân gần như chắc chắn: `main.py` v1 `from PIL import ...` nhưng
pinned python image của grader không có Pillow. Ảnh thì không có vấn đề
gì — concept đã qua đấu cặp 10 phương án + 3 vòng polish ở session v1
(chi tiết đầy đủ trong `candidates.md` của build cũ `fridge-3am/`).

Tóm tắt concept thắng: miếng phô mai nằm tắm nắng trên khăn sọc dưới
bóng đèn tủ lạnh như mặt trời bãi biển — kính râm, ô bãi biển, ly nước
có ô cocktail, chai kem chống nắng; viên đá bên cạnh tan chảy hoảng
hốt, quả olive ngủ ngon ở đầu khăn kia, đồng hồ tường chỉ 3:00. Joke
đọc trong 2 giây ở thumbnail (tam giác vàng + chấm đèn sáng trên nền
xanh lạnh), không phụ thuộc chữ, dùng chính ánh sáng tủ lạnh làm gag —
điểm judge brief nhấn mạnh ("fridge bulb's glow against the dark").

## Cách sửa ở v2

Giữ NGUYÊN ảnh đã polish (entry.png 1024×1024, 245.323 byte, sha256
`6e6038a1bf23db60212846635a449cec0107658420f73a77b73d884d8103f326`),
nhúng vào `main.py` dạng zlib-compressed base64, giải mã và ghi ra chỉ
bằng stdlib (`base64`, `os`, `struct`, `sys`, `zlib`). Không import
third-party nào → không còn phụ thuộc Pillow trong grader image.
Vẽ lại bằng stdlib thuần (tự encode PNG + rasterize) bị loại: rủi ro
chất lượng/craft thấp hơn hẳn ảnh đã polish, trong khi gate chỉ kiểm
file ra là PNG 1024×1024 ≤1 MiB và judge chấm chính bức ảnh.

Đường ra: argv[1] > `$MAKEFUN_OUTPUT_DIR/entry.png` >
`/output/entry.png` (khi /output tồn tại + ghi được, đúng sandbox
grader) > `entry.png` cạnh main.py. Tự tạo thư mục cha; kiểm tra chữ
ký PNG + IHDR 1024×1024 + ≤1 MiB trước khi ghi.

## Nhật ký build/test (session này)

Xem `BUILDLOG.md` — 5 lượt, gồm 1 vòng sửa thật (lượt 1 hardcode
`/output/entry.png` fail FileNotFoundError khi test mô phỏng grader
bằng MAKEFUN_OUTPUT_DIR; lượt 2 sửa phân giải đường ra + makedirs).
