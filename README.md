# CPOAB – Cross-Portal OTP Authentication Bypass

## 1. Introduction

During my analysis of the Student Report Portal and Payment Portal, I noticed something unusual in the way both portals handled OTP-based authentication.

Although both portals serve different purposes, they follow similar authentication procedures and use the registered mobile numbers to deliver OTPs.

After observing their behaviour and comparing their authentication processes, I discovered that an OTP generated through the Payment Portal was also being accepted by the Student Report Portal.

This raised a security concern because an authentication code intended for one portal was also being accepted by another. I started investigating how the Student Report Portal handled authentication and what role the OTP played in accessing student reports.

The following sections explain my observations and the potential vulnerability identified during this investigation.

## 2. Initial Observations

I started by examining the working process of both portals individually.

### 2.1 Student Report Portal

The Student Report Portal uses OTP-based authentication to provide access to student academic reports.

During my observation, I found that:

- The OTP is always sent to the registered parent mobile number.
- The user needs to provide the student's registration number along with the OTP.
- The OTP consists of 8 digits.

### 2.2 Payment Portal

The Payment Portal also follows OTP-based authentication, but its behaviour is slightly different.

I observed that:

- The OTP can be sent to one or more registered mobile numbers.
- Depending on the registered details, the OTP may be received by the parent, the student, or both.
- The OTP also consists of 8 digits.

### 2.3 Important Observation

While comparing the authentication behaviour of both portals, I noticed that the OTP received through the Payment Portal could also be accepted by the Student Report Portal.

This was the first indication of a possible weakness in the way authentication was being handled between the two applications.

## 3. Understanding the Working of the Student Report Portal

To understand the issue more clearly, I started examining how the Student Report Portal identifies students and handles authentication.

Initially, the portal appeared to rely on the student's registration number, which was converted into Base64 format and used as a URL parameter.

### 3.1 Inputs Required

The portal generally requires two inputs:

| Input | Description | Format |
|---|---|---|
| Registration Number | Unique identification number of the student | 12 digits |
| OTP | Verification code sent to the registered parent mobile number | 8 digits |

### 3.2 Earlier URL Structure

From my observation, the earlier implementation followed a simple process:

1. The user enters the student's registration number.
2. The registration number is converted into Base64 format.
3. The encoded value is added to the report URL.
4. The portal uses this value to identify the corresponding student record.

**Earlier URL format:**

`http://115.241.194.20/sis/Examination/Reports/StudentSearchHTMLReport_student.aspx?R=<BASE64_ENCODED_REGISTRATION_NUMBER>`

Here, `R` represents the Base64-encoded registration number.

It is important to note that Base64 is only an encoding method and does not provide encryption or security by itself.

### 3.3 Updated URL Structure

Later, I noticed that the authentication mechanism had been updated.

Instead of relying only on the encoded registration number, the portal now appeared to require an additional parameter associated with the authentication process.

The updated URL structure was:

`http://115.241.194.20/sis/Examination/Reports/StudentSearchHTMLReport_student.aspx?R=<ENCODED_REGISTRATION_NUMBER>&optT=<AUTHENTICATION_TOKEN>`

The two parameters serve different purposes:

- `R`: Identifies the student through the encoded registration number.
- `optT`: Appears to represent an authentication-related token associated with the OTP verification process.

This change suggested that the portal had introduced an additional authentication check before providing access to student reports.

## 4. Identifying the Cross-Portal OTP Authentication Bypass

After understanding the authentication process of the Student Report Portal, I compared it with the Payment Portal.

This is where I identified the main security concern.

Even though the two portals have different functionalities and authentication entry points, an OTP generated through the Payment Portal was also accepted by the Student Report Portal.

In other words, the authentication code generated for one portal was not restricted to that portal alone.

This behaviour suggests that the backend authentication mechanism may not be properly distinguishing between OTPs generated for different applications.

### 4.1 What Could Be Causing This?

One possible explanation is that both portals rely on a shared backend authentication system or token-validation mechanism.

If the server validates an OTP without checking which portal generated it and what purpose it was intended for, the same authentication token could potentially be accepted across multiple applications.

This indicates a possible failure in maintaining separate authentication boundaries between the portals.

However, the exact backend implementation would need to be examined to confirm the underlying cause.

### 4.2 Why Is This a Security Concern?

The main purpose of OTP authentication is to ensure that only an authorized user can access a particular service.

When an OTP generated for one application is accepted by another application, that separation is weakened.

Depending on the server-side validation logic, this could potentially allow someone with access to a valid Payment Portal OTP to access student academic reports without completing the intended authentication process for the Student Report Portal.

This creates a risk of unauthorized access to student information.

## 5. Key Findings

During the investigation, I identified the following points:

1. **Cross-Portal OTP Acceptance:** An OTP generated through the Payment Portal was also accepted by the Student Report Portal.

2. **Authentication Isolation Issue:** The two portals may not be maintaining separate authentication boundaries.

3. **Token Validation Concern:** The server-side validation process may not be checking whether an OTP belongs to the portal requesting authentication.

4. **Potential Information Exposure:** The issue could allow unauthorized access to student academic reports.

## 6. Conclusion

The investigation revealed a potential security weakness in the OTP authentication mechanism used by the Student Report Portal and Payment Portal.

The most important finding was that an OTP generated through the Payment Portal could also be used by the Student Report Portal.

This behaviour indicates a possible Cross-Portal OTP Authentication Bypass, where authentication credentials intended for one application are accepted by another.

Although the exact reason behind this behaviour cannot be confirmed without examining the backend implementation, it raises an important concern regarding OTP validation and session management.

Both portals should be reviewed to ensure that authentication tokens are properly restricted to their intended applications and cannot be reused across different services.

## 7. Suggested Security Improvements

To prevent this type of issue, the following improvements should be considered:

1. **Portal-Specific OTPs:** An OTP generated for one portal should only be accepted by that particular portal.
2. **Purpose-Based Validation:** The server should verify the intended purpose of every authentication token.
3. **Independent Session Management:** Each portal should maintain its own authentication context.
4. **OTP Expiration:** OTPs should expire after a limited period.
5. **Single-Use OTPs:** Once an OTP is successfully verified, it should no longer be accepted.
6. **Server-Side Validation:** All authentication checks should be performed securely on the server.
7. **Authentication Logs:** The system should record OTP generation and verification attempts to identify unusual authentication behaviour.

---

**Final Observation:**

The main issue identified during this investigation is not simply the use of OTP authentication, but the possibility that the same authentication credential is being trusted across two different portals.

Proper isolation of authentication mechanisms is essential to ensure that access granted to one application does not unintentionally provide access to another.


**Takes a look at this URL for a better Understanding and accessing the student report(with-otp):**




https://cpoab-01.vercel.app/
**STAY TUNED FOR OTP LESS AUTHENTICATION BYPASS**
