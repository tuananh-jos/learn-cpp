---
stepsCompleted:
  - step-01-init
  - step-02-discovery
  - step-02b-vision
  - step-02c-executive-summary
  - step-03-success
  - step-04-journeys
  - step-05-domain
  - step-06-innovation
  - step-07-project-type
  - step-08-scoping
  - step-09-functional
  - step-10-nonfunctional
  - step-11-polish
releaseMode: phased
inputDocuments:
  - "_bmad-output/planning-artifacts/product-brief.md"
  - "_bmad-output/planning-artifacts/product-brief-distillate.md"
documentCounts:
  briefCount: 1
  researchCount: 0
  brainstormingCount: 0
  projectDocsCount: 0
classification:
  projectType: developer_tool
  domain: fintech
  complexity: high
  projectContext: greenfield
workflowType: 'prd'
---

# Product Requirements Document - hello world c++

## Executive Summary

Lộ trình này là một chương trình đào tạo C++ Fundamentals cấp tốc, được cấu trúc theo hai giai đoạn chiến lược dành cho Administrator. Mục tiêu cốt lõi là xây dựng nền tảng kỹ thuật vững chãi về Modern C++ và hệ thống Windows SDK, giúp Administrator (một Senior Developer có nền tảng Java/C#/JS) có thể nhanh chóng tham gia bảo trì và phát triển SDK Samsung Pass trên Samsung Browser (Windows).

### What Makes This Special

Sự khác biệt của lộ trình này nằm ở phương pháp **"Ánh xạ tư duy" (Concept Mapping)**:
*   **Chuyển đổi trực tiếp:** So sánh cơ chế quản lý bộ nhớ tự động (Garbage Collection) của Java/C# với Smart Pointers và RAII trong C++.
*   **Thực chiến dự án:** Tích hợp trực tiếp việc học **CMake**, **Win32 API**, và **Native Messaging** ngay từ giai đoạn Fundamentals.
*   **Tối ưu cho Senior Dev:** Bỏ qua các lý thuyết nhập môn cơ bản, tập trung vào khả năng đọc hiểu, debug và bảo trì (maintenance-ready) mã nguồn thực tế.

## Project Classification

- **Project Type:** `developer_tool` (C++ SDK)
- **Domain:** `fintech` / `security` (Xác thực danh tính)
- **Complexity:** `high` (Yêu cầu cao về bảo mật, hiệu năng và tương tác hệ thống)
- **Project Context:** `greenfield` (Thiết lập mới lộ trình đào tạo cho dự án SDK hiện hữu)

## Success Criteria

### User Success (Administrator)
*   **Làm chủ bộ nhớ:** Áp dụng thành thạo Smart Pointers (`unique_ptr`, `shared_ptr`) và RAII để viết code an toàn, không rò rỉ bộ nhớ.
*   **Năng lực dự án:** Đọc hiểu cấu trúc file `CMakeLists.txt` của dự án và có thể tự thực hiện các thay đổi logic trong codebase của SDK thực tế.
*   **Sự tự tin:** Sẵn sàng nhận ticket đầu tiên và tham gia code review cùng team SDK sau 1-2 tuần.

### Measurable Outcomes
*   Hoàn thành **Mini-SDK prototype** mô phỏng tính năng xác thực challenge/response đơn giản.
*   Build thành công dự án mẫu sử dụng CMake và Windows SDK trên môi trường Antigravity.
*   Vượt qua ít nhất 3 bài tập thực hành về xử lý lỗi và quản lý tài nguyên hệ thống.

## Product Scope & Phasing

### Giai đoạn 1: C++ Fundamentals (Must-Have)
Tập trung xây dựng "gốc" kỹ thuật để đảm bảo code viết ra an toàn và đúng chuẩn Modern C++.
- **Modern Syntax:** Modern C++ (C++17), auto, lambda, constexpr.
- **Memory Management:** Stack/Heap, Smart Pointers, RAII.
- **STL Essentials:** Container (`vector`, `map`) và Algorithms.
- **OOP in C++:** Classes, Inheritance, Polymorphism & Safe Casting.

### Giai đoạn 2: Project-Specific Specialization (Should-Have)
Áp dụng nền tảng vào các công nghệ đặc thù của Samsung Pass SDK.
- **Build System:** Cấu hình CMake, quản lý liên kết thư viện (Linking).
- **Security APIs:** `webauthn.h`, Windows Hello Interop.
- **IPC:** Native Messaging protocol (JSON interop qua stdin/stdout).
- **Tooling:** Debugging chuyên sâu các tiến trình native trên Windows bằng Antigravity.

## User Journeys

### Hành trình 1: Từ "Managed" sang "Native" (Happy Path)
*   **Bối cảnh:** Administrator bắt đầu lộ trình với tâm thế lo lắng về việc quản lý bộ nhớ thủ công.
*   **Diễn biến:** Thông qua việc đối chiếu với Java/C#, Administrator nhận ra Smart Pointers giải quyết hầu hết các vấn đề về memory safety. Họ tự tay cấu hình project CMake đầu tiên và build thành công.
*   **Kết quả:** Administrator đọc code SDK thực tế và thấy quen thuộc, có thể tự sửa được một lỗi logic nhỏ.

### Hành trình 2: Xử lý lỗi hệ thống (Edge Case)
*   **Bối cảnh:** Administrator gặp lỗi link thư viện Windows SDK khó hiểu trong giai đoạn thực chiến.
*   **Diễn biến:** Sử dụng trình Debugger trên Antigravity để trace lỗi và phát hiện ra sự thiếu hụt trong cấu hình header path của CMake.
*   **Kết quả:** Việc giải quyết lỗi này giúp Administrator hiểu sâu về kiến trúc ứng dụng Windows bên dưới.

## Technical & Domain Requirements

### Compliance & Regulatory
- **FIDO2 / WebAuthn:** Hiểu cơ chế xác thực challenge/response.
- **Data Privacy:** Tuân thủ nguyên tắc không lưu trữ/truy cập trực tiếp dữ liệu sinh trắc học.

### Technical Constraints
- **Build System:** Sử dụng CMake 3.15+ cho toàn bộ dự án.
- **Secure Storage:** Tương tác với Windows TPM qua Key Storage Provider.
- **Integration:** Tuân thủ giao thức Native Messaging của Chromium (JSON interop).

### Risk Mitigation Strategy
- **Memory Safety:** Ưu tiên tuyệt đối Modern C++ để tránh lỗ hổng bảo mật.
- **Reliability:** Cơ chế Exception Handling phải bao phủ 100% các điểm giao tiếp hệ thống để tránh crash trình duyệt.

## Functional Requirements

### C++ Mastery (Phase 1)
- **FR1:** Administrator có thể sử dụng Modern C++ features để viết code sạch và tối ưu.
- **FR2:** Administrator có thể sử dụng `std::unique_ptr` và `std::shared_ptr` để quản lý tài nguyên tự động.
- **FR3:** Administrator có thể áp dụng RAII để quản lý tài nguyên hệ thống (handles, memory).
- **FR4:** Administrator có thể sử dụng STL containers (`vector`, `map`, `string`) hiệu quả.

### SDK Implementation (Phase 2)
- **FR5:** Administrator có thể cấu hình CMake để thêm source, include và link thư viện hệ thống.
- **FR6:** Administrator có thể gọi API từ `webauthn.h` để kích hoạt xác thực Windows Hello.
- **FR7:** Administrator có thể xử lý dữ liệu JSON cho Native Messaging host.
- **FR8:** Administrator có thể sử dụng Debugger để trace lỗi logic và lỗi bộ nhớ trên Windows.

## Non-Functional Requirements

### Security & Reliability
- **NFR1:** Không cho phép rò rỉ bộ nhớ (Memory Leak) hoặc rủi ro Buffer Overflow.
- **NFR2:** Dữ liệu nhạy cảm tuyệt đối không được ghi log ra file hoặc console.
- **NFR3:** Tỷ lệ crash-free tối thiểu 99.9% trong môi trường kiểm thử.

### Performance
- **NFR4:** Thời gian xử lý nội bộ của SDK phải dưới 200ms cho mỗi yêu cầu xác thực.
- **NFR5:** Mức chiếm dụng bộ nhớ duy trì dưới 50MB khi chạy nền.

### Integration
- **NFR6:** Tương thích hoàn toàn với giao thức Native Messaging của các trình duyệt nhân Chromium.
- **NFR7:** Hỗ trợ ổn định trên Windows 10 và Windows 11 có tích hợp Windows Hello.
