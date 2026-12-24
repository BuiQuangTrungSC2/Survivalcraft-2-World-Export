# Survivalcraft 2 Export World as Obj

<img src="sc2world.png" alt="SC2world" width="600">   

<img src="Screenshot 2026-12-22 114654.png" alt="SC2world" width="600"> 

[Link video](https://www.youtube.com/watch?v=fLKqfJyX444).

## hướng dẫn:
vào thế giới bấm F9 chờ đợi thường là rất ngắn

*lưu ý : phải chạy admin và file này không chứa scmod nên vào `survivalcraft.exe`*

vị trí nằm C:\SC2World\World SC2

**mẹo nhỏ : nếu bạn cần thế giới rộng lớn hơn thì hãy tăng tầm nhìn**

## điểm mạnh mà [SCWE](https://github.com/Lixue9jiu/SCWE/) chưa làm tốt
**Hỗ trợ đầy đủ các block từ Mod (Survivalcraft API) và hình dạng đặc biệt:** Vì công cụ này trích xuất trực tiếp lưới 3D (mesh) đang được engine của game kết xuất trong RAM, bất kỳ khối lạ nào từ bản mod (như khối trong gói `SurvivalcraftAPI 1.9.5.1`, nội thất tự chế (Furniture blocks), cầu thang hay hàng rào đều được xuất ra nguyên vẹn. Ngược lại, SCWE đọc file `.scworld`* từ bên ngoài nên chỉ tự dựng lại được các khối cơ bản mà tác giả đã lập trình sẵn trong thuật toán của tool

**Lấy chính xác hình ảnh thực tế tại góc nhìn trong game ("Thấy gì xuất nấy"):** Bạn chỉ cần đi tới đúng công trình, chỉnh tầm nhìn (render distance) vừa ý rồi bấm `F9`. Bạn không cần phải mò tọa độ chunk `-c` hay ước lượng bán kính `-r` bằng dòng lệnh như bên SCWE.

**Định dạng `.obj` phổ biến và dễ dùng ngay:** File `.obj` đi kèm vật liệu chuẩn dễ dàng kéo thả trực tiếp vào hầu hết các phần mềm 3D, game engine (Unity, Unreal) hoặc web viewer mà không cần bước trung gian chuyển đổi hay thiết lập lại shader phức tạp như file `.ply` của SCWE.
