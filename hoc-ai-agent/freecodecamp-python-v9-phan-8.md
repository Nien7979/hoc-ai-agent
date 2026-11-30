# freeCodeCamp Python v9 — Phiên 8

- Tài khoản chính: lehuunien95@gmail.com (ID fcc-07869125-76ee-40c0-8990-bf6e0fa5c0b6)
- Tiến độ đầu phiên: 471/588. Sau phần Recursion (đã làm, trừ Quiz): 479/588.
- Quy tắc phiên: bỏ qua mọi bài kiểm tra/exam cần điểm, kể cả bài thi chứng chỉ cuối khóa.

## 1. Recursion — Đệ quy (8/9 bước, đã bỏ qua "Recursion Quiz" vì là bài kiểm tra)

### Khái niệm
- Đệ quy (Recursion): hàm tự gọi chính nó; mỗi lần gọi xử lý một phiên bản nhỏ hơn của bài toán gốc.
- Trường hợp cơ sở (Base case): điều kiện dừng đệ quy. Phải định nghĩa cẩn thận, nếu không sẽ gây `RecursionError` (đệ quy vô hạn).
- Trường hợp đệ quy (Recursive case): phần hàm gọi lại chính nó với đối số tiến dần về trường hợp cơ sở, ví dụ `number - 1` khi đếm xuống.
- Ngăn xếp lời gọi (Call stack): cấu trúc LIFO, Python dùng để theo dõi các lời gọi hàm đang hoạt động; mỗi lần gọi đệ quy được đẩy (push) lên ngăn xếp.
- Tiếp tục lời gọi (Resuming calls): một lời gọi tạm dừng khi nó gọi đệ quy; khi trường hợp cơ sở trả về, Python lấy lời gọi đó ra khỏi ngăn xếp và nó tiếp tục chạy sau dòng gọi đệ quy.
- Thứ tự thực thi: vị trí đặt lời gọi đệ quy quyết định thứ tự chạy. Code đặt sau lời gọi đệ quy sẽ chạy khi các lời gọi quay trở lại.

### Code mẫu — đếm xuống
```python
def recursive_countdown(number):
    if number < 1:  # Trường hợp cơ sở
        return
    print(number)
    recursive_countdown(number - 1)
```

### Code mẫu — đếm lên (in sau khi gọi đệ quy nên in theo thứ tự tăng dần)
```python
def recursive_countup(number):
    if number < 1:
        return
    recursive_countup(number - 1)
    print(number)
```

### Code mẫu — Workshop "Build a Countup Function" (đã làm đủ 5 bước)
```python
def countup(number):
    if number < 1:
        return []
    count_list = countup(number - 1)
    count_list.append(number)
    return count_list

print(countup(5))  # [1, 2, 3, 4, 5]
```
- Giải thích: lời gọi với `1` nhận `[]` và trả về `[1]`, lời gọi với `2` nhận `[1]` và trả về `[1, 2]`, cứ thế đến `5` trả về `[1, 2, 3, 4, 5]`.

### Code mẫu — Lab "Build a Range of Numbers Generator" (đã làm, 8/8 test qua)
```python
def range_of_numbers(start_num, end_num):
    if start_num == end_num:
        return [start_num]
    return [start_num] + range_of_numbers(start_num + 1, end_num)
```
- Ví dụ: `range_of_numbers(1, 5)` trả về `[1, 2, 3, 4, 5]`; `range_of_numbers(1, 1)` trả về `[1]`.

### Điểm cần nhớ
- Luôn có trường hợp cơ sở và đảm bảo mỗi lần gọi đệ quy tiến gần hơn tới nó.
- Đệ quy phù hợp với bài toán có độ sâu chưa biết, ví dụ duyệt cây thư mục (file tree).
- Đặt code trước hay sau lời gọi đệ quy sẽ cho thứ tự thực thi khác nhau.
- Đệ quy xây dựng danh sách: mỗi lời gọi nhận danh sách từ lời gọi đệ quy, thêm phần tử của mình rồi trả về.

## 2. Algorithms — Thuật toán tìm kiếm và sắp xếp (48/49 bước, đã bỏ qua "Searching and Sorting Algorithms Quiz" vì là bài kiểm tra)

- Tiến độ sau phần này: 527/588.

### Khái niệm
- Thuật toán (Algorithm): một chuỗi các bước chính xác được tạo ra để giải một bài toán, có đầu vào và kết quả xác định; có thể viết bằng giả mã (pseudocode) trước khi viết code.
- Tìm kiếm tuyến tính (Linear Search): kiểm tra từng phần tử từ đầu tới cuối danh sách, thời gian O(n) trong trường hợp xấu nhất; không yêu cầu danh sách phải có thứ tự.
- Tìm kiếm nhị phân (Binary Search): chỉ dùng trên danh sách đã sắp xếp; lặp lại việc kiểm tra phần tử ở giữa, bỏ đi một nửa khoảng tìm kiếm. Thời gian O(log n), là cách nhanh nhất để tìm trong một danh sách lớn đã sắp xếp.
- Chia để trị (Divide and Conquer): chiến lược thuật toán chia nhỏ bài toán thành các bài toán con, giải quyết từng phần rồi hợp nhất lại; ứng dụng trong Merge Sort và Quicksort.
- Merge Sort: chia để trị, chia mảng thành các nửa đến khi chỉ còn 1 phần tử, rồi hợp nhất các nửa đã sắp xếp. Thời gian O(n log n), độ phức tạp không gian O(n), ổn định nhưng cần thêm bộ nhớ.
- Quicksort: chia để trị, chọn một trục (pivot), chia mảng thành các phần tử nhỏ hơn trục, bằng trục và lớn hơn trục, rồi sắp xếp đệ quy từng phần và nối lại.
- Selection Sort: tìm phần tử nhỏ nhất trong phần chưa sắp xếp, hoán đổi nó vào đúng vị trí; thời gian O(n^2), hoán đổi tại chỗ.
- Thuật toán Luhn: kiểm tra tính hợp lệ của số thẻ qua tổng có kiểm tra (checksum); nhân đôi một chữ số trong mỗi hai chữ số bắt đầu từ phải qua trái (không tính chữ số kiểm tra), tổng các chữ số sau khi xử lý mà chia hết cho 10 thì số thẻ hợp lệ.

### Code mẫu — Binary Search (Workshop, 16 bước, đã làm đủ)
```python
def binary_search(search_list, value):
    path_to_target = []
    low = 0
    high = len(search_list) - 1
    while low <= high:
        mid = (low + high) // 2
        value_at_middle = search_list[mid]
        path_to_target.append(value_at_middle)
        if value == value_at_middle:
            return path_to_target, f'Value found at index {mid}'
        elif value > value_at_middle:
            low = mid + 1
        else:
            high = mid - 1
    return [], 'Value not found'
```
- Ví dụ: `binary_search([1, 2, 3, 4, 5], 3)` trả về `([3], 'Value found at index 2')`; `binary_search([1, 2, 3, 4, 5, 9], 4)` trả về `([3, 5, 4], 'Value found at index 3')`; `binary_search([1, 3, 5, 9, 14, 22], 10)` trả về `([], 'Value not found')`.

### Code mẫu — Bisection Method (Lab, 23/23 test qua)
```python
def square_root_bisection(square_target, tolerance=1e-7, max_iterations=100):
    if square_target < 0:
        raise ValueError('Square root of negative number is not defined in real numbers')
    if square_target == 0 or square_target == 1:
        print(f'The square root of {square_target} is {square_target}')
        return square_target
    low = 0
    high = max(1, square_target)
    for _ in range(max_iterations):
        mid = (low + high) / 2
        if mid * mid < square_target:
            low = mid
        else:
            high = mid
        if high - low <= tolerance:
            root = (low + high) / 2
            print(f'The square root of {square_target} is approximately {root}')
            return root
    print(f'Failed to converge within {max_iterations} iterations')
    return None
```
- Ý tưởng: thu hẹp khoảng `[low, high]` cho tới khi độ rộng khoảng ≤ tolerance thì lấy điểm giữa làm căn bậc hai xấp xỉ; ví dụ `square_root_bisection(25)` ≈ 5, `square_root_bisection(0.001)` ≈ 0.0316227766.

### Code mẫu — Merge Sort (Workshop, 25 bước, đã làm đủ)
```python
def merge_sort(array):
    if len(array) <= 1:
        return
    middle_point = len(array) // 2
    left_part = array[:middle_point]
    right_part = array[middle_point:]
    merge_sort(left_part)
    merge_sort(right_part)
    left_array_index = 0
    right_array_index = 0
    sorted_index = 0
    while left_array_index < len(left_part) and right_array_index < len(right_part):
        if left_part[left_array_index] < right_part[right_array_index]:
            array[sorted_index] = left_part[left_array_index]
            left_array_index += 1
        else:
            array[sorted_index] = right_part[right_array_index]
            right_array_index += 1
        sorted_index += 1
    while left_array_index < len(left_part):
        array[sorted_index] = left_part[left_array_index]
        left_array_index += 1
        sorted_index += 1
    while right_array_index < len(right_part):
        array[sorted_index] = right_part[right_array_index]
        right_array_index += 1
        sorted_index += 1

if __name__ == '__main__':
    numbers = [4, 10, 6, 14, 2, 1, 8, 5]
    print('Unsorted array: ')
    print(numbers)
    merge_sort(numbers)
    print('Sorted array: ')
    print(numbers)  # [1, 2, 4, 5, 6, 8, 10, 14]
```
- Điểm cần nhớ: trường hợp cơ sở `len(array) <= 1` để dừng đệ quy; sau vòng lặp trộn chính cần hai vòng lặp phụ để sao chép nốt phần còn lại của nửa trái hoặc nửa phải.

### Code mẫu — Quicksort (Lab, 9/9 test qua)
```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[0]
    less = [x for x in arr if x < pivot]
    equal = [x for x in arr if x == pivot]
    greater = [x for x in arr if x > pivot]
    return quick_sort(less) + equal + quick_sort(greater)
```
- Ví dụ: `quick_sort([4, 9, 1, 5, 2, 6, 3, 8, 7])` trả về `[1, 2, 3, 4, 5, 6, 7, 8, 9]`; hàm trả về danh sách mới, không sửa danh sách gốc.

### Code mẫu — Selection Sort (Lab, 10/10 test qua)
```python
def selection_sort(arr):
    n = len(arr)
    for i in range(n):
        min_index = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_index]:
                min_index = j
        if min_index != i:
            arr[i], arr[min_index] = arr[min_index], arr[i]
    return arr
```
- Ví dụ: `selection_sort([8, 4, 5, 6, 9, 3, 7, 2, 1])` trả về `[1, 2, 3, 4, 5, 6, 7, 8, 9]`; chỉ hoán đổi khi `min_index != i` để tránh hoán đổi không cần thiết; hàm sắp xếp tại chỗ (in place).

### Code mẫu — Luhn (Lab, 7/7 test qua)
```python
def verify_card_number(card_number):
    sum_of_odd_digits = 0
    sum_of_even_digits = 0
    card_number = card_number.replace('-', '').replace(' ', '')
    reversed_card_number = card_number[::-1]
    odd_digits = reversed_card_number[::2]
    even_digits = reversed_card_number[1::2]
    for digit in odd_digits:
        sum_of_odd_digits += int(digit)
    for digit in even_digits:
        number = int(digit) * 2
        if number >= 10:
            number = (number // 10) + (number % 10)
        sum_of_even_digits += number
    total = sum_of_odd_digits + sum_of_even_digits
    if total % 10 == 0:
        return 'VALID!'
    return 'INVALID!'
```
- Ví dụ: `verify_card_number('453914889')` và `'4111-1111-1111-1111'` trả về `'VALID!'`; `'1234 5678 9012 3456'` và `'453914881'` trả về `'INVALID!'`.

### Điểm cần nhớ
- Tìm kiếm nhị phân bắt buộc danh sách đã sắp xếp; nếu không tìm thấy, trả về danh sách rỗng và thông báo.
- Merge Sort ổn định, thời gian O(n log n) nhưng tốn bộ nhớ O(n) vì cần mảng phụ để hợp nhất.
- Quicksort và Merge Sort đều dùng chia để trị và đệ quy; trường hợp cơ sở của đệ quy là mảng có 0 hoặc 1 phần tử.
- Selection Sort có độ phức tạp thời gian O(n^2) trong mọi trường hợp, phù hợp với danh sách nhỏ.
- Thuật toán Luhn chỉ kiểm tra tính hợp lệ của số thẻ qua tổng kiểm tra, không xác minh chủ thẻ.

## 3. Tower of Hanoi — Dự án chứng chỉ (đã hoàn thành, 8/8 test qua)

- Tiến độ sau dự án: 528/588.

### Khái niệm
- Tháp Hà Nội (Tower of Hanoi): bài toán đệ quy kinh điển với 3 cọc và n đĩa có kích thước khác nhau; mỗi lần chỉ được di chuyển đĩa trên cùng của một cọc sang cọc khác, và không được đặt đĩa lớn lên trên đĩa nhỏ.
- Số nước đi tối thiểu để chuyển n đĩa từ cọc nguồn sang cọc đích là 2^n - 1 (ví dụ n = 3 cần 7 nước đi, cộng trạng thái ban đầu là 8 dòng).
- Chiến lược đệ quy: để chuyển n đĩa từ nguồn sang đích, trước hết chuyển n - 1 đĩa sang cọc phụ, chuyển đĩa lớn nhất sang đích, rồi chuyển n - 1 đĩa từ cọc phụ sang đích.
- Mỗi cọc được biểu diễn bằng một danh sách, đĩa lớn nhất ở đầu danh sách, đĩa nhỏ nhất ở cuối; lấy đĩa trên cùng bằng `pop()`, đặt đĩa xuống bằng `append()`.

### Code mẫu — Lab "Implement the Tower of Hanoi Algorithm" (8/8 test qua)
```python
def hanoi_solver(n):
    rods = [list(range(n, 0, -1)), [], []]
    moves = [f'{rods[0]} {rods[1]} {rods[2]}']

    def move_disks(number, source, target, auxiliary):
        if number == 1:
            rods[target].append(rods[source].pop())
            moves.append(f'{rods[0]} {rods[1]} {rods[2]}')
            return
        move_disks(number - 1, source, auxiliary, target)
        rods[target].append(rods[source].pop())
        moves.append(f'{rods[0]} {rods[1]} {rods[2]}')
        move_disks(number - 1, auxiliary, target, source)

    move_disks(n, 0, 2, 1)
    return '\n'.join(moves)
```
- Ví dụ `hanoi_solver(2)` trả về:
```text
[2, 1] [] []
[2] [1] []
[] [1] [2]
[] [] [2, 1]
```
- Ví dụ `hanoi_solver(3)` trả về 8 dòng, bắt đầu `[3, 2, 1] [] []` và kết thúc `[] [] [3, 2, 1]`.

### Điểm cần nhớ
- Trường hợp cơ sở là `number == 1`: chỉ di chuyển một đĩa rồi ghi lại trạng thái.
- Hàm con `move_disks` dùng đệ quy với vai trò của 3 cọc (nguồn, đích, phụ) hoán đổi cho nhau ở mỗi lần gọi.
- Mỗi trạng thái được ghi lại sau mỗi nước đi, các cọc cách nhau bằng một khoảng trắng, các trạng thái cách nhau bằng ký tự xuống dòng.

## 4. Graphs and Trees — Đồ thị và Cây (50/51 bước, đã bỏ qua "Graphs and Trees Quiz" vì là bài kiểm tra)

- Tiến độ sau phần này: 578/588.

### Khái niệm
- Đồ thị (Graph): tập hợp các đỉnh (node/vertex) nối với nhau bằng các cạnh (edge); đồ thị có hướng (directed) / vô hướng (undirected), có trọng số (weighted) / không trọng số.
- DFS và BFS: DFS đi sâu theo một nhánh trước rồi quay lui (dùng stack hoặc đệ quy); BFS đi theo từng tầng, thăm hết các nút kề trước khi xuống tầng sau (dùng hàng đợi queue).
- Ma trận kề và danh sách kề: ma trận kề là bảng 2 chiều, matrix[i][j] = 1 (hoặc trọng số) nếu có cạnh từ i tới j; danh sách kề là dict {nút: [các nút kề]} — tiết kiệm bộ nhớ với đồ thị thưa.
- Cây và Trie: cây là đồ thị vô hướng, liên thông, không có chu trình; cây nhị phân, cây tìm kiếm nhị phân (BST: nút trái < nút cha < nút phải); Trie là cây tiền tố, mỗi cạnh là một ký tự, dùng tra cứu từ điển/tự động hoàn thành.
- Hàng đợi ưu tiên và Heap: heap là cây nhị phân hoàn chỉnh mà nút cha luôn nhỏ hơn (min-heap) hoặc lớn hơn (max-heap) nút con; Python dùng module heapq: heappush(heap, item), heappop(heap) lấy ra phần tử nhỏ nhất.

### Bài giảng lý thuyết (5 bài, mỗi bài 3/3 câu đúng)
- Đồ thị là gì; DFS và BFS; ma trận kề và danh sách kề; cây và Trie; hàng đợi ưu tiên và Heap (xem phần Khái niệm).

### Code mẫu — Dijkstra, thuật toán đường đi ngắn nhất (Workshop, 27 bước, 100%)
```python
def shortest_path(matrix, start_node, target_node=None):
    n = len(matrix)
    distances = [INF] * n
    distances[start_node] = 0
    paths = [[node_no] for node_no in range(n)]
    visited = [False] * n
    for _ in range(n):
        min_distance = INF
        current = -1
        for node_no in range(n):
            if not visited[node_no] and distances[node_no] < min_distance:
                min_distance = distances[node_no]
                current = node_no
        if current == -1:
            break
        visited[current] = True
        for node_no in range(n):
            distance = matrix[current][node_no]
            if distance != INF and not visited[node_no]:
                new_distance = distances[current] + distance
                if new_distance < distances[node_no]:
                    distances[node_no] = new_distance
                    paths[node_no] = paths[current] + [node_no]
    targets = [target_node] if target_node is not None else range(n)
    for node_no in targets:
        if node_no == start_node or distances[node_no] == INF:
            continue
        string_path = (str(n) for n in paths[node_no])
        path = ' -> '.join(string_path)
        print(f'\n{start_node}-{node_no} distance: {distances[node_no]}\nPath: {path}')
    return distances, paths
```
- Dùng INF = float('inf') cho "không có cạnh"; ma trận kề 6x6 ví dụ (hàng 0: [0, 5, 3, INF, 11, INF]...).
- Khởi tạo: n = len(matrix); distances = [INF] * n, distances[start_node] = 0; paths = [[node_no] for node_no in range(n)]; visited = [False] * n.
- Vòng lặp chính for _ in range(n): chọn nút chưa thăm có distances nhỏ nhất (min_distance, current); nếu current == -1 thì break; đánh dấu visited[current] = True; với mỗi nút kề node_no: distance = matrix[current][node_no]; nếu distance != INF và chưa thăm thì new_distance = distances[current] + distance; nếu new_distance < distances[node_no] thì cập nhật distances[node_no] = new_distance và paths[node_no] = paths[current] + [node_no].
- Sau vòng lặp: targets = [target_node] if target_node is not None else range(n); với mỗi node_no trong targets: bỏ qua nếu node_no == start_node hoặc distances[node_no] == INF (continue); string_path = (str(n) for n in paths[node_no]); path = ' -> '.join(string_path); in f'\n{start_node}-{node_no} distance: {distances[node_no]}\nPath: {path}'.
- Trả về return distances, paths. Kiểm tra: shortest_path(adj_matrix, 0, 5) cho 0-5 distance: 6, Path: 0 -> 2 -> 1 -> 5.

### Code mẫu — Chuyển danh sách kề thành ma trận kề (Lab, 9/9 test qua)
```python
def adjacency_list_to_matrix(adj_list):
    n = len(adj_list)
    matrix = [[0] * n for _ in range(n)]
    for node, neighbors in adj_list.items():
        for neighbor in neighbors:
            matrix[node][neighbor] = 1
    for row in matrix:
        print(row)
    return matrix
```
- Số nút n = len(adj_list); tạo ma trận 0: matrix = [[0] * n for _ in range(n)]; với mỗi node, neighbors: matrix[node][neighbor] = 1; in từng hàng print(row); trả về matrix.
- Ví dụ: {0: [2], 1: [2, 3], 2: [0, 1, 3], 3: [1, 2]} -> [[0, 0, 1, 0], [0, 0, 1, 1], [1, 1, 0, 1], [0, 1, 1, 0]].

### Code mẫu — BFS sinh dấu ngoặc đúng (Workshop, 14 bước, 100%)
```python
def gen_parentheses(pairs):
    if not isinstance(pairs, int):
        return 'The number of pairs should be an integer'
    if pairs < 1:
        return 'The number of pairs should be at least 1'
    queue = [('', 0, 0)]
    result = []
    while queue:
        current, opens_used, closes_used = queue.pop(0)
        if len(current) == 2 * pairs:
            result.append(current)
        else:
            if opens_used < pairs:
                queue.append((current + '(', opens_used + 1, closes_used))
            if closes_used < opens_used:
                queue.append((current + ')', opens_used, closes_used + 1))
    return result
```
- Hàm gen_parentheses(pairs): kiểm tra đầu vào — nếu không phải int thì trả về 'The number of pairs should be an integer'; nếu pairs < 1 thì trả về 'The number of pairs should be at least 1'.
- Hàng đợi BFS: queue = [('', 0, 0)] — mỗi phần tử là tuple (chuỗi hiện tại, số ngoặc mở đã dùng, số ngoặc đóng đã dùng); result = [].
- Vòng lặp while queue: lấy phần tử đầu bằng queue.pop(0) và unpack thành current, opens_used, closes_used; nếu len(current) == 2 * pairs thì result.append(current); ngược lại (else): nếu opens_used < pairs thì queue.append((current + '(', opens_used + 1, closes_used)); nếu closes_used < opens_used thì queue.append((current + ')', opens_used, closes_used + 1)).
- Kết quả: gen_parentheses(1) -> ['()']; gen_parentheses(2) -> ['(())', '()()']; gen_parentheses(3) -> ['((()))', '(()())', '(())()', '()(())', '()()()'].

### Code mẫu — DFS (Lab, 7/7 test qua)
```python
def dfs(matrix, start):
    visited = []
    stack = [start]
    while stack:
        node = stack.pop()
        if node not in visited:
            visited.append(node)
            for neighbor in range(len(matrix)):
                if matrix[node][neighbor] == 1:
                    stack.append(neighbor)
    return visited
```
- Hàm dfs(matrix, start): dùng stack. stack = [start]; visited = []; while stack: node = stack.pop(); nếu node chưa thăm thì thêm vào visited rồi đẩy các nút kề (matrix[node][neighbor] == 1) vào stack; trả về visited.
- Ví dụ: với ma trận đường 0-1-2-3, dfs(matrix, 1) -> [1, 2, 3, 0] (chứa đủ 4 nút); nút cô lập -> chỉ trả về chính nó, ví dụ dfs(..., 3) -> [3].

### Code mẫu — N-Queens (Lab, 11/11 test qua)
```python
def dfs_n_queens(n):
    if n < 1:
        return []
    solutions = []
    board = []
    def is_safe(row, col):
        for r in range(row):
            c = board[r]
            if c == col or abs(c - col) == abs(r - row):
                return False
        return True
    def dfs(row):
        if row == n:
            solutions.append(board[:])
            return
        for col in range(n):
            if is_safe(row, col):
                board.append(col)
                dfs(row + 1)
                board.pop()
    dfs(0)
    return solutions
```
- Hàm dfs_n_queens(n): nếu n < 1 trả về []. Dùng quay lui (backtracking) + DFS: đặt từng quân hậu theo hàng, thử các cột theo thứ tự tăng dần.
- Hàm con is_safe(row, col): kiểm tra các hàng đã đặt — trùng cột (c == col) hoặc cùng đường chéo (|c - col| == |r - row|) thì không an toàn.
- Hàm con đệ quy dfs(row): nếu row == n thì lưu bản sao board[:] vào solutions; ngược lại thử từng col, nếu an toàn thì board.append(col), đệ quy dfs(row + 1), rồi board.pop() để quay lui.
- Kết quả: n=1 -> [[0]]; n=2, n=3 -> []; n=4 -> [[1, 3, 0, 2], [2, 0, 3, 1]]; n=5 -> 10 đáp án; n=8 -> 92 đáp án.

### Điểm cần nhớ
- Dijkstra chỉ đúng với cạnh có trọng số không âm; mỗi nút được "chốt" (visited) một lần với khoảng cách nhỏ nhất.
- BFS dùng queue (FIFO, pop(0)); DFS dùng stack (LIFO, pop()) hoặc đệ quy — thứ tự thăm khác nhau nhưng tập nút tới được như nhau.
- Khi sinh tổ hợp bằng BFS: trạng thái phải mang đủ thông tin để mở rộng (chuỗi hiện tại + số lượng đã dùng); điều kiện dừng là khi chuỗi đủ dài.
- Quay lui N-Queens: chỉ kiểm tra các hàng ĐÃ đặt (r < row) vì các hàng sau chưa có hậu; nhớ board.pop() sau đệ quy để thử phương án khác.
- Ma trận kề tra cứu cạnh trong O(1) nhưng tốn O(n^2) bộ nhớ; danh sách kề tiết kiệm bộ nhớ với đồ thị thưa nhưng tra cứu cạnh chậm hơn.
- Đã BỎ QUA bài "Graphs and Trees Quiz" theo quy tắc (không làm bài kiểm tra cần điểm). Tiến độ sau phần này: 578/588; Graphs and Trees 50/51.

## 5. Dynamic Programming — Quy hoạch động (3/4 bước, đã bỏ qua "Dynamic Programming Quiz" vì là bài kiểm tra)

- Tiến độ sau phần này: 581/588.

### Khái niệm
- Quy hoạch động (Dynamic Programming, DP) là kỹ thuật giải bài toán bằng cách chia thành các bài toán con, lưu kết quả của bài toán con đã giải để tái sử dụng, tránh tính lại nhiều lần.
- Hai điều kiện bắt buộc để áp dụng DP: (1) overlapping subproblems — các bài toán con trùng lặp nhau; (2) optimal substructure — lời giải tối ưu của bài toán lớn chứa lời giải tối ưu của các bài toán con.
- Memoization (top-down, từ trên xuống): đệ quy + bộ nhớ đệm (cache, thường là dict) lưu kết quả đã tính; khi cần lại thì lấy từ cache thay vì tính lại.
- Tabulation (bottom-up, từ dưới lên): lặp từ trường hợp cơ sở, điền dần bảng kết quả cho tới đáp án cần tìm; không dùng đệ quy.
- Bài toán leo cầu thang (climbing stairs): đệ quy thuần có độ phức tạp O(2^n) vì tính lại cùng một bài toán con rất nhiều lần; dùng DP (memoization hoặc tabulation) đưa về O(n).

### Bài giảng lý thuyết (1 bài, 3/3 câu đúng)
- "What Is Dynamic Programming and What Are Some Common Algorithms?" (xem phần Khái niệm).

### Code mẫu — Tính số Fibonacci thứ n (Lab, 10/10 test qua)
```python
def fibonacci(n):
    sequence = [0, 1]
    for i in range(2, n + 1):
        sequence.append(sequence[i - 1] + sequence[i - 2])
    return sequence[n]
```
- Dùng tabulation: khởi tạo sequence = [0, 1]; vòng lặp for i in range(2, n + 1): sequence.append(sequence[i - 1] + sequence[i - 2]); trả về sequence[n].
- Kiểm tra: fibonacci(0) = 0; fibonacci(1) = 1; fibonacci(2) = 1; fibonacci(3) = 2; fibonacci(5) = 5; fibonacci(10) = 55; fibonacci(15) = 610.

### Bài toán đổi tiền (Coin Change) — từ bài Review
- Cho các mệnh giá tiền xu coins và số tiền cần đổi amount, tìm số xu ít nhất để đổi được amount (giả sử luôn đổi được).
- Đặt dp[0] = 0; với mỗi i từ 1 đến amount: dp[i] = min(dp[i - coin] + 1) trên mọi coin <= i; đáp án là dp[amount].
- Ví dụ: coins [1, 3, 4], target 6 -> dp[6] = 2 (3 + 3).
- Độ phức tạp: thời gian O(amount * số loại tiền), bộ nhớ O(amount).

### Tối ưu không gian hằng số (Constant-Space Tabulation)
- Với Fibonacci / leo cầu thang, để tính số thứ i chỉ cần hai số trước đó, nên không cần giữ cả bảng: chỉ lưu prev2 và prev1, cập nhật trượt theo vòng lặp.
- Bộ nhớ giảm từ O(n) xuống O(1), thời gian vẫn O(n).

### Ứng dụng thực tế của DP
- Tối ưu tuyến đường (route optimization), xử lý văn bản (khoảng cách chỉnh sửa — edit distance), mô hình tài chính, phân bổ tài nguyên (bài toán ba lô — knapsack).

### Điểm cần nhớ
- Khi nào dùng DP: bài toán chia được thành các bài toán con trùng lặp; có cấu trúc con tối ưu; đệ quy thuần sẽ tính lặp lại; sẵn sàng đánh đổi bộ nhớ để tối ưu thời gian.
- Nhận diện DP: câu hỏi thường có dạng "đếm số cách", "tìm giá trị nhỏ nhất/lớn nhất", "có thể đạt được hay không" với các lựa chọn lặp lại ở mỗi bước.
- Memoization dễ viết từ đệ quy (thêm cache); tabulation thường tiết kiệm bộ nhớ hơn và tránh tràn ngăn xếp đệ quy; với bài chỉ cần vài giá trị trước thì nén bảng xuống O(1) bộ nhớ.
- Đã BỎ QUA bài "Dynamic Programming Quiz" theo quy tắc (không làm bài kiểm tra cần điểm). Tiến độ sau phần này: 581/588; Dynamic Programming 3/4.

## 6. Python Review — Ôn tập tổng hợp (hoàn thành 100%)

### Nội dung đã ôn lại (bài Review cuối khóa)
- Python cơ bản: biến, chú thích, các kiểu dữ liệu thông dụng (int, float, str, bool, None), chuỗi và phương thức chuỗi, toán tử in, toán tử số học và gán tăng cường (+=, -=...), hàm, hàm tích hợp sẵn, phạm vi biến (scope), toán tử so sánh, if/elif/else, giá trị truthy/falsy, hàm bool(), toán tử boolean (and/or/not), môi trường cục bộ, interactive shell.
- Cấu trúc dữ liệu: list và các phương thức list (append, insert, remove, pop, sort...), tuple và phương thức tuple, dict và các phương thức dict, duyệt dict, set và các phương thức/phép toán trên set (hợp, giao, hiệu).
- Vòng lặp và xử lý dãy: vòng lặp for/while, range(), enumerate(), zip(), list comprehension, các hàm xử lý iterable (filter, map, sum), lambda.
- Thư viện chuẩn và nhập module: import, if __name__ == '__main__'.
- Biểu thức chính quy (regex): module re, các hàm re.search, re.match, re.findall, re.sub...
- Lỗi và gỡ lỗi: các lỗi thường gặp, kỹ thuật debug, xử lý ngoại lệ try/except, phát tín hiệu ngoại lệ (raise).
- Lập trình hướng đối tượng (OOP): class và object, thuộc tính, phương thức, dunder methods (__init__, __str__...), đóng gói (encapsulation), getter/setter, kế thừa (inheritance), đa hình (polymorphism), name mangling, trừu tượng (abstraction).
- Thuật toán và Big O: độ phức tạp thời gian (hằng số, logarit, tuyến tính, bậc hai, hàm mũ) và độ phức tạp không gian; kỹ thuật giải quyết vấn đề.
- Cấu trúc dữ liệu tuyến tính: mảng, list Python (mảng động), stack (LIFO), queue (FIFO), linked list, hash map và hash set, va chạm hash (hash collision); khi nào dùng cấu trúc nào.
- Đệ quy, thuật toán tìm kiếm (tìm kiếm tuyến tính/tìm kiếm nhị phân), thuật toán sắp xếp và chia để trị (merge sort).
- Đồ thị và cây: tổng quan đồ thị, duyệt đồ thị BFS/DFS, biểu diễn đồ thị (ma trận kề/danh sách kề), cây, trie, hàng đợi ưu tiên, heap và module heapq.
- Quy hoạch động: giới thiệu DP, các giải pháp DP (memoization/tabulation), ứng dụng thực tế, khi nào dùng DP.

### Điểm cần nhớ
- Python Review là bài ôn tập tổng hợp toàn bộ khóa học, không có bài tập code mới — hoàn thành bằng cách đọc lại và tick xác nhận đã ôn tập.
- Các chủ đề cốt lõi xuyên suốt khóa học: kiểu dữ liệu + cấu trúc dữ liệu phù hợp với bài toán; độ phức tạp Big O khi chọn thuật toán; đệ quy cần trường hợp cơ sở; DP cần bài toán con trùng lặp và cấu trúc con tối ưu; BFS dùng queue, DFS dùng stack/đệ quy.

### Tổng kết phiên 8
- Tiến độ cuối phiên: 582/588 (đọc từ trang khóa học https://www.freecodecamp.org/learn/python-v9/).
- Các phần đã hoàn thành trong phiên 8: Recursion 8/9; Algorithms 48/49; Tower of Hanoi 8/8 test; Graphs and Trees 50/51; Dynamic Programming 3/4; Python Review 100%.
- Các bài đã BỎ QUA theo quy tắc (không làm bài kiểm tra/exam cần điểm): Recursion Quiz, Searching and Sorting Algorithms Quiz, Graphs and Trees Quiz, Dynamic Programming Quiz và bài thi chứng chỉ cuối khóa Python Certification Exam (không làm, không nhờ ai làm hộ).
- Ghi chú: trong phiên 8, ở Lab Bisection Method và Lab Tower of Hanoi, sau nhiều lần gõ từng ký tự bị lệch thụt lề do trình soạn Monaco tự thụt lề, đã đặt lại bài và nhập code đã soạn đúng thụt lề bằng cách điền trực tiếp giá trị (không dùng chế độ gõ từng ký tự); cả hai bài sau đó đều qua hết test.
