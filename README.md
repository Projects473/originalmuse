# The Original Muse™ by Réhanna Warren

Website for **The Original Muse**, a beauty and lifestyle boutique in Woodlands, St. George's, Grenada.

Live demo: https://projects473.github.io/originalmuse/

 It is one self-contained `index.html` file with no build step.

Designed and built by **Savvy Tech** (ghosten@savvytechllc.net).

## Publish on GitHub Pages

1. Create a new repository on GitHub named `originalmuse`.
2. Upload `index.html`, this `README.md` and the `images/` folder (with `logo-emerald.png` and `logo-cream.png`) to the repository's main branch.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/originalmuse/`.

## What's on the page

- Rotating announcement bar, sticky header with slide-in menu
- Full-width campaign sections: *Inspired by you*, *Learn your look*, *All under one roof*
- **The Muse Menu**: makeup appointments, one-on-one masterclasses, skincare, makeup & beauty essentials, jewellery finds and curated surprises, each with a Quick Look panel and a save (heart) button
- Glam by occasion tiles and an Explore row
- Booking request form (service, preferred day and time, name, notes)
- Questions, email sign-up and footer

## Bookings

Booking requests currently go to The Original Muse's Facebook page: the request text is copied so the customer can paste it into a message.

To send requests through WhatsApp instead, open `index.html`, find this line near the top of the script and add the number (digits only, country code first):

```js
const WA="";        // e.g. "1473XXXXXXX"
```

Every booking button then opens WhatsApp with the request filled in.

## Before launch

- Replace the stock photos with The Original Muse's own photography. Photos are free images from [Unsplash](https://unsplash.com/license), loaded from `images.unsplash.com`. To use your own, add them to an `images/` folder and change the image addresses in the file.
- Add opening hours and the WhatsApp number.
- Prices show as "Price on request" until they are confirmed.
- The email sign-up form is a demo; connect it to a mailing service (for example Mailchimp) before launch.
