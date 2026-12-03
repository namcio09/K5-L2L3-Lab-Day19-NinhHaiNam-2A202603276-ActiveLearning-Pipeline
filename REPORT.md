# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`.
- **Bộ test:** 30 ảnh, gồm 85 box `car`, 5 box `truck` và 13 box `pedestrian`.
- **Chọn ảnh vòng 0:** dùng lệnh khởi tạo với seed 42. Công cụ chọn 20 ảnh và phân bố chúng qua các đoạn ghi để tập train ban đầu có nhiều bối cảnh hơn.
- **Quy ước khi gán nhãn:** với xe tự chế, chỉ gán khi hình ảnh đủ rõ để xếp vào `car` (xe chở người) hoặc `truck` (xe chở hàng/chuyên dụng); nếu không xác định được thì bỏ qua. Các đối tượng khác được xử lý theo `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

| Model    | Ảnh train | mAP50 | Precision | Recall |    F1 | AP50 car | AP50 truck | AP50 pedestrian |
| -------- | --------: | ----: | --------: | -----: | ----: | -------: | ---------: | --------------: |
| baseline |         0 | 0.567 |     0.776 |  0.738 | 0.756 |    0.848 |      0.305 |           0.549 |
| round0   |        20 | 0.643 |     0.832 |  0.767 | 0.798 |    0.876 |      0.556 |           0.497 |
| round1   |        35 | 0.609 |     0.784 |  0.777 | 0.780 |    0.866 |      0.425 |           0.537 |
| round2   |        50 | 0.589 |     0.777 |  0.777 | 0.777 |    0.855 |      0.304 |           0.608 |

AP50 đo chất lượng phát hiện của từng lớp tại ngưỡng IoU 0,50. mAP50 là trung bình AP50 trên các lớp có nhãn trong bộ test.

## 3. Từng vòng active learning

Mỗi vòng dưới đây đã duyệt đủ 15 ảnh do model chọn. Thống kê chỉnh sửa lấy từ các tệp `labels/roundN.edits.json`.

| Vòng   | Ảnh đã duyệt / ảnh được chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | Ảnh tiêu biểu và lý do model có thể phân vân                                                                            |
| ------ | ---------------------------: | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| round1 |                      15 / 15 | 48 / 21 / 0 / 9 / 8                    | `d19_008.jpg`: giao lộ có nhiều xe, một số xe bị che hoặc chồng lấp, nên việc xác định đủ vật và ranh giới box khó hơn. |
| round2 |                      15 / 15 | 33 / 6 / 0 / 1 / 6                     | `d19_016.jpg`: đường dài, xe ở xa và ngược sáng; vật thể nhỏ, độ tương phản thấp khiến dự đoán kém chắc chắn.           |

## 4. Phân tích

- So với baseline, round2 tăng AP50 của `car` từ 0.848 lên 0.855 và `pedestrian` từ 0.549 lên 0.608; AP50 của `truck` gần như không đổi, từ 0.305 xuống 0.304. mAP50 round2 là 0.589, cao hơn baseline 0.567 nhưng thấp hơn mức cao nhất ở round0 là 0.643. Việc bổ sung dữ liệu qua active learning không làm mọi chỉ số tăng đều.
- `pedestrian` cải thiện nhiều nhất khi so round2 với baseline. `truck` là lớp yếu nhất và gần như không cải thiện; bộ test chỉ có 5 box truck nên chỉ số lớp này nhạy với từng dự đoán sai. Chênh lệch giữa các vòng cũng có thể do tập train còn nhỏ và các box được bổ sung hoặc chỉnh sửa ở từng vòng.
- Trong preview round2, `d19_145.jpg` có một xe nhỏ ở xa với box nhãn xanh nhưng không thấy box dự đoán đỏ tương ứng; đây là ví dụ bỏ sót có thể liên quan đến kích thước và độ tương phản thấp. Ở `d19_024.jpg`, có dự đoán `truck` chồng lên xe con; đây là ví dụ nhận nhầm lớp, có thể do góc nhìn phía sau và hình dáng xe bị che. Các dự đoán hiển thị trong preview được lọc theo độ tin cậy từ 0,25.
- Vòng 0 được chọn bằng seed và trải đều qua các đoạn ghi. Các vòng sau ưu tiên ảnh model dự đoán chưa chắc chắn, gồm giao lộ nhiều xe và cảnh có vật thể nhỏ ở xa. Cách chọn này tập trung vào trường hợp khó nhưng không đảm bảo mAP tăng sau mỗi vòng.

## 5. Giới hạn

Bộ test gồm 30 ảnh từ ba đoạn ghi nên chưa đại diện cho đầy đủ điều kiện giao thông. Các ảnh gần nhau trong cùng đoạn có thể tương tự, vì vậy kết quả có thể phụ thuộc vào bối cảnh cụ thể. Số box `truck` thấp (5 box) cũng khiến AP50 của lớp này kém ổn định; các chỉ số cần được xem như bằng chứng trên bộ test này, không phải kết luận cho mọi môi trường.
