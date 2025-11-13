# Welcome to the SkillBridgeee wiki!


## Branch name rules

`<Username>`-`<type>`/`<short-description>`
- **`<type>`** → category of the branch (see below)  
- **`<short-description>`** → keywords describing the task, in **kebab-case** (`words-separated-by-dashes`)  


---

### 🔹 Branch Types

- **`feature/`** → new feature  
  *Example:* `feature/add-authentication`  

- **`bugfix/`** or **`fix/`** → fixing a non-critical bug  
  *Example:* `fix/fix-header-display`  

- **`hotfix/`** → urgent fix in production  
  *Example:* `hotfix/login-security`  

- **`chore/`** → technical tasks (dependencies, configs, cleanup)  
  *Example:* `chore/update-dependencies`  

- **`docs/`** → documentation updates  
  *Example:* `docs/update-readme`  

- **`test/`** → add or update tests  
  *Example:* `test/add-api-tests`  


---

## 🏗️ Architecture Diagram

Below is the current architecture diagram of the project:

<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/2de3e870-4a74-44f2-873e-d8d680878983" 
    alt="Architecture Diagram" 
    width="800"
  />
</p>


---

---

## 🏗️ Database Structure

Below is the current database structure of the project:

<p align="center">
  <img width="1088" height="522" alt="image" src="https://github.com/user-attachments/assets/cf32ae4b-9e72-442d-ae3a-479061a68aaa" />
</p>


---

## 📋 Scrum Process Documents

### 🕒 Stand-up Meeting
- [Stand-up Link](https://docs.google.com/spreadsheets/d/14jLoeYE5w8OioRP3Sm15ZNYVA-1ajLybuDtXCPSjc5s/edit?gid=1210004738#gid=1210004738)

### 🔁 Team Retrospective
- [Team Retrospective Link](https://docs.google.com/spreadsheets/d/1hy4GBwTOXRb_IYEhPGA0KiS4gvbGQAH1U76xp3KwfaE/edit?gid=0#gid=0)

### 👤 Individual Retrospective
- [Eren Bali](https://docs.google.com/spreadsheets/d/1FXKtVLavFFeMGVeenUv1SUTEPhgFt1OY1JQU07I42TY/edit?gid=269728849#gid=269728849)
- [Sanem Sarioglu](https://docs.google.com/spreadsheets/d/1xANkHWsZir-Zi5e7jQ_1tjb2uWCXgCJWI9fYP00Yfrc/edit?gid=0#gid=0)
- [Guillaume Lepin](https://docs.google.com/spreadsheets/d/1-9fjVcEcqzyMkBwdIyEZ1WaEQ6TpwK6YCW8AbNtr59o/edit?gid=0#gid=0)
- [Nahuel Della Valle](https://docs.google.com/spreadsheets/d/1YPomnbQcJLCZK6iVmjnMvEae3tPl2LmLnBagLVPtw6M/edit?gid=1131953438#gid=1131953438)
- [Nikita Karpachev](https://docs.google.com/spreadsheets/d/1IIwaObryqX7fHjZUZCIya7YUWPbHpkMl5NyjvXHXIF0/edit?gid=0#gid=0)
- [Bjork Pedersen](https://docs.google.com/spreadsheets/d/19uBxcXvKbM22nQ7WdIIXtbW7ydmm0TQIakVp77F8zBI/edit?gid=0#gid=0)
- [Alper Özyurt](https://docs.google.com/spreadsheets/d/1GoS-cQ9EU1hgj48Dxcve6bH85uZnLj8FDJbNIUazXB4/edit?gid=0#gid=0)

## 🧩 Epic: User Authentication and Profiles

> **Epic Description:**  
> This epic focuses on enabling users (both learners and tutors) to create, manage, and personalize their accounts. It ensures an intuitive onboarding experience, secure authentication, and profile management features for all user types.

---

### 🎯 Goals
- Provide a smooth onboarding process for new users.  
- Enable tutors to showcase their offerings with listings and rates.  
- Allow all users to manage and update their profile information easily.  
- Support secure login and logout functionality.

---

### ✅ User Stories

- [ ] **As a new learner**, I want to sign up easily using my Google account and be guided through completing my profile, so that I can start using the platform right away with a complete and personalized account.  
- [ ] **As a tutor**, I want to add listings with hourly rates and a description to my profile so learners can get to know me and book my lessons.  
- [ ] **As a user**, I want to be able to log out to use a different account on the same device.  
- [ ] **As a user**, I want to be able to edit my details after I create my account so I can change details if anything changes in my personal life.  
- [ ] **As a tutor**, I want a clear, easy, and intuitive way to see my profile and listings so that I can get a quick overview of how my profile looks.

---

### 📋 Acceptance Criteria
- Users can sign up and log in using Google authentication.  
- Users can log out securely.  
- Users can edit and update their profile information.  
- Tutors can add and manage their listings from their profile page.  
- Profile views are responsive and easy to navigate for both learners and tutors.


