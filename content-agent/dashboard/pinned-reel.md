# Pinned Reel — Direct Scrape Report

Direct Apify `apify~instagram-scraper` run against a single post URL.

- **Scraped:** 2026-11-21 (run `ICqbhvJIv9ISfcH8W`, status SUCCEEDED, 1 dataset item)
- **Input:** `{"directUrls":["https://www.instagram.com/p/DIl1isBOCet/"],"resultsType":"posts","resultsLimit":1}`

## ⚠️ Partial data only

The actor returned an error item, not a full post object:

- **error:** `restricted_page`
- **errorDescription:** "Restricted access, only partial data available. Reason: This content is age-restricted based on your age or account settings."

Because of this, the usual post fields were **not returned at all** — there is no `ownerFullName`, `shortCode`, `type`, `productType`, `timestamp`, `caption`, `isPinned`, `coauthorProducers`, `taggedUsers`, and **no numeric engagement fields** (`videoPlayCount`, `videoViewCount`, `likesCount`, `commentsCount` are all absent from the raw item).

## Key fields (as returned)

| Field | Value |
|---|---|
| url | https://www.instagram.com/p/DIl1isBOCet/ |
| ownerUsername (from `user.username`) | all.purpose.nutrition |
| ownerFullName | not returned (page `title`: "Nataliia Sanzo \| Hashimoto's Dietitian (@all.purpose.nutrition) • Instagram reel") |
| shortCode | not returned (DIl1isBOCet per URL) |
| owner_id | 181749912 |
| media_id | 3613529756227086253 |
| type / productType | not returned (`title` says "Instagram reel") |
| timestamp | not returned (`description` text says "on April 18, 2025") |
| isPinned | not returned |
| coauthorProducers / taggedUsers / collab fields | not returned |
| videoPlayCount / videoViewCount | **not returned** |
| likesCount / commentsCount | **not returned** as fields |

## Engagement (text-embedded only)

The only engagement numbers anywhere in the item are inside the `description` string (Instagram's meta description), not as numeric fields:

> "**7,464 likes, 2,044 comments** - all.purpose.nutrition on April 18, 2025: …"

No play/view count is present anywhere in the item.

## Caption (first 150 chars, from `description` text after the metadata prefix)

> 6 things I did immediately after being diagnosed with Hashimoto's (that most people don't talk about):
>
> 1. I stopped blaming my body and started th…

## Full raw JSON (URL fields truncated to 60 chars)

```json
{
  "url": "https://www.instagram.com/p/DIl1isBOCet/",
  "owner_id": "181749912",
  "media_id": "3613529756227086253",
  "general_uuid": "a7aef2eb-4bc0-417c-a941-ab1a55e8a3fc",
  "is_related_post_tap_trigger_upsell": false,
  "skip_ruling_for_crawler": null,
  "http_error_reason": null,
  "shared_entity_id": "3613529756227086253",
  "user": {
    "pk": "181749912",
    "username": "all.purpose.nutrition",
    "profile_pic_url": "https://scontent-ham3-1.cdninstagram.com/v/t51.2885-19/32689…[truncated]",
    "id": "17841401617362839"
  },
  "location": null,
  "sharer": null,
  "image": "https://scontent-ham3-1.cdninstagram.com/v/t51.75761-15/4914…[truncated]",
  "title": "Nataliia Sanzo | Hashimoto’s Dietitian (@all.purpose.nutrition) • Instagram reel",
  "description": "7,464 likes, 2,044 comments - all.purpose.nutrition on April 18, 2025: \"6 things I did immediately after being diagnosed with Hashimoto’s (that most people don’t talk about):\n\n1. I stopped blaming my body and started thanking it, even when it felt like it was falling apart. This diagnosis prompted me to pay closer attention to my body, respect it, nourish it, and take care of it more than ever before.\n\n2. I went gluten-free at first, but when I realized there was no real medical reason for me to stay on it—and my antibodies were still high—I reintroduced it carefully… and guess what? My antibodies actually went down! \n\n\t\n3. I stopped chasing weight loss and started chasing inflammation reduction, and only then did my body start to change. I lost 25 lbs in about 6 months (7 years ago). I lost another 6 lbs recently because I dialed in on rest, sleep, and stress management. \n\n4. I stopped taking random probiotics. (Gut health is NOT a one-size-fits-all situation.) You need specific probiotics for your specific signs and symptoms.\n\n5. I unfollowed “wellness” influencers who made me feel like healing was a 30-day cleanse away.\n\n6. I stopped looking for a “Hashimoto’s-friendly” food list and started looking at MY symptoms after eating. No one-size-fits-all elimination diet was going to fix me.\n\nGetting diagnosed with Hashimoto’s changed everything, but not in the way you might think. I didn’t go more extreme, I went more intentional.\n⁣\nIf you’re newly diagnosed or just tired of throwing spaghetti at the wall with your thyroid… I’ve got you. Let’s do this the real way. \n\nThis Reel showed up on your feed for a reason. Drop ❤️ in the comment section in support. \n-------------------------------\nSince this video went viral, and you guys have a lot of questions, here are some helpful notes:\n\nComment 👇\n\n𝐒𝐔𝐏𝐏𝐎𝐑𝐓 to get a link to helpful information, including details about my services. ⁠Plus, you'll receive 𝐞𝐱𝐜𝐥𝐮𝐬𝐢𝐯𝐞 𝐝𝐢𝐬𝐜𝐨𝐮𝐧𝐭𝐬 (𝘶𝘱 𝘵𝘰 $100 𝙤𝙛𝙛) as a way to thank you for being part of this community.⁠\n\n⁠𝐆𝐈 𝐌𝐀𝐏  to get a link to the best stool test on the market\n\n𝐆𝐔𝐈𝐃𝐄 to get my free guides on how to pick Probiotics and Prebiotics for YOUR condition. \n\n#ichreeladay\". ",
  "error": "restricted_page",
  "errorDescription": "Restricted access, only partial data available. Reason: This content is age-restricted based on your age or account settings."
}
```
