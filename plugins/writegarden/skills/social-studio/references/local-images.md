# Images from the user's computer

This works only where you can read the user's files and run shell commands: a coding agent or terminal client such as Claude Code or Codex. In a web or desktop chat (claude.ai, ChatGPT) you can't see the user's disk. There, tell the user to add photos in Writegarden → Studio, from Google Drive or by uploading. (`import_image_from_url` takes a public link, but what it imports is a reference for AI images and videos, not a photo for carousels and posts.)

The flow has two tool calls, with plain HTTP uploads in between: `start_image_upload` → `curl PUT` for each file → `finish_image_upload`. The image bytes go straight from disk to Writegarden's storage. They never pass through the conversation, so don't try to read files into a tool argument.

**If `start_image_upload` isn't among the tools**, the connection predates the upload tools. Ask the user to reconnect Writegarden in their client (in Claude Code: `/mcp`, then reconnect it), or to add the images in Writegarden → Studio. Don't improvise another way to send files.

## 1. Find the candidates cheaply

List the whole folder with sizes before opening anything (every file, so you can tell the user what you're leaving out and why):
- **Linux and Windows Git Bash:** `find "<folder>" -maxdepth 2 -type f -printf '%s\t%p\n'`
- **macOS:** `find "<folder>" -maxdepth 2 -type f -exec stat -f '%z%t%N' {} +`

Then filter:
- **Accepted types:** JPEG, PNG, WebP and AVIF, up to 50 MB each and 10 files per call.
- **HEIC (iPhone photos)** isn't accepted. If a converter exists (`sips -s format jpeg` on macOS, `magick` with ImageMagick), offer to convert copies into a temporary folder. Otherwise skip them and say so.
- **Not images:** `.gsheet`, `.gdoc`, `.gslides` and `desktop.ini` in a Google Drive folder are links and system files. Skip them.
- **Tiny files** (a few KB) are usually icons or thumbnails.
- **Google Drive for desktop folders** (such as `H:\Shared drives\…`) may download a file the first time it is read, which can be slow. Prefer subfolders whose names say what they hold.

## 2. Look before you send

The point is good material for posts, not everything in the folder.

- **Open only a sample.** Open a handful of images to see what they are (with whatever your client uses to view an image file; in Claude Code, the Read tool). Opening dozens wastes the user's time and your context. Use the file names and folders to narrow things down first.
- **Shortlist.** Propose up to 10 images per batch, with a few words on why each fits the brand or the planned post.
- **Flag these and don't upload them without the user's say:**
  - screenshots of other websites or apps;
  - other brands' products or logos;
  - watermarked stock images;
  - recognisable people (they need to have agreed);
  - anyone who could be under 18.

## 3. Ask the two questions together

In one message, ask the user:

1. **Photos or style references?** Never assume.
   - **Photos** are used in carousels and posts as the subject: the real place, product or people.
   - **Style references** show a look to follow, such as screenshots of posts. They guide the design and are never the subject. Each has one or more uses (`use_for`): `carousel_cover`, `carousel_middle`, `carousel_ending`, `post`, `image` (AI images), or `all`. A workspace keeps at most 5 per use (8 for `carousel_middle`).
   - **For references, ask what they are for** when the images or the user's words don't make it clear. For example, a set of cover screenshots is `carousel_cover`, and a general brand moodboard may be `all`.
2. **The photo-rights statements.** Show the three statements word for word, as they appear in the `start_image_upload` tool description, and ask whether they agree. Don't paraphrase them or take them from anywhere else; they are versioned, and the user is agreeing to that exact text.

Their reply is the `user_confirmation`. Pass their own words, for example "Yes, I confirm", not a paraphrase. If they don't agree, stop.

## 4. Start

Call `start_image_upload` with `purpose` (and `use_for` for style references, never for photos), and for each file:
- **`name`:** the file name.
- **`content_type`:** from the extension. `.jpg`/`.jpeg` → `image/jpeg`, `.png` → `image/png`, `.webp` → `image/webp`, `.avif` → `image/avif`.
- **`size_bytes`:** the exact size from the file system.

It returns one `upload_url` per file. Each link can be used **once**, within **1 hour**. An app can have at most 20 files (300 MB) waiting at a time per workspace, so send what you started before starting more.

## 5. Upload in one shell command

Send all the files in a single command, so it takes one turn. Quote paths, since they often contain spaces:

```bash
curl -sS -o /dev/null -w "%{http_code} lobby.jpg\n" -X PUT -H "Content-Type: image/jpeg" --data-binary @"/h/Shared drives/Marketing/lobby.jpg" "<upload_url 1>"
curl -sS -o /dev/null -w "%{http_code} pool.png\n" -X PUT -H "Content-Type: image/png" --data-binary @"/h/Shared drives/Marketing/pool.png" "<upload_url 2>"
```

- **200** means the file arrived.
- **415 `invalid_mime_type`** means the `Content-Type` header was missing or wrong, and Storage refused the file. Send it again with the right header; if that link is refused too, start again for that file.
- **409 `KeyAlreadyExists`** means that link was already used.

## 6. Finish

Call `finish_image_upload` with the `asset_ids` and the same `purpose` and `use_for`. Each file comes back with a status:
- **`ready`:** added.
- **`pending`:** the upload hasn't arrived. Check that curl's PUT returned 200, then call finish again (within the hour).
- **`invalid`:** the bytes weren't the declared type, so the file was removed. Start again for that file, declaring its real type.
- **`expired`:** the link lapsed. Start again for that file.
- **`not_found`:** not an upload from this connection in this workspace.

## 7. After

- **Photos:** Writegarden writes a description, tags and a quality score within a few minutes. After that, `list_creative_photos` shows them with ids you can pass to `create_carousel`.
- **Style references:** they show in Writegarden → Studio → References, with their uses.
- **Activity:** the upload appears there as added "via" the app.
