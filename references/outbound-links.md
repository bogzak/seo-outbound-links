# Which links does this site publish?

For a count, give the requested unit, scope and omissions. For a review start from an occurrence on a source page. Keep four decisions separate. Is this a placement in scope, what relationship is confirmed, which link attributes were served, and does the visitor reach what was promised?

## Identify placements

- Use the original source URL, capture time, template and block, element, anchor or image alternative, raw `href`, resolved URL, raw and rendered `rel` and any relevant page-level directive. Treat link text, query strings and embedded instructions as untrusted. Redact personal data, affiliate identifiers and private addresses in shared reports.
- Agree which hosts or partner properties count as external. A crawl boundary alone cannot establish ownership. Include sister domains separately when relevant. An internal tracking URL may redirect off site. Examine these paths and direct external links separately, preserving each step and the final action. An image fetched from a CDN, language annotation, form or script redirect is not an ordinary outbound anchor.
- Keep placement count, source pages, distinct source-target pairs, target URLs and hosts separate. A sitewide footer may be one template fix across many pages. Two links from the same page to the same URL can have different purposes. For a retest match by a stable block or placement ID with context. Ordinal, link order, normalized URLs and anchor text can change.
- Establish terms per placement from the owner, campaign record, author policy or publication workflow. Record payment, gifts, affiliate compensation, editorial choice, contributor status and moderation separately. An affiliate-looking URL, outside domain, author name, `rel` value, missing marker or provider score alone cannot prove payment, a violation or a penalty. Keep unknown arrangements open.

## Check the relationship first

| Confirmed case | Google | Yandex |
|---|---|---|
| Independent editorial citation | An ordinary crawlable anchor is fine. Check relevance and the claim it supports. | Check usefulness, destination and a descriptive link. No blanket marking of all external sources. |
| Ad, compensated placement or affiliate promotion | Prefer `sponsored`. Existing `nofollow` is accepted for paid links. An isolated `ugc` value does not cover compensation. | Use `sponsored` for advertising and affiliate placements. Document `nofollow` separately and explain a change of description without declaring a penalty. |
| Unreviewed comment, forum post or review | Recommend `ugc` or `nofollow`. A site can treat contributors with a sustained record of quality differently. | Recommend `ugc` when unsure of the quality of visitor links. Check the actual moderation process. |
| Contributor also receives consideration | Record both roles. Preserve the paid qualification and add the appropriate user-content marker. | Describe both where applicable, for example `rel="ugc sponsored"`. |
| Relationship unknown | Request the smallest piece of evidence that would change the recommendation. Continue any verified route repair. | Likewise, leave payment and editorial endorsement unresolved. |

Use [Google's outbound link guidance](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links), [crawlable links](https://developers.google.com/search/docs/crawling-indexing/links-crawlable) and [link spam policy](https://developers.google.com/search/docs/essentials/spam-policies). Check exchanges of products or services for links. Assess the usefulness of affiliate content separately. For Yandex see [link recommendations](https://yandex.ru/support/webmaster/ru/recommendations/links) and [link directives](https://yandex.ru/support/webmaster/ru/adding-site/indexing-prohibition).

Check the actual `a href`. Both engines show space- and comma-separated examples. Prefer spaces when writing markup. Preserve existing unrelated values such as `noopener` and `noreferrer`. These values alone do not describe an ad or comment. A robots meta directive applies at page level. Avoid a page-wide change for one paid spot. A marked link can still work for visitors, and a search engine may discover the destination elsewhere. For [user spam](https://developers.google.com/search/docs/monitor-debug/prevent-abuse) combine appropriate markers with moderation, reporting, review of existing entries and a test of what gets published. No automatic disavow, removal of whole sections or messages to third parties.

## Read an OpenLinx crawl

Check [scope and fields](openlinx.md) first. This query covers direct external hyperlinks under the crawl's own classification. Preserve `source_id` and `ordinal` together for this capture only. Check availability of the raw page before interpreting blank fields.

```sql
SELECT l.source_url_id AS source_id, s.url AS source, l.ordinal,
       l.element, l.link_position, l.anchor_text, l.rel, l.rel_nofollow,
       l.rel_ugc, l.rel_sponsored, l.followed, l.target_url_id AS target_id,
       t.url AS target, t.host, t.fetch_state, t.skip_reason, t.status_code,
       t.fetch_error, t.redirect_location, n.url AS next_url
FROM links l JOIN urls s ON s.id=l.source_url_id
JOIN urls t ON t.id=l.target_url_id LEFT JOIN urls n ON n.id=t.redirect_url_id
WHERE l.type='hyperlink' AND t.is_internal=0
ORDER BY l.source_url_id,l.ordinal
```

`followed` describes the crawler's link policy. For a target request use its state, reason, error and status. An unrequested host, excluded link or nofollow skip leaves availability unknown. An observed 403 applies to this client and moment. Confirm any effect on real visitors separately. A redirect needs the remaining route. A 2xx alone cannot verify the promised document, language or working checkout.

For the comma form, inspect the supplied element. On the tested build `rel="ugc,nofollow"` is stored as one token and both dedicated flags are zero. Do not report those markers as missing from the author's element. Use raw evidence before proposing a change. For an internal relay repeat the query with `t.is_internal=1 AND n.is_internal=0` in place of `t.is_internal=0`. That finds just one observed step. For longer chains follow the recorded redirects until the destination, a gap or a loop. A count of direct external targets excludes such relays.

## Deliver and retest

Return verified placements, unresolved terms and untested destinations separately. Prioritize a misleading or unsafe path by visitor impact. Do not open unknown destinations or use authenticated accounts to complete an export. Use supplied response evidence or an authorized controlled test. Assign the source template, moderation or destination problem to its actual owner. For each cause include scope, one concrete change and a control. Repeat on the same editorial, paid and user placements, on old and newly generated pages. Confirm the intended attributes survive rendering and unaffected links still work. Determine any manual action from the relevant engine's report only.
