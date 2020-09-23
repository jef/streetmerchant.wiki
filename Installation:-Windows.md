## Installation

- Download & Install [Node.js 14](https://nodejs.org/en/)
- Download & Install [git](https://git-scm.com/)
- Open Windows Comand Prompt
- Type `CD C:\` to change directory to the root C: drive
- Type `git clone https://github.com/jef/nvidia-snatcher.git`
- Type `CD nvidia-snatcher`
- Type `npm install`
- Navigate to the newly created `C:\nvidia-snatcher\` in Windows Explorer
- Rename the file `.env.example` to `.env`
- Edit `.env` file to your liking using notepad or similar and save
    - More on this in [`README.md#customization`](https://github.com/jef/nvidia-snatcher#customization)
- In Windows Command Prompt type `npm run start` from the `C:\nvidia-snatcher\` directory

At any point you want the program to stop, use <kbd>Ctrl</kbd> + <kbd>C</kbd>.

## Bot Update

- End the bot by pressing <kbd>Ctrl</kbd> + <kbd>C</kbd>.
- Type `git pull origin main`
- Type `npm install` (only required if there are new dependencies)
- Type `npm run start`

## Audio Notifications

This is required to make audio notifications work in Windows

- Download [cmdmp3 binaries](https://discordapp.com/channels/756303724095471617/756490034500075641/758354851099967510)
- Extract all .exe files directly into your `C:\nvidia-snatcher\`
- Place your notification sound in your `C:\nvidia-snatcher\`
- Update your `.env` to include `PLAY_SOUND=soundname.wav` (supported file types: wav, mp3, flac)
- Save your `.env`
- Restart the bot with <kbd>Ctrl</kbd> + <kbd>C</kbd> then `npm start run`

### Extras

It may be helpful to show file extensions. Winzip has a [good article](https://support.winzip.com/hc/en-us/articles/115011457948-How-to-configure-Windows-to-show-file-extensions-and-hidden-files) on this.

---

For further customization, visit the [`README.md#customization`](https://github.com/jef/nvidia-snatcher#customization) for the most up-to-date settings.