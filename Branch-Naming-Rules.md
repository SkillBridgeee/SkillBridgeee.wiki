# Branch Naming Rules 🌿

## Naming Convention

All branches must follow this format: 

```
<Username>-<type>/<short-description>
```

- **`<Username>`** → Your GitHub username
- **`<type>`** → Category of the branch (see types below)  
- **`<short-description>`** → Keywords describing the task, in **kebab-case** (`words-separated-by-dashes`)  

---

## 🔹 Branch Types

### `feature/`
**Purpose:** New feature development  
**Example:** `NedenSinir-feature/add-message-timestamps`

Use when: 
- Adding new functionality
- Implementing new user stories
- Creating new components or modules

---

### `bugfix/` or `fix/`
**Purpose:** Fixing non-critical bugs  
**Example:** `SanemSarioglu-fix/listing-detail-rating`

Use when:
- Fixing UI issues
- Resolving non-breaking bugs
- Correcting logic errors

---

### `hotfix/`
**Purpose:** Urgent fixes in production  
**Example:** `EBali2003-hotfix/login-security`

Use when:
- Critical production bugs
- Security vulnerabilities
- Breaking issues affecting users

---

### `chore/`
**Purpose:** Technical tasks and maintenance  
**Example:** `bjlpedersen-chore/update-dependencies`

Use when:
- Updating dependencies
- Modifying configuration files
- Code cleanup and refactoring
- Build process improvements

---

### `docs/`
**Purpose:** Documentation updates  
**Example:** `NedenSinir-docs/update-readme`

Use when:
- Updating README files
- Adding code comments
- Creating or updating wiki pages
- API documentation changes

---

### `test/`
**Purpose:** Adding or updating tests  
**Example:** `Zay1939-test/add-booking-tests`

Use when:
- Adding new test cases
- Improving test coverage
- Fixing failing tests
- Updating test configurations

---

## ✅ Good Examples

```bash
NedenSinir-feature/message-timestamps
SanemSarioglu-fix/remove-rating-from-listing-details
EBali2003-feature/add-logout-multiaccount
bjlpedersen-fix/minor-booking-and-listing-issues
Zay1939-feature/delete-account
```

## ❌ Bad Examples

```bash
fix-bug                    # Missing username and no type
feature/newFeature         # Missing username, wrong case
john-FEATURE/add-login     # Type should be lowercase
my-branch                  # No type specified
feature/fix_the_bug        # Using underscore instead of dash
```

---

## 🔄 Workflow

1. **Create branch from main:**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b YourUsername-type/short-description
   ```

2. **Work on your branch:**
   ```bash
   git add .
   git commit -m "descriptive commit message"
   git push origin YourUsername-type/short-description
   ```

3. **Create Pull Request** following the PR template

4. **After merge, delete the branch**

---

## 📝 Notes

- Always create branches from an up-to-date `main` branch
- Keep branch names concise but descriptive
- Use lowercase for type
- Use kebab-case for descriptions
- Delete branches after they're merged

---

[← Back to Home](Home)