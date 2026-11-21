# Pinned-posts view-count check — @all.purpose.nutrition

**Run date:** 2026-11-21 · **Actor:** `apify~instagram-scraper` · **Input:** `resultsType: "posts"`, `resultsLimit: 8`
**Purpose:** identify the pinned posts and their exact view counts, to reconcile a Reel reported at **10.4M views** in the Instagram app.

## Headline findings

1. **No pinned posts were returned.** Every one of the 8 items has `isPinned: false`. The actor returned the 8 most recent posts (2026-11-06 → 2026-11-21) in feed order — it did **not** surface pinned posts first in this run. So the pinned Reels (including the claimed 10.4M one) are not in this result set.
2. The only view/play field present on video items is `videoPlayCount` (no `videoViewCount`, `igPlayCount`, `playCount`, or `viewCount` in the raw items). Image/Sidecar posts carry no view field at all.
3. **None** of these 8 shortCodes exist in `dashboard/data.json` `allPosts` (1133 posts, generated 2026-11-16T13:14:16.642Z) — the stored history predates all of them.
4. For reference, the highest-viewed post in our stored history is **DJwt-SEuHM6** at **4,803,268** views ("Which stage of Hashimoto’s are you in?👇"). Nothing stored or scraped here reaches 10.4M, so the 10.4M Reel remains unreconciled by this run.

**Next step suggestion:** pinned posts need either a larger `resultsLimit` pull (pinned posts are usually within the full history anyway) or the profile-details scrape; alternatively reconcile the 10.4M Reel by its direct URL via `directUrls: ["https://www.instagram.com/reel/<shortCode>/"]`.

## The 8 returned posts (feed order by timestamp)

| shortCode | timestamp (UTC) | type | isPinned | videoPlayCount | likes | comments | in data.json? | caption (first line) |
|---|---|---|---|---:|---:|---:|---|---|
| [DgAStq0DNv9](https://www.instagram.com/p/DgAStq0DNv9/) | 2026-11-21T13:02:54.000Z | Image | false | — | 27 | 1 | no | The tallest tower in this picture is your supplement stack. |
| [Df7sP3FpTOE](https://www.instagram.com/p/Df7sP3FpTOE/) | 2026-11-19T18:11:11.000Z | Video (Reel) | false | 754 | 10 | 2 | no | You do not lose weight because you picked the right diet.  |
| [Df7Rr3MDuzf](https://www.instagram.com/p/Df7Rr3MDuzf/) | 2026-11-19T14:17:51.000Z | Sidecar | false | — | 52 | 21 | no | I tell a lot of women with Hashimoto’s to go gluten-free. I tell just as many th |
| [Df5p-VGpP9V](https://www.instagram.com/p/Df5p-VGpP9V/) | 2026-11-18T23:12:47.000Z | Video (Reel) | false | 2,437 | 33 | 9 | no | If your labs look fine and you’re still dragging yourself through the day, this  |
| [Df4klc2HAJG](https://www.instagram.com/p/Df4klc2HAJG/) | 2026-11-18T13:06:15.000Z | Video (Reel) | false | 661 | 17 | 0 | no | Even if you’re fully relying on thyroid medication, perimenopause can still affe |
| [DfoKds9u4el](https://www.instagram.com/p/DfoKds9u4el/) | 2026-11-12T04:09:48.000Z | Video (Reel) | false | 8,136 | 77 | 22 | no | Why you can NEVER get your TPO antibodies down to absolute zero (and why you nee |
| [Dfm7zjBJdDZ](https://www.instagram.com/p/Dfm7zjBJdDZ/) | 2026-11-11T16:42:48.000Z | Video (Reel) | false | 8,271 | 102 | 33 | no | “My TPO antibodies are finally dropping! My Hashimoto's must be going into remis |
| [DfanWiWpUZ-](https://www.instagram.com/p/DfanWiWpUZ-/) | 2026-11-06T21:53:34.000Z | Video (Reel) | false | 1,570 | 16 | 7 | no | If your labs ever came back with a high Free T4 and your dose got lowered, check |

## Raw view/pin-related fields per post

```json
{
  "shortCode": "DgAStq0DNv9",
  "type": "Image",
  "productType": "feed",
  "isPinned": false,
  "likesCount": 27,
  "commentsCount": 1,
  "timestamp": "2026-11-21T13:02:54.000Z"
}
```

```json
{
  "shortCode": "Df7sP3FpTOE",
  "type": "Video",
  "productType": "clips",
  "isPinned": false,
  "videoPlayCount": 754,
  "likesCount": 10,
  "commentsCount": 2,
  "videoDuration": 26.291666,
  "timestamp": "2026-11-19T18:11:11.000Z"
}
```

```json
{
  "shortCode": "Df7Rr3MDuzf",
  "type": "Sidecar",
  "productType": "carousel_container",
  "isPinned": false,
  "likesCount": 52,
  "commentsCount": 21,
  "timestamp": "2026-11-19T14:17:51.000Z"
}
```

```json
{
  "shortCode": "Df5p-VGpP9V",
  "type": "Video",
  "productType": "clips",
  "isPinned": false,
  "videoPlayCount": 2437,
  "likesCount": 33,
  "commentsCount": 9,
  "videoDuration": 90.649254,
  "timestamp": "2026-11-18T23:12:47.000Z"
}
```

```json
{
  "shortCode": "Df4klc2HAJG",
  "type": "Video",
  "productType": "clips",
  "isPinned": false,
  "videoPlayCount": 661,
  "likesCount": 17,
  "commentsCount": 0,
  "videoDuration": 78.505333,
  "timestamp": "2026-11-18T13:06:15.000Z"
}
```

```json
{
  "shortCode": "DfoKds9u4el",
  "type": "Video",
  "productType": "clips",
  "isPinned": false,
  "videoPlayCount": 8136,
  "likesCount": 77,
  "commentsCount": 22,
  "videoDuration": 10.00635,
  "timestamp": "2026-11-12T04:09:48.000Z"
}
```

```json
{
  "shortCode": "Dfm7zjBJdDZ",
  "type": "Video",
  "productType": "clips",
  "isPinned": false,
  "videoPlayCount": 8271,
  "likesCount": 102,
  "commentsCount": 33,
  "videoDuration": 10.00635,
  "timestamp": "2026-11-11T16:42:48.000Z"
}
```

```json
{
  "shortCode": "DfanWiWpUZ-",
  "type": "Video",
  "productType": "clips",
  "isPinned": false,
  "videoPlayCount": 1570,
  "likesCount": 16,
  "commentsCount": 7,
  "videoDuration": 68,
  "timestamp": "2026-11-06T21:53:34.000Z"
}
```

## Update (2026-11-21, later): the 10.4M Reel identified — DIl1isBOCet

Nataliia confirmed the 10.4M-view Reel is https://www.instagram.com/p/DIl1isBOCet/ ("6 things I did immediately after being diagnosed with Hashimoto's…", posted 2025-04-18).

**Why it never shows up in our data:** Instagram serves this post as **age-restricted** to anonymous/logged-out viewers. Two direct scrapes (both the `/p/` and `/reel/` URL forms) returned `error: "restricted_page"` — "This content is age-restricted based on your age or account settings" — with only partial public metadata and **no play count**. This also explains why the post is missing from the stored `allPosts` history (which has neighbors on 2025-04-17 and 2025-04-20 but skips 2025-04-18): the full-history scrapes hit the same wall and silently drop it.

**What the public metadata does confirm** (from the restricted-page fallback):

```json
{
  "shortCode": "DIl1isBOCet",
  "posted": "2025-04-18",
  "likes": 7464,
  "comments": 2044,
  "viewCount": "unavailable to anonymous scrapers (age-restricted)"
}
```

**Implication:** the 10.4M figure can only come from the owner's in-app insights; no scraper field will ever reconcile it. The dashboard's "top post" (DJwt-SEuHM6 at 4.8M) is therefore the top *scrapeable* post, not the true top post. If we want DIl1isBOCet ranked correctly, it has to be added to `data.json` manually with an owner-reported view count, flagged as such.
