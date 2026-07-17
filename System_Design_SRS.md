# TÀI LIỆU ĐẶC TẢ HỆ THỐNG (SRS)
## DỰ ÁN: HỆ THỐNG QUẢN LÝ BỆNH VIỆN ĐA KHOA (SMART HOSPITAL)

---

### 1. GIỚI THIỆU CHUNG

**Mục tiêu hệ thống:**  
Smart Hospital là hệ thống phần mềm quản lý bệnh viện đa khoa nhằm số hóa và tự động hóa quy trình khám chữa bệnh. Hệ thống giúp giảm thiểu thời gian chờ đợi của bệnh nhân, tối ưu hóa công việc của bác sĩ và nâng cao hiệu quả quản lý của bệnh viện.

**Phạm vi hệ thống:**  
Hệ thống tập trung vào các phân hệ cốt lõi:
1. **Phân hệ Quản lý Lịch hẹn (Appointment Management):** Đặt, hủy, và theo dõi lịch khám.
2. **Phân hệ Quản lý Hồ sơ Bệnh án (Medical Record Management):** Lưu trữ, truy xuất và cập nhật tình trạng sức khỏe, đơn thuốc.
3. **Phân hệ Quản lý Thanh toán (Billing & Payment):** Tính toán chi phí, xử lý thanh toán và xuất hóa đơn.

---

### 2. ĐỐI TƯỢNG NGƯỜI DÙNG (ACTORS) VÀ USER STORIES

#### 2.1. Bệnh nhân (Patient)
- **Là một** Bệnh nhân, **tôi muốn** đăng ký tài khoản trực tuyến **để** không phải xếp hàng tại bệnh viện.
- **Là một** Bệnh nhân, **tôi muốn** đặt lịch hẹn với bác sĩ chuyên khoa **để** chủ động thời gian đi khám.
- **Là một** Bệnh nhân, **tôi muốn** xem hồ sơ bệnh án và đơn thuốc trực tuyến **để** dễ dàng theo dõi sức khỏe.
- **Là một** Bệnh nhân, **tôi muốn** thanh toán viện phí qua ví điện tử/thẻ ngân hàng **để** tiết kiệm thời gian.

#### 2.2. Bác sĩ (Doctor)
- **Là một** Bác sĩ, **tôi muốn** xem danh sách bệnh nhân đã đặt lịch trong ngày **để** chuẩn bị cho ca làm việc.
- **Là một** Bác sĩ, **tôi muốn** truy cập hồ sơ bệnh án của bệnh nhân trước khi khám **để** nắm rõ tiền sử bệnh lý.
- **Là một** Bác sĩ, **tôi muốn** cập nhật chẩn đoán và kê đơn thuốc trên hệ thống **để** lưu trữ số hóa thay vì viết tay.

#### 2.3. Nhân viên Lễ tân (Receptionist)
- **Là một** Lễ tân, **tôi muốn** check-in cho bệnh nhân khi họ đến viện **để** xác nhận lịch hẹn.
- **Là một** Lễ tân, **tôi muốn** hỗ trợ đặt lịch hẹn trực tiếp cho bệnh nhân không dùng smartphone **để** đảm bảo ai cũng được phục vụ.
- **Là một** Lễ tân, **tôi muốn** thu viện phí bằng tiền mặt và in biên lai **để** phục vụ các bệnh nhân trả tiền mặt.

#### 2.4. Quản trị viên (Admin)
- **Là một** Admin, **tôi muốn** quản lý tài khoản của tất cả người dùng (Thêm, sửa, xóa, phân quyền) **để** đảm bảo an ninh hệ thống.
- **Là một** Admin, **tôi muốn** quản lý danh sách khoa và bác sĩ **để** cập nhật thông tin nhân sự kịp thời.
- **Là một** Admin, **tôi muốn** xem báo cáo doanh thu và số lượng bệnh nhân **để** đánh giá hiệu quả hoạt động.

---

### 3. SƠ ĐỒ USE CASE (USE CASE DIAGRAM)

```mermaid
usecaseDiagram
    actor "Bệnh nhân" as Patient
    actor "Bác sĩ" as Doctor
    actor "Nhân viên Lễ tân" as Receptionist
    actor "Quản trị viên" as Admin

    package "Smart Hospital System" {
        usecase "Đăng ký/Đăng nhập" as UC1
        usecase "Đặt lịch hẹn" as UC2
        usecase "Xem lịch sử bệnh án" as UC3
        usecase "Thanh toán trực tuyến" as UC4
        
        usecase "Xem danh sách lịch hẹn" as UC5
        usecase "Cập nhật bệnh án & Kê đơn" as UC6
        
        usecase "Check-in bệnh nhân" as UC7
        usecase "Thu ngân (Tiền mặt)" as UC8
        usecase "Đặt lịch tại quầy" as UC9
        
        usecase "Quản lý người dùng" as UC10
        usecase "Quản lý bác sĩ & khoa" as UC11
        usecase "Xem báo cáo thống kê" as UC12
    }

    Patient --> UC1
    Patient --> UC2
    Patient --> UC3
    Patient --> UC4

    Doctor --> UC1
    Doctor --> UC5
    Doctor --> UC6
    Doctor --> UC3

    Receptionist --> UC1
    Receptionist --> UC7
    Receptionist --> UC8
    Receptionist --> UC9

    Admin --> UC1
    Admin --> UC10
    Admin --> UC11
    Admin --> UC12
```

---

### 4. SƠ ĐỒ THỰC THỂ - MỐI QUAN HỆ (ERD)

```mermaid
erDiagram
    USERS {
        int id PK
        string username
        string password
        string role "Patient, Doctor, Receptionist, Admin"
        string email
        string phone
    }

    PATIENTS {
        int patient_id PK
        int user_id FK
        string full_name
        date dob
        string gender
        string address
    }

    DOCTORS {
        int doctor_id PK
        int user_id FK
        string full_name
        string specialty
        string room_number
    }

    APPOINTMENTS {
        int appointment_id PK
        int patient_id FK
        int doctor_id FK
        datetime appointment_time
        string status "pending, confirmed, cancelled, completed"
        string reason
    }

    MEDICAL_RECORDS {
        int record_id PK
        int patient_id FK
        int doctor_id FK
        int appointment_id FK
        date visit_date
        string diagnosis
        string prescription
    }

    PAYMENTS {
        int payment_id PK
        int patient_id FK
        int appointment_id FK
        float amount
        string payment_method "cash, credit_card, e_wallet"
        string payment_status "pending, paid, refunded"
        datetime payment_date
    }

    USERS ||--o| PATIENTS : "is a"
    USERS ||--o| DOCTORS : "is a"
    PATIENTS ||--o{ APPOINTMENTS : "books"
    DOCTORS ||--o{ APPOINTMENTS : "receives"
    PATIENTS ||--o{ MEDICAL_RECORDS : "has"
    DOCTORS ||--o{ MEDICAL_RECORDS : "creates"
    APPOINTMENTS ||--|| MEDICAL_RECORDS : "results in"
    APPOINTMENTS ||--|| PAYMENTS : "generates"
    PATIENTS ||--o{ PAYMENTS : "makes"
```
