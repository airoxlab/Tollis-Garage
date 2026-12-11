# Tolli's Garage

Single-page website for Tolli's Garage (Tolli's Garage LLC), Daniel Tolliver's owner-operated auto detailing shop in Fort Shawnee, just south of Lima, Ohio.

- **Phone (call or text):** (419) 230-6249
- **Email:** tollisgarage@gmail.com
- **Shop:** 4488 S Dixie Hwy, Lima, OH 45806
- **Hours (Google listing):** Mon to Fri 9 AM to 6 PM, Sat 9 AM to 12 PM, Sun closed
- **Facebook:** https://www.facebook.com/p/Tollis-Garage-61558122166400/

Sections: hero, at-a-glance strip, services (laid out as a shop work order), recent work, the owner, how booking works with a request form (it opens a pre-filled text to the shop), hours and location, contact. Mobile-first and dark-mode aware.

## Sources

Services, the owner's quote and the logo come from the shop's own flyer and Facebook page. Hours, the address and the accessibility details come from the Google Maps listing. The LLC name and 2024 start date come from the BBB profile. Every photo is the shop's own, from its Facebook page and Google listing. No prices or reviews are published anywhere, so the site shows none.

## Structure

- `index.html`: the whole site (inline CSS and JS, Google Fonts Anton + Libre Franklin, no build step)
- `img/`: WebP photos, the logo, and `og-tollis-garage.jpg` (1200x630) for link previews

## Deploy

Static files, so deploy the folder as is. The live URL is planned for https://tollis-garage.apps.airoxlab.com/ (canonical, Open Graph and JSON-LD already point there). Sendra tracking is in place (`sendra-track.py`).
