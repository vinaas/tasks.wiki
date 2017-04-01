
### Tính năng
> Một Module thường có 2 trang cơ bản: trang danh sách + trang chi tiết

- Trang danh sách:
  - hiển thị danh sách đối tượng mà users được phép xem, filter theo groupId (từ current UserId)
  - filter (search) actions theo 1 số fields của đối tượng
  - actions cho nhiều đối tượng, ví dụ **Selected Delete**, **Selected Approve**

- Trang chi tiết
  - dùng để **Create** hoặc **Edit** 1 đối tượng
  - Một Số actions thay đổi trạng thái của 1 đối tượng `Confirm | Approve | Delete | ...`
  
- Quick Actions của 1 đối tượng trên trang danh sách 
  - create new
  - quick Confirm | Approve | ...

### Cách xử lý:
- biến `listItems` chứa danh sách hiện tại, binding với giao diện
- biến `filters` binding với phần Filter | Search của trang
- biến `selectedItem` dùng để **Create** và **Edit**
- biên `selectedList` dùng để **Selected Delete**, ...

#### Xử lý khi vừa vào trang (GetAll) | filter | search
> mặc định ban đầu  `filters = null`

> GetAll tương ứng cho trường hợp lần đầu truy cập vào trang

1. Cập nhật giá trị của filters
  - `getAll` : áp dụng giá trị mặc định của `filter = null`
  - khi User chọn 1 trường để filter, cập nhật giá trị của trường đó của filters
  - ngay cả khi search, thì cũng cập nhật giá trị vào trường `text` của filters

2. Dùng chung 1 xử lý
  - gom trong 1 function GetAll(filters), _hoặc GetObjects() , với Objects là Users, Groups, Documents, ..._
  - gọi API `/object?filter="value_of_filters"`, với token dính kèm ở Header Request. Trên server nhận biến filters, nhớ bổ sung thêm trường `userId`, `page=0` mặc định và tiến hành filters như bình thường
  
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

