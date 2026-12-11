# Tạo và đóng góp pack RiseOn

Tác giả và reviewer đọc bộ luật **revision 1** tại [UPM CONTRIBUTING](https://github.com/riseongamestudio/upm/blob/f2dcb42dfeb35108ad7bb104513df4f76eb5b317/CONTRIBUTING.md), [code](https://github.com/riseongamestudio/upm/blob/f2dcb42dfeb35108ad7bb104513df4f76eb5b317/docs/standards/code.md), [Editor UI](https://github.com/riseongamestudio/upm/blob/f2dcb42dfeb35108ad7bb104513df4f76eb5b317/docs/standards/editor-ui.md), [tài liệu](https://github.com/riseongamestudio/upm/blob/f2dcb42dfeb35108ad7bb104513df4f76eb5b317/docs/standards/documentation.md) và [phát hành](https://github.com/riseongamestudio/upm/blob/f2dcb42dfeb35108ad7bb104513df4f76eb5b317/docs/standards/release.md).

Tác giả giữ const PascalCase, field private/internal lowerCamelCase, comment tiếng Anh Mỹ và C# BOM + CRLF + không newline cuối. Reviewer giữ API mở rộng có vai trò thật, kiểm điểm lỗi SDK và không chấp nhận fallback che lỗi. Tác giả đổi API/data trực tiếp, ghi migration trong `[Unreleased]` và đề xuất major; API thêm tương thích là minor, bug/docs/bytes là patch. Người sửa UI dùng Utils và lưu ảnh/thao tác; lint không chứng minh UX hay native runtime.

## Chuẩn bị

Tác giả, reviewer và người chạy tooling/test không đổi cài đặt chung của máy hoặc tài khoản: PATH/biến môi trường tài khoản (`HKCU\Environment`), profile shell, `/etc/paths.d`, kho chứng chỉ, Unity EditorPrefs/registry và `git config --global`. Chỉ đặt cấu hình cho tiến trình con. Mọi lệnh dotnet dùng `riseon.dotnet_process.dotnet_env`; test công cụ thật gắn `guard_user_wide_state` của tooling và chứng minh guard bắt thay đổi bằng registry giả lập/HOME tạm. Luật này áp dụng cả harness Unity và script PowerShell/sh. Riseon tự dọn một lần mỗi máy đúng mục PATH/profile analyzer tạm đã mất do bản cũ tạo, giữ mục khác và báo số mục qua stderr; dev không cần tự dọn.

Người viết test có khởi chạy Unity thật truyền `unity=True` cho guard để so thêm EditorPrefs/registry Unity và chọn môi trường không có Editor khác cùng ghi state. Suite dotnet/Git/Add-Type không quy thay đổi session/license/project của Unity đang chạy bên ngoài cho công cụ được kiểm; guard không in nội dung registry có thể chứa credential.

Người bảo trì giữ diagnostics của mọi lượt prepush, gồm native exit/stdout/stderr và dấu mốc job/command/cleanup; không loại lượt hỏng chỉ vì chạy lại xanh. Với tooling đã hỗ trợ giao thức phiên, evidence chứa mã phiên và checksum payload; cổng kiểm đủ command theo thứ tự cùng workflow/job/matrix/ref/OS. Người phát hành dùng revision UPM đã public rồi đồng bộ pin/caller/launcher và mọi liên kết standards bằng quy trình cập nhật pin.

Tác giả khai lệnh test trực tiếp trong workflow khi script có control flow hoặc lệnh động. Coverage tĩnh chỉ nhận command shell không điều kiện và subprocess Python có argv/cwd literal, có truyền lỗi; docstring, comment và function chưa gọi không chứng minh test đã chạy.

Tác giả chạy console contract bằng `dotnet run --project <literal.csproj>` để thực thi assertion trong `Main`. `dotnet test <literal.csproj>` chỉ cấp coverage cho project VSTest không khai OutputType hoặc khai Library, có `Sdk="Microsoft.NET.Sdk"`, `Microsoft.NET.Test.Sdk` và cặp framework/adapter NUnit + NUnit3TestAdapter, xunit + xunit.runner.visualstudio hoặc MSTest.TestFramework + MSTest.TestAdapter khai trực tiếp, vô điều kiện. `IsTestProject=true` riêng lẻ hay exit 0 không chứng minh test đã chạy. Project dùng imported props/targets, custom SDK, điều kiện MSBuild, asset exclusion hay cấu hình MTP chưa có adapter bị từ chối coverage; tác giả dùng command thực thi được hỗ trợ thay vì suy từ tên thư mục. Cùng quy tắc áp dụng cho command trực tiếp, script shell và subprocess Python.

Parser argument hỗ trợ configuration/framework/runtime/verbosity/architecture/OS và no-build/no-restore. Option khác hoặc application arguments cần adapter, không suy từ tên project. Analyzer dùng parser CLI canonical, gồm package được chọn và đường report `"$RUNNER_TEMP/<tên>"` có quote; help/list-only không tính là chạy test.

Người chạy chỉ nhận `PREPUSH_VERIFIED` sau ba lượt đầy đủ trên mỗi OS tại cùng SHA; từng lượt dùng checkout, venv, thư mục tạm và bản chép cache riêng cho từng job/matrix/ref. Các step trong cùng job dùng chung output. Cổng giữ env analyzer của CI, gồm `RISEON_ANALYZER_DOTNET`; một lượt đỏ hoặc thiếu job đều chặn. Điều kiện `steps.if` được đánh giá theo OS/matrix/ref như lúc lập inventory; step false không chạy và không tính coverage, điều kiện chưa có adapter làm lint dừng.

Tác giả và người phát hành bắt buộc chạy `python <clone-upm>/tools/riseon/cli.py prepush --root <repo-pack> --tag <tag-du-kien>` cho chính SHA đã commit trước push. Lệnh đọc mọi workflow/job/matrix, cả reusable UPM theo pin; chạy Windows local, macOS/Linux trên host khai riêng trong `~/.riseon/prepush.json` hoặc biến `RISEON_PREPUSH_CONFIG` trỏ file ngoài repo. File schema 1 có map `hosts` theo `windows`, `macos`, `linux`; mỗi host khai `python`, tùy chọn `path`, `env`, `nugetCache`, `timeout`; host xa khai argv `transport` cho SSH hoặc WSL. Linux offline khai `pipArgs: ["--no-index", "--find-links", "/path/to/wheels"]`. Tác giả không commit địa chỉ máy/key/config. Xem cấu trúc đầy đủ trong runbook prepush.

Tác giả khai lệnh local tương đương trong từng bước `run` hoặc script được gọi; job không có adapter, thiếu host hay bất kỳ OS đỏ đều chặn. Mọi project test/contract trong repo, kể cả `Tests~` và `Generator~/Tests`, phải được workflow push thực thi bằng `dotnet run --project` hoặc `dotnet test`; restore/build không tính là test. Prepush chạy các command này và lưu thời gian/bằng chứng đúng SHA trong Git directory. `release` và `--resume` kiểm lại trước tag/push. Người phát hành chỉ nhận `SERVED_VERIFIED` khi phân phối đúng bytes và mọi workflow push tag/main tại SHA tag đã completed + success hoặc skipped hợp lệ; CI đỏ/API lỗi không thành pass, còn chạy trả exit 6 để resume.

## Module tùy chọn và pack riêng

Tác giả đặt phần mở rộng thành module trong pack chính khi đủ cả ba điều kiện: chỉ cần có một pack RiseOn khác để bật và có pack đó đồng nghĩa với muốn tính năng; chưa cấu hình thì không làm gì; không kéo SDK bên thứ ba hoặc native. Module có asmdef riêng tham chiếu pack kia, `versionDefines` giới hạn major hỗ trợ và `defineConstraints`; `package.json` của pack chính không khai pack kia. Lõi không rải `#if`; module cắm vào điểm mở rộng của chính pack chính.

Tác giả đặt field module trong settings asset của pack chính, dùng kiểu do pack chính sở hữu để gỡ/cài lại pack kia không mất cấu hình. Trang settings của pack chính luôn hiện mục đó cạnh setting liên quan, không có trang module riêng. Thiếu pack thì mục mờ, ghi package/version cần có và nút Install theo mẫu PackAdapters của Utils như Ads mediation; sai major thì cảnh báo trong Issues, không tắt lặng lẽ. CI compile/test cả khi có lẫn khi không có pack kia.

Tác giả tạo pack riêng khi thiếu một trong ba điều kiện trên. Nếu pack chính cần nhà cung cấp để làm nhiệm vụ, như Ads mediation hoặc Analytics provider, trang chính liệt kê provider qua PackAdapters kèm Install/Update/Uninstall. Nếu pack chính hoạt động đầy đủ một mình, như Data với Data.Cloud hoặc Achievement với Achievement.Cloud, pack chính không chứa tên, gợi ý cài hay tham chiếu đến pack mở rộng; pack mở rộng có trang settings riêng. README gốc monorepo vẫn liệt kê package có trong repo.

Reviewer tham khảo asmdef InputChecks của Debug cho versionDefines, MediationListDrawer của Ads và PackAdapters của Utils cho UI. Reviewer kiểm manifest/code/asmdef/settings/README theo quy ước module; lint báo `E_OPTIONAL_DEPENDENCY` khi dependency RiseOn đồng thời là điều kiện presence-gated của module.

Tác giả cài Git, Python 3.11+, Unity Hub và Unity 6000.3.19f1 với Android/iOS modules, license Unity hợp lệ. Người chạy profile Odin cung cấp SDK Odin hợp lệ có license. Người phát hành cần quyền repo/Actions; người bảo trì registry duyệt ownership trong sources trước khi index. Người dùng đọc [phân quyền](https://github.com/riseongamestudio/upm/blob/f2dcb42dfeb35108ad7bb104513df4f76eb5b317/docs/access.md) khi thiếu quyền, module hoặc license.

Tác giả clone PackageTemplate làm nguồn chỉ đọc, giữ lịch sử Git đầy đủ để init đọc blob tại SHA. Tác giả chạy các lệnh PowerShell dưới đây từ clone template và chọn thư mục đích mới, trống bên ngoài clone. Init không chuyển đổi tại chỗ một clone chứa file placeholder.

```powershell
$source = (Get-Location).Path
$templateSha = git rev-parse HEAD
$toolingSha = (Get-Content -Raw riseon-tooling.json | ConvertFrom-Json).commit
$bundle = python -B tools/riseon.py bootstrap | ConvertFrom-Json
python -m pip install -r $bundle.requirements
$destination = Join-Path (Split-Path $source -Parent) 'Studio Toolkit'
```

Người chạy `bootstrap` tải bundle theo SHA cố định, kiểm digest rồi báo đường requirements. Launcher dùng cache `.riseon-cache/<SHA>`; cache sai digest làm lệnh dừng. Người có clone UPM đúng pin có thể thêm `--tooling-root <clone-upm>` trước lệnh để dùng source local; launcher kiểm cả HEAD và bytes. Người bảo trì chỉ đổi pin bằng diff đã review, cùng lúc cập nhật `riseon-tooling.json`, `uses` và `with.tooling-sha` của hai workflow. Người triển khai phải đưa commit UPM đã pin lên remote trước khi dùng bootstrap trên máy mới hoặc chạy Actions; nếu SHA chưa có trên remote thì download dừng và người kiểm chỉ có thể dùng clone local đúng SHA.

## Kiểm pin trước khi bàn giao

Người tích hợp nghiệm thu pin từ một bản chép chỉ có launcher và pin, để cache của clone hiện tại không che lỗi tải trên máy mới:

```powershell
$probe = Join-Path ([IO.Path]::GetTempPath()) ('riseon-bootstrap-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path "$probe/tools" | Out-Null
Copy-Item -LiteralPath tools/riseon.py -Destination "$probe/tools/riseon.py"
Copy-Item -LiteralPath riseon-tooling.json -Destination "$probe/riseon-tooling.json"
python -B "$probe/tools/riseon.py" bootstrap
if ($LASTEXITCODE -ne 0) { throw 'Pinned tooling bootstrap failed; integration is incomplete.' }
$pin = Get-Content -Raw riseon-tooling.json | ConvertFrom-Json
$remote = "https://raw.githubusercontent.com/$($pin.repository)/$($pin.commit)"
foreach ($relative in @('CONTRIBUTING.md', 'docs/standards/code.md', 'docs/standards/editor-ui.md', 'docs/standards/documentation.md', 'docs/standards/release.md', 'docs/access.md', 'docs/sandbox.md', '.github/workflows/pack-lint.yml', '.github/workflows/pack-release.yml')) {
    Invoke-WebRequest -Uri "$remote/$relative" -Method Head -ErrorAction Stop | Out-Null
}
```

Người tích hợp giữ output bootstrap và kết quả liên kết cùng SHA đã kiểm; bootstrap thành công xác nhận digest của bundle tải qua mạng. Người gặp HTTP 404 dừng bàn giao và chuyển việc đưa đúng revision đã duyệt lên remote cho người có nhiệm vụ phát hành; kiểm local bằng `--tooling-root` chỉ xác nhận bản local. Người tích hợp đổi revision cần review bundle và đồng thời cập nhật SHA/digest, hai `uses`/`with.tooling-sha` và mọi liên kết revision trong tài liệu. Người nghiệm thu CI kiểm kết quả hai caller workflow tại cùng revision trong nhiệm vụ được cấp phép; bootstrap và HTTP HEAD chưa xác nhận Actions đã chạy thành công.

## Một pack ở gốc

Tác giả chọn repo độc lập với ID package và namespace. Ví dụ repo `StudioToolkit`, package `com.riseon.widget`, namespace `RiseOn.Widget`:

```powershell
python -B tools/riseon.py init --root "$destination" --repo riseongamestudio/StudioToolkit --package com.riseon.widget --namespace RiseOn.Widget --path . --description 'Reusable widget controls for Unity' --template-root "$source" --template-sha $templateSha --tooling-sha $toolingSha --dry-run
python -B tools/riseon.py init --root "$destination" --repo riseongamestudio/StudioToolkit --package com.riseon.widget --namespace RiseOn.Widget --path . --description 'Reusable widget controls for Unity' --template-root "$source" --template-sha $templateSha --tooling-sha $toolingSha --apply
```

## Repo nhiều pack

Tác giả chọn một đích trống khác cho monorepo và thêm từng package một cấp. Ví dụ repo `StudioFirebase` có Core và RemoteConfig:

```powershell
$destination = Join-Path (Split-Path $source -Parent) 'Studio Firebase'
python -B tools/riseon.py init --root "$destination" --repo riseongamestudio/StudioFirebase --package com.riseon.firebase --namespace RiseOn.Firebase --path Core --description 'Firebase initialization for Unity' --template-root "$source" --template-sha $templateSha --tooling-sha $toolingSha --dry-run
python -B tools/riseon.py init --root "$destination" --repo riseongamestudio/StudioFirebase --package com.riseon.firebase --namespace RiseOn.Firebase --path Core --description 'Firebase initialization for Unity' --template-root "$source" --template-sha $templateSha --tooling-sha $toolingSha --apply
python -B tools/riseon.py init --root "$destination" --repo riseongamestudio/StudioFirebase --package com.riseon.firebase.remoteconfig --namespace RiseOn.Firebase.RemoteConfig --path RemoteConfig --description 'Remote configuration for Unity' --template-root "$source" --template-sha $templateSha --tooling-sha $toolingSha --add-package --dry-run
python -B tools/riseon.py init --root "$destination" --repo riseongamestudio/StudioFirebase --package com.riseon.firebase.remoteconfig --namespace RiseOn.Firebase.RemoteConfig --path RemoteConfig --description 'Remote configuration for Unity' --template-root "$source" --template-sha $templateSha --tooling-sha $toolingSha --add-package --apply
```

Tác giả kiểm Core có Git URL `https://github.com/riseongamestudio/StudioFirebase.git?path=/Core`, repository.directory `Core` và documentationUrl tag `com.riseon.firebase/1.0.0/Core/README.md`. RemoteConfig dùng cùng repo, directory `RemoteConfig` và tag `com.riseon.firebase.remoteconfig/1.0.0/RemoteConfig/README.md`. Tác giả khai dependency Core trong RemoteConfig nếu code thật cần; package ID không suy từ tên repo. Người dùng cài Git URL không thêm tag version.

## Hoàn thiện repo mới

Tác giả chạy lại cùng tham số init khi chưa tùy chỉnh để kiểm `ALREADY_INITIALIZED`; init giữ meta hiện có và từ chối file khác nội dung. Người thêm pack cần `--add-package`; README gốc đã tùy chỉnh cần được merge thủ công. Người gặp lỗi quyền giữa write kiểm `.riseon-state/init.json`: giao dịch có thể là `ROLLED_BACK` hoặc còn `WRITING` nếu process bị ngắt. Người chạy kiểm diff và journal trước khi thử lại, không reset repo để che lỗi.

Init sinh file package, config, workflow và hướng dẫn chuẩn; tác giả chép launcher/pin/checklist từ clone vào repo đích sau khi kiểm ba đường dẫn còn trống:

```powershell
$files = @('tools/riseon.py', 'riseon-tooling.json', '.github/pull_request_template.md')
foreach ($relative in $files) {
    if (Test-Path -LiteralPath (Join-Path $destination $relative)) { throw "File already exists: $relative" }
}
foreach ($relative in $files) {
    $target = Join-Path $destination $relative
    New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null
    Copy-Item -LiteralPath (Join-Path $source $relative) -Destination $target
}
```

Tác giả bổ sung export-ignore dưới đây vào `.gitattributes` do init sinh, giữ dòng `*.cs -text whitespace=cr-at-eol`. Repo nguồn giữ tooling; archive package chỉ xuất asset cần thiết:

```gitattributes
/.github export-ignore
/tools export-ignore
/tools.meta export-ignore
/CONTRIBUTING.md.meta export-ignore
/riseon-pack.json.meta export-ignore
/riseon-tooling.json.meta export-ignore
/.npmignore export-ignore
/riseon-pack.json export-ignore
/riseon-tooling.json export-ignore
/CONTRIBUTING.md export-ignore
/.editorconfig export-ignore
/.gitattributes export-ignore
/.gitignore export-ignore
```

Tác giả viết README cho người dùng pack, hoàn thiện description, bảng dependency, ví dụ và `[Unreleased]`; README gốc monorepo liệt kê từng pack. Tác giả chỉ giữ các hướng dẫn liên quan đến pack thật. Skeleton không kèm GUID `.meta`: mỗi pack mới phải nhận GUID riêng từ Unity.

## Sandbox và kiểm trước commit

Người kiểm dùng [recipe công khai](https://github.com/riseongamestudio/upm/blob/f2dcb42dfeb35108ad7bb104513df4f76eb5b317/docs/sandbox.md), chọn output chưa tồn tại ngoài repo và chạy timeout hữu hạn. Người dùng Windows có thể đặt `$checks` dưới thư mục tạm của hệ thống:

```powershell
$checks = Join-Path ([IO.Path]::GetTempPath()) ('riseon-check-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path $checks | Out-Null
$unity = 'C:/Program Files/Unity/Hub/Editor/6000.3.19f1/Editor/Unity.exe'
python -B tools/riseon.py sandbox create --output "$checks/no-odin" --source "$destination" --profile no-odin --unity "$unity" --timeout 900
python -B tools/riseon.py sandbox check --project "$checks/no-odin" --timeout 900
python -B tools/riseon.py sandbox create --output "$checks/odin" --source "$destination" --profile odin --odin-source 'C:/licensed/Sirenix' --unity "$unity" --timeout 900
python -B tools/riseon.py sandbox check --project "$checks/odin" --targets Editor,Android,iOS --timeout 900
```

Người kiểm monorepo thay `--source "$destination"` bằng `--source "$destination/Core" --source "$destination/RemoteConfig"`. Người có SDK cần Unity.Mathematics thêm dependency exact theo recipe. CLI chép source vào LocalPackages; Unity chỉ sinh meta trong bản copy. Tác giả kiểm inventory/diff rồi chép các meta còn thiếu từ đúng package trong LocalPackages về source, giữ GUID đã có và kiểm không trùng giữa pack. Tác giả kiểm cả meta thư mục và tài liệu được xuất; sidecar của CONTRIBUTING.md, riseon-pack.json, riseon-tooling.json, tools/ và con là tùy chọn khi nguồn còn tồn tại. Tác giả giữ mọi sidecar hợp lệ đã có; `.gitignore` chỉ bỏ qua sidecar tooling mới do Unity sinh. Người kiểm vẫn sửa sidecar mồ côi thật thay vì xóa sidecar hợp lệ để làm xanh validator. Người đóng gói dùng `.npmignore` cho npm và export-ignore cho Git để loại cả tooling lẫn sidecar; validator áp cùng policy theo cặp cho source và archive. Người chạy không upload sandbox hay SDK có license.

Tác giả chạy lint không secret và giữ báo cáo ngoài repo:

```powershell
python -B tools/riseon.py check --root "$destination" --all --worktree --json-output "$checks/worktree.json"
```

Người tạo repo Git chạy `git init` tại đích, stage chính xác file đã review và commit theo prefix của repo. Sau commit, tác giả kiểm raw bytes bằng `python -B tools/riseon.py check --root "$destination" --all --ref HEAD --json-output "$checks/ref.json"`. Người chuẩn bị phát hành kiểm dependency online bằng `--network`; offline pass chưa xác nhận dependency đã served. Skeleton placeholder luôn bị validator chặn; người bảo trì không tag hay phát hành nó.

Người phát hành theo [runbook chung](https://github.com/riseongamestudio/upm/blob/f2dcb42dfeb35108ad7bb104513df4f76eb5b317/docs/standards/release.md), duyệt semver và dependency trước tag. Một pack ở gốc dùng `v<version>`; mono dùng `<package-id>/<version>`, mỗi lần push một tag. Người phát hành xác nhận asset, Index và served receipt; người triển khai skeleton chỉ cập nhật `[Unreleased]`, không tăng manifest version hay trỏ docs tới tag chưa có.

Người bảo trì PackageTemplate dùng CI init root/monorepo với GUID fixture trong thư mục tạm rồi kiểm worktree/Git bằng pin hiện tại trên Windows/Linux. Fixture xác minh hợp đồng tĩnh; bước Unity import/compile với SDK có license vẫn chạy riêng trong sandbox.


## Sorting order

Tác giả dùng 0–9999 cho UI game; 10000–19999 cho màn che Scene (mặc định 15000, chỉnh trên trang Scene); 20000–29999 cho Debug do Unity vẽ; 30000–32767 cho giả lập native/OS trong Editor. Mỗi pack chỉ kiểm và ghi README về dải của chính mình.

## Bước boot cho pack

Tác giả tích hợp Bootstrapper chép [khung bước](Templates~/BootStep.cs.txt) và [settings](Templates~/BootStepSettings.cs.txt) thành hai file `.cs` trong assembly runtime của pack:

1. Tác giả thay `#SCRIPTNAME#` trong cả hai mẫu bằng cùng tên bước, ví dụ `Widget`, rồi đặt tên file `Widget.cs` và `WidgetSettings.cs`.
2. Tác giả thay `#NAMESPACE#` trong cả hai mẫu bằng namespace đã chọn qua `init --namespace`, khớp `namespace` của package trong `riseon-pack.json` và `rootNamespace` của asmdef runtime. Namespace độc lập với tên script, repo và ID package; ví dụ bước `Widget` có thể thuộc `RiseOn.Services.Content`. Thuộc tính `rootNamespace` không tự bọc mã C# vào namespace.
3. Tác giả khai dependency `com.riseon.bootstrapper` trong `package.json` của pack và thêm `RiseOn.Bootstrapper` vào mảng `references` của asmdef runtime chứa hai file. Tác giả giữ `ODIN_INSPECTOR` trong `defineConstraints` của asmdef đó; dependency UPM không tự tạo assembly reference.
4. Tác giả triển khai `ExecuteAsync` và khai các stage/settings cần cho pack trước khi bật bước boot. Tác giả giữ SDK, stage, step và settings trong cùng namespace pack, đồng thời lưu BootStepSettings trong asset settings của pack.

Generator Bootstrapper phát hiện bước và giữ đúng đối tượng static trong SDK. Asset settings do dev tạo trong Resources, không lưu vào package. Trường boot chỉ vẽ ở Project Settings > RiseOn > Bootstrapper; trang pack đặt nút dẫn tới bước. Tác giả thêm test dùng RiseOn.Bootstrapper.Testing và PrebuildSetup của Bootstrapper. Khung trong Templates~ không được Unity compile tự động.


Người phát hành bắt buộc kiểm consumer mới từ registry bằng `consumer-check` cho cả `--profile odin` và `--profile no-odin`, với manifest exact version, không `file:` hoặc testables. Lưu evidence ngoài project, dùng Unity 6000.3.19f1 batchmode có timeout. Profile Odin phải compile đủ assembly và force-import/load mọi asset Unity của closure RiseOn; profile không Odin chỉ chấp nhận đúng lỗi Requirements. Mọi lỗi parse/import asset chặn nghiệm thu dù Unity exit 0. `SERVED_VERIFIED` về phân phối không thay cổng consumer này.

```text
python <clone-upm>/tools/riseon/cli.py consumer-check --manifest <manifest.json> --project <project-moi> --output <evidence> --profile odin --odin-source <licensed-Sirenix> --unity <Unity.exe> --timeout 900
python <clone-upm>/tools/riseon/cli.py consumer-check --manifest <manifest.json> --project <project-moi-khong-Odin> --output <evidence-khong-Odin> --profile no-odin --unity <Unity.exe> --timeout 900
```

Tác giả chỉ áp BOM/CRLF/không newline cuối cho `.cs`. Asset YAML Unity phải có newline cuối (LF hoặc CRLF); không chuẩn hóa bằng helper C#. Validator raw tag/archive và CI báo `E_UNITY_YAML_EOF` trước upload khi thiếu newline cuối.

Tác giả dùng `git add` cho nguồn mới trước khi kiểm worktree, tạo sandbox hoặc fingerprint/build analyzer. Trong Git, index xác định file thuộc pack và tooling đọc bytes hiện tại; checkout tooling/cache/thư mục tạm chưa track không thuộc nguồn. Fixture Template kiểm cả pack ở gốc và monorepo với checkout lồng, cache chưa track và sidecar mồ côi đã stage; CI Template và reusable pack lint là hai cổng riêng.

Người bảo trì chuẩn bị pin mới bằng `python <clone-upm>/tools/riseon/cli.py update-tooling --root <repo-pack> --tooling-root <clone-upm> --tooling-sha <40-hex-SHA> --dry-run`, review danh sách file rồi chạy `--apply`. Updater đọc bytes tại Git revision, đồng bộ launcher/pin/caller/input/liên kết CONTRIBUTING và bảo vệ launcher bằng `-text`; người phát hành vẫn kiểm pin công khai sau khi revision UPM được đưa lên remote.

Người kiểm project tích hợp có sẵn dùng `consumer-check --existing-project --allow-local-packages` trên bản chép, giữ profile Odin đã cài và chỉ định `--manifest` khớp project. Evidence phân biệt local/registry và ghi `freshProject: false`; người phát hành vẫn nghiệm thu bằng hai consumer registry mới ở trên.
## Repository metadata

`package.json` must contain a non-empty English `description` and at least one lowercase domain `keyword`. After creating or releasing a repository, run:

```powershell
python <clone-upm>/tools/riseon/cli.py repo-meta --check --repo <RepoName>
python <clone-upm>/tools/riseon/cli.py repo-meta --apply --repo <RepoName>
```

The CLI reads `package.json` and `riseon-pack.json` as the source of truth and synchronizes description, topics, and homepage through the GitHub API. Topics always include `unity` and `upm`; `openupm` and its homepage are added only after an OpenUPM lookup confirms registration. README, CHANGELOG, and CONTRIBUTING are English documentation for pack users and maintainers. Odin Inspector is required for every RiseOn package; install the licensed SDK before opening Unity.
