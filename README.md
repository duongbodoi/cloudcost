# Cloud Cost Guardian

**Tự động canh chi phí cho tài khoản AWS của bạn:** cảnh báo ngay khi có tài nguyên tốn tiền được tạo ở bất kỳ Region nào, gửi báo cáo mỗi sáng, tự dừng máy thử nghiệm hết hạn và cảnh báo khi sắp vượt ngân sách. Cài vào tài khoản bằng một lệnh, gỡ sạch bằng một lệnh.

Cloud trả tiền theo giờ, nên một máy quên tắt qua cuối tuần, một NAT Gateway còn sót, hay một máy tạo nhầm ở Region khác (AWS Console chỉ hiện Region đang chọn) đều âm thầm cộng vào hóa đơn cuối tháng. Cloud Cost Guardian chạy hoàn toàn bằng dịch vụ Serverless trong chính tài khoản của bạn, chi phí vận hành nằm trong mức miễn phí (Free Tier) của AWS.

> Dự án môn Điện toán đám mây (2627I_INT3319_1), Trường Đại học Công nghệ – ĐHQGHN · Nhóm 11.

---

## Mục lục

- [Hệ thống làm gì](#hệ-thống-làm-gì)
- [Cách hoạt động](#cách-hoạt-động)
- [Yêu cầu](#yêu-cầu)
- [Cài đặt nhanh](#cài-đặt-nhanh)
- [Hướng dẫn chi tiết từng bước](#hướng-dẫn-chi-tiết-từng-bước)
- [Dùng hằng ngày: tag TTL](#dùng-hằng-ngày-tag-ttl)
- [Các tùy chọn cấu hình](#các-tùy-chọn-cấu-hình)
- [Thay đổi cấu hình và gỡ cài đặt](#thay-đổi-cấu-hình-và-gỡ-cài-đặt)
- [Xử lý sự cố](#xử-lý-sự-cố)
- [Giới hạn cần biết](#giới-hạn-cần-biết)
- [Chi phí vận hành](#chi-phí-vận-hành)
- [Cấu trúc mã nguồn](#cấu-trúc-mã-nguồn)

---

## Hệ thống làm gì

Sau khi cài, bạn nhận 4 loại email. Ba loại đầu có tiêu đề bắt đầu bằng `[Cost-Guardian]` để dễ lọc thư.

| Email | Khi nào | Nội dung |
|---|---|---|
| **[ALERT]** Tài nguyên mới | Vài phút sau khi ai đó tạo hoặc bật EC2, RDS, NAT Gateway, Elastic IP, Load Balancer, EKS, ElastiCache – ở **bất kỳ Region nào** | Ai tạo, tài nguyên gì, ở đâu, lúc nào, **ước tính USD/giờ và USD/tháng**. Hệ thống tự gắn tag `Owner` và `CreatedBy` để luôn biết tài nguyên của ai |
| **[DAILY]** Báo cáo hằng ngày | Mỗi sáng, mặc định 7h00 (giờ Việt Nam) | Tài nguyên đang chạy ở mọi Region kèm tổng chi phí ước tính; mục **"Có thể đang bị bỏ quên"**: Elastic IP không gắn, ổ EBS không gắn, snapshot cũ hơn 90 ngày, Load Balancer không có target, máy EC2 có CPU dưới 5% suốt 7 ngày |
| **[TTL]** Đã tự dừng | Khi có tài nguyên hết hạn (kiểm tra mỗi 30 phút) | Danh sách máy EC2, RDS, Aurora đã bị dừng vì chạy quá thời gian cho phép trong tag `TTL` |
| **Budgets** Cảnh báo ngân sách | Chi phí thực tế vượt 80%, 100% ngân sách, hoặc chi phí dự báo cuối tháng vượt ngân sách | Do AWS Budgets gửi, nội dung bằng tiếng Anh |

Hệ thống **chỉ dừng, không bao giờ xóa** tài nguyên, và chỉ dừng tài nguyên **có gắn tag `TTL`**. Điều này được chặn ở cả mã lẫn quyền IAM: kể cả khi mã có lỗi, AWS vẫn từ chối lệnh dừng một máy không có tag.

---

## Cách hoạt động

```mermaid
flowchart LR
    subgraph local["Máy của bạn"]
        CLI["CLI cost-guardian.py"] --> TF["Terraform"]
    end
    TF -- "dựng / gỡ hạ tầng" --> home

    subgraph other["Mỗi Region khác"]
        CT2["CloudTrail: lệnh tạo tài nguyên"] --> FWD["EventBridge rule chuyển tiếp<br/>(đặt bằng CloudFormation StackSet)"]
    end

    subgraph home["Region trung tâm (us-east-1)"]
        CT1["CloudTrail"] --> RULE["EventBridge rule"]
        RULE --> L1["Lambda ALERT"]
        SCH["EventBridge Scheduler"] --> L2["Lambda DAILY"]
        SCH --> L3["Lambda TTL"]
        BUD["AWS Budgets"] --> SNS
        L1 --> SNS["SNS topic Cost-Guardian"]
        L2 --> SNS
        L3 --> SNS
    end

    FWD --> RULE
    SNS --> MAIL["Email của bạn"]
```

- **Hướng sự kiện:** CloudTrail ghi lại mỗi lệnh tạo tài nguyên; EventBridge lọc 12 loại lệnh tốn tiền và gọi Lambda ALERT ngay.
- **Đa Region kiểu trung tâm – vệ tinh:** EventBridge chỉ thấy sự kiện trong cùng Region, nên ở mỗi Region khác có một rule nhỏ chuyển sự kiện về Region trung tâm. Mọi xử lý nằm một chỗ.
- **Theo lịch:** EventBridge Scheduler gọi Lambda DAILY mỗi sáng và Lambda TTL mỗi 30 phút; hai hàm này tự đi qua mọi Region bằng AWS API.
- **Một kênh thông báo:** cả 3 Lambda và AWS Budgets cùng gửi vào một SNS topic.
- **Hạ tầng dưới dạng mã:** toàn bộ được mô tả bằng Terraform; CLI bọc Terraform để bạn không cần biết Terraform.

---

## Yêu cầu

| Cần có | Phiên bản | Kiểm tra |
|---|---|---|
| Tài khoản AWS | Một IAM user hoặc AWS SSO có quyền quản trị (`AdministratorAccess`) – **không dùng tài khoản root** | `aws sts get-caller-identity` |
| Python | 3.10 trở lên | `python --version` |
| Terraform | 1.10 trở lên | `terraform version` |
| AWS CLI | Phiên bản 2 | `aws --version` |
| Git | Bất kỳ | `git --version` |
| Email | Một hộp thư để nhận thông báo | – |

Cài nhanh các công cụ:

| Hệ điều hành | Lệnh |
|---|---|
| Windows (PowerShell) | `winget install Python.Python.3.12`, rồi lần lượt `winget install Hashicorp.Terraform`, `winget install Amazon.AWSCLI`, `winget install Git.Git` |
| macOS | `brew install python hashicorp/tap/terraform awscli git` |
| Linux | Theo hướng dẫn của [Terraform](https://developer.hashicorp.com/terraform/install) và [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html); Python và Git có sẵn trong trình quản lý gói |

Cài xong, **mở lại cửa sổ terminal** để các lệnh mới có hiệu lực.

---

## Cài đặt nhanh

Đã có đủ công cụ và đã đăng nhập AWS? Chỉ cần:

```bash
git clone https://github.com/duongbodoi/cloudcost.git
cd cloudcost/cost-guardian
pip install -r cli/requirements.txt
python cli/cost-guardian.py --profile <tên-profile> deploy
```

Trả lời vài câu hỏi, xem lại những gì sẽ được tạo, gõ `yes`. Sau đó **mở email và bấm "Confirm subscription"** – xong.

---

## Hướng dẫn chi tiết từng bước

Các lệnh dưới đây viết cho **Windows PowerShell**. Trên macOS/Linux, thay `\` bằng `/` trong đường dẫn và `.venv\Scripts\activate` bằng `source .venv/bin/activate`.

### Bước 1. Tạo quyền truy cập AWS

1. Đăng nhập [AWS Console](https://console.aws.amazon.com/) → **IAM** → **Users** → **Create user**, đặt tên (ví dụ `cost-guardian-admin`), gắn quyền `AdministratorAccess`.
2. Vào user vừa tạo → **Security credentials** → **Create access key** → chọn *Command Line Interface (CLI)*. Lưu lại *Access key ID* và *Secret access key*.
3. Lưu thông tin đăng nhập vào máy:

   ```powershell
   aws configure --profile cost-guardian
   # AWS Access Key ID:     <dán access key id>
   # AWS Secret Access Key: <dán secret access key>
   # Default region name:   us-east-1
   # Default output format: json

   aws sts get-caller-identity --profile cost-guardian
   ```

   Lệnh cuối phải in ra **số tài khoản AWS** của bạn.

> **Bảo mật:** access key chỉ nằm trong thư mục cấu hình của AWS CLI trên máy bạn. Không bao giờ dán access key vào mã nguồn, file cấu hình của dự án hay gửi cho người khác. Nên bật MFA cho IAM user.

### Bước 2. Tải mã nguồn

```powershell
git clone https://github.com/duongbodoi/cloudcost.git
cd cloudcost\cost-guardian
```

Repo có hai thư mục lồng nhau: `cloudcost\` (gốc repo) và `cloudcost\cost-guardian\` (mã nguồn). **Mọi lệnh bên dưới chạy trong `cloudcost\cost-guardian`.**

Cài thư viện cho CLI (nên dùng môi trường ảo):

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r cli\requirements.txt
```

### Bước 3. Kiểm tra môi trường

```powershell
python cli\cost-guardian.py --profile cost-guardian check
```

```
==> Kiểm tra môi trường
   [OK] Terraform 1.x.x  (...)
   [OK] Mã Terraform: ...\cost-guardian\terraform\main
   [OK] Tài khoản AWS: 123456789012
        Danh tính   : arn:aws:iam::123456789012:user/cost-guardian-admin
        Profile     : cost-guardian

Môi trường sẵn sàng.
```

**Kiểm tra kỹ số tài khoản** – hệ thống sẽ được cài vào đúng tài khoản này. Lệnh `check` không thay đổi gì trên AWS.

> `--profile` luôn đặt **trước** tên lệnh. Nếu đã đặt biến môi trường `AWS_PROFILE` thì có thể bỏ `--profile`.

### Bước 4. Cấu hình và triển khai

```powershell
python cli\cost-guardian.py --profile cost-guardian deploy
```

CLI hỏi 4 câu cơ bản; nhấn **Enter** để giữ giá trị trong `[ngoặc vuông]`:

```
==> Cấu hình
   Email nhận thông báo: ban@example.com
   Ngân sách hằng tháng (USD) [100]: 20
   Giám sát mọi Region đang bật? (n = chỉ Region trung tâm) [y]:
   Bật tự động dừng tài nguyên có tag TTL? [y]:
   Tùy chỉnh nâng cao (ngưỡng ngân sách, giờ báo cáo, EC2 không hoạt động, TTL...)? [n]:
```

Câu trả lời sai (email thiếu `@`, giờ `25:00`…) được báo ngay và hỏi lại. Chọn `y` ở câu cuối để chỉnh thêm 9 tùy chọn ([xem bảng](#các-tùy-chọn-cấu-hình)). Cấu hình được lưu vào `terraform\main\terraform.tfvars.json`.

Tiếp theo CLI cho xem trước **những gì sẽ được tạo** và hỏi xác nhận:

```
==> Xem trước thay đổi (terraform plan)
   [OK] Tạo mới: N   Sửa: 0   Thay thế: 0   Xóa: 0
        module.alert: ...
        module.daily_scan: ...
        module.event_forwarder: ...
        module.notification: ...
        module.ttl: ...

Triển khai N thay đổi vào tài khoản 123456789012? Gõ 'yes' để đồng ý:
```

Gõ đúng **`yes`** (gõ `y` hay bất kỳ chữ nào khác là hủy, không có gì thay đổi).

Lần đầu Terraform tải thêm khoảng vài trăm MB (AWS provider), sau đó dựng hệ thống trong vài phút. Bật giám sát mọi Region thì lâu hơn một chút vì phải đặt rule chuyển tiếp ở từng Region.

### Bước 5. Xác nhận email – bắt buộc

AWS gửi thư **"AWS Notification - Subscription Confirmation"** tới email bạn đã nhập. Mở thư và bấm **Confirm subscription**. Chưa bấm thì bạn **không nhận được bất kỳ thông báo nào**. Không thấy thư thì xem thư mục Spam.

### Bước 6. Kiểm tra hệ thống chạy được

1. Vào EC2 Console, chọn một Region bất kỳ (ví dụ Singapore), tạo một máy `t3.micro` và thêm tag `TTL` = `30m`.
2. Trong vài phút bạn nhận email **[ALERT]**; ở tab *Tags* của máy sẽ thấy `Owner` và `CreatedBy` được gắn tự động.
3. Trong vòng khoảng một giờ, máy bị dừng và bạn nhận email **[TTL]**.
4. Sáng hôm sau, email **[DAILY]** đến đúng giờ đã cấu hình. Muốn xem ngay: AWS Console (us-east-1) → Lambda → `cg-daily-scan` → **Test** với sự kiện `{"dry_run": true}` (chỉ in kết quả, không gửi email).

Thử xong nhớ **terminate** máy thử nghiệm.

---

## Dùng hằng ngày: tag TTL

Gắn tag `TTL` khi tạo máy EC2, RDS hoặc cụm Aurora dùng để thử nghiệm:

| Giá trị | Ý nghĩa |
|---|---|
| `30m` | 30 phút |
| `4h` | 4 giờ |
| `2d` | 2 ngày |

- Thời gian được tính từ **lúc máy bật** (EC2: thời điểm khởi động; RDS/Aurora: lần kiểm tra đầu tiên thấy tài nguyên, ghi vào tag `TTL-Start`).
- Hệ thống kiểm tra mỗi 30 phút, nên tài nguyên bị dừng **trong vòng 30 phút sau khi hết hạn**.
- Muốn dùng lâu hơn: sửa giá trị tag. Bật lại máy đã bị dừng: thời gian được tính lại từ đầu.
- Tag sai định dạng (ví dụ `4 gio`): máy **không** bị dừng, bạn nhận email báo lỗi để sửa.
- Tài nguyên **không có tag `TTL` không bao giờ bị đụng tới.** Máy thuộc Auto Scaling Group, read replica và Aurora Serverless v1 luôn được bỏ qua.

---

## Các tùy chọn cấu hình

| Tùy chọn | Mặc định | Ý nghĩa |
|---|---|---|
| Email nhận thông báo | – (bắt buộc) | Địa chỉ nhận mọi thông báo |
| Ngân sách hằng tháng | 100 USD | Mức ngân sách cho AWS Budgets |
| Giám sát mọi Region | Có | Không = chỉ giám sát Region trung tâm |
| Tự dừng theo TTL | Có | Không = tắt lịch kiểm tra TTL |
| *Nâng cao:* Region trung tâm | `us-east-1` | Nơi đặt hệ thống. Đổi sau khi đã cài sẽ dựng lại toàn bộ |
| *Nâng cao:* Ngưỡng cảnh báo ngân sách | 80, 100 (%) | 1–4 ngưỡng theo chi phí thực tế |
| *Nâng cao:* Cảnh báo theo dự báo | Có | Cảnh báo khi chi phí dự báo cuối tháng vượt ngân sách |
| *Nâng cao:* Bỏ qua credits | Có | Nên bật nếu tài khoản có AWS credits |
| *Nâng cao:* Giờ gửi báo cáo | 07:00 | Giờ Việt Nam (UTC+7) |
| *Nâng cao:* Snapshot cũ | 90 ngày | Snapshot cũ hơn số ngày này được đưa vào báo cáo |
| *Nâng cao:* Ngưỡng CPU không hoạt động | 5% | CPU trung bình mỗi ngày dưới ngưỡng này… |
| *Nâng cao:* Số ngày CPU thấp | 7 ngày | …liên tục từng ấy ngày thì máy được báo là có thể bị bỏ quên |
| *Nâng cao:* Chu kỳ kiểm tra TTL | 30 phút | 5–1440 phút |

Chỉ muốn sửa cấu hình mà chưa triển khai: `python cli\cost-guardian.py config`.

---

## Thay đổi cấu hình và gỡ cài đặt

**Xem trước mà không thay đổi gì:**

```powershell
python cli\cost-guardian.py --profile cost-guardian plan
```

**Thay đổi cấu hình** (đổi email, ngân sách, giờ báo cáo…): chạy lại `deploy`. CLI hiện cấu hình đang dùng, bạn trả lời `n` ở câu "Dùng lại cấu hình này?" để sửa. Terraform chỉ cập nhật đúng phần thay đổi.

**Gỡ cài đặt:**

```powershell
python cli\cost-guardian.py --profile cost-guardian destroy
```

CLI liệt kê mọi tài nguyên của hệ thống sẽ bị gỡ và yêu cầu bạn **gõ lại số tài khoản AWS** để xác nhận. Chỉ tài nguyên của Cloud Cost Guardian bị gỡ; EC2, RDS… của bạn không bị ảnh hưởng. Sau khi gỡ, kiểm tra trong **Resource Groups & Tag Editor**: tìm ở mọi Region tag `Project = cost-guardian` – danh sách phải trống.

> **Giữ lại thư mục đã clone**, đặc biệt file `terraform\main\terraform.tfstate`. Đây là "bộ nhớ" của Terraform về những gì đã tạo; mất file này thì không gỡ bằng `destroy` được nữa và phải xóa tay trên Console.

---

## Xử lý sự cố

| Thông báo / hiện tượng | Cách xử lý |
|---|---|
| `Không tìm thấy Terraform` | Cài Terraform (bảng [Yêu cầu](#yêu-cầu)), **mở lại terminal**, chạy lại |
| `Terraform ... quá cũ` | Cập nhật lên 1.10 trở lên: `winget upgrade Hashicorp.Terraform` / `brew upgrade terraform` |
| `Không có AWS profile ...` | Tên profile gõ sai, hoặc chưa chạy `aws configure --profile <tên>` |
| `InvalidClientTokenId` | Access key sai, đã bị xóa hoặc vô hiệu hóa. Tạo access key mới ở IAM rồi chạy lại `aws configure` |
| `Chưa có cấu hình` | Chạy `config` hoặc `deploy` không kèm `--skip-config` |
| Không nhận được email nào | Chưa bấm **Confirm subscription** (Bước 5), hoặc thư nằm trong Spam |
| Lỗi trùng tên khi `deploy` (`already exists`) | Tài khoản đã có một bản Cloud Cost Guardian (hoặc tài nguyên trùng tên như SNS topic `Cost-Guardian`). Mỗi tài khoản chỉ cài một bản |
| `deploy` dừng giữa chừng vì lỗi mạng hoặc timeout | Chạy lại `deploy`: Terraform chỉ làm nốt phần còn thiếu |
| Chữ tiếng Việt hiện sai trên terminal Windows | Chạy `$env:PYTHONIOENCODING="utf-8"` rồi chạy lại lệnh, hoặc dùng Windows Terminal |
| Đã bật thêm một Region sau khi cài | Chạy lại `deploy` để có cảnh báo [ALERT] ở Region mới (báo cáo DAILY và TTL tự có) |

---

## Giới hạn cần biết

- **Một tài khoản AWS, một bản cài.** Hệ thống giám sát mọi Region đang bật của tài khoản đó.
- **Chỉ dừng, không xóa.** NAT Gateway, Elastic IP, EBS, snapshot, Load Balancer chỉ được cảnh báo – xóa là việc không hoàn tác được nên để bạn tự quyết.
- **Dừng không đưa chi phí về 0:** EC2 đã dừng vẫn tính phí ổ EBS, RDS đã dừng vẫn tính phí lưu trữ. AWS tự bật lại RDS sau 7 ngày bị dừng; khi đó hệ thống sẽ dừng lại ở lần kiểm tra kế tiếp.
- **Ước tính chi phí là tham khảo:** dùng giá On-Demand từ AWS Price List API, chưa tính Savings Plans, Reserved Instances, ổ đĩa và lưu lượng mạng.
- **"Vài phút" không phải cam kết:** cảnh báo phụ thuộc thời gian CloudTrail giao sự kiện; dữ liệu của AWS Budgets chỉ cập nhật vài lần mỗi ngày.
- **"Có thể đang bị bỏ quên" chỉ là gợi ý:** một máy CPU thấp vẫn có thể đang làm việc quan trọng.

---

## Chi phí vận hành

Ở quy mô một tài khoản, mọi thành phần nằm trong mức miễn phí của AWS:

| Dịch vụ | Mức dùng ước tính / tháng | Mức miễn phí |
|---|---|---|
| Lambda | ~1.600 lượt gọi | 1 triệu lượt/tháng |
| EventBridge Scheduler | ~1.500 lần | 14 triệu lần/tháng |
| SNS (email) | ~150 email | 1.000 email/tháng |
| CloudTrail | 1 trail ghi sự kiện quản trị | Bản sao đầu tiên của management events miễn phí; chỉ trả phí lưu log trên S3 (vài MB) |

Chi phí phát sinh thường dưới 0,1 USD/tháng (log S3, vài lượt đọc CloudWatch). Bảng giá AWS có thể thay đổi; hãy đối chiếu với trang giá chính thức.

---

## Cấu trúc mã nguồn

```
cloudcost/
└─ cost-guardian/
   ├─ cli/                    CLI: cost-guardian.py (lệnh), config.py (hỏi đáp), deploy.py (chạy Terraform)
   ├─ lambdas/
   │  ├─ chargeable_event/    Lambda ALERT + event pattern
   │  ├─ daily_scan/          Lambda DAILY + phát hiện EC2 không hoạt động
   │  ├─ ttl/                 Lambda TTL
   │  └─ common/              notify.py (định dạng, gửi SNS), pricing.py (tra giá)
   ├─ terraform/
   │  ├─ main/                Cấu hình gốc + 6 module
   │  └─ bootstrap/           Bucket lưu state dùng chung (chỉ cho nhóm phát triển)
   ├─ tests/                  Bộ kiểm thử pytest (chạy offline)
   └─ test_events/            Sự kiện mẫu và dữ liệu kiểm thử
```

**Dành cho nhóm phát triển:** quy ước, phân công và quy trình làm việc ở [`cost-guardian/README.md`](cost-guardian/README.md) và [`cost-guardian/CONVENTIONS.md`](cost-guardian/CONVENTIONS.md). Chạy kiểm thử: `pip install -r requirements-dev.txt` rồi `python -m pytest tests` trong thư mục `cost-guardian`.

---

## Nhóm thực hiện

| Thành viên | Phụ trách |
|---|---|
| Nguyễn Tùng Dương (nhóm trưởng) | SNS, Budgets, Terraform, đa Region, CLI phần triển khai |
| Ngô Xuân Hậu | Cảnh báo tài nguyên mới (ALERT), CLI phần cấu hình |
| Nguyễn Xuân Hải | Báo cáo hằng ngày (DAILY), ước tính chi phí |
| Trần Mạnh Chiến | Tự động dừng (TTL), phát hiện EC2 không hoạt động |

Giảng viên hướng dẫn: TS. Hoàng Xuân Tùng.
