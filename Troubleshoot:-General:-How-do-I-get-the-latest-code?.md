Run the following commands:

```
git pull origin main
npm install
npm run start
```

If you changed the code at all, this will most likely fail. You can clear out your changes by doing:

```
git checkout .
git pull origin main
npm install
npm run start
```

You can also to [git-stash](https://git-scm.com/docs/git-stash), but I won't talk about this here. You can look that one up on Google.