## Automation Playwright

#### Some useful powershell command

**Set powershell execution policy**

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Disable SSL/TLS Certificate Verification**
```
$env:NODE_TLS_REJECT_UNAUTHORIZED="0"
```

**Store browsers in a custom folder**

```
$env:PLAYWRIGHT_BROWSERS_PATH="C:\pw-browsers"
```

#### Set github global parameters

```
git config --global user.name "<user-name>"
git config --global user.email "<user-email>"
git config --global user.password "<user-password>"
```

#### Clone github repository from remote to local

```
git clone https://github.com/automation-code/Automation-Playwright.git
```

#### Setup project after clone repository from remote to local

```
cd Automation-Playwright
npm install
```

#### Pull latest code from target branch

```
git branch --show-current
git branch -a
git checkout "<branch-name>"
git pull origin "<branch-name>"
```

#### Push local code to remote repository

```
git init
git add .
git commit -m "Automation Playwright"
git branch -M main
git remote add origin https://github.com/automation-code/Automation-Playwright.git
git push -u origin main
```

#### Installing Playwright

```
npm init playwright@latest
```

#### Check Playwright installed version

```
npx playwright --version
```

#### Update Playwright

```
npm install -D @playwright/test@latest
npx playwright install --with-deps
```

#### Run Playwright Test

```
npx playwright test
```

#### Run Playwright Test in UI Mode

```
npx playwright test --ui
```

#### Run Playwright test headed mode

```
npx playwright test --headed
```

#### Run Playwright tests on different browsers

To specify which browser you would like to run your tests on, use the --project flag followed by the browser name.

```
npx playwright test --project=webkit
npx playwright test --project=firefox
npx playwright test --project=chromium
```

To specify multiple browsers to run your tests on, use the --project flag multiple times followed by each browser name.

```
npx playwright test --project=webkit --project=firefox --project=chromium
```

#### Run Playwright specific tests

Run a single test file, pass in the test file name that you want to run.

```
npx playwright test landing-page.spec.ts
```

Run a set of test files from different directories, pass in the directory names that you want to run the tests in.

```
npx playwright test tests/todo-page/ tests/landing-page/
```

Run files that have landing or login in the file name, simply pass in these keywords to the CLI.

```
npx playwright test landing login
```

To run a test with a specific title, use the -g flag followed by the title of the test.

```
npx playwright test -g "add a todo item"
```

Run tests at a specific line

```
npx playwright test my-spec.ts:42
```

Disable parallelization

```
npx playwright test --workers=1
```

#### Run Playwright last failed tests

To run only the tests that failed in the last test run, first run your tests and then run them again with the --last-failed flag.

```
npx playwright test --last-failed
```

#### Run in debug mode with Playwright Inspector

To debug all tests, run the Playwright test command followed by the --debug flag.

```
npx playwright test --debug
```

To debug one test file, run the Playwright test command with the test file name that you want to debug followed by the --debug flag.

```
npx playwright test example.spec.ts --debug
```

To debug a specific test from the line number where the test is defined, add a colon followed by the line number at the end of the test file name, followed by the --debug flag.

```
npx playwright test example.spec.ts:10 --debug
```

#### Clear playwright cache

```
npx playwright clear-cache
```

#### Open HTML Test Reports

```
npx playwright show-report
```
