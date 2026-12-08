# Lịch sử thay đổi

Mọi thay đổi đáng kể của `com.riseon.packagename` được ghi ở đây. Định dạng theo
[Keep a Changelog](https://keepachangelog.com/vi/1.1.0/), đánh số theo
[Semantic Versioning](https://semver.org/lang/vi/).

## [Unreleased]

- Tác giả không dùng `dotnet test` để chạy console contract kể cả khi project cài Test SDK/adapter; coverage VSTest yêu cầu OutputType không khai hoặc là Library.

- Tác giả dùng `dotnet run` cho console contract; lint/prepush chỉ tính `dotnet test` khi project khai test SDK và framework/adapter VSTest được hỗ trợ. Command exit 0 nhưng không chạy `Main` không còn cấp coverage giả.

- Tác giả không tính help/list-only hoặc project path động là test đã chạy; hợp đồng analyzer theo parser CLI và giữ đường report của reusable workflow.

- Tác giả khai test bằng lệnh thực thi trực tiếp khi script không có hợp đồng tĩnh; nội dung trong docstring hay nhánh không chạy không tính coverage.

- Người bảo trì giữ diagnostics của mọi lượt prepush và kiểm đủ command/job/ref/OS trước khi phát hành; hướng dẫn nêu ranh giới bằng chứng của phiên native.

- Người bảo trì giữ mọi liên kết standards cùng immutable tooling pin; hướng dẫn prepush và module mới nằm đầy đủ inline. Prepush bắt buộc ba lượt mỗi OS và môi trường riêng từng job.

### Sửa

- Tác giả và người phát hành đọc quy ước module tùy chọn/pack riêng, nối mọi test/contract vào CI và chạy prepush trên đủ OS trước push; trạng thái phát hành hoàn tất yêu cầu CI xanh tại SHA tag trên cả tag/main. Thay đổi hướng dẫn không phát hành version package mới.

- Người bảo trì dùng tooling chép đầy đủ SDK Odin được chỉ định dù SDK hoặc DLL bị Git ignore; hướng dẫn sandbox mô tả đúng phạm vi gate no-Odin. Người tạo pack giữ snapshot package theo policy Git và kiểm an toàn nguồn. Không phát hành version package cho cập nhật pin tooling này.

- Người bảo trì dùng tooling đã sửa E_META giả của cache bị Git ignore và diagnostic compiler giả từ log Unity ILPP. Fixture init root/monorepo kiểm cache kèm sidecar vẫn xanh, sidecar mồ côi không bị ignore vẫn đỏ. Không phát hành version package cho thay đổi tooling này.

- Người bảo trì kiểm init root/monorepo bằng bytes Git blob tại revision skeleton đã chọn, kể cả clean checkout có `core.autocrlf=true`; fixture xác nhận CRLF của working tree không làm sai phép so sánh `.npmignore`.

- Tác giả giữ sidecar tooling hợp lệ theo policy validator thống nhất cho worktree/ref/archive; người đóng gói loại cả nguồn tooling và sidecar qua `.npmignore` hoặc export-ignore. Người bảo trì cập nhật pin tooling cùng launcher/workflow, không phát hành package vì thay đổi chỉ thuộc tooling.

- Tác giả bỏ qua `.meta` Unity mới tạo cho các mục tooling được validator miễn trong repo template và giữ sidecar hợp lệ đã theo dõi. Tooling đã pin chép nguyên `.gitignore` từ revision skeleton được chọn khi init, nên pack mới nhận đủ quy tắc; pack đã có cần tự gộp theo diff.
- Tác giả dùng mẫu boot khai dependency `com.riseon.bootstrapper` và thêm assembly reference `RiseOn.Bootstrapper` theo CONTRIBUTING, giữ gate `ODIN_INSPECTOR` để hai file mẫu biên dịch trong assembly runtime của pack.
- Người bảo trì rollout template dùng revision UPM đã public; kiểm mặc định xác minh pin, bundle và reusable workflow qua mạng trước init để chặn SHA chỉ tồn tại local.
- Tác giả và reviewer theo đường onboarding của template và init tới cùng bộ chuẩn đầy đủ về commit, bố cục/hook component, họ API đối xứng và mô tả package/repo; pin, digest và hai caller dùng revision UPM đã review của P01.
- Người bảo trì kiểm nội dung luật từ CONTRIBUTING của template và output init root/monorepo; bước kiểm local không thay nghiệm thu tải revision qua mạng trước khi bàn giao.

- Người bảo trì template kiểm init root/monorepo, chạy lại giữ GUID và validator worktree/Git trên Windows/Linux bằng pin hiện tại; skeleton tiếp tục không có meta dùng chung.

- Người bảo trì dùng cùng revision tooling cho launcher, lint và release; validator kiểm meta/GUID ở gốc plugin `.androidlib`.

### Đồng bộ chung

- Người bảo trì dùng launcher, checklist và workflow lint/release cùng revision UPM có kiểm SHA/digest. Dev chạy `python tools/riseon.py check` theo CONTRIBUTING; repo nguồn giữ tooling ngoài archive package.

- Người dùng tra repository nguồn từ metadata package và cài đúng version của manifest trong ví dụ README. Người bảo trì kiểm bytes C# trong worktree, Git blob và archive trước khi phát hành; version giữ nguyên tới bước phát hành.

### Thêm

- Tác giả tích hợp Bootstrapper dùng hai mẫu `Templates~/BootStep.cs.txt` và `BootStepSettings.cs.txt`, triển khai `ExecuteAsync`, khai dependency `com.riseon.bootstrapper` và tạo asset settings trong Resources của project.
- Tác giả tạo bước boot thay `#SCRIPTNAME#` và `#NAMESPACE#` trong cả hai mẫu theo hướng dẫn CONTRIBUTING; tác giả đã chép mẫu bổ sung namespace khớp config/asmdef cho SDK, stage, step và settings.
- Tác giả chọn sorting order theo CONTRIBUTING: UI game 0–9999, màn che Scene 10000–19999 (mặc định 15000), Debug do Unity vẽ 20000–29999 và giả lập native/OS trong Editor 30000–32767; mỗi pack chỉ kiểm và mô tả dải của mình.

- Tác giả tạo pack có launcher kiểm SHA/digest, workflow lint/release pin cùng revision, checklist review và hướng dẫn root/monorepo/sandbox.

### Sửa

- Người tích hợp có bước nghiệm thu pin bằng bootstrap cache trống và kiểm liên kết luật/workflow; HTTP 404 giữ trạng thái bàn giao chưa hoàn tất.
- Tác giả dùng skeleton C# có BOM/CRLF/không newline cuối, repository metadata và marker cài đặt riêng cho package.
- Người thiếu Odin nhận hướng dẫn cài SDK có license từ Requirements.

### Nâng cấp

- Tác giả tạo repo đích trống bằng init, tách repo/package/namespace/path và kiểm diff trước khi áp dụng.
- Người tích hợp giữ cùng SHA trong riseon-tooling.json, hai workflow và input tooling-sha; cài requirements đã pin, sinh meta riêng trong sandbox và chép lại sau review.
- Người bảo trì giữ package placeholder ở version hiện có, không tạo tag/release cho template.

## [1.0.0] - YYYY-MM-DD

### Thêm

<!-- Những gì bản đầu tiên có, mỗi ý một dòng; đổi YYYY-MM-DD thành ngày đặt tag. -->
