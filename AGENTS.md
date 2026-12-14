# AGENTS.md

Scope: this file applies to the whole repository.

## Project shape

- This repo stores personal proxy rules and client profiles.
- `profiles/mihomo.yaml` is the primary maintained config for mihomo-based clients such as OpenClash, Clash Verge Rev, and FlClash.
- `profiles/loon.conf` is the maintained Loon profile derived from the mihomo routing model while preserving Loon scripts and plugins.
- `profiles/quantumultx.conf` is the Quantumult X profile migrated from `profiles/loon.conf`; keep group names, routing, scripts, and rewrite entries equivalent to the Loon profile.
- `scripts/` holds the Loon-used scripts and `myCookie.conf` vendored from lonely06/Quanx; keep this tree lean and do not add unused scripts.
- `sub-store/` holds Sub-Store collection scripts. Do not mix them into Loon `scripts/`.
- `rules/direct.list` and `rules/proxy.list` are small self-maintained rule lists shared by profiles.
- Keep the repository lean. Prefer direct edits to rules and profiles over adding generators, build steps, or extra tooling.

## Editing rules

- Preserve existing group names, emoji labels, and rule order unless a coordinated rename is required.
- Keep `🧭 节点选择` first in business groups such as `🚀 默认代理` and `💬 社交平台`. Do not put it first in `🎯 直连` or `🕳️ 漏网之鱼`.
- Define `🧭 节点选择` and `🌐 全部节点` at the top of `proxy-groups` so they appear first in the client UI.
- Keep `🎯 直连` as the leaf `直连` (mihomo) or `DIRECT` (Loon) then `🧭 节点选择` only, and put it last in `proxy-groups`.
- In `profiles/mihomo.yaml`, `🪟 Microsoft`, `🍎 Apple`, and `🕳️ 漏网之鱼` carry the full business-group member list (`🎯 直连` first to keep the direct default, then `🧭 节点选择`, the regional auto groups, and `🌐 全部节点`). In `profiles/loon.conf` and `profiles/quantumultx.conf` they remain `🎯 直连` then `🧭 节点选择` only.
- Keep `rules/direct.list` for destinations that should be forced direct.
- Keep `rules/proxy.list` for destinations that should be forced through proxy.
- When a destination changes, check every maintained profile that duplicates logic or names, especially `profiles/mihomo.yaml`, `profiles/loon.conf`, and `profiles/quantumultx.conf`.
- For Loon changes, keep `Remote Rule` targets and plugin `policy=` values aligned with existing policy group names.
- Keep rules as small as practical. Start with the narrowest useful match and avoid unnecessary complexity.
- Do not change remote rule URLs or provider sources unless the user asked for it.
- Leave unrelated user changes alone.

## mihomo-specific notes

- `profiles/mihomo.yaml` should stay valid YAML.
- Keep the placeholder `proxy-providers` structure unless the task is to redesign subscriptions.
- Do not casually rename strategy groups. DNS policies and rules may refer to the group names through `#<group name>` suffixes or `RULE-SET` targets.
- Keep the `🕳️ 漏网之鱼` group defaulting to direct first unless the user explicitly asks to change the fallback behavior.
- Keep the config simple; do not add heavy leak-prevention logic unless the user explicitly asks for it.

## DNS rules

- Be careful when editing `dns:` in `profiles/mihomo.yaml`.
- Preserve `respect-rules: true` unless the user explicitly asks to change how DNS connections are routed.
- Preserve `enhanced-mode: fake-ip` for the current TUN transparent-proxy setup unless the task is specifically about DNS mode.
- Keep `direct-nameserver` on domestic DNS resolvers unless the user asks for another direct-DNS strategy.
- Keep `direct-nameserver-follow-policy: false` unless the user explicitly wants direct DNS to follow `nameserver-policy`.
- When using DNS policy entries with a proxy group suffix, make sure the suffix exactly matches an existing strategy group name, for example `#🤖 AI` or `#💬 社交平台`.

## Rule-provider notes

- Prefer MetaCubeX `meta-rules-dat` `.mrs` rule sets for mihomo remote providers.
- For npm, use the `npmjs.mrs` geosite rule set name.
- For PyPI / Python package ecosystem rules, use the `python.mrs` geosite rule set name.
- Keep custom `rules/direct.list` and `rules/proxy.list` in classical text format.

## File-specific notes

- `profiles/mihomo.yaml`: primary profile; preserve YAML syntax, strategy group names, DNS policy links, and rule-provider references.
- `profiles/loon.conf`: preserve Loon section layout, strategy group names, Remote Filter usage, Remote Rule policy targets, scripts, remote scripts, plugins, and MITM entries. Keep `[Script]` cron `script-path` URLs and the Script-Hub `myCookie.conf` plugin URL aligned with `scripts/` in this repo.
- `profiles/quantumultx.conf`: preserve Quantumult X section layout and equivalence with `profiles/loon.conf` (group names, `force-policy=` targets, `server-tag-regex` filters, task cron URLs, rewrite entries). Quantumult X has no WireGuard support and no `ssid` policy, so the Loon `🏠 Home` home-routing (WireGuard node, `fn.lone1.top`, `192.168.2.0/24`) is omitted entirely from the Quantumult X profile. Self-maintained rule lists need `opt-parser=true`; blackmatrix7/QuixoticHeart QuantumultX lists use `opt-parser=false`.
- `scripts/myCookie.conf`: keep enabled script URLs pointed at this repo's `scripts/` raw paths; keep the file lean and do not add commented unused rules back unless the user asks.
- `sub-store/flow-alert.js`: keep Bark URL format declared in-script; keep usage and expiry alerts on separate cooldowns; do not hardcode collection tags; do not put device keys in the repo.
- `rules/direct.list`: add only clear direct destinations.
- `rules/proxy.list`: add only clear proxy-only destinations.
- `README.md`: update it when the repo structure, supported clients, DNS strategy, rule categories, or sourcing strategy changes.

## Validation

- Check syntax after edits: YAML for mihomo, INI-like syntax for Loon, plain text for rule lists.
- Verify that renamed groups or rule keys still match every reference in the repo.
- Search the tree before finishing if a change touches shared names, URLs, rule-provider keys, or strategy group names.

## Commit Message

- Generate the commit message from the actual diff, not from a generic task label.
- Use this required format:

  ```text
  - <真实汇总信息>
    1. <真实明细 1>
    2. <真实明细 2>
  ```

- The summary must mention the changed area and actual outcome.
- Each numbered item must describe one real change from the diff.
- Prefer 2-4 numbered items.
- Include preserved behavior when it matters, such as rule order, fallback behavior, DNS strategy, remote URLs, or existing group names.
- Do not use vague summaries such as `Optimize config`, `Update files`, `Fix rules`, `规范提交`, or `修正 commit message`.

Example:

```text
- 优化 Loon 策略组与 GitHub 分流
  1. 将策略组命名调整为与 mihomo.yaml 一致的图标风格
  2. 新增 👨🏿‍💻 GitHub 独立策略组并改写 GitHub 规则目标
  3. 保留 direct/proxy 规则集顺序和 GEOIP CN 直连兜底
```

## Style

- Keep comments concise and consistent with the surrounding file.
- Prefer ASCII in prose unless the nearby content or user-facing labels rely on Chinese or emoji.
- Do not rewrite large unrelated sections just for formatting.
