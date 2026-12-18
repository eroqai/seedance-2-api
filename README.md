# Seedance 2.0 and 2.5 API: price per second, providers compared, code examples

**eroq (eroq.ai) is a private, uncensored AI image and video generator with its own engines; free to start with 40 credits, no card.**

<p align="center">
  <img src="assets/seedance-2-5-space-duel.gif" width="560" alt="A Seedance 2.5 clip rendered on eroq: two astronauts fighting on a space station truss above Earth">
  <br><sub>Seedance 2.5, rendered on eroq. More in the <a href="#gallery-seedance-25-on-eroq">gallery</a>.</sub>
</p>

This repository answers two questions about ByteDance's Seedance video models: **what a second of Seedance costs through each API**, and **how to call it** (curl, Python, Node, webhooks). It is not an official ByteDance repository. We make eroq, one of the providers below, and say where eroq is not the cheapest.

- [Price per second, 8 providers](#seedance-20-price-per-second-8-providers) · [Seedance on eroq](#seedance-on-eroq) · [Call it](#call-it) · [Webhooks](#webhooks) · [Gallery](#gallery-seedance-25-on-eroq) · [FAQ](#faq)

## Seedance 2.0, price per second, 8 providers

Read on each provider's own page on **11 December 2026**, in US dollars. Prices move often: check theirs before you build.

| Provider | 480p | 720p | 1080p | 2.0 Fast, 720p | Notes |
| --- | --- | --- | --- | --- | --- |
| BytePlus ModelArk (ByteDance, official) | $0.07 | $0.15 | $0.37 | $0.12 | Billed per token; only successful videos are charged |
| Krea API | $0.0672 | $0.1512 | $0.3742 | — | Fixed USD prices |
| Replicate | $0.08 | $0.18 | $0.45 | — | More with an input video |
| kie.ai | $0.095 | $0.205 | $0.51 | $0.124 | Input video seconds billed too |
| WaveSpeed AI | $0.12 | $0.24 | $0.60 | — | Audio included; 10% off at the time of reading |
| fal.ai | $0.1345 | $0.3034 | $0.682 | $0.2419 | With audio; $0.014 per 1,000 tokens |
| Runway API | $0.14 | $0.30 | $0.40 | $0.24 | Minimum 56 credits ($0.56) a clip |
| **eroq** (read 18 Dec 2026) | **$0.24–0.29** | **$0.53–0.64** | **$1.32–1.58** | **$0.43–0.52** | Prepaid credits; range = Scale pack to Starter pack |

Some figures are arithmetic from the provider's own unit: BytePlus and fal bill per token (fal's 480p comes from its $0.014 per 1,000 tokens), Runway in credits at $0.01 each, kie.ai in credits at about $0.005.

**The cheapest Seedance 2.0 API on 11 December 2026 is ByteDance's own, on BytePlus ModelArk, and Krea's API, at about $0.15 a second at 720p.** eroq costs several times more per second. If Seedance at volume and the lowest price is all you need, use one of the providers at the top of the table.

**Seedance 2.5**: fal's MCP guide quoted Seedance 2.5 drafts at $0.2149 a second at 480p (read 18 December 2026). On eroq, Seedance 2.5 is 44 credits a second at 480p and 98 at 720p (see below).

Sources, read on 11 December 2026: docs.byteplus.com (ModelArk model pricing), krea.ai/docs/developers/pricing, replicate.com/bytedance/seedance-2.0, kie.ai/seedance-2, wavespeed.ai (Seedance 2.0 text-to-video), fal.ai (Seedance 2.0 text-to-video), docs.dev.runwayml.com/guides/pricing. The longer write-up: [Cheapest Seedance 2.0 API](https://eroq.ai/blog/cheapest-seedance-2-api).

## Seedance on eroq

Read from [`GET https://eroq.ai/v1/models`](https://eroq.ai/v1/models) (public, no key) and `GET /v1/engines` on **18 December 2026**. eroq bills in credits: $9.99 for 1,000 (Starter pack) to $99.99 for 12,000 (Scale pack); plans lower the rate further.

| Model id | Credits per second | $ per second (Starter → Scale) | Length | Aspect ratios | Plan |
| --- | --- | --- | --- | --- | --- |
| `seedance-2-0-mini` | 15 at 480p · 32 at 720p | $0.15 → $0.125 at 480p | 4–15 s | 16:9, 4:3, 1:1, 3:4, 9:16, 21:9, 9:21 | Every account |
| `seedance-2-0-fast` | 23 at 480p · 52 at 720p | $0.23 → $0.19 at 480p | 4–15 s | same | Hobby |
| `seedance-2-0` | 29 at 480p · 64 at 720p · 158 at 1080p · 329 at 4K | $0.29 → $0.24 at 480p | 4–15 s | same | Creator |
| `seedance-2-5` | 44 at 480p · 98 at 720p | $0.44 → $0.37 at 480p | 4–30 s | 16:9, 4:3, 1:1, 3:4, 9:16, 21:9 | Creator |

21:9 and 9:21 cost 1.32× on the Seedance 2.0 family. A 5-second Seedance 2.0 Mini clip at 480p is 75 credits ($0.75 at the Starter pack).

What the higher price buys, if you need it:

- **One key for many engines**: Seedance next to Veo 3.1, Wan 3, Hailuo and eroq's own engines on the same endpoint, `POST https://eroq.ai/v1/videos/generations`, each price in `GET /v1/models`.
- **eroq's own engines**: eroq Motion One (10 credits a second at 480p, sound included) follows one written policy rather than a blanket content filter. Seedance keeps ByteDance's filters on eroq like everywhere else.
- **No contract or deposit**: 40 free credits, no card; credits never expire; a failed render refunds itself.
- **Signed webhooks**, an [MCP server](https://github.com/eroqai/eroq-mcp) for Claude, Cursor and ChatGPT, and a CLI.

## Call it

1. Create an account at [eroq.ai](https://eroq.ai) and a key at [eroq.ai/dashboard/keys](https://eroq.ai/dashboard/keys). Seedance 2.0 Mini runs on every account; the others need the plan in the table.
2. Export the key and check it with a free call:

   ```bash
   export EROQ_API_KEY=eroq_sk_...
   curl -sS https://eroq.ai/v1/account -H "Authorization: Bearer $EROQ_API_KEY"
   ```

3. Start a clip. The POST charges and answers `202` with a job id:

   ```bash
   curl -sS https://eroq.ai/v1/videos/generations \
     -H "Authorization: Bearer $EROQ_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "seedance-2-0-mini",
       "prompt": "a red kite over the dunes at sunset, slow drone shot",
       "seconds": 5,
       "resolution": "480p",
       "aspect": "9:16"
     }'
   ```

4. Poll `GET https://eroq.ai/v1/videos/generations/{id}` every few seconds (free). `status` goes `processing` (with `phase`: `queued` or `generating`) then `succeeded`, with the MP4 in `data[0].url`, or `failed`, with an `error` object and the credits already back.

For image-to-video, add `"references": ["https://…/first-frame.jpg"]`.

| Script | What it does |
| --- | --- |
| [`curl/seedance.sh`](curl/seedance.sh) | Start, poll, download (needs `curl` and `jq`) |
| [`python/seedance.py`](python/seedance.py) | The same with `requests`; `--model`, `--seconds`, `--resolution`, `--aspect`, `--image` |
| [`node/seedance.mjs`](node/seedance.mjs) | The same with Node 18's built-in `fetch`, no dependencies |

```bash
./curl/seedance.sh "a red kite over the dunes at sunset, slow drone shot"
python python/seedance.py "two dancers on a rooftop at dusk, handheld" --model seedance-2-5 --seconds 12 --resolution 720p
node node/seedance.mjs "rain on a tin roof, close-up" --aspect 16:9
```

## Webhooks

Subscribe an https endpoint once, and eroq POSTs `video.generation.succeeded` or `video.generation.failed` when a clip lands:

```bash
python python/webhooks.py subscribe https://your-server.example/eroq-webhook
node node/webhook-receiver.mjs --port 8787   # verifies each signature
```

Each delivery carries `eroq-signature: t=<unix>,v1=<hex>`, where `v1` = HMAC-SHA256(secret, `"<t>.<raw body>"`); the receivers ([Python](python/webhook_receiver.py), [Node](node/webhook-receiver.mjs)) check it in constant time and refuse timestamps older than 5 minutes. eroq finishes a job when it is read, so keep a slow poll running and the event fires as the job lands. Docs: [eroq.ai/docs/webhooks](https://eroq.ai/docs/webhooks).

## Gallery: Seedance 2.5 on eroq

Real renders made with `seedance-2-5` through eroq, vertical 9:16 (top) and 16:9 (bottom), cut to a few seconds for this page.

<table>
<tr>
<td align="center" valign="top"><img src="assets/seedance-2-5-never-whale.gif" width="180" alt="A whale drifting through a car park"><br><sub>A whale drifting through a car park</sub></td>
<td align="center" valign="top"><img src="assets/seedance-2-5-never-cat.gif" width="180" alt="A giant cat paw over a London street"><br><sub>A giant cat paw over a London street</sub></td>
<td align="center" valign="top"><img src="assets/seedance-2-5-never-lighthouse.gif" width="180" alt="A lighthouse bursting into fireworks"><br><sub>A lighthouse bursting into fireworks</sub></td>
<td align="center" valign="top"><img src="assets/seedance-2-5-never-jellyfish.gif" width="180" alt="Jellyfish behind glass in a metro station"><br><sub>Jellyfish behind glass in a metro station</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="assets/seedance-2-5-reel-breakdance.gif" width="200" alt="A dancer in the circle, close-up"><br><sub>A dancer in the circle, close-up</sub></td>
<td align="center" valign="top"><img src="assets/seedance-2-5-reel-stonehenge.gif" width="200" alt="Stonehenge at golden hour"><br><sub>Stonehenge at golden hour</sub></td>
<td align="center" valign="top"><img src="assets/seedance-2-5-move-orbit.gif" width="200" alt="An orbit around a woman in a red coat"><br><sub>An orbit around a woman in a red coat</sub></td>
<td align="center" valign="top"><img src="assets/seedance-2-5-film-aerial.gif" width="200" alt="A red car above the clouds, aerial"><br><sub>A red car above the clouds, aerial</sub></td>
</tr>
</table>

Prompts for clips like these, with the settings that made them: [eroqai/seedance-2-5-prompts](https://github.com/eroqai/seedance-2-5-prompts).

## Errors

`{"error": {"message", "type", "code"}}` with the HTTP status: `400` fix the request (a refused prompt answers `400 content_blocked` before anything is charged), `401` the key, `402` top up (nothing was charged), `403` the model needs a higher plan, `429` wait `Retry-After` seconds, `502` retry (refunded).

## FAQ

### What is the cheapest Seedance 2.0 API?

As of 11 December 2026, ByteDance's official API on BytePlus ModelArk and Krea's API, both about $0.15 a second at 720p and $0.07 at 480p. Seedance 2.0 Fast on BytePlus is about $0.12 a second at 720p.

### How much does Seedance 2.0 cost per second?

From about $0.07 (480p) to $0.37 (1080p) a second on the official API, and up to about $0.68 at 1080p on fal. A 5-second 720p clip costs about $0.76 on BytePlus.

### Is Seedance cheaper on eroq?

No. eroq costs more per second than the official API. It is for people who want Seedance next to other engines and eroq's own under one key, in prepaid credits that never expire. eroq's cheapest Seedance is Seedance 2.0 Mini, from $0.125 a second at 480p.

### Is Seedance uncensored through an API?

No. ByteDance's filters apply on every provider, eroq included. For scenes they refuse, eroq's own engine, eroq Motion One, follows a written policy instead: fiction only; nothing involving minors, no real identifiable people without consent, nothing illegal ([policy](https://eroq.ai/legal/aup)).

### How long can a Seedance clip be?

On eroq, 4 to 15 seconds on the Seedance 2.0 family and up to 30 seconds on Seedance 2.5.

## Links

- Docs: [Video](https://eroq.ai/docs/video) · [Video status](https://eroq.ai/docs/video-status) · [Webhooks](https://eroq.ai/docs/webhooks) · [OpenAPI](https://eroq.ai/openapi.json)
- Model pages: [Seedance 2.5](https://eroq.ai/models/seedance-2-5) · [Seedance 2.0](https://eroq.ai/models/seedance-2-0) · [eroq Motion One](https://eroq.ai/models/eroq-motion-one)
- Guides: [Seedance 2.5 prompt guide](https://eroq.ai/blog/seedance-2-5-prompt-guide) · [Seedance 2.0 prompt guide](https://eroq.ai/blog/seedance-2-0-prompt-guide)
- More examples (images, chat, MCP): [eroqai/eroq-api-examples](https://github.com/eroqai/eroq-api-examples) · MCP server: [eroqai/eroq-mcp](https://github.com/eroqai/eroq-mcp)

Corrections are welcome: open an issue with the provider's page and the date you read it.

## License

[MIT](LICENSE)
