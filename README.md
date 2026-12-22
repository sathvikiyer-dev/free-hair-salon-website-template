# Free Hair Salon Website Template (HTML, CSS, JavaScript)

A one-page, responsive website for a hair salon, beauty salon or barber. It's plain HTML with no framework and no build step. Free for personal and client sites.

**[Live preview](https://symmytech.online/demo/salons/)** · **[Download the ZIP](../../archive/refs/heads/main.zip)** · **[More templates](https://symmytech.online/templates/)**

[![Hair salon website template, desktop view](screenshots/desktop.jpg)](https://symmytech.online/demo/salons/)

## What's on the page

- Full-width photo header with booking and call buttons
- Opening hours and contact details
- Services and prices
- An interactive 3D diagram of a hair strand, made with CSS
- Studio and team section
- Reviews (samples, marked as samples)
- Booking request form with field checks and a spam trap
- FAQ and footer
- A separate thank-you page

It works on phones, tablets and desktops, can be used with a keyboard, and turns animations off for people who prefer reduced motion.

| 3D hair strand section | Phone |
| --- | --- |
| <img src="screenshots/hair-layers.jpg" alt="Interactive diagram of the layers of a hair strand" width="560"> | <img src="screenshots/phone.jpg" alt="Hair salon website template on a phone" width="220"> |

## Set it up

1. **Get the files.** Download the ZIP above, or clone this repository. Open `index.html` in any text editor.
2. **Add your details.** Use Find and Replace in both `index.html` and `thanks/index.html`:

   | Find | Replace with |
   | --- | --- |
   | `Velvet &amp; Vine Hair Studio` | your salon's name |
   | `Austin` | your city |
   | `(512) 555-0142` | your phone number |
   | `+15125550142` | the same number, digits only with country code |

   Then read the page through and change the services, prices, hours and reviews to your own.
3. **Turn on the booking form.** Get a free access key from [Web3Forms](https://web3forms.com) and paste it over `YOUR_WEB3FORMS_ACCESS_KEY` in `index.html`. Requests then arrive in your email.
4. **Use your own thank-you page (optional).** Add this inside the `<form>`, with your real address:

   ```html
   <input type="hidden" name="redirect" value="https://YOURDOMAIN.com/thanks/">
   ```
5. **Put it online.** Drag the folder onto [Netlify Drop](https://app.netlify.com/drop), or upload it to Cloudflare Pages, GitHub Pages or any web host.

**Colours** are CSS variables in the `:root` block near the top of each file. **Photos** are `<img>` tags: swap the address for your own file name.

## Files

```
index.html          the whole site: HTML, CSS and JavaScript
thanks/index.html   the page shown after the form is sent
screenshots/        images for this README, not needed on your site
```

## More templates

The same kind of one-page site for other local businesses, each with a live preview:

- Roofing, heating and air, plumbing, remodeling, house cleaning, dental, med spa and chiropractic: [$29 each](https://symmytech.online/templates/)
- [All nine as a bundle, $79](https://sathvik646.gumroad.com/l/lupae)
- [3D home builder site, $49](https://sathvik646.gumroad.com/l/3d-home-builder): a 3D house that builds itself as visitors scroll ([live preview](https://symmytech.online/demo/home-builder/))

## Licence

Free for personal and commercial use, on as many websites as you like, including sites you build for clients. No credit needed. Please don't resell or republish the template itself as a template. The full text is in [LICENSE](LICENSE).

Photos load from [Unsplash](https://unsplash.com/license) and are placeholders. The font is [Rethink Sans](https://fonts.google.com/specimen/Rethink+Sans), under the SIL Open Font License.

Found a problem? [Open an issue](../../issues).
