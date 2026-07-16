# Bible Setup

AnchorCast comes with KJV bundled by default. You can add additional Bible translations directly in the app — either with one click for public domain / free license translations, or by importing a file you've obtained yourself for copyrighted translations.

---

## Switching Translations

Use the **KJV** dropdown in the top-right toolbar to switch between installed translations at any time — even mid-service.

---

## Installing Additional Translations

The easiest way — no downloads or file handling required:

1. Go to **Settings → Bible Versions → Download Bible**
2. Search for a translation (e.g. YLT, KJV, WEB, ASV)
3. Click **Download** — AnchorCast fetches, converts, and imports it automatically
4. The translation appears immediately in the dropdown — no restart needed

Each translation is labeled by license status:

| Badge | Meaning | What happens when you click |
|-------|---------|------------------------------|
| 🟢 Public Domain | Free of copyright restrictions | Downloads and imports automatically |
| 🔵 Free License | Free to use under the publisher's license (e.g. attribution required) | Downloads and imports automatically |
| 🟡 License Required | Copyrighted (most modern translations, e.g. NIV, ESV, NASB) | Shows where to obtain the file from an authorized source, with an **Import File…** option once you have it |

You can also install a translation manually at any time if you already have a JSON file:

1. Go to **Settings → Bible Versions → General**
2. Click **Upload** next to any translation
3. Select the JSON file from your computer
4. AnchorCast converts it automatically if it isn't already in AnchorCast's format — the translation loads immediately

**Supported formats:**
- AnchorCast Bible JSON — a flat array of `{"b": book, "c": chapter, "v": verse, "t": text}` objects
- Nested `books → chapters → verses` JSON (the format used by many free Bible database projects)

> **Copyright notice:** Bible translations are owned by their respective copyright holders. AnchorCast only provides access to publicly available resources and does not claim ownership of any translation. You are responsible for complying with the applicable license terms for any translation you download or import.

---

## Downloading Bible Files Manually

If you'd rather source a file yourself instead of using the in-app Download Bible tab:

- [Scrollmapper Bible Databases](https://github.com/scrollmapper/bible_databases) — multiple public-domain translations in JSON
- Any other source you're authorized to use — check the license before importing a copyrighted translation

Once downloaded, import it via **Settings → Bible Versions → General → Upload** as described above.

---

## Searching Verses

In the **BIBLE** tab at the bottom of the app:
- Type a reference: `John 3:16`, `Gen 1:1`, `Ps 23`, `Matthew 5`
- Press **Enter** or click the search icon
- The chapter opens with all verses listed
- Click any verse to preview it
- Press **Project Live** to send it to the screen

**Navigation:**
- Use **‹** and **›** arrows to move between chapters
- Click **+Schedule** to add a verse to the service schedule

---

## Verse Display

Verses are automatically split into readable slides based on length:
- Short verses: 1 slide
- Long verses: split into 2–4 line segments across multiple slides
- Use **← →** to navigate between parts of a long verse
