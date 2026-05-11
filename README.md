# SS12 - Bai 4 Java Application

## Phan 1 - Phan tich

Spring Boot quan ly cau hinh mac dinh thong qua co che Externalized Configuration. Cac gia tri cau hinh duoc dua vao Spring Environment tu nhieu nguon nhu default properties, file `application.properties`, file YAML, bien moi truong, Java system properties va command-line arguments.

Spring Boot co thu tu uu tien ro rang cho cac `PropertySource`; nguon co do uu tien cao hon co the ghi de gia tri cua nguon truoc do. Vi vay, ta co the thay doi port va context-path bang file `application.properties` ma khong can sua ma nguon Java.

Danh sach cac cau hinh pho bien co the xem trong tai lieu chinh thuc Spring Boot tai muc Common Application Properties.

## Phan 2 - Thuc thi

File cau hinh: `src/main/resources/application.properties`

```properties
spring.application.name=SS12_bai4_java_application
server.port=8081
server.servlet.context-path=/api/v1
```

Sau khi chay ung dung, duong dan goc se la:

```text
http://localhost:8081/api/v1
```

Ghi chu: Du an can co web starter de Spring Boot khoi tao embedded server va lang nghe tren port cau hinh. Voi Spring Boot 4, du an nay su dung `spring-boot-starter-webmvc`.
