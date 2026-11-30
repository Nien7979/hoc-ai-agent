# Ghi chú học: Blender with ChatGPT Generated Python Scripts

- Khóa học: **Blender with ChatGPT Generated Python Scripts** — Salman Naseem
- Link: https://www.udemy.com/course/blender-3d-with-chatgpt-generated-python-scripts/
- Thông tin: 4,1★ (15 đánh giá), 1.179 học viên, 11 bài, 1h07m, cập nhật 4/2024, tiếng Anh, phụ đề tiếng Anh [tự động], miễn phí sẵn (không cần mã coupon)
- Giảng viên: Salman Naseem (xếp hạng 4,3; 164 đánh giá; 5.470 học viên; 7 khóa học)
- Yêu cầu: phần mềm Blender (miễn phí), tài khoản ChatGPT, không cần kỹ năng lập trình
- Đăng ký: đợt quét 154, 29/11/2026 (My Learning 1.199 → 1.201). Đã đăng Telegram @lenien_official msg 442.
- Học: 29/11/2026 ~04:44–05:31. **Cả 11 video đều phát được, không lỗi DRM** (khác các khóa trước). Đọc toàn bộ phụ đề tự động tiếng Anh của cả 11 bài + code đọc từ khung hình video. Tiến độ Udemy hiển thị 3/11 bài hoàn thành (bài 4, 5, 6 — Udemy tự đánh dấu sau khi video phát hết ở tốc độ 2x; không tự bấm hoàn thành bài nào).
- Tài nguyên đã tải về (7 file): `hidden_files/udemy-154-blender-chatgpt/` — Code.txt; Cubes_changing.blend; Data_Bar_animation_Basic.blend; Par_9_source_file.blend; Final_Data_bar_animation_with_CSV.blend; Sample_CSV.csv; Sample_file.xlsx.

## Ý tưởng chính của khóa

Dùng ChatGPT (bản miễn phí) sinh script Python chạy trong Blender (Text Editor) để modeling và animation 3D mà không cần biết lập trình. Quy trình chung: mô tả bằng tiếng Anh cho ChatGPT → copy code vào Text Editor của Blender → Run Script → gặp lỗi thì copy lỗi dán lại cho ChatGPT sửa → lặp lại cho tới khi chạy được. ChatGPT bản miễn phí có giới hạn kiến thức tới 9/2021 nên hay sinh code lỗi thời (ví dụ Animation Nodes thay vì Geometry Nodes, API Blender cũ) — phải kiểm chứng và sửa tay.

## Chương trình học

- Phần 1: Fundamentals — 2 bài, 15 phút
- Phần 2: Animation — 3 bài, 16 phút
- Phần 3: AI Chatbots Performance — 2 bài, 14 phút
- Phần 4: Blender Animation with ChatGPT — 3 bài, 17 phút
- Phần 5: AI based Modeling — 1 bài, 5 phút

## Bài 1 — Discover Blender & ChatGPT synergy with Python scripts (7:39)

- Blender là phần mềm 3D mã nguồn mở miễn phí, nổi tiếng trong animation và game; tải tại blender.org. Yêu cầu tối thiểu: CPU hỗ trợ SSE2, 8 GB RAM, card đồ họa 2 GB hỗ trợ OpenGL 4.3.
- Giao diện: viewport, timeline (dưới), outliner (phải, liệt kê mọi thứ trong scene), properties. Không dùng tab Scripting mà tách cửa sổ thành Text Editor (kéo góc cửa sổ) → bấm New. Xóa mặc định bằng A rồi X (Blender mặc định có sẵn một cube).
- Kiến thức 3D cơ bản: Tab = Edit Mode; đỉnh (vertex), cạnh (edge), mặt (face). Xoay bằng nút giữa chuột, zoom bằng con lăn, Shift + nút giữa để di chuyển (pan). Z → chế độ render (Cycles và Eevee). Xem màu/năng lượng đèn trong Object Data Properties.
- Prompt mẫu 1: "Give me a python code that create a cube in blender."
- Code "Hello world" (ChatGPT trả): xóa các mesh hiện có (`bpy.ops.object.select_all(action='DESELECT')`, `select_by_type(type='MESH')`, `delete()`), rồi `bpy.ops.mesh.primitive_cube_add(size=2, ...)` — chạy được, tạo cube kèm material.
- Prompt mẫu 2: xóa hết trong scene, tạo ba khối lập phương kích thước hơi khác nhau, thêm sàn và ba đèn point lighting màu khác nhau (three-point lighting — giảng viên Google "three-point lighting" trước khi hỏi).
- Code ba khối (bản đầu): `cube_sizes = [(2, 2, 2), (1.5, 1.5, 1.5), (1, 1, 1)]`; sàn `bpy.ops.mesh.primitive_plane_add(size=10, ...)`; màu `cube_materials = [(0.8, 0.2, 0.2, 1), (0.2, 0.8, 0.2, 1), (0.2, 0.2, 0.8, 1)]`; đèn `light_colors = [(1, 1, 1), (1, 0.5, 0.5), (0.5, 0.5, 1)]`, `light_locations = [(5, 5, 5), (-5, 5, 5), (0, -5, 5)]`.
- **LỖI điển hình:** `KeyError: bpy_prop_collection[key]: key 'Cube.1' not found` — vì Blender đặt tên khối là "Cube", "Cube.001", "Cube.002" chứ không phải "Cube.1". Cách sửa: dán lỗi vào ChatGPT nhờ sửa.
- Bản sửa (đọc từ Text Editor, dòng 22–47): đèn dùng `bpy.ops.object.light_add(type='POINT', ...)`; `light.energy = 1000`; camera `bpy.ops.object.camera_add(location=(0, -10, 5))`, `rotation_euler = (1, 0, 0.0)`; render `bpy.context.scene.render.engine = 'CYCLES'`, `cycles.samples = 200`; nền world xám đậm `(0.1, 0.1, 0.1, 1)` qua node Background. (21 dòng đầu của bản sửa không hiện trong khung hình nên không trích được.)
- Mẹo: Windows + V mở lịch sử clipboard để quay lại các đoạn code đã copy.

## Bài 2 — Crafting Multifaceted Spheres with ChatGPT (7:26)

- Material trong Blender = texture; đổi Base Color trong Material Properties thì vật đổi màu ngay; phím Z → xem trước render.
- Prompt: "Create a python code for blender in which you create a UV sphere with ten segments and ten rings. Each face should have the different material."
- Code lần 1: `bpy.ops.mesh.primitive_uv_sphere_add(segments=10, ring_count=10, radius=1)`; vòng lặp `for i, face in enumerate(sphere.data.polygons)` tạo material `Material_{i}`, `face.material_index = i` — chạy được nhưng TẤT CẢ CÙNG MÀU vì không đặt `diffuse_color`.
- Prompt sửa: mỗi mặt một màu khác nhau, không lặp lại màu. Code sửa: thêm `import random`; `color = (random.uniform(0, 1), random.uniform(0, 1), random.uniform(0, 1), 1.0)`; `material.diffuse_color = color`. Chạy lại báo lỗi ở console → mở Info Editor (ghi lại mọi thao tác trong Blender), copy lỗi, dán vào ChatGPT nhờ sửa → chạy lại thì mỗi mặt một màu.
- Cycles vs Eevee: Cycles là render engine dựa trên vật lý, dùng ray tracing (ánh sáng, bóng, phản chiếu), chậm; Eevee là real-time, dùng rasterization và screen-space reflection, nhanh nhưng phải đánh đổi chất lượng. Rasterization chiếu hình trước camera; ray tracing: tia đi từ camera tới vật, lấy ánh sáng từ nguồn rồi chiếu ảnh.
- Thêm camera: Ctrl + Alt + 0 đưa camera về góc nhìn hiện tại; giảm samples xuống 32 rồi render: Cycles 32 samples mất 22 giây; Eevee 64 samples mất khoảng 0,25 giây. Trong scene không có đèn, chỉ dựa vào ánh sáng môi trường.

## Bài 3 — Dynamic Color Animation in Blender with ChatGPT-Powered Python Script (8:16)

- Dùng lại sphere bài 2. Prompt: animate các màu thành màu xanh dương từ frame 1 tới frame 250 — frame 1 mọi mặt màu khác nhau, frame 250 tất cả chuyển thành xanh.
- Code animation (đọc toàn văn từ Text Editor): tạo UV sphere, material màu ngẫu nhiên từng mặt; `color_keyframes = 250`; vòng lặp `for i in range(color_keyframes + 1)`: `frame_factor = i / color_keyframes`; `bpy.context.scene.frame_set(i)`; `material.diffuse_color = (0.0, 0.0, frame_factor, 1.0)` (blue gradient); `material.keyframe_insert(data_path="diffuse_color", frame=i)`; cuối `bpy.context.scene.frame_set(1)`.
- Quá trình sửa lỗi: chạy lần đầu nhiều lỗi → dán lỗi vào ChatGPT sửa → chạy lại vẫn lỗi → sửa tiếp → chèn keyframes → màu chuyển dần sang xanh nhưng có lỗi: frame 1 đã mất hết màu riêng từng mặt (vòng lặp ghi đè mọi material thành gradient xanh ngay từ đầu) → nhờ ChatGPT sửa → chạy lại đạt yêu cầu, nhưng mọi thứ chuyển xong trước frame 50, các frame sau bị lãng phí → sửa tay trong Dope Sheet: keyframe chỉ tới ~frame 50; chọn tất cả, xóa, sang Graph Editor, chọn tất cả, bấm S (scale) theo trục X để kéo dài đường cong tới frame 250.
- Kiến thức keyframe cơ bản: ở frame đầu, chọn cube, bấm I → chọn "Location, Rotation, Scale" (LocRotScale); thuộc tính đã keyframe chuyển màu vàng, khi chuyển frame sẽ chuyển xanh lá (đã có keyframe trước đó); sang frame 250, di chuyển cube, tăng kích thước, xoay, bấm I → LocRotScale; phát timeline thấy cube di chuyển. Graph Editor: lọc chỉ Location, bấm Home, kéo keyframe giá trị Z, xoay đường cong Bezier (tay cầm) để đổi hành vi animation; tương tự cho rotation và scale.

## Bài 4 — Pushing the Limits (4:19)

- Thử shape keys. Hướng dẫn tay: xóa cube, thêm sphere; cửa sổ Shape Keys trong Data Properties: bấm + lưu "Basis" (shape key gốc), bấm + nữa tạo Key, chọn Key, vào Edit Mode, chọn 4 mặt, Extrude (E); Tab về lại thì sphere trở lại; kéo thanh trượt Value thì hình biến dạng; animate bằng keyframe (bấm nút kim cương bên cạnh Value); frame 50 đổi Value, thêm keyframe → có animation.
- Prompt: "write a python code which have the shape keys on three objects and put the keyframes to animate."
- Code ChatGPT: với mỗi object đã chọn (`bpy.context.selected_objects`, `obj.type == 'MESH'`): `bpy.ops.object.shape_key_remove(all=True)`; tạo `Basis`, `Key1`, `Key2` bằng `obj.shape_key_add(name=...)`; animate frame 1–100: `key_blocks["Key1"].value = frame / frame_end`, `key_blocks["Key2"].value = 1 - (frame / frame_end)`; `obj.keyframe_insert(data_path="data.shape_keys.key_blocks['Key1'].value", frame=frame)` (phần đuôi hai dòng keyframe_insert bị cắt khỏi khung hình).
- Vấn đề: chạy lần đầu "không có gì xảy ra" vì code không tự tạo object — phải chọn object trước; ChatGPT "không đủ thông minh để tự tạo object" và tạo shape key cho cả object (không cần thiết — dùng scale cũng làm được).
- Kết luận của giảng viên: "ChatGPT is actually like a little child. You will have to train everything, train your scenarios to have the good results."
- Mẹo: trước khi lấy kết quả cuối, hãy hỏi ChatGPT: "Give me the five questions. Ask me five questions to give before giving me the final result."

## Bài 5 — Building the Solar System Animation - Python Library Installation (3:02)

- Mục tiêu: hệ mặt trời 5 hành tinh quay quanh mặt trời.
- Prompt (nguyên văn): "create a python code that create a solar system of 5 plannets revoling around a sun give tham a real name".
- ChatGPT trả lời sai hướng: dùng thư viện Pygame cho mô phỏng 2D (`pip install pygame`, `pygame.init()`, `WIDTH, HEIGHT = 800, 600`...) — KHÔNG phải Blender.
- Cài thư viện Pip cho Blender: từ Blender 3.0, Pip của Python đi kèm mặc định, bật bằng code (một code cho Windows 10, một code cho các bản khác — xem nguyên văn file Code.txt ở cuối ghi chú). Trước khi chạy nên tải Python trước (video mở python.org, bản Python 3.11.5). Chạy trong terminal Windows (đường dẫn Blender Python trong video: `C:\Program Files\Blender Foundation\Blender 3.6.3\...\python.exe`).
- Ý tưởng quỹ đạo phát sáng: bản cũ dùng Animation Nodes, bản mới dùng Geometry Nodes — nhưng ChatGPT bản miễn phí chỉ biết tới Blender 3.0 (không có Geometry Nodes) nên trả code Animation Nodes.
- Code Blender (đọc từ Text Editor): `bpy.ops.mesh.primitive_uv_sphere_add(radius=..., location=(...))` cho từng hành tinh (ví dụ radius=0.12 tại (-3.64058, -2.64583, 0); radius=0.15 tại (1.05059, -3.23601, 0)); material với Emission shader; đặt tên Planet_1..Planet_5, Sun; hàm `animate_solar_system(scene)`: `angle = frame * PLANET_SPEED[i]`; `x = CENTER_X + PLANET_DISTANCE[i] * math.cos(angle)`; `y = CENTER_Y + PLANET_DISTANCE[i] * math.sin(angle)`; `planet.location = (x, y, 0)`; đăng ký `bpy.app.handlers.frame_change_post.append(animate_solar_system)`. Chỉnh được bán kính (PLANET_RADIUS), khoảng cách (PLANET_DISTANCE), tốc độ (PLANET_SPEED) và màu RGB từng hành tinh.
- Lỗi gặp: `AttributeError: 'NoneType' object has no attribute 'nodes'` khi xử lý material/shader node; ChatGPT thừa nhận: "As of my last knowledge update in September 2021, the methods I provided should have worked in earlier versions of Blender. However, there might have been changes or issues specific to Blender 3.0 and later that I'm not aware of." Giảng viên kết luận đây chưa phải giải pháp chính xác.
- Tài nguyên: file Code.txt (đọc nguyên văn ở cuối ghi chú).

## Bài 6 — Google Bard V Chatsonic V Bing Chat (7:48)

- Đưa CÙNG MỘT prompt cho 3 chatbot và so sánh kết quả trong Blender. Prompt: "write a python code for blender, which creates a gimbal with 200 cubes of different size and also all these cubes animating slowly".
- Kết quả: Google Bard — tạo 200 khối nhưng code lỗi nhiều lần; **ChatSonic thắng** — tạo được gimbal và animation chậm, đặt timeline 1000 frame để animation chậm; Bing Chat — tạo được gimbal ấn tượng nhưng các khối rời rạc, chỉ animate vị trí (location), thiếu scale/rotation.
- Code Bard bản đầu: `cubes = []`; `for i in range(200): cube = bpy.ops.mesh.primitive_cube_add(location=(i, 0, 0)); cubes.append(cube)`; rồi `cube.data.scale = ...`; `cube.keyframe_insert(data_path="location", frame=0)`...
- **Lỗi kinh điển:** `AttributeError: 'set' object has no attribute 'scale'` — vì `bpy.ops.mesh.primitive_cube_add()` trả về một set `{'FINISHED'}` chứ KHÔNG phải object. Cách đúng: sau khi gọi operator, lấy object qua `bpy.context.active_object` hoặc `bpy.context.object`.
- Bản sửa của Bard vẫn lỗi: `TypeError: ... LayerObjects.active expected Object type, not set` (vì `cubes` chứa các set).
- Bài học: **không bao giờ gán kết quả của `bpy.ops.*` vào biến rồi dùng như object** — luôn lấy object từ `bpy.context.active_object` / `bpy.context.object` ngay sau khi tạo.

## Bài 7 — Driver Blender with ChatGPT Plus (6:29)

- Thử ChatGPT Plus (GPT-4). Prompt: tạo script Blender với lưới 10×10 khối màu ngẫu nhiên, cộng một khối "Changer Cube" ảnh hưởng tới màu sắc và vị trí theo chiều dọc của các khối khác dựa trên khoảng cách tới nó.
- Bản đầu: lưới được tạo nhưng KHÔNG có ảnh hưởng màu (driver chỉ có trên vài khối, không phải mọi khối). Giải thích lại cho chatbot, chạy script mới thì thấy ảnh hưởng cả màu lẫn vị trí; di chuyển Changer Cube thì một vùng khối đổi màu và đổi vị trí theo.
- Yêu cầu thêm: các khối xoay quanh trục Y khi Changer Cube tới gần. ChatGPT đưa code cập nhật; chạy xong xoay được nhưng bán kính ảnh hưởng quá lớn → nhờ thu nhỏ bán kính → kết quả tốt.
- Code — class `RealtimeCubeUpdater(bpy.types.Operator)`: `bl_idname = "object.realtime_cube_updater"`; `modal()` xử lý `TIMER` mỗi 0,1 giây: lấy `changer_cube = bpy.context.scene.objects.get("Changer_Cube")`; với mỗi `Cube_{i}_{j}` tính `distance`, `influence = 1 - min(1, distance / 10)`; `new_color = [original_color[k] * (1 - influence) for k in range(3)]`; `cube.material_slots[0].material.diffuse_color = new_color + [1]`; `cube.location.z = influence`. `execute()` đăng ký timer `wm.event_timer_add(0.1, ...)` và modal handler; ESC để hủy. (Phần đầu script — hàm tạo material và lưới — chỉ thấy một phần trong khung hình.)
- Driver THỦ CÔNG: thêm đầu khỉ Suzanne, muốn nó xoay khi một khối di chuyển → chuột phải vào trục Y → Add Driver → cửa sổ driver properties → chọn khối điều khiển → di chuyển khối thì đầu khỉ tự xoay. Trong biểu thức driver có thể dùng `frame` để xoay theo timeline. Driver Editor liệt kê mọi driver; Modifiers có thể thêm Noise modifier; Curves dùng cho lip sync (đưa audio vào, Blender tự tạo lip sync theo đồ thị).
- Nhận xét về ChatGPT Plus: cho kết quả tốt hơn bản miễn phí, nhưng API vẫn dừng ở 2021 nên khó tạo thứ ra mắt sau 2021.
- Tài nguyên: `Cubes_changing.blend` (1,4 MB).

## Bài 8 — 3D Databar Animation with ChatGPT (7:48)

- Làm biểu đồ cột 3D, từng bước với ChatGPT. Prompt 1: "Write a python code in blender which creates a 3D bar chart in blender for six months."
- Code tạo biểu đồ cột: `def create_bar(x, y, height)` dùng `bpy.ops.mesh.primitive_cube_add(location=(x, y, height / 2))`, `scale[2] = height / 2`, `scale[0] = scale[1] = 0.5`; dọn scene (`select_all`, `select_by_type(type='MESH')`, `delete()`); `random.seed(1)`; `months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun']`; `x_start = -3`, `bar_gap = 1.5`; mỗi tháng `height = random.uniform(1, 5)`.
- Các lần sửa tiếp theo: thêm text 6 tháng (lúc đầu rất nhỏ → tăng kích thước và extrude); thêm màu ngẫu nhiên cho từng cột (thấy màu ở Material Preview nhưng không thấy ở chế độ solid); thêm số tiền USD mỗi tháng, chiều cao cột theo số tiền; số tiền lúc đầu nằm BÊN TRONG khối (chỉ thấy ở wireframe) → nhờ ChatGPT đưa ra ngoài khối; animate các cột — text xoay 90° trục Y; từng cột animate riêng, to dần theo trục Z; text ẩn trước khi animation bắt đầu, chỉ hiện sau khi cột của nó animate xong, có độ trễ.
- Thêm mặt phẳng nền (Add → Mesh → Plane, scale lên). Vấn đề: trước khi animation bắt đầu vẫn thấy màu vì mỗi cột bắt đầu ở scale 0.05 trục X và Y → nhờ ChatGPT bắt đầu từ 0,0 để lúc render chỉ thấy một chấm nhỏ; chạy lại hiệu ứng tốt nhưng mất material ("fix one stuff and destroy the other one") → prompt "where is the random material?" → mọi thứ ổn.
- Thêm mặt phẳng nền, animation ở frame ~500–550, material màu đen cho mặt phẳng nền; giấu các thứ dưới mặt phẳng trước khi chúng xuất hiện. Dữ liệu đang nằm trong code; bài sau nhập từ file CSV.
- Tài nguyên: `Data Bar animation Basic.blend` (1,0 MB).

## Bài 9 — Automated Data-Driven Bar Animations: Integrating CSV Files in Blender (3:51)

- Thay vì lấy dữ liệu từ code, lấy input từ file CSV, số cột bằng số dòng trong sheet.
- Prompt: "instead of getting a data from the code, take the input from CSV file and number of bars is equal to the number of entries in the sheet. Ask me the question if you haven't understand."
- ChatGPT đưa layout CSV trước; tạo file bằng Google Sheets (cột Month | Amount: Jan 1500, Feb 1000, Mar 1800...) rồi File → Download → CSV (cũng có thể dùng Excel).
- Code: `import bpy; import csv;` `def create_material(name, color)`; `def create_bar(x, y, height, material, start_frame)`: tạo cube, `bar.scale[2] = 0`, `scale[0] = scale[1] = 0.5`, gắn material, `bar.keyframe_insert(data_path="scale", frame=start_frame)`, rồi `bar.scale[2] = height`, keyframe ở `start_frame + 50`. (Phần cuối script — vòng lặp đọc CSV, đường dẫn 'data.csv', dọn scene, tạo text — bị cắt khỏi khung hình.)
- Phải thay đường dẫn thư mục chứa file CSV trong code để Blender đọc được.
- Chạy lần đầu: "default cleaner" không dọn sạch scene cũ → số cột không đúng; nguyên nhân: default cleaner chỉ hoạt động nếu các vật không bị ẩn trên timeline lúc bắt đầu. Xóa hết tay, chạy lại thì được đúng 3 cột (Jan/Feb/Mar: đỏ $15000, xanh lá $10000, xanh dương $18000, có nhãn tháng và số tiền dọc trên cột).
- Thử với 9 tháng (số tiền ngẫu nhiên): chỉ cần thay file CSV, không cần đổi code — chạy lại vẫn đúng. Vấn đề còn lại: text/nhãn vẫn chưa đẹp; nên giấu chúng dưới mặt phẳng như trước.
- Tài nguyên: `Par 9 source file .blend` (1013 KB).

## Bài 10 — Incorporating Image Inputs from CSV in Blender (5:25)

- Nâng cấp bài 9: thêm cột ảnh trong CSV, hiển thị ảnh (ví dụ cờ quốc gia) trên đỉnh mỗi cột.
- Prompt: lấy input hình ảnh trong file CSV từ thư mục local và hiển thị trên đỉnh mỗi cột. CSV thêm cột Image: Month | Amount | Image — ví dụ trong video: January 1500, February 900, March 1700.
- Cách làm: tải vài ảnh cờ, copy đường dẫn file từ Properties của Windows, dán với tên ảnh → được đường dẫn đầy đủ; chỉ cần thay tên ảnh + đuôi file. Không cần thay lại đường dẫn CSV vì code trước đã có.
- Code hoàn chỉnh (GPT-4): `create_bar()` như bài 9 nhưng thêm `bar.hide_viewport = True; bar.hide_render = True;` và keyframe `hide_viewport` ở frame 0; vòng lặp chính gọi `create_image_plane(x_start + i * bar_gap, y_start, height + 1, image, ...)`; ghi chú của ChatGPT: "Make sure the paths to the images in the CSV are correct and accessible by Blender. Also, adjust the size and position of the planes according to your requirements." (Thân hàm `create_image_plane` — nạp ảnh, tạo material gắn texture ảnh, xoay 90° trục X — được mô tả trong lời giảng nhưng không đọc được toàn văn từ khung hình.)
- Chạy thử: ảnh cần ở trên đỉnh cột; xoay 90° trục X thì ảnh hiển thị đúng. Hai chỗ cần thay trong code: (1) đường dẫn file CSV, (2) font (mặc định Arial, muốn font khác thì thay đường dẫn). Code tự tạo camera; bấm 0 (Numpad 0) để xem qua camera → animation hoàn chỉnh.
- Tài nguyên: `Final Data bar animation with CSV.blend` (928 KB), `Sample CSV.csv`, `Sample file.xlsx` (nguyên văn ở cuối ghi chú).

## Bài 11 — 3D Models with AI (5:27)

- Modeling rất vất vả cho người mới, nhưng có thể tạo model bằng AI chỉ từ prompt, rồi retopologize bằng cùng engine AI.
- Website 1: **Tripo3D AI (tripo3d.ai)** — bấm "Start for Free"; có thư viện model của các nghệ sĩ khác; chọn một model để xem prompt. Ví dụ prompt "humanoid lizard character" → tạo ra model; tải trực tiếp định dạng GLB đưa vào Blender.
- Prompt của giảng viên: "Donald Trump in a sports car." + "Photorealistic." — bấm Create; kết quả gần nhất có Donald Trump nhưng không thấy xe; vẫn là model 3D hoàn chỉnh; bấm Refine.
- Import GLB vào Blender: Material Preview — material rất tốt; Geometry cần refine/retopologize trước khi dùng trong Blender nếu không sẽ tốn rất nhiều tài nguyên; Texture: tab UV Editing thấy texture lộn xộn, khó chỉnh. Model sau khi refine: texture chi tiết hơn nhưng vẫn có lỗ thủng (nhìn xuyên qua được).
- Tính năng retopologize: bấm Retopologize với tùy chọn cao nhất, tải về FBX; khác biệt rõ: model đầu chưa retopologize, model sau đã refine, model thứ ba retopologize mức cao — "This work awesome and retopologize really well."
- Ví dụ vịt "super realistic": vài model được tạo ra nhưng không model nào theo đúng prompt; con vịt-humanoid trông ổn; retopologize xong thì tải về được, zoom vào thấy texture rất tốt.
- Website 2 (cuối bài): **Luma Labs (lumalabs.ai)** — gần giống Tripo3D; có hàng trăm model sẵn; dùng prompt của họ hoặc tạo prompt riêng; cho 4 lựa chọn.
- Bài này KHÔNG có code Python.

## Áp dụng vào công việc của Hoai

1. **Biểu đồ cột 3D từ CSV (bài 8–10):** dùng được ngay cho video dữ liệu/thống kê — chỉ cần thay file CSV là có animation cột mới, không cần sửa code. Ví dụ: số liệu kênh, lượt xem, doanh thu theo tháng → render thành đoạn 3D đưa vào Shorts/video dài. Lưu ý giấu text/cột dưới mặt phẳng nền trước khi animation bắt đầu, và bắt đầu scale từ 0,0 (không phải 0.05) để không lộ màu sớm.
2. **Tạo model 3D bằng AI (bài 11):** Tripo3D / Luma Labs tạo nhanh nhân vật/đạo cụ 3D từ prompt (GLB/FBX) đưa vào Blender — hữu ích khi cần nhân vật 3D cho thumbnail hoặc cảnh minh họa; nhớ retopologize trước khi dùng để nhẹ tài nguyên, và kiểm tra lỗ thủng/texture sau khi refine.
3. **Quy trình "ChatGPT sinh code Blender":** luôn kiểm chứng code chạy thật; hai bẫy lớn nhất trong khóa: (a) `bpy.ops.*` trả về set `{'FINISHED'}`, không phải object — lấy object qua `bpy.context.active_object`; (b) Blender đặt tên object trùng là `Cube.001`, `Cube.002` — không dùng `Cube.1`. Khi code lỗi, copy traceback dán lại cho ChatGPT; nếu ChatGPT sửa 2–3 lần vẫn lỗi thì sửa tay (Dope Sheet/Graph Editor) như bài 3.
4. **Mẹo prompt:** trước khi lấy kết quả cuối, hỏi ChatGPT "Give me the five questions. Ask me five questions to give before giving me the final result." — giúp code sát yêu cầu hơn.
5. **Giới hạn:** ChatGPT bản miễn phí chỉ biết tới 9/2021 — code cho Blender ≥3.0 hay Geometry Nodes thường sai; khóa này thiên về demo, một số bài (hệ mặt trời bài 5) giảng viên thừa nhận chưa có giải pháp chính xác. Không dùng nguyên xi code trong khóa cho sản phẩm thật mà chưa chạy thử.

## Độ tin cậy của ghi chú

- Phụ đề là phụ đề tự động tiếng Anh của Udemy, có lỗi nhận dạng giọng nói (ví dụ "ChatGPT" bị nhận thành "Chad Djibouti"); đã hiệu đính các lỗi rõ ràng khi tóm tắt, giữ nguyên văn các câu prompt và code đọc được từ khung hình.
- Một số dòng code bị cắt khỏi khung hình video (đuôi dòng dài, 21 dòng đầu của bản sửa bài 1, phần đọc CSV bài 9, thân hàm `create_image_plane` bài 10) — đã ghi rõ chỗ nào không đọc được, không tự bịa thêm.
- Riêng 3 file văn bản/dữ liệu (Code.txt, Sample CSV.csv, Sample file.xlsx) đã đọc NGUYÊN VĂN trực tiếp từ file tải về (không phải từ video) — xem phần dưới.

---

## Phụ lục 1 — Nguyên văn file Code.txt (tài nguyên bài 5)

```
﻿#For Blender 2.92:
#You have to have admininistor priviledges so for Windows users
#JUST THIS ONCE open Blender by R-clicking on it in the start menu and select"Run as Administrator"


#Open up the System Console (under the Window menu)
#Then paste and run the following into the scripting workspace and run it
# After it has run, then close and reopen Blender normally
# You can then then use the module as normal with 
# import MODULE


#--- FROM HERE ---#


import subprocess
import sys
import os
 
# path to python.exe
python_exe = os.path.join(sys.prefix, 'bin', 'python.exe')
 
# upgrade pip
subprocess.call([python_exe, "-m", "ensurepip"])
subprocess.call([python_exe, "-m", "pip", "install", "--upgrade", "pip"])
 
# install required packages
subprocess.call([python_exe, "-m", "pip", "install", "PACKAGE_TO_INSTALL"])


print("DONE")



























Windows 10 script:
import subprocess
import sys
import os
 
python_exe = os.path.join(sys.prefix, 'bin', 'python.exe')
target = os.path.join(sys.prefix, 'lib', 'site-packages')
 
subprocess.call([python_exe, '-m', 'ensurepip'])
subprocess.call([python_exe, '-m', 'pip', 'install', '--upgrade', 'pip'])


#example package to install (SciPy):
subprocess.call([python_exe, '-m', 'pip', 'install', '--upgrade', 'scipy', '-t', target])
 
print('DONE')
```

Lưu ý: script trên viết cho Blender 2.92 (mở Blender bằng "Run as Administrator" đúng một lần, chạy trong System Console rồi đóng/mở lại Blender). Thay `PACKAGE_TO_INSTALL` bằng tên thư viện cần cài (ví dụ `scipy` trong bản Windows 10).

## Phụ lục 2 — Nguyên văn file Sample CSV.csv (tài nguyên bài 10)

```
Serial No.,Company Name,Market Cap,Display Data,Display Picture,
1,AU,476,$476 B,C:\Users\test\Au.jpg,
2,Canada,534,$534 B,C:\Users\test\,<  Replace your links  and remove this text 
3,Germany,597,$597 B,C:\Users\test\Germany.png,
4,Italy,654,$654 B,C:\Users\test\italy.png,
5,KSA,662,$662 B,C:\Users\test\ksa.png,
6,Malaysia,1010,$1010 B,C:\Users\test\Malaysia.jpg,
7,USA,1360,$1360 B,C:\Users\test\usa.png,
8,Netherlands,1910,$1910 B,C:\Users\test\Netherlands.jpg,
9,UAE,2090,$2090 B,C:\Users\test\uae.png,
```

## Phụ lục 3 — Nội dung file Sample file.xlsx (tài nguyên bài 10)

- 3 sheet: Sheet1, Sheet2, Sheet3. Sheet2 và Sheet3 trống hoàn toàn (không có ô dữ liệu nào).
- Sheet1 — 5 cột, 9 dòng dữ liệu (giống hệt file CSV ở phụ lục 2):

| Serial No. | Company Name | Market Cap | Display Data | Display Picture |
|---|---|---|---|---|
| 1 | AU | 476 | $476 B | C:\Users\test\Au.jpg |
| 2 | Canada | 534 | $534 B | C:\Users\test\ (ô kèm ghi chú "<  Replace your links  and remove this text " ở cột kế bên) |
| 3 | Germany | 597 | $597 B | C:\Users\test\Germany.png |
| 4 | Italy | 654 | $654 B | C:\Users\test\italy.png |
| 5 | KSA | 662 | $662 B | C:\Users\test\ksa.png |
| 6 | Malaysia | 1010 | $1010 B | C:\Users\test\Malaysia.jpg |
| 7 | USA | 1360 | $1360 B | C:\Users\test\usa.png |
| 8 | Netherlands | 1910 | $1910 B | C:\Users\test\Netherlands.jpg |
| 9 | UAE | 2090 | $2090 B | C:\Users\test\uae.png |

- Lưu ý: cột Display Picture chứa đường dẫn ảnh trên máy của giảng viên (`C:\Users\test\...`) — khi dùng lại phải thay bằng đường dẫn ảnh trên máy mình. Dòng Canada bị thiếu tên file ảnh, có ghi chú thay link của mình.
