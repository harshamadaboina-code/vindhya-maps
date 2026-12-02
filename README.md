# VINDHYA MAPS — Voice journey planner and GPS navigation prototype

## Included
- AI panel greeting and browser-based voice input/spoken replies.
- Voice/text journey commands including `Dubbak to Siddipet`, `from Dubbak to Siddipet`, and `Plan my journey from Dubbak to Siddipet`.
- Blue road route with route distance, estimated time and turn list.
- Start, pause, resume and exit navigation controls.
- Live GPS position marker using the browser Geolocation API, GPS accuracy display, map follow and heading-up map orientation where the device provides a heading.
- Turn progress based on GPS proximity, spoken turn guidance (including an advance warning near a turn), remaining distance/time estimate, and automatic rerouting after repeated off-route GPS readings.
- Cloudflare Pages Function at `/api/chat` for general AI chat.

## Deploy
This package includes a Pages Function, so use Git integration or Wrangler; a static drag-and-drop upload of only `index.html` will not deploy the function.

1. Extract this ZIP on a computer.
2. Install/use Wrangler and sign in: `npx wrangler login`
3. Deploy from this folder: `npx wrangler pages deploy . --project-name vindhya-maps`
4. In Cloudflare Dashboard, open the Pages project → Settings → Bindings → Add → Workers AI.
5. Set the binding name to exactly `AI`, save, then redeploy.
6. Open the deployed HTTPS site in Chrome and allow location and microphone access when prompted.
7. Say or type `Dubbak to Siddipet`, check the blue route, then tap **Start** and allow location access to begin live navigation. Use the Pause/Resume and Exit controls as needed.

## Important limitations
- This is a navigation prototype, not a certified navigation or emergency service. Test it carefully before relying on it. Use it only in a safe, lawful context; do not operate a phone while driving.
- Live GPS requires HTTPS (or localhost), device location services, and browser permission. GPS accuracy, heading, background operation and voice playback vary by phone/browser. Navigation may stop when the browser is backgrounded or the device sleeps.
- Spoken turn prompts and rerouting are best-effort. GPS drift, missed fixes, road changes, and routing-service availability can affect results.
- Geocoding uses public OpenStreetMap/Nominatim services and routing uses the public OSRM demo endpoint. They may be rate-limited, unavailable, or have incomplete road data. They do not provide live traffic, closures, lane guidance, speed limits, or guaranteed ETA.
- Cloudflare AI chat works only after the Pages Function is deployed and the Workers AI binding named `AI` is enabled. The front end can be previewed locally, but `/api/chat` will not work from a local file.
