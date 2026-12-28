# Chirp finder

Find which smoke alarm is beeping with a low battery. Pick the room you are in, let your phone hear one chirp, and the page ranks rooms by how loud it was.

Open it on a phone: https://calmroll.github.io/chirp-finder/

- One file, `index.html`, with no build step.
- Sound is measured in the browser and is never recorded or sent.
- It listens for beeps of about 2,000 to 4,500 Hz, so it misses low-tone alarms.
- It is not a safety device and does not detect smoke or gas. If an alarm sounds repeated sets of three or four beeps, get out and call emergency services.
