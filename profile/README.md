# always-day-1

Small, public, dependency-light tools for everyday engineering work.

## Every pull request is gated

All repositories in this organization run [publish-guard](https://github.com/always-day-1/publish-guard) on pull requests and pushes. It blocks emails, IP addresses, API tokens, key material and public enterprise identifiers in files, commit history, author identities and PR descriptions, and never prints the matched values.

publish-guard does **not** guarantee 100% coverage of personal information. Contributors are responsible for their own personal terms — names, host names, private project code names — via a personal rule file:

```bash
publish-guard install-hook                            # local pre-push gate
$EDITOR ~/.config/publish-guard/personal.yaml         # your private terms, never committed
```

新仓库在 *Actions → New workflow* 选用 **publish-guard** 模板即可挂载；个人姓名、开发机名、私有代号由各自的本地 / 私有规则负责，公共门禁不做 100% 保障。
