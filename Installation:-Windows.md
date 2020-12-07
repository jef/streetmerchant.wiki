## Installation

- Download & Install [Node.js 14](https://nodejs.org/en/)
- Download & Install [git](https://git-scm.com/)
- Open Windows Comand Prompt
- Type `CD C:\` to change directory to the root C: drive
- Type `git clone https://github.com/jef/streetmerchant.git`
- Type `CD streetmerchant`
- Type `npm install`
- Navigate to the newly created `C:\streetmerchant\` in Windows Explorer
- Copy `.env-example` as `.env` using `COPY .env-example .env`
- Edit `.env` file to your liking using notepad or similar and save
    - More on this in [`README.md#customization`](https://github.com/jef/streetmerchant#customization)
- In Windows Command Prompt type `npm run start` from the `C:\streetmerchant\` directory

At any point you want the program to stop, use <kbd>Ctrl</kbd> + <kbd>C</kbd>.

## Bot Update

- End the bot by pressing <kbd>Ctrl</kbd> + <kbd>C</kbd>.
- Type `git pull origin main`
- Type `npm install` (only required if there are new dependencies)
- Type `npm run start`

## Audio Notifications

This is required to make audio notifications work in Windows

- Download [cmdmp3 binaries](http://www.mailsend-online.com/wp/cmdmp3new.zip)
- Extract all .exe files directly into your `C:\streetmerchant\`
- Place your notification sound in your `C:\streetmerchant\`
- Update your `.env` to include `PLAY_SOUND=soundname.wav` (supported file types: wav, mp3, flac)
- Save your `.env`
- Restart the bot with <kbd>Ctrl</kbd> + <kbd>C</kbd> then `npm start run`

### Extras

It may be helpful to show file extensions. Winzip has a [good article](https://support.winzip.com/hc/en-us/articles/115011457948-How-to-configure-Windows-to-show-file-extensions-and-hidden-files) on this.

---

For further customization, visit the [`README.md#customization`](https://github.com/jef/streetmerchant#customization) for the most up-to-date settings.