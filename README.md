# VIBORA

Pashto-first social network prototype with a Cloudflare Worker API and D1 database.

## Implemented
- Account registration and login (passwords are PBKDF2-hashed; session cookie is HttpOnly)
- Profile name and bio editing
- Shared text-post feed
- Likes and comments stored in D1
- Responsive Pashto/RTL interface

## Deployment
- Worker: `vibora-social`
- D1 database: `vibora-social-db`
- Worker source: `worker.js`
- Frontend is served by the Worker.

The Worker is deployed and bound to the D1 database. Before visitors can open it, enable its `workers.dev` route in Cloudflare Dashboard:
**Workers & Pages → vibora-social → Settings → Domains & Routes → workers.dev → Enable**.

App URL after enabling:
https://vibora-social.javedjanafghan2233.workers.dev/

## Not implemented yet
Photo/video storage and uploads, friend requests, private messaging, notifications, password reset, moderation/admin tools, and Play Store packaging. This is a working MVP, not a finished Facebook-scale service.
