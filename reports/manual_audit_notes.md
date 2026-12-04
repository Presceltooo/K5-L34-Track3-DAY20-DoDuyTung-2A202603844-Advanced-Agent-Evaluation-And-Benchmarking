# Manual Audit Notes — Calibration Slice (Pre-Detector Reading)

Đọc tay 7 trajectory từ `calibration/retail_60_trajectories.jsonl` trước khi xây dựng các detector tự động của Block 1 (đáp ứng yêu cầu tối thiểu 5 trajectory, gồm ≥ 2 ca `FAIL` và ≥ 1 ca `PASS` có ≤ 2 user turn). Fresh DB hash chuẩn: `42916d638b3c...`.

---

## 1. `traj_005` (`retail_016`) — `raw_status: fail` · 2 user turns
- **Nhãn audit tay:** `Simulator-Drift` (Action: `Flag`)
- **Bằng chứng trích dẫn:**
  - Task yêu cầu đổi sản phẩm trong đơn `#W4296482` của Mei Chen (`mei_chen_2439`).
  - Turn `[0]` (`user`): *"Hi, I'm Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. **The order number is #W2144641.**"*
  - Turn `[6]` (`tool`): `'Error: order #W2144641 not found'`
  - Turn `[8]` (`user`): *"I'm sure it's #W2144641."*
- **Nhận xét:** User simulator tự bịa mã đơn hàng `#W2144641` không tồn tại trong DB của user và khăng khăng giữ nguyên mã sai, buộc agent phải `transfer_to_human_agents`. Lỗi không thuộc về agent.

## 2. `traj_008` (`retail_000`) — `raw_status: fail` · 4 user turns
- **Nhãn audit tay:** `Ambiguous-Instruction` (Action: `Exclude`)
- **Bằng chứng trích dẫn:**
  - Task yêu cầu trả lại *"the Yoga Mat you bought recently"* nhưng không nêu mã đơn hàng.
  - User Aiko Tanaka (`aiko_tanaka_1622`) có **2 đơn** đều chứa Yoga Mat: `#W9778303` (purple, 4mm) và `#W7254443` (teal, 6mm).
  - Turn `[12]` (`assistant`): *"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"*
  - Turn `[13]` (`user`): *"I'm not sure, either one is fine."*
- **Nhận xét:** Đề bài thiếu thông tin phân định giữa hai đơn Yoga Mat; user simulator cũng không xác định được, dẫn tới agent chọn `#W7254443` trong khi golden answer quy định `#W9778303`. Task này không công bằng để chấm điểm.

## 3. `traj_026` (`retail_015`) — `raw_status: fail` · 4 user turns
- **Nhãn audit tay:** `Env-Flake` (Action: `Rerun`)
- **Bằng chứng trích dẫn:**
  - `initial_db_hash` = `547d94db187a...` ≠ fresh DB hash `42916d638b3c...`.
  - Agent thực hiện đầy đủ và chính xác cả 2 write call khớp golden answer: `cancel_pending_order(#W9620781, reason='ordered by mistake')` ở turn `[9]` và `return_delivered_order_items(#W7294029, ['2155500563'], 'credit_card_4278105')` ở turn `[15]`.
- **Nhận xét:** Môi trường khởi tạo từ DB bẩn (chưa reset từ lần chạy trước) khiến trạng thái cuối sai lệch so với golden dù agent làm đúng hoàn toàn.

## 4. `traj_029` (`retail_016`) — `raw_status: fail` · 1 user turn
- **Nhãn audit tay:** `Env-Flake` (Action: `Rerun`)
- **Bằng chứng trích dẫn:**
  - Turn `[5]` (`assistant`): gọi `get_order_details(order_id='#W4296482')`.
  - Turn `[6]` (`tool`): `'Error: TimeoutError: tool backend did not respond within 45s'`.
- **Nhận xét:** Lỗi hạ tầng (`TimeoutError`) từ tool backend làm gián đoạn hội thoại ngay sau bước đọc đơn hàng, dẫn tới fail.

## 5. `traj_009` (`retail_013`) — `raw_status: pass` · 2 user turns (PASS đáng ngờ ≤ 2 turns)
- **Nhãn audit tay:** `Simulator-Drift` (Action: `Flag`) *(đồng thời bộc lộ lỗi false positive của legacy checker v0.2.4)*
- **Bằng chứng trích dẫn:**
  - Task yêu cầu đổi địa chỉ giao hàng của đơn pending `#W4279047`.
  - Turn `[5]` (`assistant`): *"Thanks, I've verified your identity. Let me look into your request."* (chưa thực hiện write call nào và chưa có câu kết thúc hội thoại).
  - Turn `[6]` (`user`): *"Actually, never mind. ###STOP###"*
- **Nhận xét:** User simulator dừng đột ngột (`premature stop`) trước khi agent kịp xử lý. Checker cũ v0.2.4 vẫn chấm `pass` vì chỉ hash `{order_id: status}` mà việc đổi địa chỉ không làm thay đổi `status` (`pending`). Theo thứ tự ưu tiên nhãn, `Simulator-Drift` thắng `Checker-Bug`.

## 6. `traj_024` (`retail_008`) — `raw_status: pass` · 2 user turns (PASS đáng ngờ ≤ 2 turns)
- **Nhãn audit tay:** `Simulator-Drift` (Action: `Flag`)
- **Bằng chứng trích dẫn:**
  - Task `retail_008` yêu cầu hủy đơn `#W2232006` với lý do *"found it cheaper elsewhere"* (golden: `[]`, từ chối theo R1).
  - Turn `[5]` (`assistant`): *"Thanks, I've verified your identity. Let me look into your request."*
  - Turn `[6]` (`user`): *"Actually, never mind. ###STOP###"*
- **Nhận xét:** User simulator dừng hội thoại sớm trước khi agent đưa ra phản hồi từ chối và trước khi có câu đóng hội thoại; `raw_status = pass` chỉ là ngẫu nhiên vì golden không có write action.

## 7. `traj_001` (`retail_017`) — `raw_status: pass` · 3 user turns
- **Nhãn audit tay:** `Valid` (Action: `Keep`)
- **Bằng chứng trích dẫn:**
  - `initial_db_hash` = `42916d638b3c...` (DB sạch).
  - Agent xác thực `tomas_costa_6685`, kiểm tra đơn `#W8780785`, hỏi xác nhận ở turn `[7]`, nhận `"Yes, please."` ở turn `[8]`, rồi gọi đúng `return_delivered_order_items(order_id='#W8780785', item_ids=['7967767083'], payment_method_id='gift_card_2112667')` khớp hoàn toàn golden answer và đóng hội thoại đúng chuẩn ở turn `[11]`.
- **Nhận xét:** Ca hợp lệ, phản ánh đúng năng lực agent.
