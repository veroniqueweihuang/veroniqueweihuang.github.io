# How to write a Note

GitHub builds the Note pages automatically. You only write a text file.

## 1. Create a file in `_posts/`

Name it with the date and a short title, in lowercase with dashes:

    _posts/2027-01-15-a-morning-at-the-pantheon.md

The date in the name decides the order on the Note page (newest first).

## 2. Start the file with this block

    ---
    title: "A morning at the Pantheon"
    summary: "One or two sentences shown on the Note page."
    cover: /images/note/pantheon.jpg
    cover_caption: "Optional caption under the cover image."
    ---

- **title** is required.
- **summary**, **cover** and **cover_caption** are optional. Delete a line to leave it out.

## 3. Write underneath, in plain text

    A normal paragraph is just text.

    ## A small heading

    - a list item
    - another one

    **bold**, *italic*, [a link](https://example.com)

    > A quote on its own line

    ![Describe the picture](/images/note/my-photo.jpg)
    *A caption in italics right under the picture.*

## 4. Pictures

Put them in `images/note/` and point to them as `/images/note/name.jpg`.
Keep them around 1400 px wide so pages load quickly.

## 5. Publish

Commit the file to GitHub. The note appears on the site within a minute or two.
To keep a note hidden while you're still writing, put it in a folder called `_drafts/` instead of `_posts/`.

People can follow your notes in a reader app at `/note/feed.xml`.
