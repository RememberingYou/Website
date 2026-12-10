# Remembering You website

## Before you publish
Gold dashed outlines on the site mark details taken from public listings or still missing.
Fix them in `_data/practice.yml`, then set `show_review_marks: false`.

- [ ] Office address
- [ ] Phone and email (blank for now; the contact form needs the email to work)
- [ ] Insurance plans (copied from a Headway listing, so some may apply only to Headway bookings)
- [ ] Medicaid: an older Zencare listing mentioned it through UnitedHealthcare. Add it only if current
- [ ] Headway booking link (delete it if you don't want it)
- [ ] Languages (Yoruba and Spanish) in `about.html`. This line has its own outline; edit or delete it there
- [ ] Your photo
- [ ] All wording, especially the About page, which is written in your voice
- [ ] Both blog posts. Edit them, then turn off "needs_review" in each
- [ ] Add your Notice of Privacy Practices (HIPAA requires posting it on a practice website)

The contact form opens the visitor's email app. It is not a secure patient messaging system.

## Publish with GitHub Pages (free)
1. Create a public repository on github.com.
2. Upload everything inside this folder, including the hidden file `.pages.yml`
   (on a Mac, press Command + Shift + Period to see it).
3. Settings > Pages > Deploy from a branch > `main`, folder `/ (root)`.
4. Add your domain under "Custom domain" and follow GitHub's DNS steps.

GitHub builds the site, `sitemap.xml` and the blog feed (`feed.xml`) for you.
Page addresses use your domain automatically.

## Write a blog post
**In a browser editor:** go to app.pagescms.org, sign in with GitHub, pick the repository,
open **Blog posts** and add one. Save, and the post appears in a few minutes.

**Or by hand:** add a file in `_posts` named like `2027-01-15-short-title.md`:

    ---
    title: "Your title"
    date: 2027-01-15
    description: "One sentence that shows in Google."
    ---
    Write your post here.

A post dated in the future stays hidden until the site is rebuilt on or after that date.

## After it is live
1. Add the site to Google Search Console and submit `sitemap.xml`.
2. Use the exact same name, address and phone on Google Business Profile, Psychology Today,
   Headway and Zencare. Public listings currently disagree with each other.
3. Link to the website from each of those listings.
