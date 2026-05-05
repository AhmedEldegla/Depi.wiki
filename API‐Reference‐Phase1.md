# 🟢 Phase 1 API — Auth + Marketplace

> **Base URL:** `http://depiplatform.runasp.net/api`  
> **Swagger UI:** `http://depiplatform.runasp.net/swagger/index.html`  
> **Content-Type:** `application/json`  
> **Auth:** `Authorization: Bearer <token>`

---

## 🔐 Quick Start

### 1. Get a Token

```bash
curl -X POST http://depiplatform.runasp.net/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ahmed@depismart.com","password":"Ahmed@123"}'
```

```json
// Response 200
{
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "base64string...",
  "expiresAt": "2026-05-02T19:15:00Z",
  "user": {
    "id": "d01ca4b9-...",
    "email": "ahmed@depismart.com",
    "firstName": "Ahmed",
    "lastName": "Mohamed",
    "fullName": "Ahmed Mohamed",
    "userType": 2,
    "status": 2,
    "gender": 1,
    "isIdentityVerified": false,
    "isEmailVerified": false,
    "isPhoneVerified": false,
    "roles": ["Client"]
  }
}
```

### 2. Use the Token — Add to Every Request

```
Authorization: Bearer eyJhbGciOi...
```

### 3. Refresh When Expired (15 min)

```bash
curl -X POST http://depiplatform.runasp.net/api/auth/refresh \
  -d '{"refreshToken":"base64string..."}'
```

---

## 📖 Enums

### UserType
| Value | Name |
|-------|------|
| 1 | Freelancer |
| 2 | Client |
| 3 | Admin |
| 4 | Student |
| 5 | HeadHunter |
| 6 | Coach |

### UserStatus
| Value | Name |
|-------|------|
| 1 | Pending |
| 2 | Active |
| 3 | Suspended |
| 4 | Banned |
| 5 | Deactivated |

### Gender
| Value | Name |
|-------|------|
| 0 | NotSpecified |
| 1 | Male |
| 2 | Female |

### ProjectStatus
| Value | Name |
|-------|------|
| 1 | Draft |
| 2 | Open |
| 3 | InProgress |
| 4 | Completed |
| 5 | Cancelled |

### ProjectType
| Value | Name |
|-------|------|
| 1 | FixedPrice |
| 2 | Hourly |

### ProposalStatus
| Value | Name |
|-------|------|
| 1 | Pending |
| 2 | Accepted |
| 3 | Rejected |
| 4 | Withdrawn |

### ContractStatus
| Value | Name |
|-------|------|
| 1 | Pending |
| 2 | Active |
| 3 | Paused |
| 4 | Completed |
| 5 | Disputed |
| 6 | Cancelled |

### MilestoneStatus
| Value | Name |
|-------|------|
| 1 | Pending |
| 2 | InProgress |
| 3 | Completed |
| 4 | Cancelled |

### ReviewType
| Value | Name |
|-------|------|
| 1 | FreelancerToClient |
| 2 | ClientToFreelancer |
| 3 | FreelancerToFreelancer |
| 4 | ClientToClient |

### MediaType
| Value | Name |
|-------|------|
| 0 | Avatar |
| 1 | Cover |
| 2 | Portfolio |
| 3 | Document |
| 4 | ProjectAttachment |
| 5 | ContractAttachment |
| 6 | MessageAttachment |

### DocumentType (Verification)
| Value | Name |
|-------|------|
| 1 | NationalID |
| 2 | Passport |
| 3 | DriversLicense |
| 4 | ResidencePermit |

### VerificationStatus
| Value | Name |
|-------|------|
| 1 | Pending |
| 2 | Approved |
| 3 | Rejected |

---

## 1. Auth — `api/auth`

### `POST api/auth/register` 🔓

```json
// Request
{
  "email": "user@example.com",
  "password": "Password123",
  "firstName": "Ahmed",
  "lastName": "Mohamed",
  "userType": 1,
  "gender": 1,
  "dateOfBirth": "1995-06-15",
  "phoneNumber": "+201234567890",
  "countryId": 1
}
```
```json
// Response 201 — full AuthResponse
```

### `POST api/auth/login` 🔓

```json
// Request
{ "email": "ahmed@depismart.com", "password": "Ahmed@123" }
```
```json
// Response 200 — full AuthResponse
```

### `POST api/auth/refresh` 🔓

```json
// Request
{ "refreshToken": "base64string..." }
```
```json
// Response 200 — new AuthResponse
```

### `POST api/auth/logout` 🔒

No body. Returns `204 No Content`.

### `GET api/auth/me` 🔒

Returns `UserResponse`.

### `POST api/auth/forgot-password` 🔓
```json
// Request
{ "email": "user@example.com" }
// Response 200
{ "message": "إذا كان البريد مسجلاً، تم إرسال رابط إعادة التعيين" }
```

### `POST api/auth/reset-password` 🔓
```json
// Request
{ "email": "user@example.com", "token": "CfDJ8K...", "newPassword": "NewPass123" }
// Response 200
{ "message": "تم إعادة تعيين كلمة المرور بنجاح" }
```

### `POST api/auth/change-password` 🔒
```json
// Request
{ "currentPassword": "OldPass123", "newPassword": "NewPass456" }
// Response 200
{ "message": "تم تغيير كلمة المرور بنجاح" }
```

---

## 2. Identity Verification — `api/verifications`

### `POST api/verifications/submit` 🔒
```json
// Request
{
  "documentType": 1,
  "documentImageUrl": "https://storage/passport.jpg",
  "selfieImageUrl": "https://storage/selfie.jpg"
}
```
```json
// Response 201
{
  "id": "guid",
  "userId": "guid",
  "userName": "Ahmed Mohamed",
  "documentType": 1,
  "documentTypeName": "بطاقة هوية وطنية",
  "documentImageUrl": "https://storage/passport.jpg",
  "selfieImageUrl": "https://storage/selfie.jpg",
  "status": 1,
  "statusName": "قيد المراجعة",
  "rejectionReason": null,
  "submittedAt": "2026-05-02T18:00:00Z",
  "reviewedAt": null,
  "reviewedBy": null
}
```

### `GET api/verifications/my` 🔒
Returns list of all verifications for current user.

### `GET api/verifications/pending` 🔒 Admin
Returns all pending verifications.

### `POST api/verifications/{id}/approve` 🔒 Admin
Approves verification. User becomes `isIdentityVerified: true`.

### `POST api/verifications/{id}/reject` 🔒 Admin
```json
// Request
{ "rejectionReason": "الصورة غير واضحة" }
```

---

## 3. Profiles — `api/profiles`

### `POST api/profiles` 🔒 (Freelancer, Student, Coach, HeadHunter)
```json
// Request
{
  "displayName": "Ahmed Mohamed",
  "title": "Senior Developer",
  "bio": "5 years experience in web development",
  "hourlyRate": 50,
  "currencyId": "guid"
}
```
```json
// Response 201 — UserProfileResponse
{
  "id": "guid",
  "userId": "guid",
  "displayName": "Ahmed Mohamed",
  "title": "Senior Developer",
  "bio": "...",
  "hourlyRate": 50,
  "currencyCode": "USD",
  "isAvailable": true,
  "responseTime": 0,
  "completedProjects": 0,
  "countryId": null,
  "countryName": null,
  "linkedInUrl": null,
  "portfolioUrl": null,
  "githubUrl": null,
  "websiteUrl": null,
  "gender": 1,
  "birthDate": null,
  "phoneNumber": null,
  "address": null,
  "createdAt": "2026-05-02T18:00:00Z"
}
```

### `GET api/profiles/me` 🔒

### `GET api/profiles/available?search=react&page=1&pageSize=20` 🔓

### `PUT api/profiles/me` 🔒 (Profile roles)
```json
// Request
{
  "displayName": "Ahmed M.",
  "title": "Lead Developer",
  "bio": "Updated bio...",
  "hourlyRate": 75,
  "countryId": "guid",
  "linkedInUrl": "https://linkedin.com/in/...",
  "portfolioUrl": null,
  "githubUrl": "https://github.com/...",
  "websiteUrl": "https://myportfolio.com",
  "gender": 1,
  "birthDate": "1995-06-15",
  "phoneNumber": "+201234567890",
  "address": "Cairo, Egypt"
}
```

### `PUT api/profiles/me/availability` 🔒 (Freelancer)
```json
// Request
{ "isAvailable": false }
```

---

## 4. Skills — `api/skills`

### `GET api/skills?isActive=true` 🔓

```json
// Response 200
[
  {
    "id": "guid",
    "name": "تطوير الويب",
    "nameEn": "Web Development",
    "description": null,
    "isVerified": true,
    "isActive": true,
    "displayOrder": 1,
    "createdAt": "2026-01-01T00:00:00Z"
  }
]
```

### `POST api/skills` 🔒 Admin
```json
// Request
{
  "name": "Blockchain",
  "nameEn": "Blockchain",
  "description": "Smart contracts...",
  "isVerified": true,
  "displayOrder": 20
}
```

### `PUT api/skills/{id}` 🔒 Admin
```json
// Request
{
  "name": "Blockchain Dev",
  "nameEn": "Blockchain Development",
  "description": "Updated...",
  "isVerified": true,
  "isActive": true,
  "displayOrder": 15
}
```

---

## 5. Media — `api/media`

### `POST api/media/upload` 🔒
```json
// Request
{
  "fileName": "profile.jpg",
  "originalName": "my-photo.jpg",
  "filePath": "/uploads/profile.jpg",
  "fileSize": 204800,
  "mimeType": "image/jpeg",
  "type": 0,
  "description": "Profile picture"
}
```
```json
// Response 201
{
  "id": "guid",
  "fileName": "profile.jpg",
  "originalName": "my-photo.jpg",
  "filePath": "/uploads/profile.jpg",
  "fileExtension": ".jpg",
  "fileSize": 204800,
  "mimeType": "image/jpeg",
  "type": 0,
  "ownerId": "guid",
  "description": "Profile picture",
  "isActive": true,
  "createdAt": "2026-05-02T18:00:00Z"
}
```

### `GET api/media/my-files?type=0` 🔒

### `GET api/media/avatar` 🔒

### `DELETE api/media/{id}` 🔒

---

## 6. Projects — `api/projects`

### `GET api/projects` 🔓
| Query | Type | Default | Description |
|-------|------|---------|-------------|
| `status` | `int?` | — | 1=Draft, 2=Open, 3=InProgress, 4=Completed, 5=Cancelled |
| `type` | `int?` | — | 1=FixedPrice, 2=Hourly |
| `category` | `Guid?` | — | Category ID |
| `level` | `int?` | — | 1=Beginner, 2=Intermediate, 3=Expert |
| `minBudget` | `decimal?` | — | Minimum budget |
| `maxBudget` | `decimal?` | — | Maximum budget |
| `searchTerm` | `string?` | — | Search in title/description |
| `page` | `int` | 1 | Page number |
| `pageSize` | `int` | 20 | Items per page |

```json
// Response 200
{
  "projects": [
    {
      "id": "guid",
      "ownerId": "guid",
      "ownerName": "Ahmed",
      "categoryId": "guid",
      "categoryName": "Web",
      "title": "Build E-Commerce Website",
      "description": "Full-featured platform...",
      "type": 1,
      "status": 2,
      "budgetMin": 5000,
      "budgetMax": 10000,
      "fixedPrice": null,
      "estimatedHours": null,
      "requiredLevel": 2,
      "deadline": "2026-08-01T00:00:00Z",
      "skills": "C#,React,SQL",
      "isFeatured": false,
      "isUrgent": false,
      "isNda": false,
      "viewsCount": 45,
      "proposalsCount": 12,
      "assignedFreelancerId": null,
      "assignedFreelancerName": null,
      "startedAt": null,
      "completedAt": null,
      "finalPrice": null,
      "createdAt": "2026-04-15T10:00:00Z"
    }
  ],
  "totalCount": 150,
  "page": 1,
  "pageSize": 20,
  "totalPages": 8
}
```

### `GET api/projects/my-projects` 🔒 (Admin, Client, Freelancer)
Same filters as above, returns only current user's projects.

### `GET api/projects/{id}` 🔓
Returns single project full details.

### `POST api/projects` 🔒 (Admin, Client)
```json
// Request
{
  "title": "Build E-Commerce Website",
  "description": "Need a full-featured e-commerce platform...",
  "type": 1,
  "budgetMin": 5000,
  "budgetMax": 10000,
  "fixedPrice": null,
  "estimatedDays": 45,
  "requiredLevel": 2,
  "deadline": "2026-08-01T00:00:00Z",
  "skills": "C#,React,SQL",
  "isNda": false,
  "categoryId": "guid"
}
```
```json
// Response 201 — ProjectResponse (status = 1 = Draft)
```

### `PUT api/projects/{id}` 🔒 (Admin, Client — Owner)
```json
// Request
{
  "title": "Updated Title",
  "description": "Updated description...",
  "budgetMin": 8000,
  "budgetMax": 15000,
  "estimatedDays": 60,
  "requiredLevel": 2,
  "deadline": "2026-09-01T00:00:00Z",
  "skills": "C#,React,SQL,Azure",
  "isNda": true
}
```
⚠️ **Note:** Handler pending — will be operational in next build.

### `POST api/projects/{id}/open` 🔒 (Admin, Client — Owner)
Changes status: Draft → Open. No body.

### `DELETE api/projects/{id}` 🔒 (Admin, Client — Owner)
Returns `204 No Content`.

---

## 7. Proposals — `api/proposals`

### `POST api/proposals` 🔒 (Admin, Freelancer, Student)
```json
// Request
{
  "projectId": "guid",
  "proposedAmount": 7500,
  "estimatedDays": 30,
  "coverLetter": "I have 5 years of experience in..."
}
```
```json
// Response 201
{
  "id": "guid",
  "projectId": "guid",
  "projectTitle": "Build E-Commerce",
  "freelancerId": "guid",
  "freelancerName": "Mohamed",
  "proposedAmount": 7500,
  "estimatedDays": 30,
  "coverLetter": "I have 5 years...",
  "status": 1,
  "rejectionReason": null,
  "acceptedAt": null,
  "createdAt": "2026-05-02T12:00:00Z"
}
```

### `POST api/proposals/{id}/accept` 🔒 (Admin, Client)
No body. Status → Accepted. Returns ProposalResponse.

### `POST api/proposals/{id}/reject` 🔒 (Admin, Client)
```json
// Request Body (raw string)
"Budget is too high for this scope"
```

### `POST api/proposals/{id}/withdraw` 🔒 (Admin, Freelancer, Student)
Returns `204 No Content`.

### `GET api/proposals/my-proposals` 🔒 (Admin, Freelancer, Student)

### `GET api/proposals/project/{projectId}` 🔒 (Admin, Client)
All proposals for a project (client view).

---

## 8. Contracts — `api/contracts`

### `POST api/contracts` 🔒 (Admin, Client)
```json
// Request
{
  "projectId": "guid",
  "totalAmount": 7500
}
```
```json
// Response 201
{
  "id": "guid",
  "projectId": "guid",
  "projectTitle": "Build E-Commerce",
  "clientId": "guid",
  "clientName": "Ahmed",
  "freelancerId": "guid",
  "freelancerName": "Mohamed",
  "totalAmount": 7500,
  "status": 1,
  "startedAt": null,
  "completedAt": null,
  "milestones": [],
  "createdAt": "2026-05-02T14:00:00Z"
}
```

### `GET api/contracts/{id}` 🔒
Returns contract with milestones array.

### `POST api/contracts/{id}/start` 🔒 (Admin, Client)
Status: Pending → Active

### `POST api/contracts/{id}/pause` 🔒 (Admin, Client)
Status: Active → Paused

### `POST api/contracts/{id}/complete` 🔒 (Admin, Client)
Status → Completed

### `POST api/contracts/{id}/milestones` 🔒 (Admin, Client)
```json
// Request
{
  "title": "Frontend Design",
  "description": "Complete the UI/UX design",
  "amount": 2500,
  "dueDate": "2026-06-15T00:00:00Z"
}
```
```json
// Response 201
{
  "id": "guid",
  "contractId": "guid",
  "title": "Frontend Design",
  "description": "Complete the UI/UX design",
  "amount": 2500,
  "status": 1,
  "startedAt": null,
  "dueDate": "2026-06-15T00:00:00Z",
  "completedAt": null,
  "deliverables": null,
  "createdAt": "2026-05-02T14:30:00Z"
}
```

### `POST api/contracts/{contractId}/milestones/{milestoneId}/complete` 🔒 (Admin, Client)
```json
// Request (optional body)
{ "deliverables": "Figma file + HTML/CSS prototype" }
```

### `GET api/contracts/my-contracts` 🔒

---

## 9. Reviews — `api/reviews`

### `POST api/reviews` 🔒 (Admin, Client, Freelancer)
```json
// Request
{
  "revieweeId": "guid",
  "rating": 5,
  "comment": "Excellent work, delivered on time and within budget!",
  "type": 2,
  "projectId": "guid",
  "contractId": "guid"
}
```

### `POST api/reviews/{id}/respond` 🔒 (Admin, Client, Freelancer, Coach)
```json
// Request
{ "response": "Thank you for the feedback! Looking forward to more projects." }
```

### `GET api/reviews/user/{userId}` 🔓
```json
// Response 200
{
  "reviews": [ { ... } ],
  "totalCount": 15,
  "averageRating": 4.7,
  "fiveStarsCount": 12,
  "fourStarsCount": 2,
  "threeStarsCount": 1,
  "twoStarsCount": 0,
  "oneStarCount": 0
}
```

### `GET api/reviews/me` 🔒

---

## ❌ Error Responses

```json
// 400
{ "error": "يجب توثيق هويتك قبل نشر المشروع" }

// 401
{ "error": "You are not authorized to perform this action" }

// 404
{ "error": "Project not found" }

// 500
{ "error": "An internal error occurred" }
```

---

## 📊 Summary

| # | Controller | Endpoints |
|---|-----------|:--------:|
| 1 | Auth | 8 |
| 2 | Verifications | 5 |
| 3 | Profiles | 5 |
| 4 | Skills | 3 |
| 5 | Media | 4 |
| 6 | Projects | 7 |
| 7 | Proposals | 6 |
| 8 | Contracts | 8 |
| 9 | Reviews | 4 |
| | **Total** | **50** |
