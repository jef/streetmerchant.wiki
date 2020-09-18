### Windows Installation:

- Download & Install [Node.js 14](https://nodejs.org/en/)
- Download & Install [git](https://git-scm.com/)
- Open Windows Comand Prompt
- Type `CD C:\` to change directory to the root C: drive
- Type `git clone https://github.com/jef/nvidia-snatcher.git`
- Navigate to the newly created `C:\nvidia-snatcher\` in Windows Explorer
- Rename the file `.env.example` to `.env`
- Edit `.env` file to your liking using notepad or similar and save
    - More on this in [customization](#Customization)
- In Windows Command Prompt type `npm run start` from the `C:\nvidia-snatcher\` directory

### Customization

There is not much to configure (as of now), but there are some options that you can choose to utilize.

First, you're going to need to copy the `.env.example` to `.env`. The current options are:

| **Environment variable** | **Description** |
|:---:|:---:|
| `EMAIL_USERNAME` | Gmail address; e.g. `jensen.robbed.us@gmail.com` |
| `EMAIL_PASSWORD` | Gmail password; see below if you have MFA |
| `STORES` | List of [stores](#Supported-stores) you want to be scraped; optional, default: `nvidia` |

> :point_right: If you have multi-factor authentication (MFA), you will need to create an [app password](https://myaccount.google.com/apppasswords) and use this instead of your Gmail password.