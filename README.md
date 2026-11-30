# NexQ Scoop bucket

[![Tests](https://github.com/naxhq/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/naxhq/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/naxhq/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/naxhq/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [NexQ](https://getnexq.com/), the open-source meeting assistant that transcribes both sides of a call live and answers from your own notes.

## Install

```powershell
scoop bucket add naxhq https://github.com/naxhq/scoop-bucket
scoop install naxhq/nexq
```

Update with `scoop update nexq`. The manifest follows NexQ's GitHub releases and is updated automatically once a day.

NexQ can also update itself. If you'd rather Scoop handle updates, turn off automatic updates in NexQ under Settings > About.

## Problems

App bugs go to [naxhq/NexQ issues](https://github.com/naxhq/NexQ/issues). Problems with the manifest itself (hash errors, a version that doesn't install) go to [this repository's issues](https://github.com/naxhq/scoop-bucket/issues).
