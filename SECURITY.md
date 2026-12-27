# Security Policy

## Reporting a problem

Please open an issue at https://github.com/yuzhang-zhong/socialmedia-gpthalf/issues.
If the details should not be public, open an issue that only asks for a private way to reach me and leave the details out. Don't put API keys in an issue. I'll reply there.

Fixes go to the `main` branch; only the latest version there is supported.

## What the plugin does on your machine

SocialMedia GPTHalf is a Markdown skill plus Python scripts under `skills/socialmedia-gpthalf/scripts/`.

- **Reads:** the post text, images and JSON input you pass. Media files must sit inside the folder you allow, stay under the size limit and pass a file-type check before anything reads them.
- **Writes:** `report.json` and `report.md` in the output folder you give. Nothing else.
- **Dependencies:** the text checks use only the Python standard library. C2PA checks need `c2pa-python`, and the optional Hive call needs `requests` (both listed in `skills/socialmedia-gpthalf/scripts/requirements.txt`). Without them those parts report that they couldn't run.
- **Network:** off by default. The scripts upload an image to Hive's detection API (`api.thehive.ai`) only when you pass `--allow-external`, choose the image with `--external-image`, and set `HIVE_API_KEY` yourself. The key is removed from error messages before they're shown.

## Reading posts

For a post URL, the skill asks your coding agent to open the public page in a browser it already has and save the original images. It does not sign in for you: on a login wall it asks you to sign in yourself or paste the content, and it does not try to get past CAPTCHAs.

The post text and the agent's reading of it go wherever your coding agent sends its context, for example to the model provider you use.

## Limits

The style checks are untrained and uncalibrated rules. They describe patterns; they are not evidence of who wrote a post, and the reports say so.
