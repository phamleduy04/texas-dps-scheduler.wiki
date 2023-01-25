If you are new to this or not a developer, I would suggest using [replit](#replit-easiest-way) because that just requires you to have a browser. Details below

## Replit (easiest way)
Check out the [youtube video](https://youtu.be/7VFo3wvVrUM). It is a little bit outdated but still contains information to set it up correctly :)

[![Run on Repl.it](https://repl.it/badge/github/phamleduy04/texas-dps-scheduler)](https://replit.com/github/phamleduy04/texas-dps-scheduler)

- Import the code from GitHub (button above or manually import)
- Duplicate `example.config.yml` and rename it to `config.yml`. 
- Edit `config.yml` to your information.
- Make sure the `webserver` option is set to `true` in `config.yml` file.
- Press Run :)
- If you use a free plan please use monitor services like [uptimerobot](https://uptimerobot.com/) or [cron-job](https://cron-job.org/en/).

## Run on your computer
- Make sure you installed [node.js](https://nodejs.org/en/) on your computer.
- Clone the repo
- Install dependencies
- Copy `example.config.yml` to `config.yml` and edit it to your preference.
- `npm install`
- `npm run start`

## Run using docker-compose
- Clone the repo
- Copy `example.config.yml` to `config.yml` and edit it to your preference.
- `docker-compose up` 

