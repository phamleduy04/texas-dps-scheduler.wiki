If you are new to this or not a developer, I would suggest using Github Codespaces because that just requires you to have a browser. Details below

## Github Codespaces
> [!NOTE]  
> Github Codespace might get issues with token acceptance. If you get 403s try using local method.

  - Youtube Video [Here](https://youtu.be/H1cYwQ16sws)
  ### Free user get 60 hours/month (which is plenty for your need if you only need 1-2 appointment/month)

  - Go to the code section and press the green "Code button"  
  - Go to Codespaces → Create Codespace on main
  - Duplicate `example.config.yml` and rename it to `config.yml`
  - Edit `config.yml` to your preferences.
  - Open hamburger menu on the left pane -> terminal -> open new terminal
  - Type `npm install` and enter.
  - Wait until the command run correctly, type `npm run start` and enter.
  - **If you want to change config after you run or just stop the app, just use Ctrl + C in the terminal and it will stop**
  - After you done you will get an email and a text (if you set your phone number)
> [!WARNING]  
> REMEMBER to destroy your codespace, or it will use up your allowance (60 hours/month for free users). Check your current allowance [here](https://github.com/settings/billing/summary)

## Run on your computer
- Ensure you installed [node.js](https://nodejs.org/en/) on your computer. (LTS version)
- Clone/Download the repo and unzip
- Open powershell/terminal in the unzipped folder
- Install dependencies (`npm install`)
- Install chromium (`npx patchright install --with-deps --no-shell chromium`)
- Copy `example.config.yml` to `config.yml` and edit it to your preference.
- `npm run start`

> [!NOTE]  
> If you get error `running script is disabled on this system`. Do this:
> - Open Powershell as administrator, run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

## Run using docker-compose
- Clone the repo
- Copy `example.config.yml` to `config.yml` and edit it to your preference.
- `docker-compose up` 

