# Enterprise Application Examples

Documenting a **client/server Enterprise Application test in Microsoft Entra ID (Azure AD)**, a good approach is to describe both the identity architecture and the validation activities performed.

Based on internal Entra-related design and testing documents, server-side token validation and centralized authentication controls are considered the preferred model because trust decisions should occur on the API/server rather than on the client. citeturn1search20turn1search36

## 1. Objective

Validate that a client application can securely authenticate users through Microsoft Entra ID and access a protected server-side API using OAuth 2.0/OpenID Connect authentication.

## 2. Architecture

```text
+-------------------+
| Client Application|
| (Web/Mobile/App)  |
+---------+---------+
          |
          | Authentication Request
          v
+-------------------+
| Microsoft Entra ID|
+---------+---------+
          |
          | ID Token / Access Token
          v
+-------------------+
| Protected API     |
| Server Enterprise |
| Application       |
+---------+---------+
          |
          | Business Logic
          v
+-------------------+
| Backend Services  |
| Database          |
+-------------------+
```

## 3. Components Under Test

| Component | Purpose |
|------------|---------|
| Client Application Registration | User authentication |
| Server/API Application Registration | Resource/API protection |
| Enterprise Application (Service Principal) | Tenant representation |
| Entra ID | Identity Provider |
| Microsoft Graph Permissions | User information access |
| Access Tokens | API authorization |
| ID Tokens | User identity validation |

## 4. Test Environment

| Item | Value |
|--------|--------|
| Tenant | Test Entra Tenant |
| Authentication | OAuth 2.0 / OIDC |
| Client Type | Web/Mobile/Desktop |
| API Type | ASP.NET / Node.js / Java |
| Test Users | Standard User, Admin User |
| Conditional Access | Enabled where applicable |

Test tenants and cloud-only test users are commonly used when validating Entra-integrated applications. citeturn1search24turn1search52

# Authentication Test Cases

## TC-01 User Authentication

**Objective**

Verify user can authenticate through Entra ID.

**Steps**

1. Launch client application.
2. Select Sign In.
3. Redirect to Microsoft Entra login page.
4. Enter valid credentials.

**Expected Result**

- Authentication successful.
- ID Token issued.
- User returned to application.

## TC-02 Access Token Acquisition

**Objective**

Validate API access token is issued.

**Steps**

1. Authenticate user.
2. Request API scope.
3. Receive Access Token.

**Expected Result**

- Token contains:
  - issuer
  - audience
  - tenant ID
  - user claims

Token audience and claim validation are important authentication requirements. citeturn1search67

## TC-03 Server-Side Token Validation

**Objective**

Verify API validates access token.

**Steps**

1. Send token to API.
2. API validates:
   - signature
   - issuer
   - audience
   - expiration

**Expected Result**

- Valid token accepted.
- Invalid token rejected.

Internal technical guidance specifically notes that token validation should occur on the resource server/API and not be trusted on the client side. citeturn1search20turn1search36

## TC-04 Authorization

**Objective**

Verify role-based access control.

**Steps**

1. Login as standard user.
2. Attempt administrator action.

**Expected Result**

- Access denied.

3. Login as administrator.
4. Attempt same action.

**Expected Result**

- Access granted.

## TC-05 Tenant Validation

**Objective**

Verify only approved tenants can access the application.

**Steps**

1. Authenticate from approved tenant.
2. Authenticate from non-approved tenant.

**Expected Result**

- Approved tenant succeeds.
- Unauthorized tenant denied.

Several internal Entra designs include validating the tenant ID from the token against an approved tenant allow-list. citeturn1search23turn1search29

## TC-06 Conditional Access Validation

**Objective**

Verify Conditional Access policies apply correctly.

**Scenarios**

- Managed device
- Unmanaged device
- MFA required
- Geographic restriction

**Expected Result**

- Policy enforced appropriately.

# Security Testing

## Token Replay Test

Attempt to reuse a captured token.

**Expected**

- Request denied or token invalid.

## Expired Token Test

Use token after expiration.

**Expected**

- API returns 401 Unauthorized.

## Invalid Signature Test

Modify token payload.

**Expected**

- Validation failure.

## Scope Validation Test

Call API without required scope.

**Expected**

- 403 Forbidden.

# Test Results Summary

| Test Case | Status | Notes |
|------------|---------|---------|
| User Authentication | Pass | |
| Token Issuance | Pass | |
| Server Validation | Pass | |
| Authorization | Pass | |
| Conditional Access | Pass | |
| Tenant Restriction | Pass | |

# Key Validation Evidence

- Screenshots of successful login
- Enterprise Application configuration
- Application Registration configuration
- JWT token claims
- Server API logs
- Conditional Access results
- Sign-in logs from Entra ID

This format works well for architecture reviews, security reviews, SARC reviews, and operational handoff documents for Enterprise Applications in Entra ID. It also aligns with the client/server pattern you've been discussing recently around application registrations, enterprise apps, token issuance, and server-side validation. citeturn1search20turn1search29turn1search67
