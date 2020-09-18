## Installation

[Instructions](https://github.com/jef/nvidia-snatcher#installation-and-prerequisites) on the `README.md` should be sufficient, but there is one catch:

If you're getting a window like this:

![image](https://user-images.githubusercontent.com/12074633/93616357-a36bf180-f9a2-11ea-82fa-da2a44807802.png)

Then run this command:

```sh
sudo codesign --force --deep --sign - ./node_modules/puppeteer/.local-chromium/mac-800071/chrome-mac/Chromium.app
```

The `mac-800071` may be different on your machine, so I would start from `./node_modules/puppeteer/.local-chromium` and auto complete from there.