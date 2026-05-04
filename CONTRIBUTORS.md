# SmartBank - Team Contribution Plan

This document maps each team member to specific files they should commit to their GitHub branches. Follow the workflow below for clean, attributable commits.

---

## Git Workflow (per member)

```bash
# 1. Clone the repo (first time only)
git clone https://github.com/YOUR_ORG/SmartBank.git
cd SmartBank

# 2. Create your feature branch
git checkout -b feature/<your-sprint-name>

# 3. Add only YOUR files (listed below)
git add <file1> <file2> ...

# 4. Commit with a descriptive message
git commit -m "feat(<sprint>): <description>"

# 5. Push to remote
git push origin feature/<your-sprint-name>

# 6. Create a Pull Request on GitHub to merge into 'main'
```

---

## Member 1: Authentication and Security Lead

**Branch name:** `feature/auth-security`

**Sprint 1 focus:** Login, Registration, JWT, Profile API, Accounts API

### Files to commit:

```bash
# Models & DTOs
git add SmartBank.Models/DTOs/Auth/AuthDtos.cs
git add SmartBank.Models/DTOs/Profile/ProfileDtos.cs
git add SmartBank.Models/DTOs/Accounts/AccountsDto.cs

# Repository
git add SmartBank.Data/Repositories/IAuthRepository.cs
git add SmartBank.Data/Repositories/AuthRepository.cs

# Services
git add SmartBank.API/Services/Interfaces/IAuthService.cs
git add SmartBank.API/Services/AuthService.cs
git add SmartBank.API/Helpers/JwtHelper.cs
git add SmartBank.API/Middleware/GlobalExceptionMiddleware.cs

# API Controllers
git add SmartBank.API/Controllers/AuthController.cs
git add SmartBank.API/Controllers/ProfileController.cs
git add SmartBank.API/Controllers/AccountsController.cs

# API Configuration
git add SmartBank.API/Program.cs
git add SmartBank.API/appsettings.json
git add SmartBank.API/SmartBank.API.csproj

# MVC Auth
git add SmartBank.MVC/Controllers/AuthController.cs
git add SmartBank.MVC/Views/Auth/Login.cshtml
git add SmartBank.MVC/Views/Auth/Register.cshtml

# Database
git add SmartBankDB_Sprint1.sql

# Solution
git add SmartBank.sln
git add .gitignore

git commit -m "feat(sprint1): Authentication, JWT, Profile API, Accounts API, Auth MVC"
```

---

## Member 2: Customer Experience (Profile + Accounts MVC)

**Branch name:** `feature/customer-accounts`

**Sprint 2 focus:** Profile MVC, Accounts MVC, Layout, Design System

### Files to commit:

```bash
# Shared infrastructure
git add SmartBank.MVC/Controllers/SecureControllerBase.cs

# Design system
git add SmartBank.MVC/wwwroot/css/smartbank.css

# Layout
git add SmartBank.MVC/Views/Shared/_Layout.cshtml

# Profile MVC
git add SmartBank.MVC/Controllers/ProfileController.cs
git add SmartBank.MVC/Views/Profile/Index.cshtml
git add SmartBank.MVC/Views/Profile/Edit.cshtml

# Accounts MVC
git add SmartBank.MVC/Controllers/AccountsController.cs
git add SmartBank.MVC/Views/Accounts/Index.cshtml
git add SmartBank.MVC/Views/Accounts/Open.cshtml
git add SmartBank.MVC/Views/Accounts/Details.cshtml

# Dashboard
git add SmartBank.MVC/Controllers/DashboardController.cs
git add SmartBank.MVC/Views/Dashboard/Index.cshtml

# MVC project files
git add SmartBank.MVC/SmartBank.MVC.csproj
git add SmartBank.MVC/Program.cs
git add SmartBank.MVC/appsettings.json

git commit -m "feat(sprint2): SecureControllerBase, design system, layout, Profile MVC, Accounts MVC"
```

---

## Member 3: Transactions (API + MVC)

**Branch name:** `feature/transactions`

**Sprint 3 focus:** Deposit, Withdraw, Transfer (atomic), Transaction History

### Files to commit:

```bash
# DTOs
git add SmartBank.Models/DTOs/Transactions/TransactionDtos.cs

# Repository
git add SmartBank.Data/Repositories/ITransactionRepository.cs
git add SmartBank.Data/Repositories/TransactionRepository.cs

# Service
git add SmartBank.API/Services/Interfaces/ITransactionService.cs
git add SmartBank.API/Services/TransactionService.cs

# API Controller
git add SmartBank.API/Controllers/TransactionsController.cs

# MVC Controller
git add SmartBank.MVC/Controllers/TransactionsController.cs

# MVC Views
git add SmartBank.MVC/Views/Transactions/Deposit.cshtml
git add SmartBank.MVC/Views/Transactions/Withdraw.cshtml
git add SmartBank.MVC/Views/Transactions/Transfer.cshtml
git add SmartBank.MVC/Views/Transactions/History.cshtml

git commit -m "feat(sprint3): Deposit, Withdraw, atomic Transfer, paginated History"
```

---

## Member 4: Loans, Support and Notifications

**Branch name:** `feature/loans-support`

**Sprint 4 focus:** Loan application + review, Support tickets, Notifications

### Files to commit:

```bash
# DTOs
git add SmartBank.Models/DTOs/Loans/LoanDtos.cs
git add SmartBank.Models/DTOs/Support/SupportDtos.cs
git add SmartBank.Models/DTOs/Notifications/NotificationDtos.cs

# Repositories
git add SmartBank.Data/Repositories/LoanRepository.cs
git add SmartBank.Data/Repositories/SupportRepository.cs
git add SmartBank.Data/Repositories/NotificationRepository.cs

# Services
git add SmartBank.API/Services/LoanService.cs
git add SmartBank.API/Services/SupportService.cs
git add SmartBank.API/Services/NotificationService.cs

# API Controllers
git add SmartBank.API/Controllers/LoansController.cs
git add SmartBank.API/Controllers/TicketsController.cs
git add SmartBank.API/Controllers/NotificationsController.cs

# MVC Controllers
git add SmartBank.MVC/Controllers/LoansController.cs
git add SmartBank.MVC/Controllers/SupportController.cs
git add SmartBank.MVC/Controllers/NotificationsController.cs

# MVC Views - Loans
git add SmartBank.MVC/Views/Loans/Index.cshtml
git add SmartBank.MVC/Views/Loans/Apply.cshtml
git add SmartBank.MVC/Views/Loans/Calculator.cshtml

# MVC Views - Support
git add SmartBank.MVC/Views/Support/Index.cshtml
git add SmartBank.MVC/Views/Support/Create.cshtml
git add SmartBank.MVC/Views/Support/Details.cshtml

# MVC Views - Notifications
git add SmartBank.MVC/Views/Notifications/Index.cshtml

git commit -m "feat(sprint4): Loans (apply + EMI calc), Support tickets, Notifications"
```

---

## Member 5: Admin Panel, Reports, Testing and DevOps

**Branch name:** `feature/admin-devops`

**Sprint 5 + 6 focus:** Admin dashboard, user management, reports, xUnit tests, CI/CD

### Files to commit:

```bash
# DTOs
git add SmartBank.Models/DTOs/Admin/AdminDtos.cs

# Repository
git add SmartBank.Data/Repositories/AdminRepository.cs

# Service
git add SmartBank.API/Services/AdminService.cs

# API Controller
git add SmartBank.API/Controllers/AdminController.cs

# MVC Controller
git add SmartBank.MVC/Controllers/AdminController.cs

# MVC Views
git add SmartBank.MVC/Views/Admin/Index.cshtml
git add SmartBank.MVC/Views/Admin/Users.cshtml
git add SmartBank.MVC/Views/Admin/Loans.cshtml
git add SmartBank.MVC/Views/Admin/Tickets.cshtml
git add SmartBank.MVC/Views/Admin/Reports.cshtml

# Tests
git add SmartBank.Tests/SmartBank.Tests.csproj
git add SmartBank.Tests/Services/AuthServiceTests.cs
git add SmartBank.Tests/Services/TransactionServiceTests.cs
git add SmartBank.Tests/Services/LoanServiceTests.cs

# CI/CD
git add .github/workflows/ci.yml

# Documentation
git add README.md
git add CONTRIBUTORS.md

git commit -m "feat(sprint5+6): Admin panel, Reports, xUnit tests, GitHub Actions CI/CD"
```

---

## Shared Files

The following are shared across the solution and should be committed by **Member 1** (project owner):

- `SmartBank.sln`
- `SmartBank.Models/SmartBank.Models.csproj`
- `SmartBank.Data/SmartBank.Data.csproj`
- `SmartBank.Data/Context/SmartOnlineBankingDbContext.cs`
- `SmartBank.Models/Entities/*.cs` (all entity files)
- `.gitignore`

---

## Commit Message Convention

```
feat(<scope>): <description>     # New feature
fix(<scope>): <description>      # Bug fix
docs(<scope>): <description>     # Documentation
test(<scope>): <description>     # Tests
chore(<scope>): <description>    # Build, config changes
```

Examples:
- `feat(sprint1): Add JWT authentication with BCrypt hashing`
- `feat(sprint3): Implement atomic fund transfer with rollback`
- `test(sprint6): Add xUnit tests for TransactionService`
- `docs: Update README with setup instructions`
