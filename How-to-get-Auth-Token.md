## Why?
- Captcha token is now required to get an auth token, which is used to send requests to the official DPS scheduler. The automated way is on development so here is how you can get the token manually.


## Steps
- Go to the [official appointment website](https://public.txdpsscheduler.com/)
- Turn on dev tools (F12 or Ctrl + Shift + I or Command + Shift + I for Mac)
- On the top of the dev tools, go to the Network tab
- Enter your first name, last name, zip and hit next.
- Check on the dev tools for auth endpoint (there should be 2 auth endpoint)
- Go to the one that the request method is POST

<img width="748" alt="Screenshot 2024-08-06 at 10 12 57 AM" src="https://github.com/user-attachments/assets/15d53819-d35f-465b-b371-27ed41591418">

- Go to the `response` tab and copy the token

![image](https://github.com/user-attachments/assets/c7c704d0-d487-4a8f-980d-652c63ef2953)


- Paste to the config.yml file:

```yaml
appSettings:
  # Keep this empty, if it didnt work for you, use the wiki below to obtain one
  # https://github.com/phamleduy04/texas-dps-scheduler/wiki/How-to-get-Auth-Token
  authToken: <REPLACE_ME>
```

