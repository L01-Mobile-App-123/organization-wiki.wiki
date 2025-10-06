# 👥 User Flows

## 🧭 Flow 1: User Sign-Up
**Mục tiêu:** Người dùng mới tạo tài khoản nhanh chóng.

```mermaid
flowchart LR
A[Open App] --> B[Click Sign Up]
B --> C[Enter Email/Password]
C --> D[Verify Email]
D --> E[Access Dashboard]

**Mục tiêu:** Người dùng đăng bài trao đổi đồ.
```mermaid
flowchart LR
A[Dashboard] --> B[Click "Post Item"]
B --> C[Upload Images + Details]
C --> D[Confirm Post]
D --> E[Item Visible to Others]
