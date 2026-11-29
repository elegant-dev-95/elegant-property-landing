ELEGANT PROPERTY - LEASING PROSPECTUS LANDING PAGE
==================================================
Upload this whole folder (index.html + images/ + fonts/ + media/) to your hosting,
e.g. elegant.com.bd/lease  or  elegantproperty.com once it is live.

1) META PIXEL
   Open index.html and find this line near the top:
       window.EP_PIXEL_ID = '';
   Paste your Pixel ID (numbers only, from Events Manager > Data sources)
   between the quotes, e.g.  window.EP_PIXEL_ID = '123456789012345';
   Nothing is sent to Meta until the ID is filled in.

   Events already wired:
   - PageView      every visit
   - ViewContent   when a visitor scrolls to a building (content_name = building)
   - Contact       any WhatsApp or call tap (method = whatsapp / call, placement = which button)
   - Lead          enquiry card submitted (content_name = chosen building)
   Use "Lead" (or "Contact") as the conversion event; build retargeting
   audiences from ViewContent per building.

2) UPDATING AVAILABILITY
   Near the bottom of index.html, find "VACANCY DATA". Each building has a
   "units" list (floor, size, use). Edit, add or remove lines there; the
   schedule, totals, floor diagrams, cover index and form update by themselves.

3) UTM TRACKING
   Add UTMs to ad links, e.g.
   ?utm_source=facebook&utm_campaign=aj-height&utm_content=video1
   The source is added to the WhatsApp enquiry message automatically.

4) DIRECT LINKS (for ads / posts)
   #available  #who  #aj-height  #elegant-tower  #anj-heights  #elegant-heights  #why  #visit

Contact on page: WhatsApp & phone 017 3072 8921. No prices are shown (by design).

5) BACKGROUND FILM (hero)
   The hero plays a silent 21-second loop behind the headline, made from your
   own building photos:
     media/elegant-hero-wide.mp4  (+ .jpg poster)  computers / landscape
     media/elegant-hero-tall.mp4  (+ .jpg poster)  phones / portrait
   To use your own footage later, export a silent MP4 (H.264, under ~5 MB):
   1280x720 for the wide file and 720x1080 for the tall file, keep the same
   names and replace them (and their first-frame .jpg posters).
   The small "now showing" caption lists the buildings in the film; edit the
   SHOTS list in index.html if you change the film.
   (media/elegant-intro.mp4 and elegant-intro-poster.jpg are no longer used.)

6) MAPS
   Each building section has an embedded Google Map. The pins come from the
   "ll" (latitude,longitude) value of each building in VACANCY DATA.

7) TENANT BRANDS (moving row in "Why Elegant")
   The row scrolls to the right and pauses when hovered. Brand names show as
   text until a logo is added. To use logos: put each logo (PNG with a
   transparent or white background, about 400px wide) in images/tenants/,
   then in index.html find "TENANTS" and fill in the logo path, e.g.
     {name:'Pizzolo', logo:'images/tenants/pizzolo.png'},
