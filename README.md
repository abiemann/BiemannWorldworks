# Biemann Worldworks

The [Biemann Worldworks website](https://abiemann.github.io/BiemannWorldworks/) links to both games and their respective privacy policies.

| Game | Website | Privacy policy |
| --- | --- | --- |
| Velvet Sky | [Stargazing, trailer and location QR](https://abiemann.github.io/BiemannWorldworks/velvet-sky/) | [Velvet Sky privacy](https://abiemann.github.io/BiemannWorldworks/velvet-sky/privacy/) |
| Orbital Overkill | [Arcade shooter for Quest 3 and 3S](https://abiemann.github.io/BiemannWorldworks/orbital-overkill/) | [Orbital Overkill privacy](https://abiemann.github.io/BiemannWorldworks/orbital-overkill/privacy/) |

GitHub Pages serves the static site from the root of `main`. Each game's HTML lives in its own directory. The original Velvet Sky `assets/` URLs are retained for screenshots and the trailer. The legacy `privacy/` and `gps/` URLs forward to Velvet Sky's policy and location generator. Old links to the studio root's `#trailer` and `#places` fragments lead to the same sections on the Velvet Sky page.

## Velvet Sky privacy history

The November 17, 2026 policy revision responds to Meta's Data Use Checkup feedback on the November 13 version's contradictory collection wording. It explicitly identifies Meta User ID (`USER_ID`) and broad age group (`USER_AGE`) as user data processed by the platform integration, explains purposes and retention, and distinguishes transient processing from developer-held records. A clearly marked deletion/correction section provides the confirmed email request channel for all users and parents/guardians, alongside headset data-removal instructions and the limits of our control over Meta's own records. Deploying this website does not itself resubmit or resolve the DUC review.

The **Delete your data** section leads with uninstalling Velvet Sky to remove saved on-headset locations/settings, explains that no email is needed for that step and that the developer has no server copy of those details to erase, then retains the email help/deletion/correction route for all users and parents. This wording clarification preserves the Meta platform disclosures and existing request-handling commitments. It does not itself resubmit the DUC or establish a new review outcome.

The owner confirmed a **Mixed Ages** intended audience, including children aged 10–12 and teens/adults. The policy describes this 10+ audience and parent/guardian help for the optional website and support contact. Age category is requested to support Meta's mixed-age requirements; it does not unlock different features. Application code holds the category only in session memory and does not separately fetch, display, log or persist a User ID. These implementation limits do not mean the overall app collects or processes no user data. Both platform permissions remain Active. The November 17 policy correction was published from commit `a217ece`, with successful GitHub Pages deployment and exact public-content verification. The owner then approved the final compliance certification and DUC recertification was submitted; Meta now shows **Under Review**, which is not approval. No new feature access was requested. Local location, preferences, QR camera, GitHub hosting and optional is.gd disclosures remain in the policy. The original public URL forwards to its new location. See [Meta's disclosure requirement](https://developers.meta.com/vr/resources/vrc-quest-privacy-2/), [deletion requirement](https://developers.meta.com/vr/resources/vrc-quest-privacy-4/) and [age-group guidance](https://developers.meta.com/vr/resources/age-groups/).

To preview locally, serve this directory with a static HTTP server and open its home page. Sky imagery credits are in the Velvet Sky page footer.

The company browser icon is a black capital B on an opaque white square. The original vector is `favicon.svg`, with 16/32/48-pixel ICO fallbacks, a 32-pixel PNG and a 180-pixel Apple touch icon.

## Location QR generator

Use the memorable [is.gd/vtsky](https://is.gd/vtsky) shortcut, or the direct [Velvet Sky location generator](https://abiemann.github.io/BiemannWorldworks/velvet-sky/gps/) address. Name the place, press **Use my location** and grant permission, or enter signed decimal coordinates manually. Desktop browsers may give coarse estimates; reported accuracy is displayed. Choose **Time zone at this place** before generating: it starts with the device's zone, so correct it when entering a location elsewhere. Press **Generate QR code** and scan the result in Velvet Sky's **A → Location → Enter GPS → Scan QR**. Scanning fills the form, including its local time zone, for review; **Save** applies it. A phone and laptop both work, and optical scanning needs no shared Wi-Fi network.

The free is.gd shortcut redirects to the original generator address, with detailed statistics enabled. Its [public redirect statistics](https://is.gd/stats.php?url=vtsky) count accesses to this shortcut, not all website visits or unique people; automated requests and repeat visits can be included. is.gd may report browser, country and referring-page information, and keeps IP information for abuse prevention under [its privacy policy](https://is.gd/privacy.php). No place name or coordinates appear in the shortcut. Its target cannot be changed later, so retain the stable GitHub route and direct link as a fallback. The older [is.gd/velvetsky](https://is.gd/velvetsky) alias still works with its original detailed statistics off.

QR generation runs locally using the bundled [Nayuki library and license](velvet-sky/gps/vendor/NOTICE.txt). Names/coordinates are not uploaded, added to URLs, or saved by the page. Downloading explicitly creates a location-bearing PNG. Anyone with the QR can read its location.

To check statistics, bookmark [https://is.gd/stats.php?url=vtsky](https://is.gd/stats.php?url=vtsky). **No account, username or password is needed.** The report is public and free to view.

Version 1 payload is plain text: `DV=1&LAT=47.6062095&LON=-122.3320708&Name=Seattle+balcony&TZ=America%2FLos_Angeles`. New codes have five case-sensitive fields and include a region time-zone identifier, preserving local daylight-saving rules. Names and values use UTF-8 form encoding. Only finite in-range coordinates, trimmed single-line names of 1–64 UTF-16 characters and supported IANA zone identifiers are accepted, matching the updated app. The app also accepts old four-field codes and asks the user to confirm their missing time zone before saving. The generator clears a stale code whenever its inputs, including time zone, change. Geolocation is requested only from the button, times out after 15 seconds and offers retry/manual entry on errors.

## Publishing

The website has no added page-visit counter. Stargazing remains offline and the app has no developer analytics service; Meta account checks are separate platform-service processing. Deployment requires committing/pushing this repository's changes to main; changes in the VelvetSky app repository do not publish this website.

## Checks

Run `node --test tests/location.test.cjs`. Ten tests execute the shipped event handlers with unit DOM doubles and the real bundled QR encoder. They cover five legacy fixtures and five shared time-zone fixtures, zone selection/validation and stale-code clearing, geolocation success and reported accuracy, denied/unavailable/timed-out fixes and retry, insecure/unsupported browsers, editing while a fix is pending, invalid fields and PNG download data. A fallback-form check ensures no named controls can place input values into a native GET URL if scripts fail. These tests use synthetic fixes; they do not claim a real phone GPS fix or browser permission trial. A new local browser check verifies selection of Pacific/Auckland and America/Los_Angeles, their exact TZ payloads, stale-code clearing and a 320-pixel layout without horizontal overflow. Prior actual canvas PNGs decoded to the exact expected four-field payload with ZXing, and the Quest camera read the original public Seattle fixture; the new time-zone payload still needs its optical/device check. Full physical device/browser acceptance is separate from these checks.
