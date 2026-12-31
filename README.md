# Nota TinyASR mix

- `nota-tinyasr-mix-prompt-2026-12-31.md` — original prompt file.
- `nota-tinyasr-library-2026-12-31.zip.b64.part00` … `part21` — the original 63MB library zip, base64-encoded and split only because the upload tool cannot send a binary file that large in one piece.

Reassemble the exact original zip:

```sh
cat nota-tinyasr-library-2026-12-31.zip.b64.part* | base64 -d > nota-tinyasr-library-2026-12-31.zip
sha256sum nota-tinyasr-library-2026-12-31.zip
# expected: 34f43614f4087ce7b7f91bab084b1630107c9f0f563102b0f210c71c2f577fe2
```
