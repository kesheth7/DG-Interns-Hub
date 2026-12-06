# Week 7 - Burp Suite Web Application Testing & VAPT

## Overview
Complete Week 7 Cybersecurity Internship submission covering theoretical foundations (Q1–Q8), practical PortSwigger & TryHackMe labs (Labs 1–5), hands-on vulnerability assessment against OWASP Juice Shop (`http://127.0.0.1:3000`), formal VAPT reporting, and HTTP reference documentation.

## Folder Structure
```text
Week 7/
├── README.md
├── LinkedIn_Posts.md
├── Week_7_VAPT_Weekly_Report.pdf
├── Week_7_Weekly_Presentation.pptx
├── Notes/
│   ├── Q1_Intercepting_Proxy_and_HTTPS.docx
│   ├── Q2_Burp_Suite_Modules_and_Limits.docx
│   ├── Q3_HTTP_In_Depth.docx
│   ├── Q4_Recon_and_Application_Mapping.docx
│   ├── Q5_Directory_and_Endpoint_Discovery.docx
│   ├── Q6_Intruder_Attack_Types.docx
│   ├── Q7_Broken_Access_Control_IDOR_and_MITRE.docx
│   └── Q8_Anatomy_of_Professional_Finding.docx
├── Writeups/
│   ├── Lab1_Access_Control_Unprotected_Admin-v2.docx
│   ├── Lab2_Access_Control_IDOR_User_ID-v2.docx
│   ├── Lab3_File_Path_Traversal_Absolute_Bypass-v2.docx
│   ├── Lab4_OS_Command_Injection_Simple-v2.docx
│   └── Lab5_TryHackMe_Burp_Suite_Repeater.docx
├── Findings/
│   ├── Hands_On_Tasks_1_to_4.docx
│   └── Burp Screenshots/
│       ├── 01_Burp_HTTP_History_Initial.png
│       ├── 02_Burp_Proxy_Intercept.png
│       ├── 03_Burp_HTTP_History_Login_401.png
│       ├── 04_Burp_HTTP_History_Admin_Endpoints.png
│       ├── 05_Burp_Target_Site_Map.png
│       ├── 06_Burp_Repeater_SQLi_Bypass.png
│       ├── 07_Burp_Intruder_Error_Fuzzing.png
│       └── 08_ffuf_Directory_Discovery.png
├── VAPT Report/
│   ├── OWASP_Juice_Shop_VAPT_Report.pdf
│   └── OWASP_Juice_Shop_VAPT_Presentation.pptx
└── Cheat Sheet/
    └── HTTP_Headers_and_Status_Codes_Cheat_Sheet.docx
```

## Summary of Confirmed Vulnerabilities (OWASP Juice Shop)
- **VAPT-01 (Critical — CVSS 9.8):** SQL Injection Authentication Bypass (`POST /rest/user/login`) using `' OR 1=1--`, returning `HTTP 200 OK` and an Administrator JWT token.
- **VAPT-02 (High — CVSS 7.5):** Overly permissive wildcard CORS header (`Access-Control-Allow-Origin: *`) across REST API endpoints.
- **VAPT-03 (Medium — CVSS 5.3):** Improper error handling triggering `HTTP 500 Internal Server Error` stack trace leakage on single-quote input.
- **VAPT-04 (Medium — CVSS 5.3):** Exposed `/ftp` directory and Angular SPA soft-404 behavior identified during `ffuf` discovery.
- **VAPT-05 (Low — CVSS 3.1):** Information disclosure via custom `X-Recruiting` HTTP response header.
