# 6 · Bảng tổng hợp ngắn của cả bàn

- Bàn số: Nhóm Đạt – Mai – Tấn *(bản tạm từ phần cá nhân trước khi ghép đủ ngành của cả bàn)*
- Thành viên và ngành: Lê Tuấn Đạt — Mobility / autonomous driving; Đỗ Thanh Mai — *(chờ chốt ngành tại Bài tập 2)*; Nguyễn Huy Tấn — *(chờ chốt ngành tại Bài tập 2)*

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| **Mobility / autonomous driving** *(Lê Tuấn Đạt)* | **Cao** — Sai sót trong `1–5` giây tác động trực tiếp tới tính mạng và an toàn thân thể ngoài đường công cộng. | **Injury** (chấn thương, tử vong) và **Misuse / over-trust & regulatory loss** (lạm dụng tin cậy vào tự động hóa, mất phép vận hành). | **Safety system** và **Giao diện (UX)** *(kèm giả thuyết lớp **Model** ở khâu phân loại vật thể di chuyển tại Uber ATG)* — thường do tắt phanh dự phòng, thiếu khóa đứng sau va chạm hoặc cảnh báo tài xế quá yếu. | Rất cao: giữ nguyên AEB dự phòng, khóa cứng xe sau va chạm người đi bộ chờ người xác minh, giám sát độ tập trung tài xế L2 cưỡng bức và hậu kiểm bắt buộc mọi sự cố. |

## B · Bốn câu hỏi

*(Rút ra từ `3` case đã xác minh trong ngành Mobility / autonomous driving; sẽ bổ sung đối chiếu liên ngành ngay khi Đỗ Thanh Mai và Nguyễn Huy Tấn chốt ngành và case tại Bài tập 2.)*

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | **Mobility / autonomous driving** có mức high stakes rất cao (`Cao`) vì hậu quả xảy ra tức thì ngoài đường công cộng, chạm trực tiếp tới **tính mạng của cả người không dùng sản phẩm** (người đi bộ, lực lượng cứu hộ) mà không thể hoàn tác. | **Uber ATG Tempe 2018** (`1` người đi bộ tử vong tại chỗ — Lê Tuấn Đạt · Mobility); **Tesla Autopilot EA22002 / 23V-838** (`13` vụ chết người / `14` ca tử vong, `54` ca thương tích — Lê Tuấn Đạt · Mobility). |
| Harm nào hay lặp lại? | Lặp lại nổi bật là **tổn hại thân thể (`Injury`)** kết hợp **hệ quả quản trị/pháp lý** khi sản phẩm tự hành gây tai nạn hoặc thiếu minh bạch điều tra. | **Uber ATG Tempe 2018** (`1` tử vong — Lê Tuấn Đạt · Mobility); **Cruise San Francisco 2023** (kéo lê nạn nhân `20 feet`, `7 mph`, bị đình chỉ toàn bộ phép không người lái — Lê Tuấn Đạt · Mobility); **Tesla Autopilot 23V-838** (`467` vụ va chạm trọng tâm, thu hồi `2,031,220` xe — Lê Tuấn Đạt · Mobility). |
| Layer nào hay bắt đầu lỗi? | Lỗi ít khi chỉ nằm riêng ở *Model* mà thường khởi phát ở **Safety system** (thiếu chốt chặn an toàn hoặc tắt lớp dự phòng) và **Giao diện (UX)** (tên gọi/hiển thị dễ gây tin quá mức, cảnh báo yếu). | **Uber ATG Tempe 2018** (tắt AEB gốc Volvo và bật trì hoãn phanh tại lớp *Safety system* — Lê Tuấn Đạt · Mobility); **Cruise San Francisco 2023** (*Safety system* tự chạy tấp lề sau va chạm thay vì khóa đứng — Lê Tuấn Đạt · Mobility); **Tesla Autopilot 23V-838** (*Giao diện UX* & *Safety system* giám sát yếu khiến tài xế lơ là — Lê Tuấn Đạt · Mobility). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Ngành **Mobility / autonomous driving** bắt buộc phải giữ **guardrail đa tầng độc lập** (không được cắt bỏ AEB gốc khi thử nghiệm, cấm tự nhả phanh sau va chạm khi chưa có xác minh người) và ràng buộc **human-in-the-loop thật sự hiệu quả** thay vì phó mặc 1 người lái bị động. | **Uber ATG Tempe 2018** (tài xế an toàn đơn lẻ phân tâm trước va chạm `1` giây — Lê Tuấn Đạt · Mobility); **Tesla Autopilot 23V-838** (kiểm soát gắn kết tài xế không đủ bù cho quyền tự lái cao — Lê Tuấn Đạt · Mobility); **Cruise San Francisco 2023** (thiếu bước người xác minh gầm xe trước khi tấp lề — Lê Tuấn Đạt · Mobility). |
