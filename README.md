## Automation Playwright

### Some useful window powershell command
***Set windows PowerShell execution policy***
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

***Skip playwright browser download***
> $env:PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD="1"

***Store browsers in a custom folder***
> $env:PLAYWRIGHT_BROWSERS_PATH="C:\browsers"

### Set github global parameters
> git config --global user.name "user-name" <br>
> git config --global user.email "user-email" <br>
> git config --global user.password "user-password"

### Clone github repository from remote to local
> git clone https://github.com/automation-code/Automation-Playwright.git

### Setup project after clone repository from remote to local
> cd Automation-Playwright <br>
> npm install

### Pull latest code from target branch
> **Check current branch in git repository** <br>
> git branch --show-current <br>

> **Show all branch in git repository** <br>
> git branch -a <br>

> git checkout "branch-name" <br>
> git pull origin "branch-name"

### Push local code to remote repository
> git init <br>
> git add . <br>
> git commit -m "Automation Playwright" <br>
> git branch -M main <br>
> git remote add origin https://github.com/automation-code/Automation-Playwright.git <br>
> git push -u origin main

### Installing Playwright
> npm init playwright@latest

### Check Playwright installed version
> npx playwright --version

### Update Playwright
> npm install -D @playwright/test@latest <br>
> npx playwright install --with-deps

### Running Playwright Test
> npx playwright test

### Open HTML Test Reports
> npx playwright show-report

### Running Playwright Test in UI Mode
> npx playwright test --ui

