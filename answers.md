Phần A:
    C1:
dự đoán                 |kết quả                                                 |lý do
                        |                                                        |   
undefined               |undefined                                               |Với var, biến được hoisted (kéo lên đầu scope) nhưng giá trị
                        |                                                        |chưa được gán.
                        |                                                        |
chưa được khai báo      |ReferenceError: Cannot access 'y' before initialization |Với let, biến cũng được hoisted nhưng nằm trong Temporal Dead
                        |                                                        |Zone (TDZ) cho đến khi được gán.
                        |                                                        |     
lỗi gán cho biến const  |TypeError: Assignment to constant variable.             |const không cho phép gán lại giá trị sau khi khởi tạo.
                        |                                                        |
lỗi thay đổi mảng const |hoạt động bình thường                                   |const bảo vệ binding (không đổi tham chiếu), nhưng nội dung bên
                        |                                                        |object/array vẫn có thể thay đổi.
                        |                                                        |
hoạt động bình thường   |hoạt động bình thường                                   |let có block scope. Biến a bên trong {} là biến khác, không ảnh 
                        |                                                        |hưởng bên ngoài.
    C2:
    Dự đoán     Kết quả
    undefined   object
    undefined   undefined
    undefined   number
    "53"        "53"
    undefined   2
    undefined   15
    true        2
    []          ""
    []          "[object Object]"
    []          "[object Object]"

    -toán tử + trong "5" + 3 là nối string
    -toán tử - trong "5" - 3 là trừ số(js ép kiểu "5" thành kiểu số)
    C3:
    dự đoán     kết quả
    false       true
    false       false
    true        true
    true        false
    true        false
    false       true
    false       false
    fales       true

    -Nên dùng === (strict equality) thay vì ==.

    -Lý do: === so sánh cả giá trị và kiểu dữ liệu, tránh những trường hợp ép kiểu.

            == chỉ so sánh giá trị(có ép kiểu) nên dùng khi thật sự muốn cho phép ép kiểu.

    C4:
    -các giá trị falsy: false; 0; -0; 0n; ""; null; undefined; NaN
    -tất cả giá trị còn lại là truthy
    dự đoán         kết quả
    A               A

    C               C
                    D


    G               G
    H               h
    C5:
    var greeting = `Xin chào ${name}! bạn ${age} tuổi.`;
    var url = `https://api.example.com/users/${userID}/orders?page=${page}`;
    var html = `
    <div class="card>
        <h2>${title}</h2>
        <p>${description}</p>
        <span>Giá: ${price}đ</span>
    </div>`;
Phần C: