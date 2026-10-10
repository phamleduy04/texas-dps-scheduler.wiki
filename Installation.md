> [!TIP]
> **Too much work to set this up yourself?** Let [License Now TX](https://licensenowtx.com) find and book your DPS appointment for you.
> Use code **`BETATEST`** at checkout for **40% off**: $6 instead of $10. (first 100 users)

Youtube video link: https://youtu.be/YdxDm3GPcWQ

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

