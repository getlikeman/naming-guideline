# naming-guideline

[![skills.sh](https://skills.sh/b/getlikeman/naming-guideline)](https://skills.sh/getlikeman/naming-guideline)

An agent skill that audits the names in a project and reports which ones to change and why. Agents
also use it to pick a good name while they write code.

The rules come from [kettanaito/naming-cheatsheet](https://github.com/kettanaito/naming-cheatsheet).
The audit steps are new. Everything is in [SKILL.md](SKILL.md).

## Install

```sh
npx skills add getlikeman/naming-guideline -g
```

## Use

```
/naming-guideline audit src/users
/naming-guideline audit my uncommitted changes
```

The audit only reads and reports. Tell the agent which findings to rename.

## License

MIT. The original cheatsheet is © Artem Zakharchenko, see [LICENSE](LICENSE).
