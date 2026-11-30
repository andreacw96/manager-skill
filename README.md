# manager has moved

This plugin now lives in [andreacw96/skills](https://github.com/andreacw96/skills/tree/main/plugins/manager), together with my other agent skills. This repo is archived and gets no updates.

## Install from the new repo

In Claude Code:

```
/plugin marketplace add andreacw96/skills
/plugin install manager@andreacw96-skills
```

If you installed from this repo before, remove the old one first:

```
/plugin uninstall manager@manager-skill
/plugin marketplace remove manager-skill
```

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add andreacw96/skills --skill manager
```
