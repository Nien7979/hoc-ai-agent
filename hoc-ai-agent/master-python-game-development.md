# Master Python Game Development: A Project-Based Journey 2027

- Khóa học: Master Python Game Development: A Project-Based Journey 2027 — S. Emadedin Hashemi
- Link: https://www.udemy.com/course/master-python-game-development/
- Đăng ký: đợt quét 87, 26/11/2026, mã 4AF2EB55A94CF3383004, 0đ (gốc 399.000₫)
- Quy mô: 8 bài, 3h06m, 7 phần, 4,8★ (7 đánh giá), 6.242 học viên, cập nhật 11/2026
- Tiến độ: ĐÃ HỌC XONG 8/8 bài (100%), 26/11/2026 ~02:06 → ~03:45. Không có quiz/bài tập nộp bài — "bài tập" thực tế là tự gõ và chạy code từng game theo hướng dẫn. Chứng chỉ hoàn thành đã có sẵn trên Udemy (chưa bấm nhận).
- Lưu ý: transcript là phụ đề tự động, có lỗi nhận dạng giọng nói (vd "Teaching Tool" = Tkinter, "means" = mines, "snip box" = Spinbox); nội dung dưới đây đã đối chiếu với code hiện trên màn hình. Bài 1 và đầu bài 3 phụ đề mặc định tiếng Tây Ban Nha, đã chuyển sang tiếng Anh [Tự động].

## Bài 1 — Introduction (2m47s)

Python thân thiện với người mới nhưng đủ mạnh để làm game thật: cú pháp gọn, hệ sinh thái thư viện phong phú, tập trung vào logic, sáng tạo và giải quyết vấn đề. Học viên học hàm, điều kiện, vòng lặp, xử lý sự kiện, cấu trúc code gọn, và các thư viện để vẽ hình, nhận input, phát hiện va chạm, quản lý logic game.

6 game cổ điển làm trong khóa: Minesweeper, Snake, 2048, Tetris, Pong, Tic-Tac-Toe.

## Bài 2 — Minesweeper (41m38s, Tkinter + random + time)

Xây game Minesweeper hoàn chỉnh trong Jupyter Notebook.

- Lớp `Cell`: `row`, `col`, `is_mine` (mặc định False), `is_revealed`, `is_flagged`, `adjacent_mines` (số mìn kề trong 8 ô xung quanh).
- Lớp `Minesweeper`: lưới mặc định 9×9, 10 mìn, cờ `first_click_safe`, đồng hồ bấm giờ, `timer_running`. Khung điều khiển trên cùng: Spinbox chọn số hàng (5–30), số cột, số mìn; nhãn đếm mìn còn lại; nhãn thời gian; nút Restart.
- `update_size()`: đọc Spinbox, giới hạn hàng/cột 5–30, số mìn tối đa = hàng × cột − 1 (chừa ít nhất 1 ô an toàn).
- `create_board()`: tạo ma trận Cell và ma trận nút Button Tkinter, gắn click trái/phải.
- `place_mines(first_row, first_col)`: `random.sample`, loại trừ ô click đầu và các ô kề → lần click đầu luôn an toàn; sau đó đếm mìn kề.
- `on_left_click()`: bắt đầu tính giờ; lần đầu đặt mìn; click trúng mìn thì mở hết mìn và thua; còn không thì mở ô.
- `on_right_click()` / `toggle_flag()`: cắm/gỡ cờ, cập nhật số mìn còn lại.
- `reveal_cell()`: mở ô, hiện số kề tô màu theo số; nếu 0 thì mở lan (flood fill) sang các ô kề.
- `reveal_all_mines()`: hiện ★ cho mìn, 💥 cho ô mìn bị click.
- `check_win()`: thắng khi mọi ô không phải mìn đã mở.
- `game_over(win)`: dừng timer, hiện messagebox chúc mừng/thua, vô hiệu hóa nút.
- `start_timer()` / `tick()`: cập nhật thời gian mỗi 250 ms. `restart()`: xóa nút cũ, reset timer, tạo bàn mới. `get_number_color(n)`: tô màu số theo chuẩn Minesweeper.
- Cuối file: tạo cửa sổ Tk, khởi tạo Minesweeper, chạy `mainloop()`.

## Bài 3 — Snake (35m16s, Tkinter + random)

Xây game Snake cổ điển, file `Snake.ipynb`, Python 3.

- Hằng số: `CELL_SIZE` (pixel mỗi ô), `GRID_WIDTH` / `GRID_HEIGHT` (số ô), `INITIAL_DELAY` (ms giữa các bước di chuyển), `SPEED_INCREMENT` (trừ vào delay mỗi lần ăn mồi để rắn nhanh dần).
- Lớp `SnakeGame`: `__init__(root)` tính kích thước canvas theo số ô × CELL_SIZE, tạo `tk.Canvas` nền đen, `StringVar` gắn Label hiển thị điểm, cờ `running` / `game_over` / `after_id`, gọi `reset_game()`, `bind_keys()`, `game_loop()`.
- `reset_game()`: rắn ban đầu 3 ô gần góc trên-trái, đầu rắn ở index 0, hướng "Right", gọi `spawn_food()`, điểm 0, delay = `INITIAL_DELAY`.
- `bind_keys()`: phím mũi tên đổi hướng, R/r chơi lại, Space tạm dừng.
- `try_restart()`: chỉ chạy khi đã thua, xóa canvas và reset. `toggle_pause()`: lật cờ `running`, hiện "PAUSED".
- `change_dir(new_dir)`: dùng dict hướng đối ngược để cấm quay đầu 180 độ.
- `spawn_food()`: `random.randint` chọn ô trống không trùng thân rắn.
- `game_loop()`: thoát sớm nếu tạm dừng/thua; nếu không thì `move_snake()`, `draw_all()`, hẹn lần gọi sau bằng `root.after(delay)`, lưu id vào `after_id`.
- `move_snake()`: tính đầu mới theo hướng; chạm tường hoặc tự cắn thân thì `end_game()`; chèn đầu mới vào đầu danh sách; nếu ăn mồi thì điểm +1, cập nhật StringVar, giảm delay (tối thiểu 20 ms), sinh mồi mới; nếu không thì pop đuôi.
- `end_game()`: đặt `game_over` True, dừng vòng lặp, hủy callback đã hẹn (try/except), vẽ màn hình kết thúc.
- `draw_all()` / `draw_cell()`: xóa canvas, vẽ mồi màu đỏ, đầu rắn màu khác thân; tạm dừng hiện "PAUSED"; thua hiện "GAME OVER" + điểm cuối + hướng dẫn chơi lại.
- Cuối file: `if __name__ == "__main__":` tạo Tk root, khởi tạo SnakeGame, `root.mainloop()`.

## Bài 4 — Tetris (24m02s, Pygame + random)

Xây Tetris, file `Tetris.ipynb`.

- `pygame.init()`, cửa sổ 300×600 px, mỗi khối 30 px, tiêu đề "Tetris". Màu RGB: đen (nền), trắng, xám nhạt (lưới); màu tươi cho các khối: cyan, xanh lá, đỏ, vàng, cam, xanh dương, tím. 7 hình Tetris, mỗi hình là lưới nhỏ gồm 1 (ô đầy) và 0 (ô trống).
- Lớp `Piece`: `x`, `y`, hình, màu ngẫu nhiên, `rotation` bắt đầu 0.
- `create_grid(locked_positions)`: lưới 20 hàng × 10 cột, ban đầu toàn đen (trống), điền các khối đã khóa theo màu.
- `convert_shape_format(piece)`: chuyển hình thành các ô lưới thực tế theo vị trí x/y.
- `valid_space(piece, grid)`: kiểm tra các ô của khối có nằm trong lưới và không chồng lên khối đã khóa.
- `check_lost(positions)`: thua khi có khối khóa ở hàng trên cùng (vị trí < 1).
- `get_shape()`: sinh khối mới ở giữa phía trên, hình ngẫu nhiên.
- `draw_grid(surface, grid)`: vẽ từng ô (tô màu khối + viền xám nhạt).
- `clear_rows(grid, locked)`: quét từ dưới lên, hàng nào không còn ô trống thì xóa và dời các khối phía trên xuống, trả về số hàng đã xóa để tính điểm.
- `draw_window(surface, grid)`: tô nền đen, vẽ lưới, cập nhật màn hình mỗi khung hình.
- `main()`: vòng lặp chính; phím mũi tên trái/phải di chuyển, xuống rơi nhanh, lên xoay khối (di chuyển không hợp lệ thì hoàn tác); khối tự rơi theo thời gian, khi không rơi được nữa thì khóa lại, lấy khối tiếp theo, xóa hàng đầy; chạm đỉnh thì kết thúc game, `pygame.quit()`.

## Bài 5 — 2048 (19m26s, Pygame + random + sys)

Xây game 2048.

- Hằng số: `SIZE = 4` (lưới 4×4), `WINDOW_SIZE = 500` px, `CELL_SIZE = WINDOW_SIZE // SIZE`, `FPS = 60`. Từ điển `COLORS` gán mỗi số một màu như bản 2048 gốc; ô 0 (trống) màu xám nhạt.
- `create_board()`: bảng 4×4 toàn 0 rồi thêm 2 ô ban đầu ngẫu nhiên (2 hoặc 4).
- `add_new_tile()`: chọn ngẫu nhiên một ô trống, thường là 2, thỉnh thoảng là 4.
- `compress(row)`: loại bỏ số 0, dồn số sang trái, điền 0 vào cuối.
- `merge(row)`: sau khi nén, gộp hai ô kề bằng nhau (ô đầu nhân đôi, ô sau thành 0) và cộng điểm.
- `move_left(board)`: nén từng hàng → gộp → nén lại. `move_right()`: đảo ngược hàng rồi dùng lại logic `move_left` rồi đảo lại. `move_up()`: chuyển vị bảng (hàng thành cột), dùng lại logic trái, rồi chuyển vị lại — không phải viết logic riêng cho từng hướng.
- `can_move()`: kiểm tra còn ô trống hoặc còn cặp kề bằng nhau; nếu không thì hết nước đi (thua).
- `draw_board()`: vẽ từng ô theo màu, viết số ở giữa, hiển thị điểm hiện tại ở dưới.
- Vòng lặp chính: xử lý phím mũi tên/đóng cửa sổ, di chuyển các ô, thêm ô mới, cập nhật điểm, vẽ bảng mỗi khung hình; lặp đến khi đạt 2048 (thắng) hoặc hết nước đi. Chạy trong khối try/except để tránh lỗi hệ thống hiện ra trong Jupyter.

## Bài 6 — Pong (47m02s, Pygame + random)

Xây game Pong 2 người chơi, file `Pong.ipynb`. Bài dài nhất khóa.

- `pygame.init()`, cửa sổ 800×600, tiêu đề "Pro Pong Game", FPS = 60.
- Lớp `InputBox`: hình chữ nhật vùng nhập, chuỗi text, `text_surface`, cờ `active` khi được click; `handle_event`: click vào trong ô thì active, Enter trả về True, Backspace xóa ký tự cuối, ký tự khác thêm vào; `draw` vẽ nền, chữ, viền.
- `show_menu()`: ô nhập tên người chơi trái/phải và điểm thắng, nút Start; vẽ bàn (đường giữa + vòng tròn giữa); nút Start có hiệu ứng khi di chuột; trả về dữ liệu nhập khi bấm Start.
- `reset_game()`: vợt trái `pygame.Rect(30, HEIGHT//2 − 50, 15, 100)`, vợt phải `Rect(WIDTH − 45, …)`, bóng `Rect(WIDTH//2 − 7, HEIGHT//2 − 7, 15, 15)`, điểm 0, tốc độ bóng 5 px/khung hình theo hướng ngẫu nhiên (`random.choice((1, −1))`), danh sách `trail` lưu các vị trí bóng trước đó để tạo vệt/phát sáng.
- `draw_score()`: hiệu ứng "pop" (chữ điểm phóng to rồi thu dần về bình thường khi ghi điểm).
- `show_win_screen()`: thông báo thắng lớn trong hộp trắng, nút Restart và Quit, hiệu ứng di chuột đổi màu.
- Vòng lặp chính: hiện menu lấy tên/điểm thắng; vẽ bàn; di chuyển vợt bằng phím, chặn không cho ra khỏi màn hình; cập nhật vị trí bóng, nảy khi chạm tường trên/dưới và khi chạm vợt, vẽ vệt bóng (ellipse mờ phía sau bóng) và hiệu ứng phát sáng; bóng qua biên trái thì người chơi phải ghi điểm (và ngược lại), đặt lại bóng ở giữa theo hướng ngẫu nhiên, xóa trail, áp dụng hiệu ứng pop; ai đạt điểm thắng thì `game_over` True, hiện màn hình thắng, xử lý nút Restart/Quit; cập nhật màn hình 60 fps; thoát Pygame an toàn.
- Gợi ý mở rộng: thêm âm thanh, menu bắt đầu.

## Bài 7 — Tic-Tac-Toe (16m16s, Tkinter + messagebox)

Xây game Tic-Tac-Toe giao diện đồ họa.

- `check_winner()`: duyệt chỉ số 0, 1, 2 cho hàng và cột, nếu 3 nút trong một hàng/cột có cùng chữ khác rỗng thì trả về ký tự đó (X hoặc O); kiểm tra đường chéo chính và đường chéo phụ; nếu không có thì trả về None.
- `on_click(row, col)`: dùng biến toàn cục `current_player`; nếu nút còn trống mới tiếp tục (tránh ghi đè), đặt chữ X/O lên nút, gọi `check_winner`; có người thắng thì hiện messagebox "Winner" + tên người thắng rồi `reset_board()`; cả 9 nút đã đầy thì hiện messagebox hòa (Tie) rồi reset; nếu không thì đổi lượt X ↔ O (toán tử ternary).
- `reset_board()`: xóa chữ trên các nút về "", đặt `current_player` về X (X luôn đi trước).
- Phần chính: `root = tk.Tk()`, tiêu đề "Tic Tac Toe", `current_player = "X"`, `buttons` là danh sách 3×3; vòng lặp hàng/cột tạo Button, chữ trống, font Arial lớn, `command = lambda r=row, c=col: on_click(r, c)`, bố trí bằng grid, lưu tham chiếu vào danh sách `buttons`.
- Tài nguyên: bài này có file đính kèm "Codes.zip" trong mục "Tài nguyên" (chưa tải về).

## Bài 8 — The End (bài viết, 1 phút)

Chỉ có một câu: "I hope you enjoy." Không có code, không quiz.

## Áp dụng vào công việc của anh Hoai

- Mẫu thiết kế game loop dùng được ngay: vòng lặp chính + `after()`/clock FPS + xử lý sự kiện + vẽ lại mỗi khung hình — cùng cấu trúc với pipeline render video theo khung hình (duyệt từng frame, cập nhật trạng thái, vẽ lại).
- Kỹ thuật tái sử dụng logic bằng phép biến đổi (2048: đảo hàng/chuyển vị thay vì viết 4 hướng riêng) — áp dụng khi viết hàm xử lý ma trận/lưới: xử lý ảnh, subtitle theo lưới thời gian, bảng dữ liệu.
- Tkinter làm GUI desktop nhanh (công cụ nội bộ: bảng điều khiển, form nhập liệu, xem trước) — không cần cài thêm gì, có sẵn trong Python chuẩn; Pygame khi cần vẽ đồ họa theo thời gian thực (hiệu ứng, preview chuyển động).
- Minesweeper: flood fill mở lan, đặt mìn loại trừ ô đầu + ô kề (đảm bảo lần đầu luôn an toàn) — mẫu thuật toán lan truyền trên lưới, dùng được cho xử lý vùng ảnh/mask.
- Pong: hiệu ứng "pop" khi ghi điểm, vệt bóng (trail) — ý tưởng hiệu ứng chữ/đồ họa động cho video: chữ phóng to rồi thu về, vệt chuyển động.
- Ý tưởng nội dung: series video "làm game bằng Python" cho kênh — mỗi game cổ điển là một video ngắn, code chạy được ngay, phù hợp người mới học lập trình.
