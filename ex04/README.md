# Bài 4. Kết nối Spring Boot và Prometheus bằng Docker Compose

Trong thư mục ex04, dùng JDK 17 để đóng gói ứng dụng giỏ hàng đã tích hợp Actuator. Dockerfile đưa JAR vào image chạy bằng tài khoản không đặc quyền.

```bash
./gradlew bootJar
docker compose up -d --build
docker compose ps
curl -fsS http://127.0.0.1:9090/api/v1/targets
```

Compose tạo mạng mặc định và DNS cho hai service. Prometheus gọi `http://ecommerce-api:8080/actuator/prometheus` trong mạng này. API không publish cổng. Chỉ máy chạy Docker truy cập được [giao diện Prometheus](http://127.0.0.1:9090/targets) qua cổng 9090. Kiểm tra `up{job="backend"}` bằng 1 sau khi JVM khởi động.

## Nạp lại khi thay đổi cấu hình

Bind mount `./prometheus.yml:/etc/prometheus/prometheus.yml:ro` cho phép container đọc file từ host. Phiên bản và các cờ trong bài không tự động nạp lại khi nội dung thay đổi. Sau khi sửa, kiểm tra file mà container đang thấy rồi gọi API đã bật bằng `--web.enable-lifecycle`.

```bash
docker compose exec prometheus cat /etc/prometheus/prometheus.yml
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml &&
  curl -fsS -X POST -w 'HTTP %{http_code}\n' http://127.0.0.1:9090/-/reload
curl -fsS http://127.0.0.1:9090/metrics | grep '^prometheus_config_last_reload_success'
```

HTTP 200 và `prometheus_config_last_reload_successful 1` xác nhận thành công. Nếu trình soạn thảo thay cả file bằng thao tác đổi tên, bind mount có thể vẫn trỏ vào inode cũ. Khi đó dùng `docker compose up -d --force-recreate prometheus` để gắn lại file. Không công khai API lifecycle vì nó còn cho phép dừng Prometheus. Khi hoàn tất, chạy `docker compose down`.

Kết quả chạy trong lab Ubuntu 24.04 với Docker-in-Docker nằm ở [run-output.txt](run-output.txt).

![Kết quả kiểm thử](reload.png)
