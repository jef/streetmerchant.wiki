# New instructions

- Navigate to your `nvidia-snatcher` folder (example: `C:\nvidia-snatcher` or `/Users/username/nvidia-snatcher`)
- Run `npm run test:notification`

---

# Old instructions

### You must have a Gmail account to send emails.

- Navigate to your `nvidia-snatcher` folder (example: C:\nvidia-snatcher)
- Open the `src` folder
- Open the `store` folder
- Edit `evga.ts` with notepad or your text editor of choice
- On line 9 replace `url: 'https://www.evga.com/products/productlist.aspx?type=0&family=GeForce+30+Series+Family&chipset=RTX+3080',` with `url: 'https://www.google.com',` and save
- Stop the bot from running with with <kbd>Ctrl</kbd> + <kbd>C</kbd>
- Type `npm run start`
- You should receive a notification that there is an EVGA card in stock and a browser window will open.  Check your email.
- **Do not forget to change your EVGA URL back and restart the bot!**

### I saw the alert and a browser opened to Google, but I didn't get an email. 

- Verify if you are using 2FA (Two Factor Authentication).  **If you are using 2FA, you will need to create an [app password](https://myaccount.google.com/apppasswords) and use this instead of your Gmail password.**
- I you are not using 2FA verify your email address and password are properly input into your `.env` file`EMAIL_USERNAME="youremailhere@gmail.com"` `EMAIL_PASSWORD="yourpasswordhere"`

### I didn't see an alert and no browser opened.

- Verify the configuration of your `evga.ts` file be sure the Google URL is properly formatted