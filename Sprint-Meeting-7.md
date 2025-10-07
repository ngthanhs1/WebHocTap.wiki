#User Story 14: Phát triển Resfful API trong Lavarel

## Miêu tả
#### RESTful API là kiến trúc giúp hệ thống giao tiếp với nhau thông qua giao thức HTTP, sử dụng các phương thức như GET, POST, PUT, PATCH, DELETE để thao tác dữ liệu (CRUD).
#### Mỗi tài nguyên (resource) như user, product, order... được đại diện bởi một URL duy nhất (endpoint).

* GET /api/products → lấy danh sách sản phẩm

* POST /api/products → thêm sản phẩm mới

* GET /api/products/1 → xem chi tiết sản phẩm có id=1

* PUT /api/products/1 → cập nhật toàn bộ sản phẩm

* DELETE /api/products/1 → xóa sản phẩm

## Code
#### Api của Topics
```
public function index()
    {
        $topics = \App\Models\Topic::all();
        return response()->json($topics);
    }
```
#### Api của Questions
#### Api của Choices
#### APi của ThongKe

## Demo
#### Demo của API hiện thị
![alt](https://github.com/ngthanhs1/WebHocTap/blob/main/img/apiTop.png)

#User Story 15: API Controller

## Miêu tả
## Code
## Demo