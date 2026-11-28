# Deploy LanguageTool on Railway

Check grammar, spelling and style in 30+ languages over a private API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/languagetool-grammar-api)

## About

![LanguageTool logo](https://github.com/languagetool-org.png)

LanguageTool is an open source **grammar, spelling and style checker** that supports more than 30 languages, including English, German, Spanish, French, Dutch, Portuguese and Ukrainian. This template runs the LanguageTool HTTP server on Railway so your apps, editors, CI pipelines and browser extensions can send text to the `/v2/check` endpoint and get back a list of issues with suggested fixes, without sending documents to a third-party cloud. LanguageTool is LGPL-2.1 licensed with about 15,300 GitHub stars, and this template runs version 6.8 through the widely used erikvl87 Docker image, pinned by digest. Grammarly Pro costs about $12 per month billed yearly or $30 billed monthly per person. LanguageTool on Railway costs about $5–15/month for a private server your whole team can share.

---

Writing tools are everywhere, but most of them send every sentence to a vendor's servers and bill per seat. LanguageTool's open source engine runs on your own server with the same rule-based checks the public service uses, so private documents, support tickets and code comments stay inside your infrastructure.

**Grammar and spelling.** Thousands of rules catch agreement errors, wrong words, punctuation, capitalization and typos, with suggestions for each match.

**Style.** Flag wordiness, repeated words, passive voice and other style issues, and turn individual rules on or off per request.

**Many languages.** Check text in more than 30 languages and variants such as `en-US`, `en-GB`, `de-DE` and `pt-BR`, or let the server detect the language.

**Simple HTTP API.** Post text and a language code to `/v2/check` and read the JSON `matches` array, with offsets, messages and replacements.

**Rate limits.** Per-IP request limits and a maximum text length protect the server when it is exposed to the internet.

**N-gram data.** Optional n-gram files for English, German, Spanish, French and Dutch improve detection of confused words such as their and there.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LanguageTool | `erikvl87/languagetool:6.8@sha256:ef8fa12cbd485166c9ceeb7139d76d56d07707a624da6bb1fc1fbb5411750527` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8010 | Port LanguageTool listens on (8010, fixed by the image); the public domain routes here. |
| `Java_Xms` | 256m | Initial Java heap size. |
| `Java_Xmx` | 1g | Maximum Java heap size; raise it (e.g. 2g) for many languages or heavy traffic. |
| `NGRAM_LANGUAGES` | none | Optional n-gram data to download (en,de,es,fr,nl); none = off. Needs a volume at /ngrams. |
| `langtool_cacheSize` | 1000 | Number of sentence results kept in memory to speed up rechecks. |
| `langtool_requestLimit` | 120 | Maximum checks per client IP per period (0 = unlimited). |
| `langtool_maxTextLength` | 100000 | Longest text accepted in one check, in characters. |
| `langtool_pipelineCaching` | true | Reuse prepared checking pipelines between requests (faster checks). |
| `langtool_maxCheckTimeMillis` | 60000 | Stop a single check after this many milliseconds. |
| `langtool_trustXForwardForHeader` | true | Use the client IP from Railway's X-Forwarded-For header for per-IP request limits. |
| `langtool_requestLimitPeriodInSeconds` | 60 | Length of the request-limit window in seconds. |

## Configuration

- **Start command:** `/bin/bash -c 'cd /LanguageTool; N=/ngrams; U=https://languagetool.org/download/ngram-data; ROOT=0; [ "$(id -u)" = 0 ] && ROOT=1; [ $ROOT = 1 ] && [ -d $N ] && chown languagetool:languagetool $N; JOBS=""; for l in $(echo "${NGRAM_LANGUAGES:-none}" | tr "A-Z," "a-z "); do case $l in none|off|false) continue ;; en) f=ngrams-en-20150817.zip ;; de) f=ngrams-de-20150819.zip ;; es) f=ngrams-es-20150915.zip ;; fr) f=ngrams-fr-20150913.zip ;; nl) f=ngrams-nl-20181229.zip ;; *) echo "ngrams: unknown language $l (choose from en,de,es,fr,nl)" >&2; continue ;; esac; if [ -d $N/$l ]; then echo "ngrams: $l already on the volume"; elif [ -d $N ] && [ -w $N ]; then JOBS="$JOBS $l:$f"; else echo "ngrams: $l requested but $N is not a writable volume; add a volume at $N (see README)" >&2; fi; done; if [ -n "$JOBS" ]; then P=$$; ( NEW=0; for j in $JOBS; do l=${j%%:*}; f=${j#*:}; echo "ngrams: downloading $f in the background (LanguageTool keeps serving meanwhile)"; rm -rf $N/.$l.zip $N/.$l.tmp; if curl -fsSL --retry 5 -o $N/.$l.zip $U/$f && unzip -q -o $N/.$l.zip -d $N/.$l.tmp && [ -d $N/.$l.tmp/$l ]; then mv $N/.$l.tmp/$l $N/$l; rm -rf $N/.$l.zip $N/.$l.tmp; [ $ROOT = 1 ] && chown -R languagetool:languagetool $N/$l; echo "ngrams: $l installed"; NEW=1; else echo "ngrams: $l download or unzip failed (check free space on the volume)" >&2; rm -rf $N/.$l.zip $N/.$l.tmp; fi; done; if [ $NEW = 1 ]; then echo "ngrams: restarting so LanguageTool loads the new data"; kill $P; fi; ) & fi; if [ -z "$langtool_languageModel" ]; then for l in en de es fr nl; do [ -d $N/$l ] && export langtool_languageModel=$N && break; done; fi; [ -n "$langtool_languageModel" ] && echo "ngrams: languageModel=$langtool_languageModel"; if [ $ROOT = 1 ]; then exec su languagetool -s /bin/sh -c "echo \"running LanguageTool as \$(id -un)\"; exec bash start.sh"; fi; exec bash start.sh'`
- **Healthcheck:** `/v2/languages`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/languagetool-grammar-api)
