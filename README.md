# YouTube Auto Clipper

A single-page tool for cutting clips out of a YouTube video, with the rest of the
post-production steps lined up as tabs.

## What works

- **Video lookup** — paste a URL, the title and duration come from the noembed API.
- **Range picking** — start and end times with a manual mode.
- **Download request** — the clip request is sent to the cobalt.tools API.

## What is still a mockup

The watermark removal, auto subtitle, thumbnail, format converter and editor tabs
are interface mockups: they animate a progress bar but do not process video.

## Running it

Open `index.html`, or:

```bash
python3 -m http.server 8000
```

## Notes

Downloading and re-publishing someone else's video can violate YouTube's terms and
the rights of the uploader. Use it on content you own or have permission to use.
