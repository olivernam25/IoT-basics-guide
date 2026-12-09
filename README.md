# IoT Basics Guide

Tổng hợp các kiến thức nền tảng và tài liệu tham khảo cho lộ trình học IoT: từ thiết kế mạch điện tử (PCB), lập trình vi điều khiển nhúng, mạng máy tính cho đến phát triển phần mềm và quản trị cơ sở dữ liệu.

## Mục Lục

- [Thiết Kế Mạch với Altium Designer](#thiết-kế-mạch-với-altium-designer)
- [Lập Trình ESP32 với IDF](#lập-trình-esp32-với-idf)
- [Nguyên Lý Mạng Máy Tính](#nguyên-lý-mạng-máy-tính)
- [Ngôn Ngữ Lập Trình](#ngôn-ngữ-lập-trình)
  - [C lang](#c-lang)
  - [C++](#c)
  - [JavaScript](#javascript)
  - [Node.js](#nodejs)
- [Git và GitHub/GitLab](#git-và-githubgitlab)
- [Cơ Sở Dữ Liệu SQL](#cơ-sở-dữ-liệu-sql)
- [Nâng cao: Hướng đến một source code "xịn xò" hơn](#nâng-cao-hướng-đến-một-source-code-xịn-xò-hơn)

---

## Thiết Kế Mạch với Altium Designer

Altium Designer là một trong những phần mềm thiết kế mạch điện tử (PCB) mạnh mẽ và phổ biến nhất hiện nay. Mặc dù có nhiều phần mềm khác như KiCad hoặc Autodesk Fusion, các bạn nên bắt đầu với Altium để thuận tiện trao đổi và nhận hỗ trợ trong quá trình học.

> Các bạn **KHÔNG** cần crack Altium. Sinh viên được đăng ký bản quyền Altium Designer & Altium 365 miễn phí tại [Altium Education](https://www.altium.com/education/students).

Cách tốt nhất để học Altium là thực hành vẽ một mạch cơ bản từ A đến Z. Từ đó, các bạn sẽ nắm được quy trình sử dụng phần mềm chuẩn chỉnh nhất:

- **[Altium Designer Tutorial for Beginners](https://www.youtube.com/watch?v=PqFtSpAXB9Q)**: Video hướng dẫn cơ bản về Altium.
- **[How to Make Custom ESP32 Board in Altium Designer | Full Tutorial](https://www.youtube.com/watch?v=KWIzhbQaZZk)**: Thiết kế một bo mạch ESP32 hoàn chỉnh từ đầu.
- **[Phil's Lab](https://www.youtube.com/@PhilsLab/featured)**: Kênh YouTube hướng dẫn thiết kế mạch rất bài bản, song song với kênh của **[Robert Feranec](https://www.youtube.com/@RobertFeranec)**. Các bạn hợp phong cách diễn giải của ai thì có thể theo dõi kênh của người đó.

> **LƯU Ý:** Một số tutorial trôi nổi trên YouTube hướng dẫn quản lý thư viện và tổ chức file chưa chuẩn. Các bạn nên ưu tiên tham khảo các nguồn ở trên.

Altium chỉ là công cụ để vẽ sơ đồ nguyên lý (Schematic) và mạch in (PCB). Trước khi đưa vào vẽ PCB, các bạn cần nắm rõ nguyên lý đấu nối linh kiện trên breadboard và kiểm tra mạch chạy ổn định trên thực tế.

---

## Lập Trình ESP32 với IDF

Có 2 framework phổ biến nhất để lập trình ESP32 là **Arduino Framework** và **ESP-IDF**. Nếu muốn tùy biến sâu và hiểu rõ kiến trúc hoạt động của vi điều khiển ESP32, các bạn nên sử dụng **ESP-IDF**:

- **[Tài liệu lập trình ESP-IDF (Official)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html)**: Tài liệu chính thức từ Espressif, dùng để cài đặt môi trường và tra cứu chuẩn xác các API.
- **[ESP32-IDF Video Tutorial](https://youtube.com/playlist?list=PLfIJKC1ud8ghS_i2Yky2actXWbQoqrscN)**: Chuỗi video hướng dẫn trực quan giúp làm quen và thực hành nhanh hơn.

---

## Nguyên Lý Mạng Máy Tính

Trong một hệ thống IoT điển hình, dữ liệu được thu thập từ cảm biến qua ESP32 rồi truyền lên server, do đó kiến thức về mạng máy tính là vô cùng quan trọng. Mảng này khá rộng nếu đi sâu vào từng chi tiết nhỏ; người mới bắt đầu nên tiếp cận theo phương pháp quy nạp: tạm chấp nhận khái niệm nền tảng A để hiểu cơ chế hoạt động của B, sau đó đào sâu bản chất của A dần dần.

> **VÍ DỤ:** Để nhiều thiết bị trong mạng nội bộ giao tiếp với nhau, ta dùng Switch vì Switch có khả năng chuyển tiếp gói tin dựa vào địa chỉ MAC (sau đó ta mới tìm hiểu sâu hơn cơ chế bảng MAC bên trong Switch hoạt động ra sao).

- **[Computer Networking: A Top-Down Approach (Playlist bài giảng)](https://www.youtube.com/playlist?list=PLm556dMNleHc1MWN5BX9B2XkwkNE2Djiu)**: Tập hợp các bài giảng từ cơ bản đến đầy đủ về mạng máy tính.
- **[Computer Networking: A Top-Down Approach (Sách PDF)](https://networking.harshkapadia.me/files/books/computer-networking-a-top-down-approach-8th-edition.pdf)**: Dành cho các bạn thích đọc sách giáo trình chi tiết hơn xem video.
- **[Networking concepts for developers (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP)**: Tổng hợp các khái niệm giao thức mạng thiết yếu khi làm việc với Web/API.

**Các khái niệm trọng tâm cần nắm vững:**

1. Các mô hình mạng
2. Truyền tin giữa các thiết bị trong mạng và định dạng dữ liệu
3. Các thành phần phần cứng trong một mạng
4. Mô hình 7 tầng (OSI) và mô hình 4 tầng (TCP/IP)
5. Chức năng của từng tầng trong kiến trúc mạng
6. Địa chỉ IPv4 và IPv6
7. Giao thức TCP và UDP
8. Client, Server, Router, Switch, DNS, ...
9. Các giao thức tầng ứng dụng phổ biến trong IoT: **HTTP** và **MQTT**

---

## Ngôn Ngữ Lập Trình

Nếu muốn nắm nhanh cú pháp của một ngôn ngữ mới, các bạn có thể xem tại **[Learn X in Y Minutes](https://learnxinyminutes.com/)** hoặc **[W3Schools](https://www.w3schools.com/)** (giải thích khái niệm ngắn gọn kèm ví dụ trực quan).

Hiện nay các mô hình AI/LLMs (ChatGPT, Gemini, Claude, ...) hỗ trợ sinh code rất mạnh, nhưng bạn vẫn bắt buộc phải **hiểu 100% đoạn code mình sử dụng**.

> **LƯU Ý:** Tuyệt đối tránh việc chỉ copy-paste code từ AI mà không hiểu luồng chạy, quản lý bộ nhớ hay cách xử lý lỗi bên dưới — đặc biệt là khi làm việc với phần cứng nhúng.

### C lang

C là ngôn ngữ cốt lõi trong lập trình nhúng và hệ điều hành (cùng với Assembly), giúp bạn hiểu sát nhất cách phần cứng và bộ nhớ hoạt động.

Thời gian đầu làm việc với vi điều khiển, bạn chủ yếu đọc tài liệu và gọi hàm từ thư viện/SDK có sẵn nên cú pháp không quá phức tạp. Tuy nhiên, hãy học thật kỹ phần **con trỏ (pointer), cấp phát/quản lý bộ nhớ, tham trị và tham chiếu** để tránh các lỗi tràn bộ nhớ (buffer overflow) hoặc rò rỉ bộ nhớ (memory leak).

- **[The C Programming Language - K&R (2nd Edition)](https://seriouscomputerist.atariverse.com/media/pdf/book/C%20Programming%20Language%20-%202nd%20Edition%20%28OCR%29.pdf)**: Cuốn sách kinh điển dạy lập trình C với hệ thống ví dụ súc tích, chuẩn mực.

### C++

Khi cần sử dụng C++ (ví dụ lập trình trên Arduino Framework, ESP-IDF với C++, hoặc xây dựng Web Server hiệu năng cao bằng thư viện Crow), các bạn nên học tại **[Learn C++ (learncpp.com)](https://www.learncpp.com/)** — nội dung dễ hiểu và luôn cập nhật theo các chuẩn C++ hiện đại.

Khi tổ chức dự án C/C++, hãy làm quen với **[CMake](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)** — công cụ quản lý build phổ biến nhất hiện nay (ESP-IDF cũng dùng CMake). Ngoài tài liệu gốc, bạn có thể đọc hướng dẫn **[An Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/)** để dễ tiếp cận hơn.

### JavaScript

JavaScript là ngôn ngữ nền tảng của Web. Từ một ngôn ngữ chạy trên trình duyệt, ngày nay JavaScript đã có mặt ở cả Backend, Mobile App cho tới các hệ thống IoT Dashboard.

- **[JavaScript.info](https://javascript.info/)**: Giáo trình hiện đại, bài bản từ cơ bản đến nâng cao.
- **[MDN Web Docs (JavaScript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)**: Tài liệu tra cứu chuẩn xác nhất từ Mozilla.
- **[freeCodeCamp - JavaScript Algorithms and Data Structures](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/)**: Học thông qua bài tập tương tác và dự án thực tế.

### Node.js

Node.js là môi trường chạy JavaScript phía server, rất phù hợp để xây dựng nhanh Backend nhận dữ liệu IoT và phục vụ giao diện Web theo thời gian thực. Đối với hệ sinh thái Web hiện đại (**Node.js**, **Express.js**, **React**, **PostgreSQL**, ...), nguồn học chuẩn nhất luôn là trang Documentation chính thức của công nghệ đó:

- **[Node.js Official Documentation](https://nodejs.org/en/docs/)**: Tài liệu chính thức của Node.js.
- **[The Node.js Handbook (freeCodeCamp)](https://www.freecodecamp.org/news/the-definitive-node-js-handbook-6912378afc6e/)**: Sổ tay hướng dẫn toàn diện cho người mới bắt đầu.
- **[Express.js](https://expressjs.com/)**: Framework gọn nhẹ và phổ biến nhất để xây dựng RESTful Web API trên Node.js.

---

## Git và GitHub/GitLab

Làm phát triển phần mềm hay firmware theo nhóm đều bắt buộc phải sử dụng Git để quản lý phiên bản mã nguồn:

- **[Pro Git Book](https://git-scm.com/book/en/v2)**: Sách hướng dẫn Git chính thức, miễn phí và đầy đủ từ cơ bản đến nâng cao.

---

## Cơ Sở Dữ Liệu SQL

Hệ thống IoT thường sử dụng cơ sở dữ liệu quan hệ (SQL) để lưu trữ, truy vấn và thống kê chuỗi dữ liệu thu thập từ cảm biến:

- **[PostgreSQL Tutorial](https://neon.com/postgresql/tutorial)**: Học nhanh các khái niệm và câu lệnh SQL thông qua ví dụ thực hành trực quan.

---

## Nâng cao: Hướng đến một source code "xịn xò" hơn

Nếu muốn tìm hiểu sâu hơn về tư duy thiết kế phần mềm để viết code sạch, tối ưu và dễ mở rộng, các bạn xem tiếp tại **[Nâng cao: Hướng đến một source code "xịn xò" hơn](Software-dev-quite-advanced.md)**.
