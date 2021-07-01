# Week 3 Report (June 21 - June 28)

- Added license browser page

- Added the login mechanism (login page, error alert, conditional login form, saving JWT tokens in cookie)

- Made cookie storage secure by adding `sameSite: 'strict'` and `secure: true` in cookies

- Added upload instructions page

- Added fossology documentation wiki link

- Added third party licenses page

- Added error 404 page

- Integrated GitHub actions for CI/CD test

- Added create folder page

## Screenshots

![Github actions](images/GithubActions.PNG)

![help license browser page](images/pages/licenseBrowser.png)

![upload Instruction page](images/pages/uploadInstruction.png)

![login page](images/pages/login/login.png)

![hidden Login Form page](images/pages/login/hiddenLoginForm.png)

![loading spinner page](images/pages/login/loadingSpinner.png)

![login error page](images/pages/login/loginError.png)

![login page](images/pages/login/login.png)

![logout page](images/pages/login/logout.png)

![Error 404 page](images/pages/Error404.png)

![Create Folder page](images/pages/Folder/CreateFolder.png)

## Pull requests

- [feat(licenseBrowser): add license browser page](https://github.com/fossology/FOSSologyUI/pull/19)

- [feat(login): add login mechanism](https://github.com/fossology/FOSSologyUI/pull/21)

- [fix(cookies): add sameSite: 'strict' in cookies](https://github.com/fossology/FOSSologyUI/pull/28)

- [feat(uploadInstructions): add upload instructions](https://github.com/fossology/FOSSologyUI/pull/29)

- [feat(wiki-link): add fossology wiki link](https://github.com/fossology/FOSSologyUI/pull/30)

- [feat(thirdPartyLicense): add third party licenses](https://github.com/fossology/FOSSologyUI/pull/31)

- [fix(404): redirect to home page if page not found](https://github.com/fossology/FOSSologyUI/pull/35)

- [feat(CI/CD): add github actions for CI/CD test](https://github.com/fossology/FOSSologyUI/pull/37)

- [feat(folder): add create folder page](https://github.com/fossology/FOSSologyUI/pull/45)