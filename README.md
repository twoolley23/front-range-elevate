# Front Range Elevate — marketing site

Static marketing site for Front Range Elevate, a service that makes local
service businesses in Longmont and Boulder County, Colorado, the name AI
assistants recommend.

- Live: https://frontrange.elevate.timsplayground.net (parked business — staged, no launch)
- Stack: plain HTML + one CSS file, no frameworks, no external dependencies.
- Served by nginx (see `Dockerfile` and `nginx.conf`), port 3000, deployed via Coolify.
- `/llms.txt`, `/robots.txt`, and `/ai-info` ship with the site; AI crawlers are allowed.

Hard rules for this site: no phone number, no street address, no customer
reviews/testimonials/ratings, no invented statistics, no contact email, and
never promise rankings or AI placements. The contact form is front-end only —
it shows a thank-you message on submit and has no backend yet. It needs an
email/backend before launch.
