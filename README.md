# DÓRNOR workshop file

One static page, served by GitHub Pages at <https://dornorfinejewelry.github.io/workshop-file/>, that saves a workshop file from DÓRNOR's Order book app.

Shopify's admin doesn't let an App Home link download a file it makes itself (it drops `data:` links, and a `blob:` link does nothing), but it keeps `https` links. So Order book's "Download W-0001.html" link opens this page with the file in the link, after the `#`:

```
https://dornorfinejewelry.github.io/workshop-file/#name=W-0001.html&file=<the file's UTF-8 bytes as base64url, no padding>
```

The part after `#` never leaves the browser: GitHub doesn't receive it. The page decodes it and hands it to the browser as `W-0001.html`, with a Download again button. It loads nothing else and sends nothing anywhere (see its Content-Security-Policy). It accepts only names like `W-0001.html`.

The link is built by `sheetLink` in the Order book repo (`order-system`, `lib/sheet.js`), and check 114 tests it.
