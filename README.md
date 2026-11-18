# The Second House website

The live site for The Second House, an AI growth agency for US med spas.

Live: https://the-second-house-ai-agency2.vercel.app
Hosted on Vercel (project: the-second-house). Every push to `main` goes live.

## Files

- `index.html` the home page
- `privacy.html` the privacy policy
- `style.css` all styles; colours and fonts live in the variables at the top

## Rules for anyone (or any AI agent) editing this site

Brand
1. Colours only from the CSS variables: ivory paper, ink, oxblood accent, brass.
2. Montserrat only: 300 for headings, 400 for text.
3. Quiet luxury: lots of space, hairline rules, no emojis, gradients, stock photos or flashy motion.
4. About 80 words per screen. Make things clearer, not longer. Simple words, no dashes.

Honesty
1. Never invent testimonials, logos, results, star ratings or numbers.
2. Dashed boxes (class `fill`) are blanks for real details. Only fill them with details Sali gives.
3. The contact form stays unconnected (`data-endpoint=""`) until Sali gives a real form or booking link.
4. Never claim HIPAA compliance unless Sali confirms it in writing.
5. Prices, the guarantee and the four promises are legal promises. Never change them without Sali's approval.

How to change things
1. Work on a new branch and open a pull request. Vercel builds a preview link for it.
2. Send Sali the preview link and a short list of what changed.
3. Merge to `main` only after Sali approves. That makes it live.
4. If anything breaks, revert the last commit on `main`.

## Still to fill in

- Contact email (home page and privacy page)
- Legal business name and address (privacy page)
- Form and booking link
- Archway "II" logo file
- Live AI demo phone number
