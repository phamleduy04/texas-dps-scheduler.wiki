## Why?
- Use to send requests to the official DPS scheduler, if dont have this all request to DPS scheduler will be rejected. The free and automated way like broswer method are not stable.


## Steps
- Go to the [official appointment website](https://public.txdpsscheduler.com/)
- Turn on dev tools (F12 or Ctrl + Shift + I or Command + Shift + I for Mac)
- On the top of the dev tools, go to the Network tab
- Enter your first name, last name, last4SSN and hit next.

> [!NOTE]
> Make sure your first name, last name, last4SSN are **the exact same** with your `config.yml` file. If not the token will be rejected when you start hold/booking the slot.

- Check on the dev tools for auth endpoint (there should be 2 auth endpoint)
- Go to the one that the request method is POST

<img width="748" alt="Screenshot 2024-08-06 at 10 12 57 AM" src="https://github.com/user-attachments/assets/15d53819-d35f-465b-b371-27ed41591418">

- Go to the `response` tab and copy the token

![image](https://github.com/user-attachments/assets/c7c704d0-d487-4a8f-980d-652c63ef2953)


