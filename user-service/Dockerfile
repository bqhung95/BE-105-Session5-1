# Sử dụng base image JRE 17 Alpine gọn nhẹ
FROM eclipse-temurin:21-jre-alpine

# Đặt thư mục làm việc mặc định
WORKDIR /app

# Sao chép file JAR đã build vào container với tên app.jar
COPY build/libs/*.jar app.jar

# Lệnh khởi chạy dạng Exec Form
ENTRYPOINT ["java", "-jar", "app.jar"]
