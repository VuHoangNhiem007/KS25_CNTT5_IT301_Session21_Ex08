
# Phân tích lỗi: chèn đơn vào lịch lấy hàng

## 1. Chạy tay upper_position(times, "09:00"), mã hiện tại

Danh sách giờ ban đầu:

```python
times = ["08:00", "08:30", "09:00", "09:00", "10:30"]
```

Giá trị cần tìm: `t = "09:00"`.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | 09:00 | 2 | times[mid] >= t, cập nhật hi = 1 |
| 2 | 0 | 1 | 0 | 08:00 | 2 | times[mid] < t, cập nhật lo = 1 |

Sau vòng 2, lo = 1 và hi = 1 nên điều kiện `lo < hi` không còn đúng. Vòng lặp kết thúc.

Hàm trả về: `2`.

Kết quả đúng phải là: `4`.

Vì vị trí đầu tiên có giờ lớn hơn 09:00 là vị trí 4 (10:30). Hai đơn 09:00 đã có phải được giữ trước đơn mới.

## 2. Lỗi làm đơn mới chen lên trước

Dòng điều kiện gây lỗi:

```python
if times[mid] >= t:
```

Điều kiện `>=` tìm vị trí đầu tiên có phần tử lớn hơn hoặc bằng t.

Đây là cách tìm vị trí kiểu `bisect_left`, tức chèn trước các phần tử có giá trị bằng nhau.

Trong khi yêu cầu bài toán là chèn sau tất cả đơn có cùng giờ, tương ứng với `bisect_right`.

Cách sửa:

```python
if times[mid] > t:
```

Khi đó, hàm chỉ ghi nhận vị trí nếu phần tử tại mid lớn hơn hẳn giờ cần tìm.

## 3. Lỗi thứ hai (chỉ sửa dấu so sánh, đặt GH106)

Sau khi chỉ sửa điều kiện thành:

```python
if times[mid] > t:
```

Ta chạy lại với `t = "09:00"` trên danh sách ban đầu.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | 09:00 | 5 | Không lớn hơn t, lo = 3 |
| 2 | 3 | 4 | 3 | 09:00 | 5 | Không lớn hơn t, lo = 4 |

Sau vòng 2, lo = 4 và hi = 4.

Do điều kiện vòng lặp vẫn là `lo < hi`, vòng lặp kết thúc mà chưa xét phần tử ở vị trí 4 (10:30).

Hàm trả về `5`, trong khi kết quả đúng phải là `4`.

Lỗi thứ hai nằm ở dòng:

```python
while lo < hi:
```

Cách sửa:

```python
while lo <= hi:
```

Dấu bằng giúp thuật toán tiếp tục kiểm tra khi đoạn tìm kiếm chỉ còn một phần tử.

## 4. Vì sao đơn 07:30 vẫn đúng?

Đơn 07:30 nhỏ hơn tất cả giờ trong danh sách ban đầu.

Ngay vòng đầu tiên:

- mid = 2.
- times[mid] = 09:00.
- 09:00 > 07:30 nên ket_qua = 2 và hi = 1.

Tiếp tục tìm kiếm, hàm cập nhật ket_qua về 0.

Khi đó, hàm trả về vị trí 0.

Trường hợp này vẫn cho kết quả đúng vì vị trí cần chèn nằm ở đầu danh sách và thuật toán tìm được vị trí đó trước khi gặp lỗi bỏ qua phần tử cuối.

## 5. Chạy tay bản đã sửa (t = "10:30")

Sau khi đặt GH106, GH107 và GH108, lịch trước khi đặt GH109 có danh sách giờ:

```python
times = [
    "07:30", "08:00", "08:30", "09:00",
    "09:00", "09:00", "10:30", "11:00"
]
```

Giá trị cần tìm: `t = "10:30"`.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 7 | 3 | 09:00 | 8 | 09:00 <= 10:30, lo = 4 |
| 2 | 4 | 7 | 5 | 09:00 | 8 | 09:00 <= 10:30, lo = 6 |
| 3 | 6 | 7 | 6 | 10:30 | 8 | 10:30 không lớn hơn t, lo = 7 |
| 4 | 7 | 7 | 7 | 11:00 | 7 | 11:00 > 10:30, ket_qua = 7, hi = 6 |

Sau vòng 4, lo = 7 và hi = 6 nên vòng lặp kết thúc.

Hàm trả về `7`.

Đơn GH109 được chèn tại vị trí 7, ngay sau GH105 cùng giờ 10:30 và trước GH108 lúc 11:00.

## 6. Độ phức tạp của book

Hàm `book` thực hiện ba công việc:

**1. Tìm vị trí chèn: O(log n)**

Hàm `upper_position` sử dụng tìm kiếm nhị phân, mỗi vòng thu hẹp phạm vi tìm kiếm khoảng một nửa.

**2. Dựng list giờ: O(n)**

Dòng lệnh:

```python
times = [s[0] for s in slots]
```

Phải duyệt toàn bộ danh sách slots để lấy giờ của từng đơn.

**3. Chèn phần tử: O(n)**

Dòng lệnh:

```python
slots.insert(i, (time, code))
```

Trong trường hợp xấu nhất, Python phải dịch chuyển nhiều phần tử để tạo vị trí chèn mới.

**Tổng độ phức tạp thời gian: O(n)**

Vì O(n) + O(log n) + O(n) = O(n).

**Bộ nhớ phụ: O(n)**

Do phải tạo thêm danh sách times có tối đa n phần tử.

**Cách giảm chi phí dựng list giờ:**

Có thể duy trì một danh sách times riêng song song với slots.

Mỗi lần đặt đơn, tìm vị trí trực tiếp trên times bằng upper_position, sau đó chèn giờ mới vào times và chèn tuple tương ứng vào slots.

Như vậy, không cần dựng lại toàn bộ list giờ mỗi lần đặt đơn. Chi phí dựng list được loại bỏ, nhưng thao tác chèn vào hai danh sách vẫn có độ phức tạp O(n).

## 7. Nếu đổi quy định

Nếu quy định chuyển thành:

"Cùng giờ thì đơn đặt sau được lấy trước."

Ta cần chèn đơn mới trước tất cả đơn có cùng giờ.

Khi đó, sửa dòng:

```python
if times[mid] > t:
```

Thành:

```python
if times[mid] >= t:
```

Đây là cách tìm vị trí kiểu `bisect_left`.

Điều kiện vòng lặp `while lo <= hi` vẫn được giữ nguyên.

## 8. Bộ dữ liệu thử

Các bộ dữ liệu được kiểm tra độc lập trên hàm sau khi sửa.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Lịch rỗng: `[]`, đặt A lúc 09:00 | 0 | 0 |
| Giờ trùng: GH106 lúc 09:00 trên lịch ban đầu | 4 | 4 |
| Sớm hơn mọi đơn: A lúc 07:30 trên lịch ban đầu | 0 | 0 |
| Muộn hơn mọi đơn: A lúc 11:00 trên lịch ban đầu | 5 | 5 |
| Trùng đơn cuối: A lúc 10:30 trên lịch ban đầu | 5 | 5 |

Kết luận:

Sau khi sửa hai lỗi trong upper_position, thuật toán tìm đúng vị trí chèn theo yêu cầu.

Đơn mới được đặt sau tất cả đơn đã có cùng giờ, đồng thời vẫn giữ thứ tự tăng dần của lịch lấy hàng.

Các trường hợp lịch rỗng, giờ trùng, giờ nhỏ nhất, giờ lớn nhất và trùng đơn cuối đều cho kết quả đúng.
