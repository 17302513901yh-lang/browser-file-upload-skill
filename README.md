# browser-file-upload-skill

A Muse skill for uploading files (video / image / document) to websites through browser automation — by attaching the file to the browser task instead of trying to operate the native OS file-picker dialog.

## Why

When automation clicks a site's upload area, the file chooser is an **operating-system window**, outside the web page. Automation that drives the page cannot reach it, so the upload stalls with no error even though the file and account are fine.

## What it does

- Attach the file(s) to the browser task itself (`files` parameter), each with a clear purpose.
- Instruct the browser to upload the attached file directly; do not click the upload area to browse local files.
- If the page only shows a drag-and-drop zone, feed the attached file to the underlying file input.
- After upload, verify the file name / progress / thumbnail before filling title and publishing.
- Test upload-only first on a new platform, then go fully automatic.

## Usage

Copy `SKILL.md` into your skills directory (for WorkBuddy: `~/.workbuddy/skills/browser-file-upload/SKILL.md`).

## Proven on

- Xiaohongshu creator platform: video note upload.
- Toutiao (头条号) creator platform: video upload.
