Welcome to the Algorithm wiki!

Bài 1: Đếm ước số của một số x nhỏ hơn số n cho trước

**Ý tưởng thuật toán:**

Với mỗi số `n`, ta cần đếm số lượng ước của `n`.

Ta dựa vào tính chất: nếu `i` là ước của `n` thì `n / i` cũng là một ước của `n`. Vì vậy, thay vì kiểm tra tất cả các số từ `1` đến `n`, ta chỉ cần duyệt `i` từ `1` đến `√n`.

Trong quá trình duyệt, nếu `n % i == 0` thì tìm được một cặp ước là `i` và `n / i`, vì vậy tăng số lượng ước lên 2.

Tuy nhiên, nếu `n` là số chính phương thì tại `i = √n`, hai ước `i` và `n / i` trùng nhau. Do đó trường hợp này chỉ được tính là một ước và cần giảm kết quả đi 1.

Ví dụ với `n = 36`, ta có các cặp ước:

`1 × 36`, `2 × 18`, `3 × 12`, `4 × 9`, `6 × 6`.

Các cặp đầu tiên tạo ra hai ước khác nhau, riêng `6 × 6` chỉ tạo ra một ước là `6`, nên cần xử lý riêng trường hợp số chính phương.

Như vậy, thuật toán chỉ cần duyệt đến `√n`, giúp giảm số lần kiểm tra từ `O(n)` xuống `O(√n)`.

code: https://github.com/TranDucDuong23x/Algorithm/blob/main/CSES%20-%20Counting%20Divisor/Solution.cpp

pass: 16/16

Bài 2: Tìm dãy con liên tiếp của chuỗi S sao cho dãy con đó có số kí tự '0' bằng số kí tự '1'

**Ý tưởng thuật toán:**

Cho một chuỗi nhị phân chỉ gồm hai ký tự `0` và `1`. Thuật toán tìm độ dài lớn nhất của một đoạn gồm hai phần: một đoạn các số `0` liên tiếp và một đoạn các số `1` liên tiếp.

Ta duyệt chuỗi từ trái sang phải và đếm số lượng số `0` liên tiếp bằng biến `cnt0`. Khi gặp ký tự `1`, thuật toán bắt đầu đếm số lượng số `1` liên tiếp và lưu số lượng này vào mảng `prefixSum`.

Sau khi có số lượng số `0` và số lượng số `1` của hai nhóm liên tiếp, ta lấy giá trị nhỏ hơn giữa chúng:

`min(số lượng 0, số lượng 1)`

Điều này giúp xác định số lượng cặp `0-1` có thể tạo ra từ hai nhóm. Sau đó, thuật toán cập nhật giá trị lớn nhất vào biến `Max`.

Cuối cùng, kết quả được tính bằng:

`2 × Max`

Việc nhân 2 nhằm tính tổng số ký tự thuộc hai nhóm `0` và `1` khi hai nhóm có số lượng bằng nhau. Vì vậy, thuật toán đang tìm đoạn có số lượng ký tự `0` và `1` cân bằng và có độ dài lớn nhất.

Ví dụ, với chuỗi:

`000111`

ta có 3 số `0` liên tiếp và 3 số `1` liên tiếp.

Khi đó:

`min(3, 3) = 3`

và kết quả là:

`2 × 3 = 6`

Do đó đoạn `000111` có độ dài 6 là đoạn thỏa mãn.

Thuật toán sử dụng biến đếm để xử lý các nhóm ký tự liên tiếp thay vì kiểm tra tất cả các đoạn con, từ đó giảm số lượng phép tính cần thực hiện.

code: https://github.com/TranDucDuong23x/Algorithm/blob/main/Bit%20Sequence/Solution.cpp

pass: 20/20


