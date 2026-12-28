# Chirp finder

Find which smoke alarm is beeping with a low battery. Pick the room you are in, let your phone hear one chirp, and the page ranks rooms by how loud it was.

Open it on a phone: https://calmroll.github.io/chirp-finder/

- The app is `index.html`, with no build step. `manifest.webmanifest`, `sw.js` and the icons let it be installed and used offline.
- Sound is measured in the browser and is never recorded or sent.
- It listens for beeps of about 2,000 to 4,500 Hz, so it misses low-tone alarms.

## Disclaimer

**In an emergency, or if you suspect a fire, smoke or carbon monoxide, leave the building immediately and call 911 or your local emergency number from outside.**

**Chirp finder is not a smoke alarm, carbon monoxide alarm or safety device, and it does not replace working alarms or professional advice. Its results can be wrong. Never ignore, disable or remove an alarm because of what it shows.**

**It is provided "as is", without warranties of any kind. You use it entirely at your own risk and responsibility. To the fullest extent permitted by law, CalmRoll is not liable for any injury, loss, damage or other claim arising from its use or from being unable to use it.**
