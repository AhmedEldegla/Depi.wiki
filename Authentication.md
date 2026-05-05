# Authentication & Authorization

## Overview

The platform uses **JWT Bearer Token** authentication with ASP.NET Core Identity, featuring **refresh token rotation** for secure, long-lived sessions.

---

## Token Flow

```
┌──────────────┐                              ┌──────────────┐
│   Client     │                              │  API Server  │
│  (Frontend)  │                              │  (.NET 8)    │
└──────┬───────┘                              └──────┬───────┘
       │                                              │
       │  POST /api/auth/login {email, password}      │
       ├─────────────────────────────────────────────►│
       │                                              │ Validate credentials
       │                                              │ Generate AccessToken (15min)
       │                                              │ Generate RefreshToken (7day)
       │                                              │ Store refresh token in DB
       │◄── {accessToken, refreshToken, user} ────────┤
       │                                              │
       │  GET /api/projects (Authorization: Bearer)   │
       ├─────────────────────────────────────────────►│
       │                                              │ Validate JWT signature
       │                                              │ Check expiry
       │                                              │ Verify roles/claims
       │◄────── {projects} ───────────────────────────┤
       │                                              │
       │  (15 minutes later - access token expired)   │
       │  POST /api/auth/refresh {refreshToken}       │
       ├─────────────────────────────────────────────►│
       │                                              │ Validate refresh token
       │                                              │ Generate new tokens
       │                                              │ Invalidate old refresh token
       │◄── {newAccessToken, newRefreshToken} ────────┤
```

---

## JWT Configuration

### Token Settings (`appsettings.json`)

```json
{
  "Jwt": {
    "SecretKey": "your-32+char-secret-key-for-hmac-sha256",
    "Issuer": "DEPI.SmartFreelance",
    "Audience": "DEPI.SmartFreelance.API",
    "AccessTokenExpirationMinutes": 15,
    "RefreshTokenExpirationDays": 7
  }
}
```

| Setting | Production | Development | Purpose |
|---------|-----------|-------------|---------|
| Access Token | 15 minutes | 60 minutes | Short-lived for API calls |
| Refresh Token | 7 days | 30 days | Long-lived for re-authentication |
| Signature | HMAC-SHA256 | HMAC-SHA256 | Token integrity |

### JWT Claims Structure

```json
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",   // User ID (Guid)
  "email": "user@example.com",                       // Email
  "jti": "unique-token-id",                          // Unique Token ID
  "type": "1",                                       // UserType enum value
  "role": ["Freelancer"],                            // ASP.NET role claims
  "iss": "DEPI.SmartFreelance",                      // Issuer
  "aud": "DEPI.SmartFreelance.API",                  // Audience
  "exp": 1746207600,                                 // Expiry (unix)
  "iat": 1746206700                                  // Issued at (unix)
}
```

---

## Roles & Permission Matrix

### 6 System Roles

| # | Role | Enum Value | Created By | Type |
|---|------|-----------|------------|------|
| 1 | **Freelancer** | 1 | Self-registration | Default |
| 2 | **Client** | 2 | Self-registration | Default |
| 3 | **Admin** | 3 | Seed only | System |
| 4 | **Student** | 4 | Self-registration | Default |
| 5 | **HeadHunter** | 5 | Admin creates | Privileged |
| 6 | **Coach** | 6 | Admin creates | Privileged |

### Permission Matrix

| Action | Admin | Client | Freelancer | Student | HeadHunter | Coach |
|--------|:-----:|:------:|:----------:|:-------:|:----------:|:-----:|
| Create Projects | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Submit Proposals | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ |
| Accept Proposals | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Manage Contracts | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Create Reviews | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| Wallet Operations | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Create Guilds | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Toggle Featured | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Register Coaches | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Register HeadHunters | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Submit Talent | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| Coaching Sessions | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Promote Students | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Post Jobs | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Apply for Jobs | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ |
| Access AI Matching | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Messaging | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Access LMS | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Community Posts | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Student Onboarding | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |

---

## Identity System

### User Entity (`Domain.Entities.Identity.User`)

```csharp
public class User : IdentityUser<Guid>
{
    public string FirstName { get; private set; }
    public string LastName { get; private set; }
    public string FullName => $"{FirstName} {LastName}";
    public UserType UserType { get; private set; }
    public UserStatus Status { get; private set; }
    public Gender Gender { get; private set; }
    public DateTime? DateOfBirth { get; private set; }
    public int? CountryId { get; private set; }
    public bool IsIdentityVerified { get; private set; }
    public string? RefreshToken { get; private set; }
    public DateTime? RefreshTokenExpiry { get; private set; }
    
    // Soft delete
    public bool IsDeleted { get; private set; }
    public DateTime? DeletedAt { get; set; }
    public Guid? DeletedBy { get; set; }
}
```

### Password Policies

| Policy | Value |
|--------|-------|
| Minimum Length | 6 characters |
| Require Digit | True |
| Require Lowercase | True |
| Require Uppercase | True |
| Require Non-Alphanumeric | False |
| Required Unique Characters | 1 |
| Lockout Threshold | 5 failed attempts |
| Lockout Duration | 15 minutes |
| Require Unique Email | True |
| Require Confirmed Email | False |
| Require Confirmed Phone | False |

### User Statuses

| Status | Description |
|--------|-------------|
| **Pending** | New registration, awaiting identity verification |
| **Active** | Fully verified and operational |
| **Suspended** | Temporarily restricted (admin action) |
| **Banned** | Permanently blocked (refresh token invalidated) |
| **Deactivated** | Soft-deleted (can be reactivated) |

---

## Authorization Implementation

### Controller-Level

```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]  // All endpoints require authentication
public class ProposalsController : ControllerBase { ... }

[HttpPost]
[Authorize(Roles = "Admin,Client")]  // Specific roles
public async Task<IActionResult> Accept(...) { ... }
```

### User ID Extraction

```csharp
private Guid GetCurrentUserId()
{
    var subClaim = User.FindFirst("sub")?.Value
                ?? User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    
    return Guid.TryParse(subClaim, out var userId) ? userId : Guid.Empty;
}
```

---

## Security Features

| Feature | Implementation |
|---------|---------------|
| **JWT Signing** | HMAC-SHA256 with 32+ char secret key |
| **Token Validation** | ValidateIssuer, ValidateAudience, ValidateLifetime, ValidateIssuerSigningKey |
| **Clock Skew** | 5 minutes tolerance |
| **Refresh Token Rotation** | New refresh token on each refresh, old one invalidated |
| **Rate Limiting** | 100 requests/minute per client with queue of 10 |
| **CORS** | Configurable allowed origins, credentials support |
| **HTTPS** | Enforced via redirection |
| **Global Exception Handling** | Structured JSON errors, no stack traces in production |
| **Input Validation** | FluentValidation pipeline for all commands/queries |
| **Soft Delete** | Data never truly deleted via IsDeleted flag |
| **Audit Trail** | CreatedBy, UpdatedBy, DeletedBy on auditable entities |

---

## Token Service (`Infrastructure.Services.TokenService`)

```csharp
public interface ITokenService
{
    string GenerateAccessToken(Guid userId, string email, string userType);
    string GenerateRefreshToken();
    (Guid UserId, string Email, string UserType)? ValidateAccessToken(string token);
    Guid? ValidateRefreshToken(string token);
    DateTime? GetRefreshTokenExpiry(string token);
}
```

### Implementation Details

| Method | Algorithm | Entropy | Expiry |
|--------|-----------|---------|--------|
| `GenerateAccessToken` | JWT with HMAC-SHA256 | — | Configurable (15min prod) |
| `GenerateRefreshToken` | `RandomNumberGenerator.GetBytes(64)` → Base64 | 512 bits | Configurable (7d prod) |
| `ValidateAccessToken` | `JwtSecurityTokenHandler.ValidateToken` | — | Checks all parameters |
| `ValidateRefreshToken` | Same JWT validation | — | Returns UserId |
