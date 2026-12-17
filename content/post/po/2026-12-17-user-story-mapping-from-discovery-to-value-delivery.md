---
title: "User Story Mapping: From Discovery to Value Delivery"
date: "2026-12-17T00:00:00Z"
draft: false
categories: [PO]
tags: [product-owner, user-story-mapping, agile, scrum, mvp, product-discovery]
slug: "user-story-mapping-from-discovery-to-value-delivery"
author: "phongthien"
---

# User Story Mapping: From Discovery to Value Delivery

User Story Mapping là kỹ thuật sắp xếp user story theo hành trình người dùng. Bản đồ giúp Product Owner và nhóm phát triển thấy các chức năng cần phối hợp để người dùng hoàn thành công việc. Nhóm dựa vào đó để quyết định phạm vi của từng phiên bản.

Bài viết dùng ví dụ ứng dụng mua sắm trực tuyến dành cho người bận rộn. Nhóm đặt mục tiêu tăng tỷ lệ hoàn tất đơn hàng và dùng bản đồ để xác định phiên bản đầu tiên cần những gì để khách có thể mua hàng.

## Giới hạn của Product Backlog dạng danh sách

Product Backlog cho nhóm biết thứ tự thực hiện các hạng mục. Khi các epic, feature và user story chỉ xuất hiện trong một danh sách, nhóm khó nhận ra bước còn thiếu trong hành trình hoặc những hạng mục phải kết hợp để tạo giá trị.

Ví dụ, nhóm có thể hoàn thành tìm kiếm, lọc và gợi ý sản phẩm trong khi khách hàng vẫn chưa đặt được đơn vì thiếu bước thanh toán. Tiến độ của từng hạng mục chỉ cho biết nhóm đã làm xong việc gì. Để quyết định phạm vi phát hành, nhóm còn cần biết khách hàng có thể hoàn thành công việc nào.

Khi thiếu góc nhìn toàn hành trình, nhóm dễ đưa quá nhiều chức năng vào sản phẩm khả dụng tối thiểu (minimum viable product, MVP) hoặc chia phiên bản theo mô-đun. Cả hai cách đều khiến nhóm mất thêm thời gian trước khi có thể kiểm chứng giá trị với người dùng.

## Khám phá người dùng và mục tiêu

Nhóm có thể bắt đầu User Story Map khi đã xác định được người dùng, nhu cầu và mục tiêu sản phẩm. Các kỹ thuật khám phá cung cấp những góc nhìn khác nhau về ba yếu tố này. Nhóm cập nhật bản đồ khi có thêm bằng chứng hoặc phản hồi.

| Đầu vào | Câu hỏi cần trả lời | Dùng trong User Story Map |
| --- | --- | --- |
| Product Vision | Sản phẩm hướng tới giá trị nào? | Định hướng cho bản đồ |
| Product Goal | Sản phẩm cần đạt mục tiêu gì? | Xác định phạm vi |
| Persona | Sản phẩm phục vụ ai? | Xác định nhóm người dùng |
| Empathy Map | Người dùng nói, nghĩ, làm và cảm thấy gì? | Tìm nhu cầu và khó khăn |
| Jobs to Be Done (JTBD) | Người dùng muốn hoàn thành việc gì? | Đánh giá giá trị của từng lát cắt phát hành |
| Customer Journey Map | Người dùng trải qua những bước và khó khăn nào? | Xác định hoạt động và công việc chính |
| Impact Map | Cần thay đổi hành vi nào? | Đánh giá user story theo mục tiêu |

```mermaid
flowchart LR
    A["Product Vision<br/>Product Goal"] --> S["User Story Map"]
    B["Persona<br/>Empathy Map"] --> S
    C["Jobs to Be Done"] --> S
    D["Customer Journey Map"] --> S
    E["Impact Map"] --> S
    S --> R["Lát cắt phát hành"]
    R -.->|Phản hồi| S
```

### Product Vision và Product Goal

Product Vision mô tả định hướng dài hạn và giá trị mà sản phẩm muốn mang lại. Với ứng dụng mua sắm, định hướng là giúp người bận rộn mua hàng nhanh, thuận tiện và an toàn.

Product Goal cụ thể hóa định hướng thành một mục tiêu để nhóm theo đuổi. Trong ví dụ này, mục tiêu là tăng tỷ lệ hoàn tất đơn hàng. Nhóm dùng mục tiêu đó để chọn những hoạt động cần đưa vào bản đồ.

Nhóm có thể dùng các kỹ thuật sau để làm rõ Product Vision.

- **Elevator pitch** tóm tắt khách hàng mục tiêu, nhu cầu, giải pháp, lợi ích và điểm khác biệt.
- **Product vision box** mô phỏng bao bì sản phẩm để xác định những lợi ích quan trọng nhất.
- **Product charter** giúp nhóm thống nhất mục tiêu, định hướng và tiêu chí thành công.

### Persona và Empathy Map

Persona là hình mẫu đại diện cho một nhóm người dùng dựa trên dữ liệu nghiên cứu. Bài viết dùng persona giả định để minh họa cách đưa bối cảnh, hành vi và nhu cầu của người dùng vào bản đồ.

| Thuộc tính | Ví dụ |
| --- | --- |
| Tên và nghề nghiệp | Lan, 34 tuổi, nhân viên văn phòng |
| Bối cảnh | Bận rộn với công việc và gia đình |
| Hành vi | Mua sắm bằng điện thoại vào buổi tối |
| Mục tiêu | Hoàn thành việc mua hàng nhanh |
| Khó khăn | Quy trình thanh toán phức tạp và phải nhập lại thông tin |

Empathy Map ghi lại những gì người dùng nói, nghĩ, làm và cảm thấy. Các ví dụ của Lan giúp nhóm xác định những giả thuyết cần kiểm chứng.

| Khía cạnh | Ví dụ |
| --- | --- |
| Nói | Tôi có ít thời gian mua sắm. |
| Nghĩ | Liệu thanh toán có an toàn không? |
| Làm | So sánh sản phẩm và đọc đánh giá. |
| Cảm thấy | Khó chịu khi phải nhập lại địa chỉ. |

Nhóm có thể kiểm chứng các giả thuyết qua phỏng vấn, quan sát hoặc dữ liệu sử dụng. Nếu việc nhập lại địa chỉ thường làm người mua mất thời gian, nhóm có cơ sở để thêm user story “Lưu địa chỉ giao hàng”.

### Jobs to Be Done

Jobs to Be Done (JTBD) làm rõ công việc người dùng muốn hoàn thành trong một hoàn cảnh cụ thể. Trong ví dụ mua sắm, công việc của Lan là mua được những món cần thiết trong thời gian ngắn vào buổi tối để dành thêm thời gian cho gia đình.

Nhóm có thể dùng nhu cầu đó để đánh giá một lát cắt phát hành. Ví dụ, trước khi thêm nhiều bộ lọc, nhóm xem khách hàng có thể tìm được sản phẩm phù hợp và hoàn tất đơn hàng trong thời gian họ có hay chưa.

### Customer Journey Map

Customer Journey Map mô tả trải nghiệm qua từng giai đoạn, gồm hành động, điểm chạm, cảm xúc và khó khăn. Với ứng dụng mua sắm, nhóm có thể dùng các hành động chính làm khung cho User Story Map và dùng các khó khăn để khám phá user story.

| Giai đoạn | Hành động | Điểm chạm | Cảm xúc | Khó khăn |
| --- | --- | --- | --- | --- |
| Tìm sản phẩm | Tìm kiếm | Trang tìm kiếm | Choáng ngợp | Quá nhiều kết quả |
| Chọn sản phẩm | Xem và so sánh | Trang chi tiết sản phẩm | Phân vân | Thiếu thông tin |
| Đặt hàng | Thêm vào giỏ, nhập địa chỉ | Giỏ hàng | Khó chịu | Phải nhập lại địa chỉ |
| Thanh toán | Chọn phương thức, xác nhận | Trang thanh toán | Lo lắng | Nhiều bước và lo ngại về an toàn |
| Nhận hàng | Theo dõi đơn hàng | Trang đơn hàng và thông báo | Sốt ruột | Thiếu thông tin về thời gian giao |

### Impact Mapping

Impact Mapping là kỹ thuật do Gojko Adzic phát triển để liên kết mục tiêu kinh doanh với thay đổi hành vi. Nhóm dùng Impact Map để đánh giá một đề xuất theo tác động mà đề xuất đó có thể tạo ra.

| Tầng | Ví dụ |
| --- | --- |
| Mục tiêu (why) | Tăng tỷ lệ hoàn tất đơn hàng |
| Đối tượng (who) | Người mua hàng bận rộn |
| Tác động (how) | Hoàn tất thanh toán trong một lần hoặc chọn được sản phẩm nhanh hơn |
| Hạng mục (what) | Lưu địa chỉ giao hàng, thanh toán nhanh, lọc theo giá hoặc so sánh sản phẩm |

```mermaid
flowchart LR
    G["Mục tiêu<br/>Tăng tỷ lệ hoàn tất đơn hàng"] --> A["Đối tượng<br/>Người mua hàng bận rộn"]
    A --> I1["Tác động<br/>Hoàn tất thanh toán trong một lần"]
    A --> I2["Tác động<br/>Chọn được sản phẩm nhanh hơn"]
    I1 --> D1["Lưu địa chỉ giao hàng"]
    I1 --> D2["Thanh toán nhanh"]
    I2 --> D3["Lọc theo giá"]
    I2 --> D4["So sánh sản phẩm"]
```

Trong ví dụ này, “hoàn tất thanh toán trong một lần” là thay đổi hành vi cần quan sát. “Lưu địa chỉ giao hàng” là một hạng mục nhóm có thể thử để tạo ra thay đổi đó. Mối liên hệ này giúp nhóm hạn chế việc mở rộng phạm vi hoặc thêm chi tiết thiếu căn cứ.

## Cấu trúc và cách xây dựng User Story Map

Jeff Patton phổ biến User Story Mapping như một cách để nhóm cùng hiểu hành trình người dùng và những gì cần xây dựng. User Story Map sắp xếp hoạt động và công việc theo trình tự từ trái sang phải. Theo chiều dọc, bản đồ thể hiện các user story chi tiết, mức độ ưu tiên và phạm vi phát hành.

### User Story Map và Product Backlog

User Story Map cho thấy các user story liên quan với nhau thế nào trong hành trình. Product Backlog là danh sách có thứ tự mà nhóm liên tục bổ sung và điều chỉnh để quản lý công việc cải thiện sản phẩm.

| Tiêu chí | User Story Map | Product Backlog |
| --- | --- | --- |
| Cấu trúc | Bản đồ hai chiều | Danh sách có thứ tự |
| Ngữ cảnh | Hành trình và mối quan hệ giữa các user story | Từng hạng mục công việc |
| Lập kế hoạch phát hành | Gom các user story thành lát cắt có giá trị | Chọn và sắp xếp các hạng mục cần triển khai |
| Làm rõ yêu cầu | Khám phá yêu cầu trong toàn bộ hành trình | Làm rõ từng hạng mục |

### User Story Map, Customer Journey Map và Impact Map

Ba loại bản đồ giúp nhóm trả lời các câu hỏi khác nhau về cùng một sản phẩm.

| Bản đồ | Câu hỏi chính | Ví dụ với ứng dụng mua sắm |
| --- | --- | --- |
| Customer Journey Map | Người dùng trải nghiệm điều gì? | Lan thấy phiền khi phải nhập lại địa chỉ giao hàng |
| Impact Map | Cần tạo ra thay đổi hành vi nào? | Lan hoàn tất thanh toán trong một lần |
| User Story Map | Cần xây dựng gì để người dùng hoàn thành công việc? | Nhập địa chỉ ở phiên bản đầu tiên, lưu địa chỉ ở phiên bản tiếp theo |

### Hoạt động, công việc và user story

User Story Map thường có ba tầng. Hai tầng đầu tạo thành khung hành trình (*backbone*). Tầng còn lại chứa các user story mà nhóm sắp xếp theo mức độ cần thiết và phạm vi phát hành.

| Tầng | Vai trò | Ví dụ |
| --- | --- | --- |
| Hoạt động (activity) | Nhóm các công việc liên quan | Tìm sản phẩm |
| Công việc (user task) | Mô tả việc cụ thể người dùng thực hiện | Tìm kiếm theo nhu cầu |
| User story | Mô tả một nhu cầu hoặc khả năng cụ thể | Tìm theo tên sản phẩm |

```mermaid
flowchart TB
    A1["Hoạt động<br/>Tìm sản phẩm"] --> T1["Công việc<br/>Tìm kiếm theo nhu cầu"]
    A2["Hoạt động<br/>Chọn sản phẩm"] --> T2["Công việc<br/>Xem và so sánh"]
    T1 --> S1["Tìm theo tên sản phẩm"]
    T1 --> S2["Lọc theo giá"]
    T2 --> S3["Xem chi tiết sản phẩm"]
    T2 --> S4["So sánh sản phẩm"]
```

Nhóm đọc khung hành trình từ trái sang phải theo trình tự người dùng thực hiện công việc (*narrative flow*). Với ứng dụng mua sắm, trình tự là tìm sản phẩm, chọn sản phẩm, đặt hàng, thanh toán rồi nhận hàng. Các bước này mô tả hành động của người mua, nên nhóm có thể theo dõi hành trình xuyên qua nhiều mô-đun kỹ thuật.

### Sáu bước xây dựng và sử dụng User Story Map

Jeff Patton mô tả sáu bước để nhóm xác định vấn đề, xây dựng bản đồ và lập kế hoạch. Nhóm cùng thực hiện các bước và có thể quay lại một bước khi hiểu thêm về sản phẩm.

1. **Xác định vấn đề** (*frame the problem*). Làm rõ người dùng, vấn đề và mục tiêu để giới hạn phạm vi khám phá.
2. **Lập bản đồ tổng thể** (*map the big picture*). Sắp xếp các hoạt động và công việc chính thành khung hành trình.
3. **Khám phá chi tiết** (*explore*). Tìm thêm nhu cầu, biến thể và trường hợp ngoại lệ để viết user story.
4. **Chia lát cắt phát hành** (*slice out a release strategy*). Gom các user story thành những phiên bản có giá trị sử dụng.
5. **Lập kế hoạch kiểm chứng** (*slice out a learning strategy*). Xác định giả thuyết cần kiểm chứng và cách thu thập bằng chứng.
6. **Lập kế hoạch triển khai** (*slice out a development strategy*). Xác định thứ tự xây dựng dựa trên rủi ro và phụ thuộc.

```mermaid
flowchart LR
    B1["1. Xác định vấn đề"] --> B2["2. Lập bản đồ tổng thể"]
    B2 --> B3["3. Khám phá chi tiết"]
    B3 --> B4["4. Chia lát cắt phát hành"]
    B4 --> B5["5. Lập kế hoạch kiểm chứng"]
    B5 --> B6["6. Lập kế hoạch triển khai"]
    B6 -.->|Điều chỉnh khi có thông tin mới| B1
```

### Ví dụ User Story Map cho ứng dụng mua sắm

Hàng tiêu đề ghi các hoạt động. Hàng “Công việc” ghi việc người mua làm trong từng hoạt động. Hai hàng này tạo thành khung hành trình. Mỗi hàng “Phiên bản” là một lát cắt phát hành.

| Tầng | Tìm sản phẩm | Chọn sản phẩm | Đặt hàng | Thanh toán | Nhận hàng |
| --- | --- | --- | --- | --- | --- |
| Công việc | Tìm kiếm theo nhu cầu | Xem và so sánh | Quản lý giỏ hàng và nhập thông tin giao hàng | Chọn phương thức và xác nhận | Theo dõi đơn hàng |
| Phiên bản 1 | Tìm theo tên | Xem chi tiết | Thêm vào giỏ, nhập địa chỉ giao hàng | Trả tiền khi nhận hàng (COD) | Xem trạng thái đơn hàng |
| Phiên bản 2 | Lọc theo giá | So sánh sản phẩm | Sửa số lượng và lưu địa chỉ giao hàng | Thanh toán bằng ví điện tử | Nhận thông báo giao hàng |
| Phiên bản 3 | Nhận gợi ý bằng AI | Lưu sản phẩm yêu thích | Mua lại đơn cũ | Trả góp | Đánh giá sản phẩm |

Phiên bản 1 cho phép Lan đặt một đơn hàng bằng COD. Phiên bản 2 bổ sung “Lưu địa chỉ giao hàng” để Lan đỡ phải nhập lại khi mua lần sau. Nhóm có thể dùng bản đồ để thảo luận việc trì hoãn một user story, phát hiện khoảng trống và làm rõ phụ thuộc giữa các phiên bản.

### Khám phá và chia nhỏ user story

Để tìm user story, nhóm xem xét từng công việc trong hành trình. Chẳng hạn, đặt hàng và thanh toán gồm các việc nhập thông tin giao hàng, chọn phương thức thanh toán, xác nhận đơn hàng và nhận kết quả thanh toán. Với mỗi công việc, nhóm khám phá nhu cầu cơ bản, biến thể, quy tắc nghiệp vụ và trường hợp ngoại lệ.

| Câu hỏi khám phá | Ví dụ ở bước thanh toán |
| --- | --- |
| Cách đơn giản nhất để hoàn thành là gì? | Trả tiền khi nhận hàng (COD) |
| Có những biến thể nào? | Ví điện tử hoặc trả góp |
| Điều gì có thể cản trở người dùng? | Ví thiếu số dư hoặc mất kết nối khi xác nhận |
| Quy tắc nghiệp vụ nào áp dụng? | Giới hạn giá trị đơn hàng có thể thanh toán bằng COD |
| Điều gì giúp người dùng thao tác thuận tiện hơn? | Ghi nhớ phương thức thanh toán đã dùng |

Mỗi user story cần đủ nhỏ để nhóm triển khai, kiểm thử và nhận phản hồi trong thời gian phù hợp. Nhóm có thể dùng INVEST để đánh giá user story, SPIDR để tìm cách chia nhỏ và *vertical slicing* để mỗi phần vẫn hoạt động xuyên suốt các tầng cần thiết của hệ thống.

### Sai lầm khi xây dựng User Story Map

| Cách làm | Hệ quả |
| --- | --- |
| Bắt đầu từ danh sách chức năng | Nhóm bỏ sót nhu cầu đằng sau chức năng |
| Lập bản đồ theo mô-đun kỹ thuật | Nhóm khó thấy trình tự công việc của người dùng |
| Chỉ giao việc lập bản đồ cho Product Owner hoặc chuyên viên phân tích nghiệp vụ | Nhóm phát triển thiếu cơ hội thống nhất cách hiểu yêu cầu |
| Bỏ qua trường hợp ngoại lệ | Nhóm bỏ sót yêu cầu và rủi ro |
| Dùng bản đồ như đặc tả chi tiết | Nhóm dễ thiếu quy tắc nghiệp vụ và tiêu chí chấp nhận |

Nhóm dùng bản đồ làm ngữ cảnh chung khi phân tích nghiệp vụ, thiết kế hệ thống và kiểm thử.

## Chiến lược phát hành và kiểm chứng

### Lát cắt phát hành

Chia lát cắt phát hành (*release slicing*) là cách gom các user story từ nhiều bước của hành trình vào cùng một phiên bản. Trước khi chốt phạm vi, nhóm đi qua hành trình để kiểm tra người dùng có thể hoàn thành công việc với phiên bản đó hay chưa.

| Phiên bản | Chia theo mô-đun | Chia theo giá trị sử dụng |
| --- | --- | --- |
| 1 | Hoàn thiện tìm kiếm | Mua được hàng với luồng cơ bản và COD |
| 2 | Hoàn thiện đặt hàng | Mua thuận tiện hơn với lọc giá, lưu địa chỉ và ví điện tử |
| 3 | Hoàn thiện thanh toán | Có gợi ý bằng AI, mua lại đơn cũ và trả góp |

```mermaid
flowchart TB
    subgraph V["Theo giá trị sử dụng"]
        direction LR
        V1["Phiên bản 1<br/>Tìm, đặt hàng và COD"] --> V2["Phiên bản 2<br/>Lọc theo giá, lưu địa chỉ và ví điện tử"]
        V2 --> V3["Phiên bản 3<br/>Gợi ý AI, mua lại đơn cũ và trả góp"]
    end
    subgraph M["Theo mô-đun"]
        direction LR
        M1["Phiên bản 1<br/>Tìm kiếm"] --> M2["Phiên bản 2<br/>Đặt hàng"]
        M2 --> M3["Phiên bản 3<br/>Thanh toán"]
    end
```

Trong ví dụ chia theo giá trị, khách hàng mua được hàng ở phiên bản 1 và nhóm có thể quan sát một luồng mua hàng ngay từ lần phát hành đó.

### Ưu tiên user story trong lát cắt phát hành

Nhóm cân nhắc giá trị với người dùng, mục tiêu kinh doanh, chi phí, rủi ro và phụ thuộc khi ưu tiên user story. Một user story có giá trị riêng lẻ thấp vẫn có thể là điều kiện để người dùng hoàn thành hành trình.

Các kỹ thuật hỗ trợ ưu tiên gồm MoSCoW, so sánh giá trị với công sức (*value versus effort*), Weighted Shortest Job First (WSJF) và mô hình Kano.

| Cách làm | Hệ quả |
| --- | --- |
| Đưa mọi user story vào MVP | Nhóm phát hành và kiểm chứng muộn |
| Chia phiên bản theo từng mô-đun | Người dùng có thể thiếu một bước để hoàn thành công việc |
| Giữ nguyên bản đồ sau khi phản hồi cho thấy nhu cầu khác | Bản đồ không còn phản ánh những gì nhóm biết về người dùng |

### Walking skeleton, MVP và MMF

Ba khái niệm có thể trùng nhau về phạm vi. Nhóm phân biệt chúng theo mục đích của phần công việc.

| Khái niệm | Mục đích | Ví dụ với ứng dụng mua sắm |
| --- | --- | --- |
| Walking skeleton | Kiểm chứng một luồng kỹ thuật tối thiểu xuyên suốt hệ thống | Đặt một đơn COD từ đầu đến cuối với dữ liệu mẫu |
| Minimum viable product (MVP) | Kiểm chứng giả thuyết sản phẩm | Phát hành một luồng đặt hàng cơ bản để quan sát hành vi mua hàng thực tế |
| Minimum marketable feature (MMF) | Cung cấp một phần chức năng có giá trị thị trường | Lưu địa chỉ giao hàng để khách mua lại đỡ phải nhập thông tin |

Ví dụ, walking skeleton có thể đủ để nhóm kiểm chứng kiến trúc và khả năng tích hợp trước khi luồng mua hàng sẵn sàng cho khách hàng sử dụng.

### Kế hoạch kiểm chứng

Kế hoạch kiểm chứng (*learning strategy*) xác định giả thuyết cần kiểm chứng và cách thu thập bằng chứng. Trong ví dụ mua sắm, nhóm giả định khách hàng bỏ giỏ hàng vì quy trình thanh toán phức tạp. Nhóm có thể dùng bản mẫu (*prototype*) để quan sát thao tác và thu thập phản hồi, hoặc dùng MVP để đo hành vi mua hàng thực tế.

Các chỉ số và phản hồi có thể theo dõi với MVP gồm tỷ lệ hoàn tất đơn hàng, thời gian thanh toán, tỷ lệ bỏ giỏ hàng và phản hồi của khách hàng. Theo chu trình Build–Measure–Learn, nhóm xây dựng MVP, thu thập dữ liệu rồi đánh giá lại giả thuyết để điều chỉnh sản phẩm.

```mermaid
flowchart LR
    H["Giả thuyết<br/>Thanh toán phức tạp khiến khách bỏ giỏ"] --> B["Xây dựng<br/>MVP"]
    B --> M["Đo lường<br/>Tỷ lệ bỏ giỏ và thời gian thanh toán"]
    M --> L["Học hỏi<br/>Giữ, sửa hoặc bỏ giả thuyết"]
    L --> H
```

### Kế hoạch triển khai

Kế hoạch triển khai (*development strategy*) xác định thứ tự xây dựng trong một lát cắt phát hành. Nhóm cân nhắc phụ thuộc giữa các user story và thử sớm những phần có rủi ro kỹ thuật. Việc tích hợp một luồng cơ bản từ đầu giúp nhóm phát hiện vấn đề trước khi hoàn thiện từng chức năng.

Jeff Patton dùng ba giai đoạn của một ván cờ để mô tả cách triển khai này.

| Giai đoạn | Trọng tâm | Ví dụ với phiên bản 1 |
| --- | --- | --- |
| Khai cuộc (*opening game*) | Dựng luồng tối thiểu và xử lý sớm rủi ro | Đặt một đơn COD với dữ liệu mẫu |
| Trung cuộc (*midgame*) | Bổ sung chức năng, biến thể và quy tắc còn thiếu | Kiểm tra tồn kho và xử lý địa chỉ không hợp lệ |
| Tàn cuộc (*endgame*) | Hoàn thiện trải nghiệm, hiệu năng và chất lượng | Tối ưu thao tác trên điện thoại và cải thiện thông báo lỗi |

## Kết luận

Khi chốt phạm vi phát hành, nhóm có thể dùng User Story Map để xác định người dùng sẽ làm được việc gì với phiên bản đó. Trong ví dụ mua sắm, phiên bản đầu tiên cho phép khách hàng tìm sản phẩm, đặt đơn, trả tiền khi nhận hàng và theo dõi đơn hàng.

## Tài liệu tham khảo

1. Jeff Patton. *User Story Mapping: Discover the Whole Story, Build the Right Product*. 2014.
2. Gojko Adzic. *Impact Mapping: Making a Big Impact with Software Products and Projects*. 2012.
3. Eric Ries. *The Lean Startup*. 2011.
4. Clayton Christensen và cộng sự. *Competing Against Luck*. 2016.
5. Ken Schwaber và Jeff Sutherland. *The Scrum Guide*. 2020.
