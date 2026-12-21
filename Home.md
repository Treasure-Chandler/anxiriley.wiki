# Anxiriley Wiki

<p align="center">
<img width="250" height="250" alt="Anxiriley logo" src="https://github.com/user-attachments/assets/0a0ec30d-7e7a-46a5-a2e9-4059cf994ea2"/>
</p>

This wiki documents how each page works, including its frontend structure, JavaScript behavior, and Firebase or other backend connections. Feel free to use this wiki as a code reference while learning about this extension's functionalities.

Below is a table with links to each page, going over its details.

Each page article will cover:
- HTML: Important elements, IDs, and dialogs used by its script.
- Frontend behavior: Event listeners, validation, navigation, and visible state changes.
- Backend behavior: Firebase Authentication and Firestore reads or writes.
- Code walkthrough: Key snippets and how data moves through the page.
- Dependencies: Related scripts, shared utilities, and CSS files.

## Page Documentation
Page | Purpose | Documentation
-- | -- | --
`login.html` | Account creation, sign in, and password recovery | [Login Page](https://github.com/Treasure-Chandler/anxiriley/wiki/Login-Page)
`confirmation.html` | Account confirmation flow | [Confirmation Page](https://github.com/Treasure-Chandler/anxiriley/wiki/Confirmation-Page)
`home.html` | Main navigation and role based routing | Home Page
`createClass.html` | Teacher class creation and banner selection | Create Class Page
`addClass.html` | Student class joining by class code | Add Class Page
`settings.html` | User preferences and settings | Settings Page

## Shared Code
- `scripts/utils/userInfo.js` — shared user profile state and setters.
- `scripts/utils/classUtils.js` — shared class state and setters.
- `scripts/firebase-init.js` — initializes Firebase for pages that load the compat SDK scripts.
- `scripts/lib/` — local Firebase SDK files.

### Example Code Reference
For example, the class creation page reads form values when the user submits:
```javascript
createBtn.addEventListener("click", async () => {
    const className = classNameInput.value.trim();
    const classHour = classHourInput.value.trim();

    // Validate input, then write class data to Firestore
    ...
});
```

This page's documentation will explain how the selected banner and input values become a Firestore class document, and how the class code is added to the teacher’s class list.