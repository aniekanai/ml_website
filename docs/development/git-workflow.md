# 🔄 Git Workflow & Branch Strategy

## 🌳 Branch Structure

### Main Branches
- **`main`** - Production-ready code (protected branch)
  - Only accepts PRs from development branches
  - Requires code review and passing tests
  - Automatically deployed to production

### Development Branches
- **`frontend-dev`** - Frontend development integration branch
  - Merge feature branches for frontend work
  - Regular integration testing
- **`backend-dev`** - Backend development integration branch
  - Merge feature branches for backend work
  - API testing and validation
- **`design-docs`** - Documentation and planning
  - Design system updates
  - Technical documentation
  - Project planning documents

### Feature Branches
- **`feature/[description]`** - New features
  - Example: `feature/user-authentication`
  - Example: `feature/ml-tutorial-component`
- **`bugfix/[description]`** - Bug fixes
  - Example: `bugfix/login-validation`
- **`hotfix/[description]`** - Critical production fixes
  - Example: `hotfix/security-patch`

## 🔄 Workflow Process

### 1. Starting Work
```bash
# Update main branch
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/your-feature-name

# Push and set upstream
git push -u origin feature/your-feature-name
```

### 2. Development Process
```bash
# Make changes and commit frequently
git add .
git commit -m "feat: add user authentication component"

# Push changes regularly
git push origin feature/your-feature-name
```

### 3. Creating Pull Request
1. Push your feature branch to GitHub
2. Create PR targeting appropriate development branch
3. Fill out PR template completely
4. Request review from team members
5. Address feedback and make changes
6. Ensure all tests pass

### 4. Merging Process
1. **Code Review** - At least one team member approval
2. **Tests Pass** - All CI/CD checks must pass
3. **No Conflicts** - Resolve any merge conflicts
4. **Squash and Merge** - Clean commit history

## 📝 Commit Message Convention

### Format
```
type(scope): description

[optional body]

[optional footer]
```

### Types
- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, etc.)
- **refactor**: Code refactoring
- **test**: Adding or updating tests
- **chore**: Maintenance tasks

### Examples
```
feat(frontend): add interactive ML tutorial component
fix(backend): resolve model prediction accuracy issue
docs(readme): update setup instructions
style(ui): improve button hover animations
refactor(auth): simplify JWT token validation
test(api): add unit tests for user endpoints
chore(deps): update dependencies to latest versions
```

## 🛡️ Branch Protection Rules

### Main Branch Protection
- Require pull request reviews (1 reviewer minimum)
- Require status checks to pass before merging
- Require branches to be up to date before merging
- Restrict pushes to main branch
- Require linear history (no merge commits)

### Development Branches
- Require pull request reviews
- Require status checks to pass
- Allow force pushes for integration work

## 🔍 Code Review Guidelines

### For Reviewers
- **Be Constructive** - Focus on improving code quality
- **Be Specific** - Point out exact lines and suggest improvements
- **Be Respectful** - Maintain a positive tone
- **Be Thorough** - Check logic, style, and testing

### For Authors
- **Keep PRs Small** - Easier to review and less error-prone
- **Write Clear Descriptions** - Explain what and why
- **Include Tests** - Ensure adequate test coverage
- **Respond to Feedback** - Address all comments

## 🚨 Emergency Procedures

### Hotfix Process
1. Create hotfix branch from main
2. Make minimal necessary changes
3. Create PR with detailed explanation
4. Fast-track review process
5. Deploy immediately after merge
6. Merge back to development branches

### Rollback Process
1. Identify problematic commit
2. Create revert PR
3. Deploy rollback
4. Investigate root cause
5. Create proper fix

## 📊 Best Practices

### General
- **Commit Often** - Small, frequent commits
- **Write Good Messages** - Clear, descriptive commit messages
- **Keep Branches Updated** - Regularly rebase on main
- **Test Before Pushing** - Run tests locally
- **Use Descriptive Branch Names** - Clear purpose

### Team Collaboration
- **Communicate** - Discuss large changes before implementing
- **Coordinate** - Avoid working on same files simultaneously
- **Document** - Update docs with code changes
- **Help Others** - Participate in code reviews

---

*This workflow ensures code quality, team collaboration, and project stability.*
