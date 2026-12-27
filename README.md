# CHN Vault 2027

Landing page for City Harvest Network's CHN Vault, celebrating Pastor Rod Parsley's 70th birthday.

Plain HTML and CSS, with no build step. Open `index.html` in a browser, or upload the folder to any web server.

## Files

- `index.html`: the page and its styles. Colours and fonts are set in `:root` at the top of the stylesheet. The design width is 1440px, where 1rem = 16px, and the desktop layout scales in proportion.
- `sermons.html`: the list of sermon outlines.
- `sermons/`: one reading page per sermon.
- `offerings.html` and `offerings/`: the list of offering outlines and one reading page for each.
- `lessons.html`: 70 Lessons from Legacy.
- `scriptures.html`: 70 Scriptures That Changed My Life.
- `css/sermons.css`: styles for every list and reading page.
- `images/`: the vault door, the portrait, one picture for each collection, and the favicon.
- `fonts/`: Liberation Serif and Liberation Sans, under the SIL Open Font License.

## Before launch

- Search `index.html` for `TO REPLACE`: the checkout URL on the final button, and the three collection links still without a page (Altar Call Moments, Digital Downloads and Recorded Interviews), which currently jump to the Get Vault Access section.
- The pictures were recovered from a 1267px-wide design image. Swap in the original artwork files if they are available.
- The reading pages have no access control. Put them behind a login or membership system if they should only open after payment.
