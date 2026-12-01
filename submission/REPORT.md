# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Hoàng Thế Duyệt · 2A202603980 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh`, CloudFormation `aws/infra.yaml` + ECS Fargate) |
| Tên lab và Region | `day16-2a202603980` · `ap-southeast-1` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:c161047641b0b85869d208c95d87cdd72e4f09e7ae9605e34d76fdf72a8e9f47` |

> Đã loại bỏ key, token và thông tin tài khoản riêng: AWS Account ID thay bằng `<ACCOUNT_ID>`, tên IAM user thay bằng `<IAM_USER>`, IP public thay bằng `<TASK_PUBLIC_IP>`. Không có `.env`, `.states/` hay Terraform state trong repo.

## Deploy và kiểm chứng API

Lệnh: `./aws/lab.sh deploy v1` — dòng xác nhận deploy:

```text
Deployed v1 (sha256:c161047641b0b85869d208c95d87cdd72e4f09e7ae9605e34d76fdf72a8e9f47). Run aws/lab.sh endpoint to get the task URL.
```

Bằng chứng service đang chạy trên ECS Fargate (`aws ecs describe-services`):

```json
{
    "service": "chatbot",
    "status": "ACTIVE",
    "launchType": "FARGATE",
    "running": 1,
    "desired": 1,
    "taskDefinition": "arn:aws:ecs:ap-southeast-1:<ACCOUNT_ID>:task-definition/day16-2a202603980:1"
}
```

Task definition chạy image theo đúng digest (không theo tag):

```text
<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/day16-2a202603980@sha256:c161047641b0b85869d208c95d87cdd72e4f09e7ae9605e34d76fdf72a8e9f47
```

Endpoint của task (`./aws/lab.sh endpoint`): `http://<TASK_PUBLIC_IP>:8080`

Lệnh: `./aws/lab.sh verify` — kết quả:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "1c240fb8c89e4ac48346e56a1d8da2d3", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud bao gồm các bước chính sau:\n\n1.  **Lưu trữ hình ảnh (Image Storage):** Đẩy image của chatbot lên registry (AWS ECR hoặc Google Artifact Registry).\n2.  **Triển khai dịch vụ (Service Deployment):**\n    *   **AWS:** Sử dụng ECS với Fargate để quản lý container.\n    *   **GCP:** Sử dụng Cloud Run để chạy container.\n3.  **Giám sát (Monitoring):** Cấu hình để đẩy logs vào dịch vụ giám sát (AWS CloudWatch hoặc Google Cloud Logging).\n\n*Lưu ý về Secrets:* Các thông tin nhạy cảm (API keys, credentials) cần được quản lý thông qua các dịch vụ như AWS Secrets Manager hoặc GCP Secret Manager và truyền vào môi trường chạy của chatbot thay vì hard-code trong mã nguồn."}
```

- `/healthz` → `status: ok`
- `/version` và `/chat` cùng báo `version=v1`, `provider=gemini`, `model=gemini-3.1-flash-lite`
- `/chat` trả câu trả lời thật từ Gemini, kèm `request_id=1c240fb8c89e4ac48346e56a1d8da2d3`

## Đối chiếu log

Lệnh: `./aws/lab.sh logs` (CloudWatch Logs, log group `/ecs/day16-2a202603980`) — dòng khớp `request_id`:

```text
2026-12-01T15:09:07.558000+00:00 ecs/chatbot/bf9b12e8472b4790a6cfe11937a0dbfa INFO:     chat_ok request_id=1c240fb8c89e4ac48346e56a1d8da2d3 version=v1 latency_ms=2678 tool_calls=2
```

- `request_id` trùng với kết quả `DAY16_SMOKE` ở trên.
- Release: `v1` · `tool_calls=2` · `latency_ms=2678`.
- Log đến từ log stream `ecs/chatbot/<task-id>` của ECS Fargate trên AWS.

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `<IAM_USER>` (profile `default` trên máy cá nhân, account `<ACCOUNT_ID>`). Danh tính này tạo stack CloudFormation, tạo secret trong Secrets Manager, build và push image lên ECR, cập nhật ECS service.
- **Danh tính runtime:** IAM role `TaskExecutionRole` do `aws/infra.yaml` tạo, chỉ cho `ecs-tasks.amazonaws.com` assume. Quyền tối thiểu: kéo image từ đúng ECR repository của stack, ghi log vào log group của stack, và `secretsmanager:GetSecretValue` trên đúng ARN secret của lab. Role này khác hẳn IAM user dùng để deploy.
- **Đường request:** máy học viên (IP `/32` = `STUDENT_CIDR`) → HTTP cổng 8080 → Security Group (chỉ mở TCP 8080 cho đúng IP đó) → public IP của ENI gắn với task Fargate (subnet public trong VPC của lab) → container `app` (uvicorn). Container tạo `request_id`, gọi Gemini qua HTTPS (egress 443 qua Internet Gateway), ghi log `chat_ok` ra CloudWatch, trả JSON về client.
- **Cách runtime nhận key:** key Gemini nằm trong secret do học viên tự tạo (`./aws/lab.sh create-secret` → `day16/day16-2a202603980/llm-api-key/gemini`). Task definition khai báo `Secrets: LLM_API_KEY ← <ARN secret>`. Khi khởi động task, ECS dùng execution role đọc secret và inject vào biến môi trường `LLM_API_KEY` của container. Key không nằm trong Dockerfile, image, hay Git.

Chi tiết kỹ thuật kiểm chứng từ `aws/infra.yaml` và `app/Dockerfile`:

| Điểm | Ý nghĩa |
| --- | --- |
| Task definition chỉ có `ExecutionRoleArn`, **không có `TaskRoleArn`** | Execution role chỉ được ECS agent dùng lúc khởi động (kéo image, đọc secret, ghi log). Code trong container không có credential AWS nào, nên nếu app bị chiếm quyền cũng không gọi được AWS API. |
| Policy `ReadChatbotKey` có `Resource: !Ref KeyArn` | Runtime chỉ đọc được đúng 1 secret của lab, không đọc được secret khác trong account. |
| Security Group: ingress TCP 8080 từ `STUDENT_CIDR` (/32), egress chỉ TCP 443 | Người ngoài không gọi được endpoint. Container chỉ ra ngoài được qua HTTPS (tới Gemini, ECR, Secrets Manager, CloudWatch). |
| Image tham chiếu `RepositoryUri@sha256:...`, ECR `ImageTagMutability: IMMUTABLE` | Tag không bị ghi đè. Task luôn chạy đúng bản build đã kiểm chứng. |
| Container chạy `USER 10001:10001` | Không chạy bằng root. |
| Container `HealthCheck` gọi `/healthz`, service có `DeploymentCircuitBreaker` (`Rollback: true`), `MinimumHealthyPercent: 100` | Rolling update chỉ thay task cũ khi task mới đã healthy. Deploy lỗi thì ECS tự quay về revision trước. |
| Log group `/ecs/day16-2a202603980`, `RetentionInDays: 3`, stream prefix `ecs` | Log `chat_ok` nằm ở stream `ecs/chatbot/<task-id>`. Log tự hết hạn, không tích chi phí. |

## Dọn tài nguyên

Dọn 2 lần: lần 1 sau khi lấy xong bằng chứng core, lần 2 sau phần L4 (xem mục dưới). Bằng chứng dưới đây là **lần dọn cuối cùng**.

Lệnh: `./aws/lab.sh destroy` với `LAB_NAME=day16-2a202603980`, `AWS_REGION=ap-southeast-1`:

```text
cleanup_ok lab=day16-2a202603980
```

Xóa secret tự tạo: `aws secretsmanager delete-secret --region ap-southeast-1 --secret-id "$AWS_LLM_SECRET_ARN"`

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-1:<ACCOUNT_ID>:secret:day16/day16-2a202603980/llm-api-key/gemini-<SUFFIX>",
    "Name": "day16/day16-2a202603980/llm-api-key/gemini",
    "DeletionDate": "2026-12-31T22:59:03.819000+07:00"
}
```

Lần dọn 1 cũng in `cleanup_ok lab=day16-2a202603980`, và `delete-secret` trả `DeletionDate: 2026-12-31T22:12:00.855000+07:00`. Để làm L4, secret được khôi phục bằng `aws secretsmanager restore-secret`, sau đó xóa lại như trên.

Kiểm tra lại sau lần dọn cuối:

```text
$ aws cloudformation describe-stacks --stack-name day16-2a202603980
An error occurred (ValidationError) ... Stack with id day16-2a202603980 does not exist
$ aws ecs describe-clusters --clusters day16-2a202603980 --query "clusters[].status"
INACTIVE
$ aws ecr describe-repositories --repository-names day16-2a202603980
An error occurred (RepositoryNotFoundException) ... does not exist
$ aws secretsmanager describe-secret --secret-id day16/day16-2a202603980/llm-api-key/gemini --query DeletedDate
2026-12-01T22:59:03.824000+07:00
$ aws logs describe-log-groups --log-group-name-prefix /ecs/day16        # (rỗng)
$ aws ec2 describe-vpcs --filters Name=tag:aws:cloudformation:stack-name,Values=day16-2a202603980   # (rỗng)
$ aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ... # không còn stack day16*
$ aws ssm describe-parameters --parameter-filters Key=Name,Option=BeginsWith,Values=/day16   # (rỗng)
$ aws ec2 describe-addresses                                                                  # (rỗng)
```

**Thu hồi secret dứt điểm.** `delete-secret` mặc định chỉ lên lịch xóa sau 30 ngày, trong thời gian đó secret vẫn còn và khôi phục được. Để thu hồi hẳn, xóa vĩnh viễn ngay cả secret của lab lẫn một secret cùng tên còn sót ở `us-east-1` (tạo ở lần thử đầu, trước khi chọn `ap-southeast-1`; `us-east-1` là region mặc định của `lab.sh` khi chưa đặt `AWS_REGION`):

```text
$ aws secretsmanager delete-secret --region ap-southeast-1 --secret-id day16/day16-2a202603980/llm-api-key/gemini --force-delete-without-recovery
{ "Name": "day16/day16-2a202603980/llm-api-key/gemini", "DeletionDate": "2026-12-01T23:14:29.009000+07:00", ... }
$ aws secretsmanager delete-secret --region us-east-1 --secret-id day16/day16-2a202603980/llm-api-key/gemini --force-delete-without-recovery
{ "Name": "day16/day16-2a202603980/llm-api-key/gemini", "DeletionDate": "2026-12-01T23:14:30.798000+07:00", ... }
$ aws secretsmanager describe-secret --region ap-southeast-1 --secret-id day16/day16-2a202603980/llm-api-key/gemini
An error occurred (ResourceNotFoundException) ... Secrets Manager can't find the specified secret.
```

**Quét toàn bộ 17 region đang bật của account** (`list-secrets --include-planned-deletion`, `cloudformation list-stacks`, `ecr describe-repositories`, `ecs list-clusters`, `logs describe-log-groups --log-group-name-prefix /ecs/day16`, `ssm describe-parameters /day16`): không còn secret, stack, ECR repo, ECS cluster, log group hay parameter nào của lab, kể cả secret đang chờ xóa.

## Phần tự chọn hoặc lỗi còn gặp

### L4 · Phát hành `v1 → v2 → v1` (rollback)

Chạy lại hạ tầng cùng `LAB_NAME`, model `gemini-3.5-flash-lite` (đổi trong `.env` vì `gemini-3.1-flash-lite` đang trả 503 quá tải; xem mục lỗi bên dưới). Mỗi bước: `./aws/lab.sh deploy <release>` → `./aws/lab.sh verify` → đối chiếu log.

| Bước | Lệnh | Task definition | Image digest | `DAY16_SMOKE` (`version` · `request_id`) | `chat_ok` trong CloudWatch |
| --- | --- | --- | --- | --- | --- |
| 1 | `deploy v1` | `:5` | `sha256:c161047641b0…8e9f47` | `v1` · `973c1afc42bb44209f98ff57d68a88eb` | `version=v1 latency_ms=3825 tool_calls=2` |
| 2 | `deploy v2` | `:6` | `sha256:c161047641b0…8e9f47` | `v2` · `5c3a13929bbc4a7baf7130464e7cd45e` | `version=v2 latency_ms=2672 tool_calls=1` |
| 3 | `deploy v1` (rollback) | `:7` | `sha256:c161047641b0…8e9f47` | `v1` · `3959737f8ce044289ec53fc64ff42f4d` | `version=v1 latency_ms=3388 tool_calls=2` |

Dòng xác nhận deploy:

```text
Deployed v1 (sha256:c161047641b0b85869d208c95d87cdd72e4f09e7ae9605e34d76fdf72a8e9f47). Run aws/lab.sh endpoint to get the task URL.
Deployed v2 (sha256:c161047641b0b85869d208c95d87cdd72e4f09e7ae9605e34d76fdf72a8e9f47). Run aws/lab.sh endpoint to get the task URL.
Deployed v1 (sha256:c161047641b0b85869d208c95d87cdd72e4f09e7ae9605e34d76fdf72a8e9f47). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả verify sau rollback (bước 3):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "3959737f8ce044289ec53fc64ff42f4d", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud bao gồm các bước chính sau:\n\n1. **Lưu trữ Image:** Đẩy Docker image của chatbot lên **ECR** (Elastic Container Registry).\n2. **Cấu hình Compute & Orchestration:** Sử dụng **ECS** (Elastic Container Service) để điều phối dịch vụ và **Fargate** để cung cấp hạ tầng máy chủ ảo (serverless compute) chạy container.\n3. **Quản lý Secret:** Cung cấp thông tin xác thực (credentials/API keys) khi container khởi động, đảm bảo không để lộ giá trị này trong image hoặc log của ứng dụng.\n4. **Theo dõi hệ thống:** Gửi nhật ký (logs) hoạt động của chatbot về **CloudWatch**."}
```

```text
ecs/chatbot/30067cf1e9944606b623dc379272e191  INFO:     chat_ok request_id=3959737f8ce044289ec53fc64ff42f4d version=v1 latency_ms=3388 tool_calls=2
```

Nhận xét:

- ECR chỉ có **một** image `sha256:c161047641b0…` mang cả 2 tag `v1,v2`. Code trong `app/` không đổi giữa 2 release, nên build `v2` ra đúng cùng nội dung. Release là cấu hình runtime (`APP_VERSION` trong task definition), không phải bản code mới. Mỗi lần deploy tạo một **task definition revision mới** (`:5 → :6 → :7`) trỏ vào image theo digest.
- Image dựng lại sau khi ECR repo đã bị xóa ở lần dọn 1 vẫn ra **đúng digest cũ** (`sha256:c161047641b0…`). Build tái lập được nên rollback bằng digest là chính xác: bước 3 chạy đúng byte-for-byte image đã kiểm chứng ở core.
- Rollback chỉ cần deploy lại release cũ. ECS rolling update thay task, `/version` trả về `v1`, và log `chat_ok` ghi `version=v1` cho request mới.
- Trước đó đã thử một lượt L4 với `gemini-3.1-flash-lite`: `v1` (`request_id=c9d9065e65464b2ebb4bce93b8cc67b5`) và `v2` (`request_id=679b496943aa47359b86186d16bd7d1b`) đều verify đạt và có `chat_ok`. Sau rollback, `/version` trả `{"version":"v1",...}` nhưng `/chat` báo 502 do Gemini 503, nên đổi model và chạy lại cả lượt như bảng trên.

### Lỗi gặp và cách xử lý

1. **`verify` trả `API verification failed (502).`** Log CloudWatch ghi `chat_failed request_id=... error_type=GoogleAPIError`. Gọi thẳng Gemini API thì nhận `503 UNAVAILABLE: This model is currently experiencing high demand`. Vậy là model `gemini-3.1-flash-lite` bị quá tải phía Google, không phải lỗi deploy hay lỗi key (`/healthz` và `/version` vẫn 200). Ở phần core, thử lại khi model hoạt động thì verify đạt. Ở phần L4, đổi sang `gemini-3.5-flash-lite` (kiểm tra model trả 200 trước) rồi deploy lại. App ghi lỗi provider thành `chat_failed` kèm `request_id` và trả 502, nên lỗi upstream truy được, không bị nuốt.
2. **`./aws/lab.sh logs` lỗi trên Git Bash** (`logGroupName failed to satisfy constraint`): MSYS tự đổi `/ecs/day16-...` thành đường dẫn Windows. Chỉ đặt `MSYS_NO_PATHCONV=1` cho lệnh `logs`. Không đặt cho `deploy`, vì `deploy` cần MSYS đổi đường dẫn khi truyền sang `python3`.
3. **Tạo stack mới bằng `./aws/lab.sh deploy` lỗi trên Git Bash** (`Unable to load paramfile file:///c/Users/...`). Tiền tố `file://` không được MSYS đổi đường dẫn, nên AWS CLI cho Windows không tìm thấy `/c/...`. Cách xử lý không sửa script của lab: chạy đúng lệnh `create-stack` như trong `apply_stack` (cùng tag `course=day16`, `day16_owner=<receipt>`, cùng tham số `StudentCidr`) với `--template-body file://$(cygpath -m aws/infra.yaml)`. Sau đó `./aws/lab.sh deploy` nhận stack có sẵn và cập nhật như bình thường (nhánh `cloudformation deploy --template-file` được MSYS đổi đường dẫn đúng).
