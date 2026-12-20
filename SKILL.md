---
name: browser_file_upload
description: Upload files (video/image/document) to websites through Muse's browser automation by attaching files to the browser task, bypassing the native OS file-picker dialog that automation cannot operate. Use whenever a site (Xiaohongshu, Toutiao, Bilibili, etc.) requires uploading a local file and clicking the upload area does not open a usable file chooser.
---

# Browser File Upload (绕过系统文件选择框)

## Problem

Browser automation clicks a site's upload area, but the native OS file-picker
dialog either never appears or cannot be operated by the automation. The upload
stalls with no error: file size and format are fine, the account is fine, but no
file ever gets selected. Manual upload works, which proves the file and account
are not the issue.

Root cause: the file picker is an operating-system window, outside the web page.
Automation that drives the page cannot reach it.

## Solution

Do not click the upload area expecting a dialog. Attach the file to the browser
task itself, and instruct the browser to upload the attached file directly into
the page's upload input.

1. Verify the file first: exists locally, size and format meet the site's
   requirements (e.g. mp4 for video platforms). Check duration/resolution if
   the site states limits.
2. Start the browser task with the file attached (`files` parameter), each file
   with a clear purpose, e.g. "upload this video to the Toutiao creator page".
3. In the task instructions, state explicitly:
   - Use the attached file for the upload.
   - Do NOT click the upload area to browse for a local file; the native file
     dialog cannot be operated.
   - If the page only shows a drag-and-drop zone, feed the attached file to the
     underlying file input.
4. After upload, verify on the page: file name / progress / thumbnail appears,
   then fill title/body/tags and publish only if authorized.
5. Test upload-only first (do not publish) when integrating a new platform, to
   prove the path before going fully automatic.

## Pitfalls

- Giving the browser only a local path: the browser may run on a different
  machine (cloud VM vs. the user's PC Chrome). A path that exists on one side
  means nothing on the other. Always attach the file to the task.
- Wrong browser, no account: phone in-app browsers and cloud browsers usually
  carry no logged-in account. Upload/publish only from the browser profile
  where the platform account is actually logged in.
- Region/IP gates: some platforms (e.g. Xiaohongshu) must publish from a
  domestic IP. Check the exit IP location before opening the platform; if it
  is wrong, stop — do not upload.
- Multiple files (video + cover image): attach all of them, each with its own
  purpose, so the browser does not mix them up.

## Proven on

- Xiaohongshu creator platform: video note upload (58s vertical mp4 + cover).
- Toutiao （头条号） creator platform: video upload test, file attached to task.
