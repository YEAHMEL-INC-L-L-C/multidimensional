# APIs: how apps talk to each other

An API is a waiter. You don't walk into the kitchen. You order from a menu, and the waiter brings back what you asked for, or tells you why you can't have it.

## What they're actually saying

One app sends a **request**:

```
GET /my-campaign?fields=name,spend
Authorization: Bearer <access token>
```

"Give me this campaign's name and spend. Here's my pass."

The other app sends a **response**, usually in a format called JSON:

```json
{ "name": "Beats carousel", "spend": "12.50" }
```

## The words

| Word | Meaning |
|---|---|
| **Endpoint** | One item on the menu, like "campaigns" or "posts" |
| **GET / POST** | Read something / create something |
| **API key or token** | Your pass. Whoever holds it can act as you |
| **Scope** | What the pass allows, such as "read ads" but not "spend money" |
| **OAuth** | The "Connect with Facebook" screen. It hands out a pass without sharing your password |
| **Webhook** | The other app calls you when something happens, so you don't keep asking |
| **Rate limit** | How many orders you can place before you have to wait |
| **MCP** | A standard way to give an AI assistant a menu of tools |

## The number that comes back

- **200**: it worked
- **401**: who are you? (missing or expired pass)
- **403**: I know you, but you're not allowed
- **404**: that doesn't exist
- **429**: slow down
- **500**: their side broke

## How an ad sale travels

1. You (or an AI) tell Meta's API to create the ad.
2. Someone taps it. The link carries `utm_` tags that say where they came from.
3. Your store page loads the **Meta Pixel**, which tells Meta "that person arrived."
4. They buy. If the store reports the purchase, Meta learns who to show the ad to next.

If step 3 or 4 is missing, the ad still costs money, but nobody can tell whether it worked.

## Try one

This is a free, public API with no pass needed. Paste it in your terminal:

```bash
curl "https://api.github.com/repos/YEAHMEL-INC-L-L-C/unimel"
```

## Running ads on more than one platform

Meta, TikTok, Google (YouTube) and LinkedIn each have their own ad manager, budget and API. One campaign can't run across all of them. Make one set of creative, then set up a campaign in each place. Meta is the exception that covers two: Facebook and Instagram.
