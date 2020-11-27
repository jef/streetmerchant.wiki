Was able to get it working on Heroku by doing the following:

1. Create a `Procfile` in the root directory of the project and add the following line:

`worker: npm run start:production`

We use `worker` or else Heroku will timeout by attempting to bind to a `port`. Also notice we're using the `start:production` target. When you push to Heroku, your code is already compiled by `tsc`.

2. Update `puppeteer` args in the `main` function in `index.ts`
```
const args: string[] = [
  '--no-sandbox',
  '--disable-setuid-sandbox'
];
```

3. Add the puppeteer buildpack in settings in your Heroku dashboard:

Manually add `https://github.com/jontewks/puppeteer-heroku-buildpack` to the "buildpacks" list