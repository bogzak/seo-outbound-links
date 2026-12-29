# SEO Outbound Links

**One URL can appear in three very different places.** Check editorial citations, compensated offers, comments, redirects and mixed link attributes in Google and Yandex. Work from a snippet, mockup, placement sheet, crawler export or existing OpenLinx data.

## One target, three placements

| Location | Confirmed relationship | Served markup | What to do |
|---|---|---|---|
| Article | Independent source | Ordinary anchor | Verify the claim and keep the citation if useful. |
| Sidebar | Paid offer | `rel="noopener"` | Add `sponsored` while preserving `noopener`. |
| Comment | Visitor submission | `rel="ugc,nofollow"` | Keep moderation. Check the original tokens before interpreting two zero crawler flags. |

These are three placements and one target. Test each occurrence separately. Check the final destination and the visible promise even after the attributes are correct. See [the full example](references/outbound-links-cases.md). No network request or paid API is needed to evaluate a supplied sample.

## Ask for a review

> Match each placement to our campaign and moderation records. What should the template change, what can stay, which destinations are still unknown and how do we verify the next export?

[Examples](examples/english.md) · [Audit guide](references/outbound-links.md) · [Browse all SEO skills for Google and Yandex](https://github.com/bogzak/seo-skills)

## Install

Review the [skill instructions](SKILL.md). From your project directory, run the [skills CLI](https://github.com/vercel-labs/skills) for the agents you use.

```sh
npx skills add bogzak/seo-outbound-links --project --agent codex --agent claude-code
npx skills list --project
```

Open a new session. Use `$seo-outbound-links` in Codex or `/seo-outbound-links` in Claude Code.

For a specific version, open the [releases](https://github.com/bogzak/seo-outbound-links/releases), download `seo-outbound-links.zip` and verify it against `SHA256SUMS`. Extract the ZIP into an empty folder. Place the entire `seo-outbound-links` folder in `.agents/skills/` for Codex or `.claude/skills/` for Claude Code.

For a manual update, save your edits outside the skills directory. Move the previous skill folder out of that directory before installing the new one. Extracting over an old copy can leave retired files in place.

If you extracted the folder next to your project, you can also install it from there.

```sh
npx skills add ../seo-outbound-links --project --agent codex --agent claude-code
```

For a manual review in chat, attach the Markdown edition and a redacted sample.

[Changes](CHANGELOG.md) · [MIT](LICENSE)
