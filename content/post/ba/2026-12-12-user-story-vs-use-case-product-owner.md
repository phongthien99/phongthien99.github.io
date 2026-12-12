---
title: "User Story vs Use Case: Choosing the Right Technique as a Product Owner"
date: "2026-12-12T00:00:00Z"
draft: false
categories: [BA]
tags: [business-analysis, user-story, use-case, babok, scrum, product-owner]
slug: "user-story-vs-use-case-product-owner"
author: "phongthien"
---

# User Story vs Use Case: Choosing the Right Technique as a Product Owner

> Làm thế nào để bàn giao giá trị sớm mà vẫn hiểu đủ nghiệp vụ?



## 1. Đặt vấn đề

Trong Scrum, Product Owner (PO) chịu trách nhiệm tối đa hóa giá trị sản phẩm từ công việc của Scrum Team. Một phần của trách nhiệm này là quản lý Product Backlog hiệu quả: xây dựng và truyền đạt Product Goal, tạo và sắp xếp các Product Backlog Item.

Tuy nhiên, một nhu cầu có giá trị chưa chắc đã là một yêu cầu đủ rõ để phát triển. Chẳng hạn, khi khách hàng muốn quản trị viên khóa được tài khoản, PO cần biết chức năng đó giải quyết vấn đề gì, còn Team phát triển (tương ứng với Developers trong Scrum, gồm tất cả những người tham gia tạo ra sản phẩm như BA, Dev, Designer, Tester…) cần biết tài khoản đang đăng nhập sẽ được xử lý ra sao.

Nếu phạm vi phát hành bỏ sót hành vi thiết yếu, sản phẩm không đạt mục tiêu dù chức năng đã được triển khai. Ngược lại, phân tích quá nhiều tình huống chưa cần thiết làm tăng chi phí và trì hoãn phản hồi từ khách hàng.

Vậy PO nên sử dụng User Story, Use Case hay kết hợp cả hai? Bài viết xem xét câu hỏi này dựa trên BABOK v3 và một bài toán quản lý tài khoản giả định.



## 2. Giải pháp và cơ sở lý thuyết

### 2.1. User Story là gì?

BABOK v3, mục 10.48, trình bày User Story như một kỹ thuật biểu diễn ngắn gọn nhu cầu hoặc chức năng có giá trị đối với stakeholder. User Story hỗ trợ trao đổi và làm rõ yêu cầu.

Một cấu trúc phổ biến là:

> As a [Role], I want [Goal], so that [Value].

Ví dụ: Là quản trị viên, tôi muốn khóa tài khoản để chặn truy cập của người dùng không còn quyền sử dụng ứng dụng.

User Story thường được giải thích qua mô hình 3C:

| Thành phần | Ý nghĩa |
|---|---|
| Card | Ghi nhận nhu cầu |
| Conversation | Trao đổi để làm rõ nhu cầu và hành vi |
| Confirmation | Xác định điều kiện chấp nhận |

Một câu theo mẫu không đại diện cho toàn bộ User Story. Conversation và Confirmation hoàn toàn đủ sức làm rõ cả những hành vi phức tạp.

```mermaid
flowchart LR
    C1["📝 Card<br/>Ghi nhận nhu cầu<br/><i>As a / I want / so that</i>"]
    C2["💬 Conversation<br/>PO và Team phát triển<br/>làm rõ hành vi"]
    C3["✅ Confirmation<br/>Acceptance Criteria"]
    C1 --> C2 --> C3
    C3 -. "phát hiện tình huống mới" .-> C2
```


### 2.2. Use Case và Scenario là gì?

BABOK v3, mục 10.47, trình bày Use Case và Scenario như kỹ thuật mô tả tương tác giữa Actor và giải pháp nhằm đạt một mục tiêu.

Use Case tập hợp các luồng tương tác liên quan đến mục tiêu đó. Scenario biểu diễn một đường đi cụ thể qua các tương tác, chẳng hạn khóa tài khoản thành công hoặc từ chối yêu cầu do thiếu quyền.

Một Use Case thường mô tả Actor, mục tiêu, điều kiện trước khi thực hiện, sự kiện kích hoạt, luồng chính, luồng thay thế, luồng ngoại lệ và điều kiện kết thúc. Đây là cấu trúc minh họa, không phải mẫu bắt buộc cho mọi Use Case.

```mermaid
flowchart TB
    UC(["🎯 Use Case<br/>Actor + Mục tiêu"])
    UC --> PRE["Điều kiện trước<br/>Sự kiện kích hoạt"]
    PRE --> MAIN["Luồng chính"]
    MAIN --> ALT["Luồng thay thế"]
    MAIN --> EXC["Luồng ngoại lệ"]
    MAIN --> POST["Điều kiện kết thúc"]
    ALT --> POST
    EXC --> POST
    subgraph SC["Scenario = một đường đi cụ thể"]
        S1["Khóa thành công"]
        S2["Từ chối do thiếu quyền"]
    end
    MAIN -.-> S1
    EXC -.-> S2
```


### 2.3. Điểm tương đồng và khác biệt

BABOK v3 xem cả hai là kỹ thuật phân tích nghiệp vụ. Cả hai đều hỗ trợ nhiệm vụ Specify and Model Requirements and Designs (mục 7.1).

| Tiêu chí | User Story | Use Case |
|---|---|---|
| Trọng tâm | Nhu cầu và giá trị | Mục tiêu và tương tác |
| Cách tổ chức | Các nhu cầu có thể trao đổi và ưu tiên | Các luồng hướng đến mục tiêu Actor |
| Thông tin cho PO | Giá trị và phạm vi bàn giao | Hành vi và rủi ro trong phạm vi |
| Phân rã | Tách theo workflow, quy tắc, dữ liệu hoặc mức độ phức tạp | Tách thành Use-Case Slice gồm một hoặc nhiều luồng |
| Kiểm chứng | Confirmation, Acceptance Criteria | Scenario, điều kiện kết thúc, kiểm thử |

Có thể gọi hai trọng tâm này là Value-oriented và Interaction-oriented. Cả hai kỹ thuật đều biểu diễn được mục tiêu người dùng và đều hỗ trợ phát triển incremental.

```mermaid
flowchart LR
    subgraph VO["Value-oriented: User Story"]
        direction TB
        V1["Nhu cầu"] --> V2["Giá trị"] --> V3["Ưu tiên trong Backlog"]
    end
    subgraph IO["Interaction-oriented: Use Case"]
        direction TB
        I1["Actor + Mục tiêu"] --> I2["Luồng tương tác"] --> I3["Ngoại lệ và rủi ro"]
    end
    VO <-->|"bổ trợ khi cần"| IO
```


### 2.4. Giả thuyết về khả năng bổ trợ

Nếu Team phát triển đã hiểu thống nhất hành vi, User Story và Acceptance Criteria (AC) là đủ. Nếu cần phân tích nhiều tương tác hoặc ngoại lệ, Use Case giúp tổ chức thông tin rõ hơn.

Giả thuyết của bài viết là: khi PO vừa cần ưu tiên nhiều phần giá trị, vừa cần hiểu hành vi dùng chung giữa các phần đó, việc kết hợp hai kỹ thuật có thể cải thiện quyết định về phạm vi và giảm chi phí làm lại.

Giả thuyết này không mặc định phương án kết hợp tốt hơn. Lợi ích phụ thuộc vào thông tin bổ sung và chi phí duy trì thông tin đó.

Scrum không bắt buộc sử dụng User Story hay Use Case để biểu diễn Product Backlog Item.



## 3. Thử nghiệm

### 3.1. Bài toán và điều kiện so sánh

Giả sử tôi là PO của một ứng dụng quản lý công việc trực tuyến. Tôi muốn quản trị viên tự quản lý được tài khoản mà không cần liên hệ đội hỗ trợ.

Phạm vi thử nghiệm gồm xem danh sách, tạo tài khoản, khóa và mở khóa tài khoản. Các chức năng nâng cao như tạo tài khoản hàng loạt nằm ngoài phạm vi.

Ba phương án sử dụng cùng các quy tắc giả định:

| ID | Quy tắc nghiệp vụ |
|---|---|
| BR-01 | Chỉ người có quyền quản lý tài khoản được khóa hoặc mở khóa tài khoản. |
| BR-02 | Tài khoản bị khóa không được truy cập ứng dụng, kể cả khi đang đăng nhập. |
| BR-03 | Mở khóa tài khoản không tự động cấp thêm quyền. |
| BR-04 | Quản trị viên không được tự khóa tài khoản của mình. |

Đây là quy tắc của ví dụ giả định, không phải chính sách của một sản phẩm thực tế. Ba phương án đều phải đáp ứng chúng.

Ở cả ba phương án, PO và Team phát triển cùng làm rõ yêu cầu; PO chịu trách nhiệm sắp xếp thứ tự trong Product Backlog. Điểm khác nhau duy nhất là cách biểu diễn thông tin.

### 3.2. Phương án A: User Story và Acceptance Criteria

Product Backlog được tổ chức theo nhu cầu:

| ID | User Story rút gọn | Giá trị |
|---|---|---|
| US-01 | Xem danh sách tài khoản | Nắm được thông tin tài khoản |
| US-02 | Tạo tài khoản | Cho phép người dùng mới tham gia |
| US-03 | Khóa tài khoản | Ngăn truy cập không còn được phép |
| US-04 | Mở khóa tài khoản | Khôi phục khả năng sử dụng |

Đối với US-03, PO và Team phát triển thống nhất các AC:

| ID | Điều kiện chấp nhận |
|---|---|
| AC-01 | Khi người có quyền khóa một tài khoản đang hoạt động không phải của mình, tài khoản chuyển sang trạng thái khóa. |
| AC-02 | Tài khoản bị khóa không thể đăng nhập. |
| AC-03 | Người dùng đang đăng nhập không thể tiếp tục truy cập sau khi tài khoản bị khóa. |
| AC-04 | Hệ thống từ chối yêu cầu của người không đủ quyền. |
| AC-05 | Hệ thống từ chối yêu cầu tự khóa tài khoản. |
| AC-06 | Hệ thống không báo thành công nếu thao tác chưa hoàn tất. |
| AC-07 | Hệ thống thông báo trạng thái hiện tại nếu tài khoản đã bị khóa. |

US-04 có các AC tương ứng: kiểm tra quyền, chuyển tài khoản bị khóa sang hoạt động, cho phép đăng nhập theo quyền hiện tại, thông báo nếu tài khoản đã hoạt động và không báo thành công khi thao tác chưa hoàn tất.

Phương án này cung cấp đủ các kết quả nghiệp vụ đã xác định, và PO ưu tiên được từng User Story. Khi cần hiểu toàn bộ vòng đời tài khoản, Team phát triển phải tự liên kết thông tin giữa US-03, US-04 và các quy tắc dùng chung.

### 3.3. Phương án B: Use Case và Use-Case Slice

Cùng phạm vi được tổ chức thành bốn Use Case: xem danh sách, tạo tài khoản, khóa tài khoản và mở khóa tài khoản.

**UC-03 — Khóa tài khoản**

- Actor: Quản trị viên.
- Điều kiện trước: Quản trị viên đã đăng nhập; tài khoản cần khóa tồn tại.
- Mục tiêu: Ngăn tài khoản tiếp tục truy cập ứng dụng.
- Điều kiện kết thúc thành công: Tài khoản ở trạng thái khóa, không thể đăng nhập và không còn phiên truy cập nào đang hoạt động.

Luồng chính:

1. Quản trị viên lựa chọn tài khoản và yêu cầu khóa.
2. Hệ thống kiểm tra quyền của quản trị viên, kiểm tra tài khoản được chọn không phải của chính quản trị viên và đang ở trạng thái hoạt động.
3. Quản trị viên xác nhận thao tác.
4. Hệ thống chuyển tài khoản sang trạng thái khóa và chặn các lần đăng nhập mới.
5. Hệ thống thông báo kết quả.

| Luồng | Tình huống | Kết quả |
|---|---|---|
| AF-01 | Tài khoản đã bị khóa (bước 2) | Thông báo trạng thái hiện tại, kết thúc |
| AF-02 | Tài khoản đang có phiên đăng nhập (sau bước 4) | Hệ thống chấm dứt mọi phiên đang hoạt động trước khi thông báo kết quả |
| EF-01 | Không đủ quyền (bước 2) | Từ chối yêu cầu |
| EF-02 | Quản trị viên tự khóa (bước 2) | Từ chối yêu cầu |
| EF-03 | Thao tác gặp lỗi (bước 4) | Không báo thành công khi chưa hoàn tất |

**UC-04 — Mở khóa tài khoản** có cùng Actor và điều kiện trước. Hệ thống kiểm tra quyền, kiểm tra trạng thái, tiếp nhận xác nhận, mở khóa và thông báo kết quả. Tài khoản đăng nhập được theo quyền hiện tại, không được cấp thêm quyền (BR-03). Các luồng thay thế và ngoại lệ xử lý tài khoản đã hoạt động, thiếu quyền và thao tác chưa hoàn tất.

Use-Case 2.0 dùng Slice để chia một Use Case thành các phần có thể phát triển và kiểm thử độc lập. Một Slice gồm một hoặc nhiều luồng, kèm điều kiện kiểm thử tương ứng. Với UC-03, có thể cắt như sau:

| Slice | Luồng | Kết quả bàn giao |
|---|---|---|
| UC-03/S1 | Luồng chính, EF-01, EF-02, EF-03 | Khóa tài khoản, chặn đăng nhập mới, kiểm tra quyền và xử lý lỗi |
| UC-03/S2 | AF-02 | Chấm dứt phiên đang hoạt động khi tài khoản bị khóa |
| UC-03/S3 | AF-01 | Thông báo rõ khi tài khoản đã bị khóa |

Việc cắt Slice làm lộ ra một câu hỏi mà danh sách bốn chức năng không cho thấy: S1 tự nó đã chạy được và kiểm thử được, nhưng chưa đáp ứng BR-02, vì người đang đăng nhập vẫn tiếp tục dùng ứng dụng. Mục 3.7 sử dụng chính điểm này để ra quyết định phạm vi.

Phương án này không yêu cầu hoàn thành toàn bộ mô hình trước khi bàn giao. PO quản lý thứ tự phát triển và giá trị thông qua các Slice.

Sơ đồ dưới đây minh họa UC-03 cùng các luồng và cách chúng được gom thành Slice:

```mermaid
flowchart TB
    START(["Quản trị viên yêu cầu khóa"]) --> CHK{"Bước 2:<br/>Kiểm tra"}
    CHK -- "Không đủ quyền" --> EF1["EF-01: Từ chối"]
    CHK -- "Tự khóa mình" --> EF2["EF-02: Từ chối"]
    CHK -- "Đã bị khóa" --> AF1["AF-01: Thông báo<br/>trạng thái hiện tại"]
    CHK -- "Hợp lệ" --> CONF["Bước 3: Xác nhận"]
    CONF --> LOCK{"Bước 4:<br/>Khóa tài khoản"}
    LOCK -- "Lỗi" --> EF3["EF-03: Không báo<br/>thành công"]
    LOCK -- "Thành công" --> SES{"Có phiên<br/>đang hoạt động?"}
    SES -- "Có" --> AF2["AF-02: Chấm dứt<br/>mọi phiên"]
    SES -- "Không" --> DONE(["Bước 5: Thông báo kết quả"])
    AF2 --> DONE

    classDef s1 fill:#dbeafe,stroke:#2563eb
    classDef s2 fill:#fee2e2,stroke:#dc2626
    classDef s3 fill:#fef9c3,stroke:#ca8a04
    class START,CHK,EF1,EF2,CONF,LOCK,EF3,DONE s1
    class SES,AF2 s2
    class AF1 s3
```

<small>🔵 UC-03/S1 · 🔴 UC-03/S2 · 🟡 UC-03/S3</small>


### 3.4. Phương án C: Kết hợp User Story và Use Case

PO giữ User Story làm đơn vị quản lý nhu cầu trong Product Backlog. Use Case chỉ được dùng cho các nghiệp vụ cần mô hình tương tác rõ ràng, đồng thời tham chiếu các quy tắc dùng chung.

| User Story | Mô hình hành vi | Phạm vi |
|---|---|---|
| US-01 — Xem danh sách | AC | Thông tin tài khoản và quyền xem |
| US-02 — Tạo tài khoản | AC | Tạo thành công, dữ liệu không hợp lệ, tài khoản trùng, thiếu quyền và lỗi |
| US-03 — Khóa tài khoản | UC-03 + AC | Luồng chính và toàn bộ ngoại lệ liên quan |
| US-04 — Mở khóa tài khoản | UC-04 + AC | Khôi phục truy cập theo quyền hiện tại |

Ví dụ truy vết trong US-03:

| AC | Tham chiếu |
|---|---|
| AC-01 | UC-03, luồng chính; BR-01, BR-04 |
| AC-02 | UC-03, luồng chính bước 4; BR-02 |
| AC-03 | UC-03, AF-02; BR-02 |
| AC-04 | UC-03, EF-01; BR-01 |
| AC-05 | UC-03, EF-02; BR-04 |
| AC-06 | UC-03, EF-03 |
| AC-07 | UC-03, AF-01 |

Nếu cần tách US-03 thành các User Story nhỏ hơn, đường cắt có thể đi theo các Slice ở mục 3.3.

Phương án kết hợp không bổ sung quy tắc nghiệp vụ mới so với hai phương án trước. Điểm khác biệt là cách tổ chức và truy vết thông tin: AC tham chiếu quy tắc hoặc luồng thay vì sao chép toàn bộ nội dung.

```mermaid
flowchart LR
    US["📋 US-03<br/>Khóa tài khoản"]
    subgraph ACS["Acceptance Criteria"]
        AC1["AC-01"]
        AC3["AC-03"]
        AC4["AC-04"]
        AC5["AC-05"]
    end
    subgraph UCF["UC-03"]
        MF["Luồng chính"]
        AF2["AF-02"]
        EF1["EF-01"]
        EF2["EF-02"]
    end
    subgraph BRS["Quy tắc nghiệp vụ"]
        BR1["BR-01"]
        BR2["BR-02"]
        BR4["BR-04"]
    end
    US --> AC1 & AC3 & AC4 & AC5
    AC1 --> MF
    AC3 --> AF2
    AC4 --> EF1
    AC5 --> EF2
    MF --> BR1 & BR4
    AF2 --> BR2
    EF1 --> BR1
    EF2 --> BR4
```


### 3.5. Đánh giá ba phương án

| Tiêu chí | A: US + AC | B: UC + Slice | C: Kết hợp |
|---|---|---|---|
| Biểu diễn giá trị | Trực tiếp qua US | Qua mục tiêu Actor và Slice | Trực tiếp qua US |
| Bao phủ hành vi đã xác định | Đủ | Đủ | Đủ |
| Ưu tiên bàn giao | Theo US | Theo Slice | Theo US |
| Xem tổng thể tương tác | Cần liên kết AC | Qua Use Case | Qua Use Case |
| Truy vết nhu cầu đến hành vi | Qua AC và quy tắc | Qua Slice và luồng | Qua US, UC và AC |
| Gợi ý câu hỏi về tình huống thay thế | Phụ thuộc chất lượng Conversation | Có cấu trúc luồng thay thế và ngoại lệ | Có cấu trúc luồng thay thế và ngoại lệ |
| Chi phí duy trì | Phụ thuộc số US và AC | Phụ thuộc số UC và Slice | Thêm chi phí liên kết hai mô hình |

Vì ba phương án được xây dựng từ cùng một bộ quy tắc, kết quả cuối cùng của chúng giống nhau: cả ba đều bao phủ đủ hành vi và đều hỗ trợ Agile. Bảng này vì thế không cho thấy phương án nào tốt hơn. Khác biệt thực sự nằm ở quá trình đi đến kết quả đó, được minh họa ở mục 3.6.

Phương án C có lợi thế khi cần đồng thời quản lý Backlog theo User Story và phân tích tương tác tập trung. Nếu Use-Case Slice đã đáp ứng nhu cầu quản lý giá trị, bổ sung User Story là không cần thiết.

### 3.6. Khác biệt trong quá trình làm rõ yêu cầu

Giả sử ở buổi trao đổi đầu tiên, US-03 chỉ có AC-01, AC-02 và AC-04. Mỗi AC đều đúng, và kiểm thử đều đạt: tài khoản bị khóa không đăng nhập được. Nhưng người dùng đang đăng nhập vẫn tiếp tục làm việc cho đến khi phiên hết hạn, tức là vi phạm BR-02.

```mermaid
sequenceDiagram
    actor U as 👤 Người dùng
    actor A as 🛡 Quản trị viên
    participant S as 🖥 Hệ thống

    U->>S: Đăng nhập
    S-->>U: Phiên hợp lệ
    A->>S: Khóa tài khoản của U
    S-->>A: ✅ Khóa thành công (AC-01)
    U->>S: Tiếp tục thao tác bằng phiên cũ
    rect rgba(220, 38, 38, 0.1)
        S-->>U: ❌ Vẫn cho phép, vi phạm BR-02
    end
    Note over U,S: Thiếu AC-03 / AF-02:<br/>chấm dứt phiên khi khóa
    U->>S: Đăng nhập lại
    S-->>U: ⛔ Từ chối (AC-02)
```


Khi viết UC-03, việc phải liệt kê luồng thay thế buộc nhóm trả lời câu hỏi: "Tài khoản đang ở trạng thái nào khi bị khóa?" Từ đó xuất hiện AF-02, rồi đến AC-03. Khi cắt Slice, nhóm còn thấy rõ AF-02 là một phần việc riêng, có thể bị hoãn nhầm.

Kịch bản ngược lại cũng xảy ra được: một buổi Conversation tốt sẽ đặt ra đúng câu hỏi đó mà không cần Use Case, còn một Use Case viết vội vẫn có thể bỏ sót. Đây là minh họa cơ chế, không phải bằng chứng rằng một kỹ thuật tốt hơn. Điều nó cho thấy là Use Case cung cấp một khung câu hỏi có sẵn, còn User Story dựa nhiều hơn vào kinh nghiệm của người tham gia trao đổi.

### 3.7. Quyết định của Product Owner

Việc cắt Slice giúp tôi phân biệt chức năng có thể trì hoãn với hành vi thiết yếu của chức năng đã chọn.

```mermaid
flowchart LR
    subgraph R1["🚀 Lần phát hành đầu"]
        direction TB
        L["Xem danh sách"]
        C["Tạo tài khoản"]
        subgraph LOCK["Khóa tài khoản: đi cùng nhau"]
            S1["UC-03/S1"]
            S2["UC-03/S2"]
        end
        UN["Mở khóa tài khoản"]
    end
    subgraph LATER["⏳ Sau MVP"]
        direction TB
        S3["UC-03/S3"]
        BULK["Tạo tài khoản hàng loạt"]
    end
    R1 --> LATER
```


| Phạm vi | Quyết định minh họa | Lý do |
|---|---|---|
| Xem danh sách, tạo tài khoản | Lần phát hành đầu | Nhu cầu quản trị cơ bản |
| Khóa tài khoản: UC-03/S1 | Lần phát hành đầu | Kiểm soát vòng đời truy cập |
| Chấm dứt phiên đang hoạt động: UC-03/S2 | Bắt buộc phát hành cùng S1 | Không có S2 thì chức năng khóa không đạt BR-02 |
| Thông báo tài khoản đã bị khóa: UC-03/S3 | Có thể hoãn | Hệ thống vẫn đúng nghiệp vụ, chỉ kém thân thiện |
| Mở khóa tài khoản | Lần phát hành đầu | Khắc phục khi khóa nhầm |
| Tạo tài khoản hàng loạt | Sau MVP | Tối ưu công sức quản trị |

Tôi bàn giao quản lý tài khoản cơ bản trước, sau đó mở rộng chức năng quản trị. Chức năng khóa chỉ được vào lần phát hành đầu khi có cả S1 và S2. Nếu S2 chưa kịp hoàn thành, có hai lựa chọn: hoãn cả chức năng khóa và tạm thời để đội hỗ trợ chặn truy cập như hiện nay, hoặc trì hoãn lần phát hành.

Quyết định quan trọng không phải là chọn thêm tài liệu, mà là xác định đúng phạm vi giá trị. Một tài khoản đã bị khóa nhưng vẫn truy cập được là ví dụ về chức năng chưa đạt mục tiêu nghiệp vụ.

### 3.8. Kiểm chứng giả thuyết

Đây là so sánh mô phỏng, không phải thực nghiệm có đối chứng. Các phương án được xây dựng từ cùng tập quy tắc, và tình huống ở mục 3.6 là giả định, nên không thể dùng kết quả này để chứng minh phương án B hoặc C phát hiện nhiều yêu cầu hơn.

Để kiểm chứng trong thực tế, PO có thể so sánh các hạng mục tương đương về độ phức tạp và rủi ro:

| Chỉ số | Cách đo |
|---|---|
| Task Success Rate | Tỷ lệ thao tác quản trị đạt kết quả mong muốn |
| Requirement-related Defects | Số lỗi do thiếu hoặc hiểu sai yêu cầu |
| Rework Effort | Số giờ làm lại do vấn đề yêu cầu |
| Analysis Effort | Số giờ phân tích và duy trì tài liệu |
| Lead Time | Thời gian từ tiếp nhận đến bàn giao |

Lợi ích về công sức được ước tính bằng số giờ làm lại tiết kiệm được trừ số giờ phân tích và duy trì bổ sung. PO cần xem xét thêm chất lượng, rủi ro và kết quả sản phẩm. Bài viết chưa có dữ liệu để định lượng lợi ích này.



## 4. Kết luận

User Story và Use Case có phần giao nhau nhưng khác nhau về cách tổ chức thông tin. Không có quan hệ một-một bắt buộc giữa hai kỹ thuật.

Từ góc nhìn Product Owner, việc lựa chọn dựa trên nhu cầu thông tin:

```mermaid
flowchart TB
    Q1{"Hành vi đã được<br/>hiểu thống nhất?"}
    Q1 -- "Có" --> A["User Story + AC"]
    Q1 -- "Chưa: nhiều tương tác,<br/>ngoại lệ" --> Q2{"Backlog quản lý<br/>bằng User Story?"}
    Q2 -- "Có" --> C["Kết hợp US + UC + AC"]
    Q2 -- "Không" --> B["Use Case + Slice"]
```


| Nhu cầu | Cách tiếp cận phù hợp |
|---|---|
| Ưu tiên giá trị, hành vi đã rõ | User Story + AC |
| Phân tích tương tác và ngoại lệ | Use Case; phân rã thành Slice khi cần |
| Quản lý giá trị bằng US và cần mô hình hành vi dùng chung | Kết hợp US + UC + AC |


Việc kết hợp chỉ có ý nghĩa khi thông tin bổ sung giúp Team phát triển hiểu nghiệp vụ tốt hơn hoặc giúp PO đưa ra quyết định tốt hơn. Với yêu cầu đơn giản, thêm một Use Case chỉ làm tăng chi phí tài liệu.

**User Story giúp tổ chức nhu cầu theo giá trị. Use Case giúp tổ chức hành vi theo mục tiêu. Product Owner lựa chọn cách biểu diễn phù hợp để bàn giao giá trị với chi phí và rủi ro có thể chấp nhận.**



## Tài liệu tham khảo

- [IIBA — BABOK v3, 10.47: Use Cases and Scenarios](https://www.iiba.org/knowledgehub/business-analysis-body-of-knowledge-babok-guide/10-techniques/10-47-use-cases-and-scenarios/)
- [IIBA — BABOK v3, 10.48: User Stories](https://www.iiba.org/knowledgehub/business-analysis-body-of-knowledge-babok-guide/10-techniques/10-48-user-stories/)
- [IIBA — Specify and Model Requirements and Designs](https://www.iiba.org/contentassets/8f8f91ae96f94fe5abe56369cdd4bfe8/task-card-specify-and-model-req-and-design.pdf)
- [Ivar Jacobson International — Use-Case 2.0](https://www.ivarjacobson.com/files/use-case_2_0_e-book_2023_0.pdf)
- [The Scrum Guide](https://scrumguides.org/scrum-guide.html)

