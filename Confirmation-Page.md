<img width="1360" height="450" alt="image" src="https://github.com/user-attachments/assets/6376ed40-f203-4c2e-af94-95bed9f5f3ae"/>

# Confirmation Page

This article documents the account confirmation page implemented by `main_pages/confirmation.html`, `scripts/confirmation.js`, and `styles/confirmation.css`. The page appears after a successful account creation and explains that the user must verify their email before signing in.

## Files and Dependencies

| File | Responsibility |
|---|---|
| `main_pages/confirmation.html` | Confirmation message, welcome-name placeholder, contact link, Continue button, and confetti image |
| `scripts/confirmation.js` | Reads the temporary name, handles navigation and connectivity, and controls confetti visibility |
| `styles/confirmation.css` | Page layout, typography, button and confetti presentation |
| `scripts/utils/connectionUtils.js` | Provides browser online detection and online/offline event listeners |
| `scripts/login.js` | Creates the account, requests verification email, stores the temporary name, and navigates here |

The page loads its behavior as an ES module and does not initialize Firebase itself:

```html
<script type="module" src="../scripts/confirmation.js"></script>
<link rel="stylesheet" href="../styles/confirmation.css">
```

## Frontend Structure

The page has a welcome heading, a paragraph with `id="replacePlaceholderName"`, instructions for finding the verification email, a contact mail link, a `#continue` button, and an image with `id="confetti"`.

The Continue button returns the user to the login page:

```js
document.getElementById('continue').addEventListener('click', function () {
    window.location.replace('login.html');
});
```

`window.location.replace()` replaces the current history entry, so the native back button on the browser does not return to the confirmation screen from that entry.

## Name Handoff from Sign-Up

After Firebase Authentication creates an account, `login.js` stores the entered name temporarily and redirects to this page:

```js
localStorage.setItem('tempUserName', name);
window.location.replace('confirmation.html');
```

On page load, `confirmation.js` reads the value and replaces the welcome placeholder. It then removes the temporary value so it is not reused on a later visit:

```js
const replacedName = localStorage.getItem('tempUserName');

if (replaceName && replacedName) {
    replaceName.innerHTML = `Welcome, ${replacedName} <3`;
    localStorage.removeItem('tempUserName');
}
```

If `tempUserName` is missing, the HTML placeholder remains visible. This page does not verify the Firebase account itself and does not perform backend reads or writes. Email verification is requested by the sign-up handler in `login.js`; this page just provides the next-step instructions.

## Connectivity Behavior

The page checks `navigator.onLine` through `isBrowserOnline()`. If offline on load, it shows a browser alert and disables the Continue button. It registers `online` and `offline` listeners to update the button state and show an alert when connectivity changes:

```js
monitorConnectionStatus(
    () => setFeaturesDisabled(false),
    () => setFeaturesDisabled(true)
);
```

The page itself is informational, so the Continue control is the only interactive feature disabled by this check.

## Confetti Animation

The confetti GIF is initially controlled by CSS and JavaScript. After a short delay, the script displays it and hides it 1.5 seconds later:

```js
setTimeout(() => {
    confetti.style.display = 'block';

    setTimeout(() => {
        confetti.style.display = 'none';
    }, 1500);
}, 50);
```

The image source is `/assets/confetti.gif` in the HTML.

## User Flow

1. The user completes account creation on the login page.
2. The login handler requests a Firebase verification email, signs out, and redirects to `confirmation.html`.
3. This page displays the stored name and instructions to verify the email, including checking spam or junk folders.
4. The user presses Continue to return to `login.html`.
5. The login handler checks `user.emailVerified` and blocks access to the home page until verification succeeds.

## Related Files

- `main_pages/login.html` and `scripts/login.js` — account creation and verification-email request.
- `scripts/utils/connectionUtils.js` — connectivity helpers.
- `styles/confirmation.css` — visual styles for this page.
