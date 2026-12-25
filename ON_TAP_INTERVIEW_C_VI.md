# 30 câu thuật toán ôn phỏng vấn bằng C

Mỗi ngày luyện một nhóm. Dành 15–25 phút mỗi bài. Đọc đề, tự nêu cách vét cạn, viết lời giải rồi mở gợi ý để đối chiếu. Khi ít thời gian, làm 10 bài đánh dấu ★ trước.

Quy ước dùng chỉ số từ 0. T và S lần lượt là thời gian và bộ nhớ phụ, tính cả ngăn xếp đệ quy, bỏ qua vùng lưu kết quả. Độ phức tạp là trường hợp xấu nhất trừ khi ghi rõ.

## Ngày 1 · Mảng và tìm kiếm

1. ★ Tìm một vị trí của x trong mảng số nguyên tăng không nghiêm ngặt. Trả -1 nếu thiếu. Với [1,2,5,5,6,9], x = 2, kết quả là 1.
2. ★ Tìm vị trí đầu và cuối của x trong mảng đã sắp tăng. Với mảng trên và x = 5, trả [2,3]. Nếu thiếu, trả [-1,-1].
3. Đảo mảng tại chỗ bằng hàm swapData. Thử mảng có độ dài chẵn, lẻ và bằng 0.
4. Tìm giá trị lớn thứ hai phân biệt trong một lượt. [9,9,3] cho 3. Báo thất bại nếu mọi phần tử bằng nhau.
5. ★ Tìm hai chỉ số khác nhau có tổng giá trị bằng k trong mảng chưa sắp xếp. [3,3], k = 6 cho [0,1].

<details><summary>Gợi ý và độ phức tạp</summary>

1. Binary search. Tính mid = low + (high - low) / 2. T O(log n), S O(1). Trong main.c, data chưa được sắp xếp nên tìm 2 có thể trả -1 dù 2 ở vị trí 1. Nếu cần chỉ số gốc trên mảng chưa sắp, có thể duyệt tuyến tính.
2. Tìm phần tử đầu tiên ≥ x và phần tử đầu tiên > x trên khoảng [lo,hi). Kiểm tra x tồn tại trước khi trừ 1 ở biên phải. T O(log n), S O(1).
3. Đổi hai đầu rồi tiến vào giữa. T O(n), S O(1).
4. Giữ hai giá trị và cờ hợp lệ để xử lý cả INT_MIN. T O(n), S O(1).
5. Tra k - a[i] trước khi thêm a[i] vào bảng băm. T trung bình O(n), S O(n). Dùng kiểu đủ rộng khi trừ.

</details>

## Ngày 2 · Chuỗi và cửa sổ trượt

6. ★ Kiểm tra chuỗi đối xứng, bỏ qua ký tự ngoài chữ và số, không phân biệt hoa thường. “A man, a plan, a canal: Panama” cho true. Giả sử ASCII.
7. Kiểm tra hai chuỗi byte có cùng số lần xuất hiện của từng byte. “listen” và “silent” cho true.
8. Dồn số 0 về cuối, giữ thứ tự phần tử khác 0. [0,1,0,3,2] thành [1,3,2,0,0].
9. Tìm tổng lớn nhất của đúng k phần tử liên tiếp. [-4,-1,-3], k = 2 cho -4. Báo lỗi nếu k ngoài [1,n].
10. ★ Tìm độ dài chuỗi con liên tiếp dài nhất không lặp byte. “abba” cho 2.

<details><summary>Gợi ý và độ phức tạp</summary>

Cả nhóm có T O(n) với n là tổng độ dài đầu vào và S O(1) khi byte có 8 bit.

6. Hai con trỏ. Ép sang unsigned char trước khi gọi isalnum và tolower.
7. Tăng và giảm bộ đếm theo byte, cuối cùng kiểm tra tất cả bằng 0.
8. Ghi lần lượt các số khác 0 vào đầu mảng, điền 0 vào phần còn lại.
9. Khởi tạo bằng tổng cửa sổ đầu tiên. Mỗi bước bỏ phần tử cũ và cộng phần tử mới.
10. Lưu vị trí gần nhất cộng 1 của mỗi byte. Biên trái chỉ tăng, kể cả khi gặp lại chữ a cuối “abba”.

</details>

## Ngày 3 · Sắp xếp và mảng con

11. Viết insertion sort tăng dần và giữ thứ tự các khóa bằng nhau. Khi nào chạy tuyến tính?
12. Trộn hai mảng tăng có m và n phần tử vào mảng kết quả. Giữ mọi phần tử trùng.
13. Viết merge sort cho mảng số nguyên. Làm sao tránh cấp phát bộ nhớ ở mỗi lần trộn?
14. ★ Tìm tổng lớn nhất của một đoạn con liên tiếp không rỗng. [-2,1,-3,4,-1,2,1,-5,4] cho 6.
15. Gộp các khoảng đóng giao nhau. [[5,7],[1,3],[3,4]] cho [[1,4],[5,7]].

<details><summary>Gợi ý và độ phức tạp</summary>

11. Chỉ dịch khóa lớn hơn khóa đang chèn. T O(n²), tốt nhất O(n) khi đã tăng, S O(1).
12. Mỗi bước lấy đầu nhỏ hơn, sau đó chép phần dư. T O(m+n), S O(1).
13. Dùng chung một vùng đệm. T O(n log n), S O(n).
14. Kadane. Chọn bắt đầu lại tại a[i] hoặc nối vào đoạn tốt nhất kết thúc tại i-1. Khởi tạo từ a[0] để xử lý mảng toàn âm. T O(n), S O(1).
15. Sắp theo đầu trái bằng merge sort rồi quét, cập nhật đầu phải bằng max. T O(n log n), S O(n).

</details>

## Ngày 4 · Danh sách liên kết, stack và queue

16. ★ Đảo danh sách liên kết đơn tại chỗ. Trả con trỏ đầu mới.
17. ★ Phát hiện chu trình trong danh sách liên kết đơn. Nếu có, tìm nút bắt đầu chu trình.
18. Tìm nút giữa trong một lượt. Với 1 → 2 → 3 → 4, trả nút 3.
19. ★ Kiểm tra chuỗi chỉ gồm ba loại ngoặc tròn, vuông, nhọn có lồng đúng không. “([])” hợp lệ, “([)]” sai.
20. Cài hàng đợi vòng chứa đủ k số nguyên với k > 0. Báo lỗi khi lấy từ hàng rỗng hoặc thêm vào hàng đầy.

<details><summary>Gợi ý và độ phức tạp</summary>

16. Lưu next trước khi đổi liên kết sang prev. T O(n), S O(1).
17. Floyd. Khi hai con trỏ gặp nhau, đưa một con về đầu rồi cho cả hai đi từng bước đến khi gặp lại. T O(n), S O(1).
18. Con trỏ nhanh đi hai bước, chậm đi một bước. Kiểm tra fast và fast->next trước khi tiến. T O(n), S O(1).
19. Đẩy ngoặc mở vào stack, kiểm tra đỉnh khi đóng. Cuối cùng stack phải rỗng. T O(n), S O(n).
20. Lưu head, tail và count. Quay vòng chỉ số theo modulo k. T O(1) mỗi thao tác, bộ nhớ hàng đợi O(k).

</details>

## Ngày 5 · Bit và bài tập C

21. ★ Kiểm tra một uint32_t có phải lũy thừa của 2. Thử 0, 1, 3 và 0x80000000u.
22. Đếm số bit 1 của một uint32_t mà không dùng hàm có sẵn.
23. Tìm số xuất hiện một lần khi mọi số khác đều xuất hiện đúng hai lần. [4,1,4,2,2] cho 1.
24. Đảo thứ tự 32 bit. Đầu vào 1 cho 0x80000000u.
25. Viết hàm sao chép n byte như memmove, xử lý hai vùng chồng lấn trong cùng một mảng. Cho trước hai offset hợp lệ và đủ dung lượng.

<details><summary>Gợi ý và độ phức tạp</summary>

21. x != 0 && (x & (x - 1u)) == 0. T O(1).
22. Lặp x &= x - 1u đến khi bằng 0. Số vòng bằng số bit 1, tối đa 32.
23. XOR toàn bộ mảng vì x ^ x bằng 0. T O(n).
24. Mỗi lượt lấy bit thấp nhất, dịch kết quả trái một bit rồi ghép bit vừa lấy. Dùng kiểu unsigned. T O(1) với 32 lượt.
25. Nếu offset đích lớn hơn offset nguồn, chép từ cuối về đầu. Ngược lại chép xuôi. T O(n). Cả nhóm dùng S O(1).

</details>

## Ngày 6 · Cây, đồ thị và quy hoạch động

26. Tính chiều cao cây nhị phân theo số nút trên đường dài nhất từ gốc xuống lá. Cây rỗng cao 0.
27. In các nút cây nhị phân theo từng tầng, từ trái sang phải.
28. Đếm số đảo trong lưới 0 và 1, chỉ nối bốn hướng. Hai ô 1 chỉ chạm góc tính là hai đảo.
29. Tìm số cạnh ít nhất từ s đến t trong đồ thị không trọng số cho bằng danh sách kề. Trả -1 nếu không tới được.
30. Có bao nhiêu cách leo n bậc nếu mỗi lần đi 1 hoặc 2 bậc? Với n = 4 có 5 cách. Quy ước n = 0 có 1 cách.

<details><summary>Gợi ý và độ phức tạp</summary>

26. DFS trả 1 + max(trái, phải) với nút khác NULL. T O(n), S O(h) với h là chiều cao.
27. BFS bằng queue, ghi nhận số nút đầu mỗi tầng. T O(n), S O(w) với w là độ rộng lớn nhất.
28. Mỗi lần gặp đất chưa thăm, tăng bộ đếm rồi duyệt toàn đảo. T và S O(rows × cols) với stack hoặc queue tường minh.
29. BFS, đánh dấu ngay khi đưa vào queue. T O(V+E), S O(V).
30. f(0) = f(1) = 1. Cộng hai kết quả trước và chỉ giữ hai giá trị gần nhất. T O(n), S O(1) với kiểu số cố định. Kiểm tra tràn trước khi cộng.

</details>

## Tự kiểm tra trước khi kết thúc mỗi bài

- Giải thích điều gì luôn đúng sau mỗi vòng lặp và vì sao thuật toán dừng.
- Chạy tay một ví dụ thường và một trường hợp biên như mảng rỗng, trùng giá trị, toàn âm hoặc không có đáp án.
- Kiểm tra truy cập ngoài mảng, phép trừ 1 khi size_t bằng 0, tràn số và quyền sở hữu bộ nhớ cấp phát.
- Nêu T, S và cách lời giải thay đổi nếu phải giữ nguyên đầu vào.
