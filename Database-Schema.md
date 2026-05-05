# Database Schema

## Overview

- **RDBMS:** Microsoft SQL Server
- **ORM:** Entity Framework Core 8.0
- **Migration Tool:** EF Core CLI
- **Naming:** PascalCase tables, columns; GUID primary keys
- **FK Strategy:** All foreign keys use `DeleteBehavior.Restrict`
- **Identity Tables:** Custom renamed (not default `AspNet*` prefix)

---

## Entity Relationship Map

```
┌────────────────────────────────────────────────────────────────────┐
│                         IDENTITY LAYER                              │
│  Users ──┬── UserRoles ──── Roles                                   │
│          ├── UserClaims                                              │
│          ├── UserLogins                                              │
│          ├── UserSessions                                            │
│          └── RolePermissions ─── Permissions                         │
└────────────────────────────────────────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│   PROJECTS     │     │   PROFILES     │     │   WALLETS      │
│  Projects ───► Proposals             │     │  Wallets       │
│  Categories    │  Contracts ◄─ User  │     │  Transactions  │
│                │  Milestones         │     │  Escrows       │
│                │  Reviews            │     │  Connects      │
└───────────────┘     └───────────────┘     └───────────────┘
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│   COMMUNITY    │     │   LEARNING     │     │  RECRUITMENT   │
│  Posts         │     │  Courses       │     │  Jobs          │
│  Comments      │     │  Lessons       │     │  Categories    │
│  ForumThreads  │     │  Enrollments   │     │  Applications  │
│  Categories    │     │  LearningPaths │     └───────────────┘
└───────────────┘     └───────────────┘
```

---

## Complete Table Catalog (65 Tables)

### Identity & Auth (6 tables)

| Table | Primary Entity | Key Columns |
|-------|---------------|-------------|
| `Users` | `User : IdentityUser<Guid>` | Id (PK), Email, UserName, FirstName, LastName, UserType, Status, Gender, CountryId, RefreshToken, IsDeleted |
| `Roles` | `Role : IdentityRole<Guid>` | Id (PK), Name, Description, IsDefault |
| `UserRoles` | `IdentityUserRole<Guid>` | UserId (FK), RoleId (FK) |
| `UserClaims` | `IdentityUserClaim<Guid>` | Id (PK), UserId (FK), ClaimType, ClaimValue |
| `UserLogins` | `IdentityUserLogin<Guid>` | LoginProvider, ProviderKey, ProviderDisplayName, UserId (FK) |
| `UserTokens` | `IdentityUserToken<Guid>` | UserId (FK), LoginProvider, Name, Value |

### Extended Identity (3 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Permissions` | `Permission` | Id (PK), Name, Description, Module |
| `RolePermissions` | `RolePermission` | RoleId (FK), PermissionId (FK) |
| `UserSessions` | `UserSession` | Id (PK), UserId (FK), Token, ExpiresAt, IpAddress, UserAgent |

---

### Core Freelance Platform (6 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Projects` | `Project` | Id (PK), OwnerId (FK→Users), Title, Description, Type (enum), Status (enum), BudgetMin, BudgetMax, FixedPrice, Deadline, RequiredLevel, NDARequired, ViewsCount, ProposalsCount, CategoryId (FK) |
| `Categories` | `Category` | Id (PK), Name, NameEn, Description |
| `Proposals` | `Proposal` | Id (PK), ProjectId (FK), FreelancerId (FK), ProposedAmount, EstimatedDays, CoverLetter, Status (enum) |
| `Contracts` | `Contract` | Id (PK), ProjectId (FK), ClientId (FK), FreelancerId (FK), TotalAmount, Status (enum), StartDate, EndDate, Terms |
| `Milestones` | `Milestone` | Id (PK), ContractId (FK), Title, Description, Amount, DueDate, Status (enum), Deliverables (JSON) |
| `Reviews` | `Review` | Id (PK), ReviewerId (FK), RevieweeId (FK), Rating (1-5), Comment, Response, ReviewType (enum), ProjectId, ContractId |

---

### Profiles & Portfolio (6 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `UserProfiles` | `UserProfile` | Id (PK), UserId (FK), DisplayName, Title, Bio, HourlyRate, IsAvailable, CountryId, SocialLinks (JSON), WebsiteUrl, GithubUrl, LinkedInUrl, CompletedProjects, TotalEarnings |
| `Skills` | `Skill` | Id (PK), Name (Arabic), NameEn, Description, IsVerified, DisplayOrder |
| `FreelancerSkills` | `FreelancerSkill` | Id (PK), UserId (FK), SkillId (FK), YearsExperience, ProficiencyLevel |
| `PortfolioItems` | `PortfolioItem` | Id (PK), UserId (FK), Title, Description, ProjectUrl, ImageUrls (JSON), IsPublished, IsFeatured |
| `ServicePackages` | `ServicePackage` | Id (PK), UserId (FK), Title, Description, Price, DeliveryDays, IsActive, IsFeatured |

---

### Wallets & Payments (5 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Wallets` | `Wallet` | Id (PK), UserId (FK), Balance (decimal), PendingBalance (decimal), TotalEarnings, TotalSpent, IsActive, CurrencyId (FK) |
| `Transactions` | `Transaction` | Id (PK), WalletId (FK), Type (enum), Amount (decimal), Fee (decimal), Status (enum), Description, ReferenceType, ReferenceId, FromWalletId, ToWalletId |
| `Escrows` | `Escrow` | Id (PK), ContractId (FK), Amount, Status (enum), PayerWalletId (FK), PayeeWalletId (FK) |

---

### Connects System (6 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Connects` | `Connect` | Id (PK), UserId (FK), Balance (int), PurchasedTotal, UsedTotal |
| `ConnectPurchases` | `ConnectPurchase` | Id (PK), UserId (FK), PackName, Amount (int), Price (decimal), TransactionId |
| `ConnectUsages` | `ConnectUsage` | Id (PK), UserId (FK), Amount (int), Action, ReferenceType, ReferenceId |
| `FreelancerSubscriptions` | `FreelancerSubscription` | Id (PK), UserId (FK), PackageType, StartDate, EndDate, IsActive |
| `ConnectEarningRules` | `ConnectEarningRule` | Id (PK), Name, Description, ConnectAmount, MaxPerDay, TriggerType |
| `ConnectEarnings` | `ConnectEarning` | Id (PK), UserId (FK), RuleId (FK), ConnectAmount, EarnedAt |

---

### Messaging (5 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Conversations` | `Conversation` | Id (PK), Title, Type (Direct/Group), CreatedAt |
| `ConversationParticipants` | `ConversationParticipant` | Id (PK), ConversationId (FK), UserId (FK), JoinedAt |
| `Messages` | `Message` | Id (PK), ConversationId (FK), SenderId (FK), Content, SentAt, ReplyToMessageId, IsRead |
| `MessageAttachments` | `MessageAttachment` | Id (PK), MessageId (FK), FileUrl, FileName, FileSize, FileType |
| `Notifications` | `Notification` | Id (PK), UserId (FK), Title, Body, Type, ReferenceType, ReferenceId, IsRead, CreatedAt |

---

### Media (1 table)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `MediaFiles` | `MediaFile` | Id (PK), UserId (FK), FileName, OriginalFileName, FileUrl, FileSize, FileType (enum), ContentType, Width, Height, IsPublic |

---

### Shared/Lookup (5 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Countries` | `Country` | Id (PK), Name (Arabic), NameEn, Iso2, Iso3, PhoneCode |
| `Currencies` | `Currency` | Id (PK), Code, Name, Symbol, ExchangeRate, IsDefault |
| `Languages` | `Language` | Id (PK), Name, Code |
| `UserLanguages` | `UserLanguage` | Id (PK), UserId (FK), LanguageId (FK), ProficiencyLevel |
| `IndustryCategories` | `IndustryCategory` | Id (PK), Name |

---

### Companies (5 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Companies` | `Company` | Id (PK), OwnerId (FK), Name, Description, LogoUrl, Website, Size, Industry, IsVerified, FoundedYear |
| `CompanyMembers` | `CompanyMember` | Id (PK), CompanyId (FK), UserId (FK), Role, JoinedAt |
| `CompanyProjects` | `CompanyProject` | Id (PK), CompanyId (FK), ProjectId (FK) |
| `CompanyFollowers` | `CompanyFollower` | Id (PK), CompanyId (FK), UserId (FK) |
| `CompanyReviews` | `CompanyReview` | Id (PK), CompanyId (FK), UserId (FK), Rating, Comment |

---

### Community & Forum (8 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `CommunityPosts` | `CommunityPost` | Id (PK), UserId (FK), Title, Content, Type (enum: Text/Image/Video/Link/Poll/Announcement), IsFeatured, Category, Tags (JSON), LikesCount, CommentsCount |
| `PostComments` | `PostComment` | Id (PK), PostId (FK), UserId (FK), Content |
| `PostLikes` | `PostLike` | Id (PK), PostId (FK), UserId (FK) |
| `PostBookmarks` | `PostBookmark` | Id (PK), PostId (FK), UserId (FK) |
| `PostShares` | `PostShare` | Id (PK), PostId (FK), UserId (FK), SharedAt |
| `ForumCategories` | `ForumCategory` | Id (PK), Name, Description, DisplayOrder |
| `ForumThreads` | `ForumThread` | Id (PK), CategoryId (FK), UserId (FK), Title, Content, IsPinned, ViewsCount |
| `ForumReplies` | `ForumReply` | Id (PK), ThreadId (FK), UserId (FK), Content |

---

### Learning Platform (8 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Courses` | `Course` | Id (PK), InstructorId (FK), Title, Description, Category, Level, DurationHours, Price, IsPublished, IsFeatured, ImageUrl, EnrollCount, Rating |
| `CourseLessons` | `CourseLesson` | Id (PK), CourseId (FK), Title, Content, VideoUrl, DurationMinutes, DisplayOrder, IsPublished |
| `CourseEnrollments` | `CourseEnrollment` | Id (PK), UserId (FK), CourseId (FK), Status, StartedAt, CompletedAt, ProgressPercentage |
| `CourseReviews` | `CourseReview` | Id (PK), CourseId (FK), UserId (FK), Rating (1-5), Comment |
| `LessonProgresses` | `LessonProgress` | Id (PK), UserId (FK), LessonId (FK), WatchTime (seconds), CompletedAt, IsCompleted |
| `LearningPaths` | `LearningPath` | Id (PK), Title, Description, Category, IsPublished, IsFeatured, DurationWeeks |
| `LearningPathCourses` | `LearningPathCourse` | Id (PK), LearningPathId (FK), CourseId (FK), DisplayOrder |
| `Certifications` | `Certification` | Id (PK), UserId (FK), CourseId (FK), CertificateUrl, IssuedAt, ExpiresAt |

---

### Recruitment (6 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Jobs` | `Job` | Id (PK), EmployerId (FK→Users), Title, Description, Type (enum), Location, SalaryMin, SalaryMax, IsFeatured, CategoryId (FK), RequiredLevel, Status |
| `JobCategories` | `JobCategory` | Id (PK), Name, ParentCategoryId (self-ref FK) |
| `JobSkills` | `JobSkill` | Id (PK), JobId (FK), SkillId (FK), ImportanceLevel |
| `JobQuestions` | `JobQuestion` | Id (PK), JobId (FK), QuestionText, IsRequired, DisplayOrder |
| `JobApplications` | `JobApplication` | Id (PK), JobId (FK), ApplicantId (FK→Users), CoverLetter, Status, AppliedAt |
| `JobApplicationAttachments` | `JobApplicationAttachment` | Id (PK), ApplicationId (FK), FileUrl, FileName, FileSize |

---

### AI Matching (9 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `SkillMatches` | `SkillMatch` | Id (PK), FreelancerId (FK), SkillId (FK), MatchScore, MatchedAt |
| `ProjectMatches` | `ProjectMatch` | Id (PK), ProjectId (FK), FreelancerId (FK), OverallScore, SkillScore, BudgetScore, ExperienceScore, LocationScore, AvailabilityScore, MatchedAt |
| `JobMatches` | `JobMatch` | Id (PK), JobId (FK), FreelancerId (FK), OverallScore, MatchedAt |
| `FreelancerScores` | `FreelancerScore` | Id (PK), FreelancerId (FK), OverallScore, SkillScore, ExperienceScore, SuccessRateScore, ResponseTimeScore, QualityScore, ReliabilityScore, DomainExpertiseScore, CalculatedAt |
| `ScoringRules` | `ScoringRule` | Id (PK), Name, Description, Weight, Category |
| `ScoringCriterias` | `ScoringCriteria` | Id (PK), RuleId (FK), Name, ScoreFormula, MaxScore |
| `Recommendations` | `Recommendation` | Id (PK), UserId (FK), RecommendedFreelancerId (FK), Score, Reason, Type |
| `AIModelConfigs` | `AIModelConfig` | Id (PK), ModelName, Version, Parameters (JSON), IsActive |
| `AILogs` | `AILog` | Id (PK), Action, Input (JSON), Output (JSON), Duration, ErrorMessage, CreatedAt |

---

### Guilds (3 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `Guilds` | `Guild` | Id (PK), LeaderId (FK→Users), Name, Description, Specialization, LogoUrl, BannerUrl, MemberCount, IsActive |
| `GuildMembers` | `GuildMember` | Id (PK), GuildId (FK), UserId (FK→Users), Role, JoinedAt, Skills (JSON) |
| `GuildProjects` | `GuildProject` | Id (PK), GuildId (FK), ProjectId (FK) |

---

### Head Hunters (3 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `HeadHunters` | `HeadHunter` | Id (PK), UserId (FK→Users), FullName, Specialization, YearsExperience, Level, SuccessRate, TotalAssignments, IsActive |
| `HeadHunterAssignments` | `HeadHunterAssignment` | Id (PK), HunterId (FK), ClientId (FK), Description, RequiredSkills, Status, Budget, Deadline |
| `TalentRecommendations` | `TalentRecommendation` | Id (PK), AssignmentId (FK), FreelancerId (FK→Users), Score, Justification, Status (Submitted/Reviewed/Accepted/Rejected) |

---

### Coaching (2 tables)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `CoachProfiles` | `CoachProfile` | Id (PK), UserId (FK→Users), FullName, Specialization, Bio, YearsExperience, HourlyRate, Rating, TotalSessions, IsAvailable |
| `CoachingSessions` | `CoachingSession` | Id (PK), CoachId (FK), StudentId (FK), Title, ScheduledAt, DurationMinutes, Status, Notes, Feedback, ActionItems (JSON), Rating |

---

### Students (1 table)

| Table | Entity | Key Columns |
|-------|--------|-------------|
| `StudentProfiles` | `StudentProfile` | Id (PK), UserId (FK→Users), CurrentStep (enum: 1-5), Step1Complete (Profile), Step2Complete (Portfolio), Step3Complete (Skills), Step4Complete (Coach), Step5Complete (FirstProject), CoachId (FK), IsReadyForMarket, PromotedToFreelancerAt |

---

## Entity Framework Configuration

### Global Settings (`ApplicationDbContext.OnModelCreating`)

```csharp
// All FKs use Restrict to prevent cascade cycles
foreach (var relationship in modelBuilder.Model.GetEntityTypes()
    .SelectMany(e => e.GetForeignKeys()))
{
    relationship.DeleteBehavior = DeleteBehavior.Restrict;
}

// Identity tables renamed
modelBuilder.Entity<User>().ToTable("Users");
modelBuilder.Entity<Role>().ToTable("Roles");
modelBuilder.Entity<UserRole>().ToTable("UserRoles");
// etc.
```

### Index Strategy

| Table | Index | Type |
|-------|-------|------|
| Users | Email | Unique |
| Users | UserName | Unique |
| Users | (Status, UserType) | Composite |
| Projects | (OwnerId, Status) | Composite |
| Projects | (Title, OwnerId) | Unique |
| Proposals | (ProjectId, FreelancerId) | Unique |
| Wallets | UserId | Unique |
| Contracts | ProjectId | Unique |
| Messages | (ConversationId, SentAt) | Composite |
| Notifications | (UserId, IsRead) | Composite |

---

## Migration History

| # | Migration | Date | Description |
|---|-----------|------|-------------|
| 1 | `20260422190652_InitialCreate` | Apr 22, 2026 | Initial schema |
| 2 | `20260424043203_InitialIdentityMigration` | Apr 24, 2026 | Identity tables setup |
| 3 | `20260424051046_IntialIdentityMig` | Apr 24, 2026 | Identity refinement |
| 4 | `20260424053246_IntialIdentity_RenameTables` | Apr 24, 2026 | Custom table naming |

---

## Seed Data

The following data is automatically seeded on first run:

| Data Type | Count | Details |
|-----------|-------|---------|
| Roles | 6 | Admin, Client, Freelancer, Student, HeadHunter, Coach |
| Currencies | 6 | USD (default), EUR, GBP, EGP, SAR, AED |
| Countries | 18 | Egypt, Saudi Arabia, UAE, Jordan, Kuwait, Qatar, Bahrain, Oman, Lebanon, Morocco, Algeria, Tunisia, Iraq, Syria, Yemen, Libya, Sudan, Palestine |
| Skills | 20 | Bilingual (Arabic/English) tech & creative skills |
| Connect Rules | 10 | Project Completed (+10), 5-Star Review (+5), Fast Response (+2), Profile Complete (+15), Portfolio Published (+3), Daily Login (+1), First Project (+20), Guild Joined (+5), Course Completed (+8), Cert Earned (+10), 7-Day Streak (+25) |
| Demo Users | 7 | One per role with test passwords |
