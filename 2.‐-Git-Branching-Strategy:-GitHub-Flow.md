---

### **Git Branching Strategy: GitHub Flow**  

#### **Overview**  
We have adopted **GitHub Flow** as our Git branching strategy because it is simple, easy to follow, and integrates well with continuous deployment workflows. This document outlines the process to ensure consistency and efficiency in our development cycle.  

---

## **GitHub Flow Process**  

### **1. Main Branch (`main`)**  
- The `main` branch is always **deployable** and should remain stable.  
- No direct commits are allowed to `main`. All changes must go through pull requests (PRs).  
- Every commit to `main` should trigger an automatic deployment (if applicable).  

### **2. Creating a Feature Branch**  
- When starting work on a new feature, bug fix, or enhancement, create a branch from `main` using:  
  ```bash
  git checkout main
  git pull origin main
  git checkout -b feature-branch-name
  ```  
- Use descriptive names for branches, such as:  
  - `feature/login-page` (for new features)  
  - `bugfix/user-authentication` (for bug fixes)  
  - `hotfix/critical-bug` (for urgent fixes)  

### **3. Making Changes and Pushing Code**  
- Work on the feature branch locally, making commits as needed.  
- Follow best practices for **commit messages**:  
  ```
  feat: Add login functionality
  fix: Resolve issue with authentication timeout
  refactor: Improve performance of search function
  ```
- Push the branch to the remote repository:  
  ```bash
  git push origin feature-branch-name
  ```

### **4. Opening a Pull Request (PR)**  
- Once the feature is complete, open a **Pull Request (PR)** to merge it into `main`.  
- Add a **clear description** of the changes, including:  
  - Purpose of the feature/fix  
  - Any dependencies or affected files  
  - Screenshots (if applicable)  
- Request at least one **code review** before merging.  

### **5. Reviewing and Merging PRs**  
- The PR should be reviewed by at least **one team member**.  
- If changes are required, push new commits to the same branch.  
- Once approved, merge the PR into `main`:  
  ```bash
  git checkout main
  git pull origin main
  git merge feature-branch-name
  git push origin main
  ```
- **Delete the feature branch** after merging:  
  ```bash
  git branch -d feature-branch-name
  git push origin --delete feature-branch-name
  ```

### **6. Deployment**  
- Every merge into `main` should trigger a deployment (if applicable).  
- The `main` branch should always be stable and production-ready.  

---

## **Best Practices**  
✅ Keep feature branches **small and focused**.  
✅ Use **meaningful commit messages**.  
✅ Ensure **code reviews** before merging.  
✅ Delete branches **after merging**.  
✅ Keep `main` **deployable at all times**.  

---

## **Repository Settings (To Be Configured)**  
✔ **Protect `main` branch**: Prevent direct commits and require PR approvals.  
✔ **Require at least 1 approval before merging PRs**.  
✔ **Enable automatic checks (CI/CD pipelines)** before merging.  

---

## **FAQ**  
**Q: What if two feature branches have conflicting changes?**  
A: You will need to rebase your branch with `main`:  
```bash
git checkout main
git pull origin main
git checkout feature-branch-name
git rebase main
git push --force-with-lease
```

**Q: What happens if I push directly to `main`?**  
A: If branch protections are enabled, direct pushes to `main` will be blocked. Always use PRs.

---

This GitHub Flow strategy ensures a **simple, efficient, and structured workflow** for our team. 🚀  