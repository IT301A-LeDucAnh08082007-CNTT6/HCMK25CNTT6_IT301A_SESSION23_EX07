# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

Bộ 2: `prices = [480]`, `budget = 960`.

Mã cũ của `brute`:

```python
for i in range(len(prices)):          # i = 0
    for j in range(i, len(prices)):   # j = 0 (bắt đầu từ i!)
        if prices[i] + prices[j] == budget:
            return i, j
```

Chạy tay: `i = 0`; vòng trong `j = 0`; `prices[0] + prices[0] = 480 + 480 = 960 == budget`, nên `brute` trả về `(0, 0)`. Dòng sai là `for j in range(i, len(prices))`: phải là `range(i + 1, len(prices))` để hai dịch vụ là hai vị trí khác nhau và `i < j`.

Một bản đối chiếu sai còn nguy hiểm hơn hàm cần kiểm tra sai, vì:

- Nó là "thước đo" để kết luận hàm đúng hay sai. Thước đo sai sẽ báo hàm đúng là sai (như `find_hash` bị báo sai ở bộ 2), khiến nhóm loại bỏ mã đúng; ngược lại nó có thể chấp nhận hàm sai (false positive).
- Khi cả mã lẫn bộ kiểm tra đều sai, kết quả không còn đáng tin, mất thời gian truy vết sai hướng và làm xói mòn niềm tin vào bộ test.

## 2. Bộ 5: hai cặp đúng

Bộ 5: `prices = [400, 100, 500, 200]`, `budget = 600`. Có hai cặp hợp lệ: `(0, 3)` (400 + 200) và `(1, 2)` (100 + 500).

- `brute` cũ: `i = 0`, duyệt `j` từ 0 đến 3; đến `j = 3` thấy `400 + 200 = 600` nên trả `(0, 3)`.
- `find_hash`: duyệt `j = 0` (400) → lưu; `j = 1` (100) → cần 500 chưa có, lưu; `j = 2` (500) → cần `600 - 500 = 100`, có trong `seen` ở vị trí 1 → trả `(1, 2)`.

Cả hai cặp đều đúng. Dòng gây lỗi trong `is_valid` cũ là:

```python
return result == brute(prices, budget)
```

Nó so sánh `(1, 2) == (0, 3)` → `False`, nên báo `find_hash` sai dù kết quả của nó hợp lệ. Bài toán có thể có nhiều đáp án, vì vậy phải kiểm tra **tính hợp lệ** của kết quả chứ không so bằng `==` với một đáp án duy nhất.

## 3. Ba điều kiện của một cặp hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ) |
| ------------ | --------------------------------- |
| 1. Hai chỉ số nằm trong phạm vi: `0 <= i < len(prices)` và `0 <= j < len(prices)` | `(1, 4)` trên list 4 phần tử (vượt ngoài), `(-1, 1)` (chỉ số âm) |
| 2. Hai vị trí khác nhau và đúng thứ tự: `i < j` (không ghép một phần tử với chính nó, không đảo ngược) | `(0, 0)` trên `[480, 480]` với 960 (tự ghép); `(3, 0)` trên `[400, 100, 500, 200]` (ngược thứ tự) |
| 3. Tổng giá đúng ngân sách: `prices[i] + prices[j] == budget` | `(0, 1)` trên `[400, 100, 500, 200]` với 600 (tổng 500 ≠ 600) |

Ngoài ra còn trường hợp `result is None`: chỉ hợp lệ khi thật sự không tồn tại cặp nào (xem mục 4).

## 4. Trường hợp không có cặp

Khi `result is None`, `is_valid` vẫn phải gọi `brute` để biết có cặp nào không: nếu `brute` trả `None` thì `None` là đáp án đúng; nếu `brute` tìm thấy một cặp thì việc hàm trả `None` là thiếu kết quả, tức sai. Nếu bỏ gọi `brute`, một hàm luôn trả `None` (hoặc một hàm bỏ sót cặp) sẽ bị chấp nhận sai.

Ví dụ hàm trả `(0, 1)` trên list rỗng (`prices = []`, `budget = 500`): `result` khác `None` nên đi vào nhánh kiểm tra cặp; điều kiện `0 <= i < j < len(prices)` tức `0 <= 0 < 1 < 0` là `False`, nên bị bắt ở nhánh kiểm tra chỉ số (nhánh cặp không hợp lệ), không phải nhánh `None`.

## 5. adjacent_only sau khi sửa

`adjacent_only` chỉ xét hai phần tử kề nhau nên bỏ sót các cặp cách xa nhau:

- Bộ 4: `[150, 320, 480, 250, 600, 410]`, budget 730. Có cặp kề `480 + 250 = 730` tại `(2, 3)`, nên hàm trả `(2, 3)` — hợp lệ.
- Bộ 5: `[400, 100, 500, 200]`, budget 600. Có cặp kề `100 + 500 = 600` tại `(1, 2)`, nên hàm trả `(1, 2)` — hợp lệ.

Vì vậy nó qua được bộ 4 và 5 dù thuật toán không đúng tổng quát. Bộ 6 `[100, 500, 300, 400]`, budget 500 chỉ có cặp đúng `(0, 3)` không kề nhau, nên `adjacent_only` trả `None` và bị bắt.

Nếu bỏ bộ 6 khỏi danh sách, `adjacent_only` sẽ được báo "đạt mọi bộ" — tức bộ đối chiếu không còn phân biệt được hàm sai này với hàm đúng. Điều đó cho thấy bộ dữ liệu thử phải có trường hợp cặp đúng đứng xa nhau.

## 6. Hai bộ dữ liệu bổ sung

- Bắt hàm trả vị trí ngược `(j, i)`: `([100, 400], 500)`. Đáp án đúng duy nhất là `(0, 1)`; hàm lỗi trả `(1, 0)` vẫn có tổng đúng 500 nhưng vi phạm `i < j`, nên `is_valid` phải trả `False`.
- Bắt hàm ghép một giá với chính nó: `([300, 100], 600)`. Không có cặp hai phần tử nào có tổng 600 (300 + 100 = 400), nên đáp án đúng là `None`; hàm lỗi ghép `300 + 300` sẽ trả `(0, 0)` và bị loại vì `i < j` không thỏa. (Có thể dùng thêm `([480], 960)` — bộ 2 hiện có cũng bắt trường hợp này.)

## 7. Chi phí của bộ đối chiếu

Với `m` bộ, mỗi bộ có `n` phần tử:

- `brute` chạy hai vòng lặp lồng nhau, trường hợp xấu nhất `O(n²)` phép so sánh.
- `cross_check` gọi `func` (thường `O(n)` như `find_hash`) và `is_valid`; trong trường hợp tổng quát `is_valid` có thể cần `brute` `O(n²)`. Do đó chi phí xấu nhất của `cross_check` là `O(m · n²)` (cộng thêm `O(m · n)` cho `func`), bộ nhớ phụ `O(1)` ngoài dữ liệu vào/ra.
- Chỉ nên dùng dữ liệu nhỏ vì: (a) `brute` bậc hai nên dữ liệu lớn rất chậm; (b) mục tiêu của bộ đối chiếu là bắt lỗi logic bằng nhiều tình huống biên (rỗng, một phần tử, trùng giá, cặp xa nhau, nhiều đáp án), không phải kiểm tra hiệu năng; (c) dữ liệu nhỏ dễ tính tay, dễ kiểm chứng chính bộ đối chiếu; (d) chạy nhiều bộ nhỏ nhanh hơn và bao phủ tình huống tốt hơn một vài bộ lớn. Hiệu năng được kiểm tra riêng bằng bộ dữ liệu lớn.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai |
| ---- | ------------ |
| `find_hash` | không có (`[]`) — `find_hash: đạt mọi bộ` |
| `adjacent_only` | `[6]` — `adjacent_only: sai ở bộ 6` |
| Hàm luôn trả `None` | `[3, 4, 5, 6]` (bốn bộ có cặp đúng) |

Kết quả kiểm tra:

- `python doi_chieu_ghep.py` in đúng `find_hash: đạt mọi bộ` và `adjacent_only: sai ở bộ 6`.
- `pytest -q`: 5 passed.
