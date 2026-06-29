# 🧱 1. Cài & chạy môi trường

## 1.1 Cài Docker

Cài Docker Desktop (Mac/Windows/Linux)

---

## 1.2 Start LocalStack bằng Docker Compose

```bash id="d1"
docker compose up -d
```

---

## 1.3 Kiểm tra container

```bash id="d2"
docker ps
```

---

# 🌐 2. Set environment (AWS fake config)

```bash id="d3"
export AWS_ENDPOINT_URL=http://localhost:4566
export AWS_DEFAULT_REGION=us-east-1
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
```

---

# ⚙️ 3. Base config AWS CLI (profile floci)

```bash id="d4"
aws configure --profile floci
```

Nhập:

```
AWS Access Key: test
AWS Secret Key: test
Region: us-east-1
Output: json
```

---

# 🪣 4. Tạo bucket

```bash id="d5"
aws s3 mb s3://floci-bucket \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

Kiểm tra:

```bash id="d6"
aws s3 ls \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# 📦 5. Upload file test

```bash id="d7"
echo "version 1" > file.txt
```

```bash id="d8"
aws s3 cp file.txt s3://floci-bucket/file.txt \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# 🔁 6. Bật Versioning

```bash id="d9"
aws s3api put-bucket-versioning \
  --bucket floci-bucket \
  --versioning-configuration Status=Enabled \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

Check:

```bash id="d10"
aws s3api get-bucket-versioning \
  --bucket floci-bucket \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# 🔄 7. Tạo nhiều version

```bash id="d11"
echo "version 2" > file.txt
aws s3 cp file.txt s3://floci-bucket/file.txt \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# 📜 8. List versions

```bash id="d12"
aws s3api list-object-versions \
  --bucket floci-bucket \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# ⏪ 9. Rollback

## Cách 1: lấy version cũ

```bash id="d13"
aws s3api get-object \
  --bucket floci-bucket \
  --key file.txt \
  --version-id <VERSION_ID> \
  file-old.txt \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

## Cách 2: overwrite lại (chuẩn DevOps)

```bash id="d14"
aws s3 cp file-old.txt s3://floci-bucket/file.txt \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# 🗑️ 10. Delete object (soft delete)

```bash id="d15"
aws s3 rm s3://floci-bucket/file.txt \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# ♻️ 11. Restore sau delete

```bash id="d16"
aws s3api list-object-versions \
  --bucket floci-bucket \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

Restore:

```bash id="d17"
aws s3api get-object \
  --bucket floci-bucket \
  --key file.txt \
  --version-id <OLD_VERSION> \
  file.txt \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

```bash id="d18"
aws s3 cp file.txt s3://floci-bucket/file.txt \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# 🧹 12. Cleanup

```bash id="d19"
aws s3 rm s3://floci-bucket --recursive \
  --endpoint-url=http://localhost:4566 \
  --profile floci

aws s3 rb s3://floci-bucket \
  --endpoint-url=http://localhost:4566 \
  --profile floci
```

---

# 🧠 Tóm tắt kiến trúc (rất quan trọng)

```text id="arch1"
Docker
  ↓
LocalStack (AWS giả lập)
  ↓
S3 API emulator
  ↓
File system trong container
  ↓
AWS CLI / SDK gọi qua port 4566
```

---
