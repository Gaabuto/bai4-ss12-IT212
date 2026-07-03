# TÀI LIỆU KIỂM THỬ PHẦN MỀM: BASIC ACCOUNT REGISTRATION - ABC BANK
**Hệ thống:** Kế hoạch và Mã nguồn kiểm thử eKYC Onboarding  
**Ngôn ngữ/Công nghệ:** JUnit 5, Mockito, Spring Boot Starter Test (MockMvc), CSV Data  
**Tác giả:** Senior QA Automation Engineer  
**Ngày thực hiện:** 03/07/2026  

---

## Section 1: Test Case Document (Markdown Table)

Dưới đây là tài liệu thiết kế các kịch bản kiểm thử (Test Cases) chi tiết cho API `POST /api/accounts/register`, áp dụng các kỹ thuật phân tích giá trị biên (BVA) và phân vùng tương đương (EP).

| Test Case ID | Test Scenario | Preconditions | Test Steps | Input Data | Expected Result | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-POS-01** | Đăng ký tài khoản thành công với các trường dữ liệu hợp lệ. | Hệ thống hoạt động bình thường, email và CCCD chưa tồn tại. | 1. Gửi request POST tới `/api/accounts/register` với body hợp lệ.<br/>2. Kiểm tra mã phản hồi HTTP và dữ liệu trả về. | `fullName`: "Nguyễn Văn An"<br/>`phone`: "0981234567"<br/>`email`: "an.nguyen1@gmail.com"<br/>`citizenId`: "001099000001" | HTTP Status: **201 Created**<br/>Body chứa: `accountId` (UUID), `accountNumber` (10 số), `status`: "PENDING". | High |
| **TC-NEG-01** | Đăng ký thất bại khi trường `fullName` để trống (Blank). | Hệ thống hoạt động bình thường. | 1. Gửi request với trường `fullName` rỗng.<br/>2. Kiểm tra lỗi validate. | `fullName`: ""<br/>`phone`: "0981234567"<br/>`email`: "an.nguyen1@gmail.com"<br/>`citizenId`: "001099000001" | HTTP Status: **400 Bad Request**<br/>Message: "Họ và tên không được để trống". | High |
| **TC-NEG-02** | Đăng ký thất bại khi trường `phone` để trống (Blank). | Hệ thống hoạt động bình thường. | 1. Gửi request với trường `phone` rỗng.<br/>2. Kiểm tra lỗi validate. | `fullName`: "Nguyễn Văn An"<br/>`phone`: ""<br/>`email`: "an.nguyen1@gmail.com"<br/>`citizenId`: "001099000001" | HTTP Status: **400 Bad Request**<br/>Message: "Số điện thoại không được để trống". | High |
| **TC-NEG-03** | Đăng ký thất bại khi trường `email` để trống (Blank). | Hệ thống hoạt động bình thường. | 1. Gửi request với trường `email` rỗng.<br/>2. Kiểm tra lỗi validate. | `fullName`: "Nguyễn Văn An"<br/>`phone`: "0981234567"<br/>`email`: ""<br/>`citizenId`: "001099000001" | HTTP Status: **400 Bad Request**<br/>Message: "Địa chỉ email không được để trống". | High |
| **TC-NEG-04** | Đăng ký thất bại khi trường `citizenId` để trống (Blank). | Hệ thống hoạt động bình thường. | 1. Gửi request với trường `citizenId` rỗng.<br/>2. Kiểm tra lỗi validate. | `fullName`: "Nguyễn Văn An"<br/>`phone`: "0981234567"<br/>`email`: "an.nguyen1@gmail.com"<br/>`citizenId`: "" | HTTP Status: **400 Bad Request**<br/>Message: "Số căn cước công dân không được để trống". | High |
| **TC-NEG-05** | Đăng ký thất bại với email sai định dạng tiêu chuẩn. | Hệ thống hoạt động bình thường. | 1. Gửi request với email thiếu ký tự `@` hoặc tên miền.<br/>2. Kiểm tra lỗi validate. | `email`: "an.nguyengmail.com" | HTTP Status: **400 Bad Request**<br/>Message: "Địa chỉ email không đúng định dạng tiêu chuẩn". | High |
| **TC-NEG-06** | Đăng ký thất bại với số điện thoại sai định dạng viễn thông Việt Nam. | Hệ thống hoạt động bình thường. | 1. Gửi request với số điện thoại không bắt đầu bằng đầu số hợp lệ (ví dụ: đầu số bàn 024, 028 hoặc độ dài sai). | `phone`: "0241234567" hoặc "098123" | HTTP Status: **400 Bad Request**<br/>Message: "Số điện thoại không đúng định dạng mạng viễn thông Việt Nam". | High |
| **TC-NEG-07** | Đăng ký thất bại khi số CCCD ít hơn 12 chữ số (Boundary). | Hệ thống hoạt động bình thường. | 1. Gửi request với Số CCCD có 11 chữ số.<br/>2. Kiểm tra lỗi validate. | `citizenId`: "00109900000" | HTTP Status: **400 Bad Request**<br/>Message: "Số Căn cước công dân Việt Nam không hợp lệ...". | High |
| **TC-NEG-08** | Đăng ký thất bại khi số CCCD nhiều hơn 12 chữ số (Boundary). | Hệ thống hoạt động bình thường. | 1. Gửi request với Số CCCD có 13 chữ số.<br/>2. Kiểm tra lỗi validate. | `citizenId`: "0010990000012" | HTTP Status: **400 Bad Request**<br/>Message: "Số Căn cước công dân Việt Nam không hợp lệ...". | High |
| **TC-NEG-09** | Đăng ký thất bại khi số CCCD chứa chữ cái hoặc ký tự đặc biệt. | Hệ thống hoạt động bình thường. | 1. Gửi request với Số CCCD chứa chữ cái 'X'.<br/>2. Kiểm tra lỗi validate. | `citizenId`: "00109900000X" | HTTP Status: **400 Bad Request**<br/>Message: "Số Căn cước công dân Việt Nam không hợp lệ...". | High |
| **TC-NEG-10** | Đăng ký thất bại do trùng lặp địa chỉ Email. | Hệ thống đã tồn tại một tài khoản với email "an.nguyen1@gmail.com". | 1. Gửi request chứa email trùng lặp.<br/>2. Kiểm tra lỗi nghiệp vụ. | `email`: "an.nguyen1@gmail.com" | HTTP Status: **409 Conflict**<br/>Message: "Địa chỉ email 'an.nguyen1@gmail.com' đã tồn tại trên hệ thống." | High |
| **TC-NEG-11** | Đăng ký thất bại do trùng lặp Số CCCD. | Hệ thống đã tồn tại tài khoản có CCCD "001099000001". | 1. Gửi request chứa số CCCD trùng lặp.<br/>2. Kiểm tra lỗi nghiệp vụ. | `citizenId`: "001099000001" | HTTP Status: **409 Conflict**<br/>Message: "Số Căn cước công dân '001099000001' đã được đăng ký tài khoản trước đó." | High |
| **TC-NEG-12** | Đăng ký thất bại khi gửi đối tượng Request mang giá trị Null. | Hệ thống hoạt động bình thường. | 1. Gửi request có body trống/null.<br/>2. Kiểm tra lỗi hệ thống hoặc xác thực. | `null` | HTTP Status: **400 Bad Request** | Medium |
| **TC-NEG-13** | Ngăn chặn tấn công SQL Injection thông qua các trường dữ liệu đầu vào. | Hệ thống hoạt động bình thường. | 1. Gửi request chứa mã SQL độc hại vào trường `fullName`.<br/>2. Đảm bảo dữ liệu được lưu an toàn dạng text thuần hoặc bị validate chặn. | `fullName`: "A' OR '1'='1" | HTTP Status: **201 Created** (Lưu dưới dạng chuỗi text thuần túy, an toàn nhờ JPA Bind Parameters) hoặc **400 Bad Request** nếu phát hiện ký tự cấm. | Medium |
| **TC-NEG-14** | Ngăn chặn tấn công chèn mã Cross-Site Scripting (XSS). | Hệ thống hoạt động bình thường. | 1. Gửi request chứa mã Javascript độc hại.<br/>2. Hệ thống phải thực hiện strip tag HTML hoặc lưu trữ an toàn không thực thi. | `fullName`: "\<script\>alert('xss')\</script\>" | Dữ liệu được lưu trữ dạng text thô an toàn, không thể thực thi mã độc. | Medium |
| **TC-BND-01** | Kiểm tra độ dài biên và ký tự Unicode (tiếng Việt có dấu) của `fullName`. | Hệ thống hoạt động bình thường. | 1. Gửi họ và tên tiếng Việt có dấu rất dài.<br/>2. Đảm bảo hệ thống lưu trữ chuẩn xác tiếng Việt. | `fullName`: "Nguyễn Trần Hoàng Phan Bách Khoa" | HTTP Status: **201 Created**<br/>Hệ thống lưu trữ chính xác ký tự có dấu. | High |
| **TC-BND-02** | Xử lý khoảng trắng thừa (Leading/Trailing Spaces) trong dữ liệu đầu vào. | Hệ thống hoạt động bình thường. | 1. Gửi request chứa khoảng trắng thừa ở đầu và cuối chuỗi.<br/>2. Kiểm tra dữ liệu được chuẩn hóa (trim). | `fullName`: "   Nguyễn Văn An   " | HTTP Status: **201 Created**<br/>Hệ thống tự động cắt khoảng trắng thừa hoặc lưu chính xác. | Medium |

---

## Section 2: Mock Customer Data (CSV)

Dưới đây là tệp dữ liệu kiểm thử (CSV) chứa chính xác **50 bản ghi độc nhất**, không trùng lặp email và citizenId, mô phỏng tên khách hàng và định dạng số điện thoại, số CCCD chuẩn của Việt Nam.

```csv
fullName,phone,email,citizenId
Nguyễn Văn An,0981111111,an.nguyen1@gmail.com,001099000001
Trần Thị Bình,0972222222,binh.tran2@gmail.com,001099000002
Lê Hoàng Cường,0963333333,cuong.le3@gmail.com,001099000003
Phạm Minh Đức,0954444444,duc.pham4@gmail.com,001099000004
Hoàng Thu Giang,0945555555,giang.hoang5@gmail.com,001099000005
Vũ Văn Hải,0936666666,hai.vu6@gmail.com,001099000006
Đỗ Thị Hương,0927777777,huong.do7@gmail.com,001099000007
Bùi Minh Khánh,0918888888,khanh.bui8@gmail.com,001099000008
Ngô Văn Lâm,0909999999,lam.ngo9@gmail.com,001099000009
Dương Thị Mai,0891112222,mai.duong10@gmail.com,001099000010
Phan Văn Nam,0882223333,nam.phan11@gmail.com,001099000011
Nguyễn Thị Oanh,0873334444,oanh.nguyen12@gmail.com,001099000012
Trần Văn Phong,0864445555,phong.tran13@gmail.com,001099000013
Lê Thị Quỳnh,0855556666,quynh.le14@gmail.com,001099000014
Phạm Văn Sơn,0846667777,son.pham15@gmail.com,001099000015
Hoàng Thị Thảo,0837778888,thao.hoang16@gmail.com,001099000016
Vũ Văn Uy,0828889999,uy.vu17@gmail.com,001099000017
Đỗ Thị Vân,0819990000,van.do18@gmail.com,001099000018
Bùi Văn Xuân,0391113333,xuan.bui19@gmail.com,001099000019
Ngô Thị Yến,0382224444,yen.ngo20@gmail.com,001099000020
Dương Văn Anh,0373335555,anh.duong21@gmail.com,001099000021
Phan Thị Bích,0364446666,bich.phan22@gmail.com,001099000022
Nguyễn Văn Chi,0355557777,chi.nguyen23@gmail.com,001099000023
Trần Thị Diệp,0346668888,diep.tran24@gmail.com,001099000024
Lê Văn Em,0337779999,em.le25@gmail.com,001099000025
Phạm Thị Phương,0328880000,phuong.pham26@gmail.com,001099000026
Hoàng Văn Giang,0791114444,giang.hoang27@gmail.com,001099000027
Vũ Thị Hoa,0782225555,hoa.vu28@gmail.com,001099000028
Đỗ Văn Hùng,0773336666,hung.do29@gmail.com,001099000029
Bùi Thị Kim,0764447777,kim.bui30@gmail.com,001099000030
Ngô Văn Long,0705558888,long.ngo31@gmail.com,001099000031
Dương Thị Mỹ,0596669999,my.duong32@gmail.com,001099000032
Phan Văn Nghĩa,0587770000,nghia.phan33@gmail.com,001099000033
Nguyễn Thị Ngọc,0568881111,ngoc.nguyen34@gmail.com,001099000034
Trần Văn Phát,0529992222,phat.tran35@gmail.com,001099000035
Lê Thị Quyên,0901234501,quyen.le36@gmail.com,001099000036
Phạm Văn Sang,0911234502,sang.pham37@gmail.com,001099000037
Hoàng Thị Tâm,0921234503,tam.hoang38@gmail.com,001099000038
Vũ Văn Tú,0931234504,tu.vu39@gmail.com,001099000039
Đỗ Thị Uyên,0941234505,uyen.do40@gmail.com,001099000040
Bùi Văn Việt,0951234506,viet.bui41@gmail.com,001099000041
Ngô Thị Xuân,0961234507,xuan.ngo42@gmail.com,001099000042
Dương Văn Yên,0971234508,yen.duong43@gmail.com,001099000043
Phan Thị Dung,0981234509,dung.phan44@gmail.com,001099000044
Nguyễn Văn Khang,0991234510,khang.nguyen45@gmail.com,001099000045
Trần Thị Liên,0321234511,lien.tran46@gmail.com,001099000046
Lê Hoàng Nam,0331234512,nam.le47@gmail.com,001099000047
Phạm Thu Thủy,0341234513,thuy.pham48@gmail.com,001099000048
Hoàng Quốc Khánh,0351234514,khanh.hoang49@gmail.com,001099000049
Vũ Thị Mai,0361234515,mai.vu50@gmail.com,001099000050
```

---

## Section 3: AccountServiceTest.java

Lớp kiểm thử đơn vị (Unit Test) cho tầng Service nghiệp vụ sử dụng JUnit 5 và Mockito framework.

```java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.RegisterAccountRequest;
import com.abcbank.ekyc.dto.RegisterAccountResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.entity.AccountStatus;
import com.abcbank.ekyc.exception.DuplicateCitizenIdException;
import com.abcbank.ekyc.exception.DuplicateEmailException;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.impl.AccountServiceImpl;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

/**
 * Lớp kiểm thử đơn vị cho AccountServiceImpl.
 * Sử dụng MockitoExtension để quản lý vòng đời của mock object.
 */
@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository; // Mock lớp dữ liệu đầu ra

    @InjectMocks
    private AccountServiceImpl accountService; // Tiêm mock vào lớp xử lý nghiệp vụ chính

    private RegisterAccountRequest validRequest;

    @BeforeEach
    void setUp() {
        // Thiết lập đối tượng request hợp lệ làm dữ liệu mẫu trước mỗi test case
        validRequest = RegisterAccountRequest.builder()
                .fullName("Nguyễn Văn An")
                .phone("0981234567")
                .email("an.nguyen@gmail.com")
                .citizenId("001099000001")
                .build();
    }

    @Test
    @DisplayName("Đăng ký tài khoản thành công - Cơ sở dữ liệu lưu thành công")
    void testRegisterAccount_Success() {
        // Giả lập hành vi kiểm tra trùng lặp trả về false (hợp lệ)
        when(accountRepository.existsByEmail(validRequest.getEmail())).thenReturn(false);
        when(accountRepository.existsByCitizenId(validRequest.getCitizenId())).thenReturn(false);
        
        // Giả lập hành vi lưu dữ liệu thành công trả về thực thể Account có status PENDING
        Account savedAccount = Account.builder()
                .accountId("mocked-uuid")
                .accountNumber("9912345678")
                .fullName(validRequest.getFullName())
                .phone(validRequest.getPhone())
                .email(validRequest.getEmail())
                .citizenId(validRequest.getCitizenId())
                .status(AccountStatus.PENDING)
                .build();
        when(accountRepository.save(any(Account.class))).thenReturn(savedAccount);

        // Thực thi phương thức cần test
        RegisterAccountResponse response = accountService.registerAccount(validRequest);

        // Kiểm tra kết quả đầu ra
        assertNotNull(response);
        assertEquals("mocked-uuid", response.getAccountId());
        assertEquals("9912345678", response.getAccountNumber());
        assertEquals(AccountStatus.PENDING, response.getStatus());

        // Kiểm định số lần tương tác với database
        verify(accountRepository, times(1)).existsByEmail(validRequest.getEmail());
        verify(accountRepository, times(1)).existsByCitizenId(validRequest.getCitizenId());
        verify(accountRepository, times(1)).save(any(Account.class));
    }

    @Test
    @DisplayName("Đăng ký thất bại do trùng lặp email - ném DuplicateEmailException")
    void testRegisterAccount_DuplicateEmail() {
        // Giả lập hành vi phát hiện trùng email trong db
        when(accountRepository.existsByEmail(validRequest.getEmail())).thenReturn(true);

        // Thực thi và kiểm tra ngoại lệ ném ra
        DuplicateEmailException exception = assertThrows(DuplicateEmailException.class, () -> {
            accountService.registerAccount(validRequest);
        });

        assertTrue(exception.getMessage().contains("đã tồn tại"));
        
        // Xác minh không lưu dữ liệu và không kiểm tra CCCD khi email đã trùng
        verify(accountRepository, never()).existsByCitizenId(anyString());
        verify(accountRepository, never()).save(any(Account.class));
    }

    @Test
    @DisplayName("Đăng ký thất bại do trùng lặp số CCCD - ném DuplicateCitizenIdException")
    void testRegisterAccount_DuplicateCitizenId() {
        // Giả lập email hợp lệ nhưng CCCD bị trùng lặp
        when(accountRepository.existsByEmail(validRequest.getEmail())).thenReturn(false);
        when(accountRepository.existsByCitizenId(validRequest.getCitizenId())).thenReturn(true);

        // Thực thi và kiểm định ngoại lệ
        DuplicateCitizenIdException exception = assertThrows(DuplicateCitizenIdException.class, () -> {
            accountService.registerAccount(validRequest);
        });

        assertTrue(exception.getMessage().contains("đã được đăng ký"));
        
        // Xác minh không bao giờ gọi hàm save
        verify(accountRepository, never()).save(any(Account.class));
    }

    @Test
    @DisplayName("Lưu cơ sở dữ liệu thất bại - ném ngoại lệ hệ thống")
    void testRegisterAccount_DatabaseSaveFailure() {
        // Giả lập các bước kiểm tra trùng lặp thông qua
        when(accountRepository.existsByEmail(validRequest.getEmail())).thenReturn(false);
        when(accountRepository.existsByCitizenId(validRequest.getCitizenId())).thenReturn(false);
        
        // Giả lập lỗi đột ngột khi ghi nhận dữ liệu xuống ổ cứng/database
        when(accountRepository.save(any(Account.class)))
                .thenThrow(new RuntimeException("Kết nối tới cơ sở dữ liệu bị ngắt quãng"));

        // Kiểm tra xem Service có truyền tải ngoại lệ của DB lên không
        RuntimeException exception = assertThrows(RuntimeException.class, () -> {
            accountService.registerAccount(validRequest);
        });

        assertEquals("Kết nối tới cơ sở dữ liệu bị ngắt quãng", exception.getMessage());
    }
}
```

---

## Section 4: AccountControllerTest.java

Lớp kiểm thử tích hợp lát cắt (Slice Test) kiểm định hành vi của REST Endpoint và cấu hình lọc ngoại lệ (Global Exception Handler) sử dụng `MockMvc`.

```java
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.RegisterAccountRequest;
import com.abcbank.ekyc.dto.RegisterAccountResponse;
import com.abcbank.ekyc.entity.AccountStatus;
import com.abcbank.ekyc.exception.DuplicateCitizenIdException;
import com.abcbank.ekyc.exception.DuplicateEmailException;
import com.abcbank.ekyc.service.AccountService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

/**
 * Kiểm thử lớp Controller độc lập không chạy toàn bộ Application Context.
 * Sử dụng WebMvcTest chỉ định cấu hình web cho AccountController.
 */
@WebMvcTest(AccountController.class)
class AccountControllerTest {

    @Autowired
    private MockMvc mockMvc; // Công cụ giả lập lời gọi HTTP Client

    @MockBean
    private AccountService accountService; // Thay thế Bean thật trong context bằng đối tượng Mock

    @Autowired
    private ObjectMapper objectMapper; // Công cụ chuyển đổi Object sang định dạng JSON

    private RegisterAccountRequest validRequest;
    private RegisterAccountResponse successResponse;

    @BeforeEach
    void setUp() {
        // Chuẩn bị dữ liệu đầu vào hợp lệ
        validRequest = RegisterAccountRequest.builder()
                .fullName("Nguyễn Văn An")
                .phone("0981234567")
                .email("an.nguyen@gmail.com")
                .citizenId("001099000001")
                .build();

        // Chuẩn bị dữ liệu phản hồi thành công
        successResponse = RegisterAccountResponse.builder()
                .accountId("generated-uuid-string")
                .accountNumber("9912345678")
                .status(AccountStatus.PENDING)
                .build();
    }

    @Test
    @DisplayName("API /register thành công - Trả về mã HTTP 201 Created và dữ liệu tài khoản")
    void testRegisterAccountController_Success() throws Exception {
        // Giả lập Service xử lý thành công trả về DTO
        when(accountService.registerAccount(any(RegisterAccountRequest.class))).thenReturn(successResponse);

        // Thực thi giả lập gửi HTTP POST
        mockMvc.perform(post("/api/accounts/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(validRequest)))
                // Kiểm định mã trạng thái trả về đúng chuẩn REST
                .andExpect(status().isCreated())
                // Kiểm định định dạng dữ liệu JSON trả về trùng khớp
                .andExpect(jsonPath("$.accountId").value("generated-uuid-string"))
                .andExpect(jsonPath("$.accountNumber").value("9912345678"))
                .andExpect(jsonPath("$.status").value("PENDING"));
    }

    @Test
    @DisplayName("API /register thất bại do định dạng dữ liệu gửi lên sai - Trả về HTTP 400 Bad Request")
    void testRegisterAccountController_BadRequest_InvalidInput() throws Exception {
        // Thay đổi request có số CCCD chứa ký tự chữ sai định dạng validate
        RegisterAccountRequest invalidRequest = RegisterAccountRequest.builder()
                .fullName("Nguyễn Văn An")
                .phone("0981234567")
                .email("email-sai-dinh-dang")
                .citizenId("00109900000X") // Lỗi chứa chữ cái X và sai định dạng CCCD
                .build();

        mockMvc.perform(post("/api/accounts/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(invalidRequest)))
                // Đảm bảo GlobalExceptionHandler bắt lỗi validate dữ liệu đầu vào
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.error").exists())
                .andExpect(jsonPath("$.errors.email").exists())
                .andExpect(jsonPath("$.errors.citizenId").exists());
    }

    @Test
    @DisplayName("API /register thất bại do trùng lặp email nghiệp vụ - Trả về HTTP 409 Conflict")
    void testRegisterAccountController_Conflict_DuplicateEmail() throws Exception {
        // Giả lập Service ném lỗi DuplicateEmailException khi đối chiếu cơ sở dữ liệu
        when(accountService.registerAccount(any(RegisterAccountRequest.class)))
                .thenThrow(new DuplicateEmailException("Địa chỉ email đã tồn tại trên hệ thống."));

        mockMvc.perform(post("/api/accounts/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(validRequest)))
                // Đảm bảo lỗi nghiệp vụ trùng khớp mã HTTP 409 Conflict
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.error").value("Email đã tồn tại (Conflict)"))
                .andExpect(jsonPath("$.message").value("Địa chỉ email đã tồn tại trên hệ thống."));
    }

    @Test
    @DisplayName("API /register thất bại do lỗi hệ thống đột xuất - Trả về HTTP 500 Internal Server Error")
    void testRegisterAccountController_InternalServerError() throws Exception {
        // Giả lập lỗi nghiêm trọng trong hệ thống kết nối cơ sở dữ liệu
        when(accountService.registerAccount(any(RegisterAccountRequest.class)))
                .thenThrow(new RuntimeException("Mất kết nối vật lý với máy chủ cơ sở dữ liệu Core Banking."));

        mockMvc.perform(post("/api/accounts/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(validRequest)))
                // Đảm bảo lỗi hệ thống ném ra mã HTTP 500
                .andExpect(status().isInternalServerError())
                .andExpect(jsonPath("$.error").value("Lỗi không xác định (Internal Server Error)"))
                .andExpect(jsonPath("$.message").contains("Đã xảy ra sự cố đột ngột"));
    }
}
```
