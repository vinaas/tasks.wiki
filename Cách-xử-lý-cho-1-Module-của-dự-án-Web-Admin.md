
### Tính năng
> Một Module thường có 2 trang cơ bản: trang danh sách + trang chi tiết

- Trang danh sách:
  - hiển thị danh sách đối tượng, mà users được phép xem, filter theo groupId (từ current UserId)
  - filter (search) actions theo 1 số fields của đối tượng
  - actions cho nhiều đối tượng, ví dụ **Selected Delete**, **Selected Approve**

- Trang chi tiết
  - dùng để **Create** hoặc **Edit** 1 đối tượng
  - Một Số actions thay đổi trạng thái của 1 đối tượng `Confirm | Approve | Delete | ...`
  
- Quick Actions của 1 đối tượng trên trang danh sách 
  - create new
  - quick Confirm | Approve | ...

### Cách xử lý:
- biến listItems chứa danh sách hiện tại, binding với giao diện
- biên filters binding với phần Filter | Search của trang
- biến selectedItem dùng để **Create** và **Edit**
- biên selectedList dùng để **Selected Delete**, ...

#### Xử lý khi filter | search
> ban đầu biến `filters = null`
1. User chọn 1 field để filter, cập nhật giá trị của field đó của biến `filters`
  - ngay cả khi search, thì cũng cập nhật vào filters
2. sau đó callAPI `/object?filter="value_of_filters"`  
3. ghi đè vào biến `listItems`
4. Phần còn lại là binding của Aurelia

#### Xử lý khi create | Edit
> mặc định biến `selectedItem = null`
1. Cập nhật `selectedItem`
 - Trường hợp **Create**, update `selectedItem = new ItemModel()` với `status = new` 
 - Trường hợp **Edit**, khi chọn 1 item, cập nhật selectedItem = thatItem

2. call Details Popup , binding với selectedItem
 - tùy theo trạng thái mà hiển thị button text phù hợp

3. bấm "Create | Update", tùy theo trạng thái mà sẽ thực hiện tương ứng
 - `POST /objects`
 - `PUT /objects/{objId}`

#### Xử lý khi lựa chọn nhiều items
- Khi users chọn 1 item, có 2 hành động tương ứng
  - selectedItem = item_da_chon (dùng cho phần Edit)
  - selectedList.add(item_da_chon)
- Các actions tương ứng sẽ chuyển trạng thái từ "Invisiable" thành "Clickable"
  - Selected Delete, ...


