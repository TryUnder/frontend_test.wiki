# Frontend-test Project

This repository is a solution to the recruitment task.

## Frontend-test Project

* The project implementation is based on React.
* The directory structure of the project `frontend_test\react_solution\src\`:
    * The `components` directory contains three main components. `Header.jsx` is responsible for rendering the header, `Content.jsx` for the main part of the page, and `Footer.jsx` for the footer.
    * `data\data.json` - A set of sample data necessary for testing the functionality of the second block of the application.
    * `scss\` - Files responsible for styling the main components of the application.

## Goal
The main goal of the application has been successfully achieved, namely:

* The sliced page fills the entire browser window. The main breakpoint differentiating the application running in a desktop environment from a mobile environment is set to a width of <960px. Different styles are applied to ensure the page displays correctly on mobile devices.
* The header is fixed to the top, and the logo links to "/".
* Radiobuttons have been implemented to most accurately reflect the design appearance.
* The functionality related to appending and replacing text works correctly, and everything is saved to the browser's local storage.
* The `Show` button in the footer slides out a frame, from which the `SHOW PERSONAL DATA` button appends the author's name to the header, and the `RESET SETTINGS` button reloads the page.

## Additional Tasks
✅ Embedding the entire task in a JS framework (preferably Angular) - <b>React was used.</b>
<br /> ✅ No graphic files in the final project (no files of type jpg, gif, png, svg).
<br /> ✅ CSS IS AWESOME in the footer - when hovering with the mouse, the frame (without text) should perform an animated rotation.
<br /> ✅ Use of BEM.
<br /> ✅ Adherence to a11y principles.
<br /> ✅ Logical use of rem, em, vh, vw units (resulting in minimal use of the px unit) - to ensure responsiveness with the minimal amount of code.
<br />⬜ Mobile first.
<br /> ✅ When appending content, ensure that in the last block, the contents are sorted alphabetically.
<br /> ✅ When appending content, if the content cannot be unique, display an appropriate message (e.g., alert/dialog/modal).
<br /> ⬜ Button in the footer ("show") that slides out the frame without using JS.
<br /> ✅ Deploy the work result to a free platform (e.g., netlify/heroku). - [Link](https://chipper-gingersnap-914633.netlify.app/)

## Installation
Run the following commands in the terminal to install the project.
* `git clone https://github.com/TryUnder/frontend_test.git`
* `cd frontend_test/react_solution`
* `npm install`
* `npm start`

## Desktop Version Preview
![desktop](https://github.com/user-attachments/assets/a0daeae2-faf4-46cf-8510-534a482af88d)

## Mobile Version Preview
![mobile](https://github.com/user-attachments/assets/6e05b973-2d24-4a00-b4ba-c79374555a8c)
