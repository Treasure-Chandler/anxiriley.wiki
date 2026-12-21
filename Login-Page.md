<img width="1360" height="400" alt="image" src="https://github.com/user-attachments/assets/190c0465-978d-46cf-b1e1-7937b2148353" />

# Login Page

This page documents how `main_pages/login.html` works with `scripts/login.js`, Firebase Authentication, and Cloud Firestore. It covers the current implementation in the repository.

## Files and Dependencies

| File | Responsibility |
|---|---|
| `main_pages/login.html` | Login, sign-up, and password-reset UI; form IDs and dialogs consumed by JavaScript |
| `scripts/login.js` | UI interactions, validation, authentication, account records, and redirects |
| `styles/login.css` | Layout, modal transitions, overlay, alerts, and loading spinner |
| `scripts/firebase-init.js` | Initializes the Firebase app and exposes the compat SDK globally |
| `scripts/utils/userInfo.js` | In-memory setters for the signed-in profile information |
| `scripts/utils/classUtils.js` | In-memory class data state used during account setup |
| `scripts/utils/connectionUtils.js` | Browser online status and online/offline event listeners |

The HTML loads Firebase's local compat scripts before the module script. `login.js` imports project utilities as ES modules and uses the global compat `firebase` object for Auth and Firestore.

```html
<script src="../scripts/lib/firebase-app-compat.js"></script>
<script src="../scripts/lib/firebase-auth-compat.js"></script>
<script src="../scripts/lib/firebase-firestore-compat.js"></script>
<script src="../scripts/firebase-init.js"></script>
<script type="module" src="../scripts/login.js"></script>
```

`firebase-init.js` initializes the app with the project's configuration. The page then obtains Firestore inside its `DOMContentLoaded` callback:

```js
document.addEventListener('DOMContentLoaded', async function () {
    const db = firebase.firestore();
    // Bind page events and check authentication state
});
```

## Frontend Structure

The page has three main panels controlled by JavaScript and CSS:

- Sign-up panel: `#signUp`, with `#name`, `#signUpEmail`, `#signUpPassword`, `#isStudent`, `#isTeacher`, and `#suButton`.
- Login panel: `#logIn`, with `#logInEmail`, `#logInPassword`, `#stayLoggedIn`, and `#liButton`.
- Password-reset panel: `#forgotPassword`, with `#forgotPasswordForm` and `#resetEmail`.

The main buttons `#signUpButton` and `#logInButton` open their panels. `#black-overlay` is what "dims" the page behind the panels. Close buttons hide panels, and `#universalLISUAlert` displays validation or Firebase error messages. `#spinner` indicates work during authentication and Firestore requests, replicating a spinning icon when a page loads.

The JavaScript applies transitions by changing `opacity`, `visibility`, and `display`. For example, opening sign-up fades in the overlay and panel:

```js
signUpForm.style.display = 'block';
signUpForm.style.transition = 'opacity 0.6s ease';
signUpForm.style.opacity = 0;
signUpForm.style.visibility = 'visible';
void signUpForm.offsetWidth;
signUpForm.style.opacity = 1;
```

The page also uses `#credIssues` for an empty-field alert and `#resetSuccessAlert` for the successful password-reset message. All `.ok` buttons close their nearest `<dialog>`.

## Sign-Up Flow

The create-account handler validates the name, email, role, and password before contacting Firebase. The name must contain two alphabetic words. The password must contain lowercase and uppercase letters and a digit, with a minimum length of six characters. The current email check requires `@students.sbcsc.k12.in.us` or `@sbcsc.k12.in.us` to be contained for both selected roles.

After validation, Firebase Authentication creates the account and sets its display name. Firestore then receives a profile document and a separate class-list document, both keyed by the Firebase user ID.

```js
const userCredential = await firebase.auth().createUserWithEmailAndPassword(email, password);
const user = userCredential.user;

const collectionName = role === 'Student' ? 'students' : 'teachers';
await db.collection(collectionName).doc(user.uid).set(profileData);

const classCollection = role === 'Student' ? 'studentClasses' : 'teacherClasses';
await db.collection(classCollection).doc(user.uid).set(newClassData);
```

### Firestore records created

`students/{uid}` contains `Student Name`, `Student Email`, `Student ID`, `Number of Classes`, `Language Preference`, and `Dark Mode`.

`teachers/{uid}` contains the corresponding teacher fields: `Teacher Name`, `Teacher Email`, `Teacher ID`, `Number of Classes`, `Language Preference`, and `Dark Mode`.

`studentClasses/{uid}` or `teacherClasses/{uid}` contains the matching `Student ID` or `Teacher ID`, `Inbox Count`, and `Class 1` through `Class 7`. The class slots initially contain `'x'`, which will then be replaced with the actual class code, formatted `ab12cd`.

The current code stores the selected role and temporary name in `localStorage`, sends a verification email, signs the user out (to prevent errors with the auto login feature), and navigates to `confirmation.html`:

```js
localStorage.setItem('userRole', role);
localStorage.setItem('tempUserName', name);
user.sendEmailVerification();
firebase.auth().signOut();
window.location.replace('confirmation.html');
```

The verification-email and sign-out calls are not awaited in the current implementation. Firebase errors caught during account creation restore the sign-up panel and will throw the corresponding user alert.

## Login Flow

The login handler reads the email, password, and “Stay logged in?” checkbox. It sets Firebase Auth persistence to local storage when checked and to the browser session otherwise:

```js
const persistence = keepMeLoggedIn
    ? firebase.auth.Auth.Persistence.LOCAL
    : firebase.auth.Auth.Persistence.SESSION;

await firebase.auth().setPersistence(persistence);
await firebase.auth().signInWithEmailAndPassword(email, password);
```

After authentication, the handler requires `user.emailVerified`. It determines the role from `localStorage.userRole`, falling back to `inferRoleFromEmail()`, then loads the user document from `students/{uid}` or `teachers/{uid}`. Profile values such as display name, class count, language preference, and teacher icon are copied into the setters in `userInfo.js`.

When persistence is enabled, role-specific login details are cached in `localStorage` under `studentInfo` or `teacherInfo`. Successful manual login hides the spinner and redirects to `home.html`. Authentication errors restore the panel and display an alert, and the handler signs out after a failed attempt.

## Remembered Session

`firebase.auth().onAuthStateChanged()` checks for an existing Firebase session. If a verified user is already signed in and no manual login is needed, the handler reads `studentInfo` or `teacherInfo` from local storage, fetches the matching Firestore profile, updates shared user state, and automatically redirects to `home.html`.

```js
firebase.auth().onAuthStateChanged(async (user) => {
    if (!user || isLoggingInManually) return;

    if (user.emailVerified) {
        // Read stored role, load the Firestore profile, then redirect
    }
});
```

`isLoggingInManually` prevents this automatic listener from racing with the manual login handler. If there is no remembered Firebase user, the page remains visible and the spinner is hidden.

## Password Reset

The reset form handles its `submit` event and calls `preventDefault()` so the browser does not navigate away. It checks the email format, checks whether Firebase reports sign-in methods for the address, and requests a reset email:

```js
const signInMethods = await firebase.auth().fetchSignInMethodsForEmail(email);
if (signInMethods.length === 0) {
    showAlert('Email Not Registered', 'There is no Firebase account registered with this email address.');
    return;
}

await firebase.auth().sendPasswordResetEmail(email);
```

On success, the page shows `#resetSuccessAlert` with the destination address and closes the reset panel and overlay after a delay. Firebase errors are converted to an invalid-email or general delivery alert.

## Network State

`connectionUtils.js` checks `navigator.onLine` and listens for `online` and `offline` events. While offline, `login.js` disables the sign-up, login, and password-reset controls and shows an alert. When connectivity changes, it enables or disables those controls and reports the change.

```js
monitorConnectionStatus(
    () => setFeaturesDisabled(false),
    () => setFeaturesDisabled(true)
);
```

## Navigation and Troubleshooting

- Successful sign-up redirects to `confirmation.html` after requesting email verification.
- Successful manual login redirects to `home.html`.
- A verified remembered session also redirects to `home.html`.
- An unverified account is signed out and shown an “Unverified Email” alert.
- Firebase needs to be initialized before `login.js` runs. If the console reports `firebase is not defined`, check script order in `login.html`.
- If a control appears unresponsive, check for an earlier JavaScript exception and confirm its HTML `id` matches the selector in `login.js`.

## Related Pages and Utilities

- `main_pages/confirmation.html` handles the post-sign-up confirmation page.
- `main_pages/home.html` is the destination after login.
- `scripts/utils/userInfo.js` holds shared in-memory profile values.
- `scripts/utils/classUtils.js` holds shared class-related values.
- `scripts/utils/connectionUtils.js` provides connectivity helpers.
