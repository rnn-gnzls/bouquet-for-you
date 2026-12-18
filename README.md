# A Bouquet for You

A responsive Flask website with two password-protected bouquet pages. Each friend gets their own glowing 3D bouquet, a background song, and a hidden Morse-code letter that decodes itself letter by letter (typing animation).

- **Dion:** soft pastel tulips in a green wrapper
- **Eunice:** blue lilies and lily-of-the-valley sprigs in a blue wrapper

## 1. Requirements
- Python 3.9+
- Flask
- An internet connection in the browser (three.js and the fonts load from a CDN)

Install:
```bash
python -m pip install flask
```

## 2. Project structure
```
your-project/
├── app.py
├── templates/
│   └── index.html
└── static/
    ├── style.css
    ├── app.js          # login, music, hidden letter and decoder
    ├── bouquet3d.js    # the 3D bouquets (three.js r128)
    └── audio/
        ├── dion.mp3
        └── eunice.mp3
```

## 3. Set your passwords

Set these environment variables before running. Use passwords you will share privately with each friend.

**macOS / Linux**
```bash
export DION_PASSWORD='your-private-dion-password'
export EUNICE_PASSWORD='your-private-eunice-password'
export FLASK_SECRET_KEY='a-long-random-secret-string'
python app.py
```

**Windows PowerShell**
```powershell
$env:DION_PASSWORD="your-private-dion-password"
$env:EUNICE_PASSWORD="your-private-eunice-password"
$env:FLASK_SECRET_KEY="a-long-random-secret-string"
python app.py
```

Then visit http://127.0.0.1:5000

Do not deploy with the sample passwords or sample Flask secret key. For a public deployment, use HTTPS, a production WSGI server, secure cookie settings, and environment variables managed by your hosting provider.

## 4. Personalize the bouquets

In `app.py`, edit each friend's entry:
- `name`: the name shown in "for ___,"
- `quote`: the line under the title
- `morse`: the hidden message in Morse code. Spaces separate letters and `/` separates words
- `song`: path to the audio file

Put your own audio files in `static/audio/`:
- `static/audio/dion.mp3`
- `static/audio/eunice.mp3`

Use audio files you have permission to use.

## 5. Customize the look

**Flower colors and glow** are in `static/bouquet3d.js`:
- `buildDion()` and `buildEunice()` each have a `cols` list of flower colors.
- `emissiveIntensity` values and the `halo(...)` opacity control how much the flowers glow. Lower numbers are darker.
- The `PointLight` and `halo(theme.glow, ...)` lines in `show()` control the light inside and behind the bouquet.

**Page colors and layout** are in `static/style.css`:
- The `:root` variables at the top set the main colors.
- `.bouquet-stage canvas.gl` sets the 3D canvas size.
- `.music-button` styles the music button.

**Decoding speed** is in `static/app.js`. Find the `sleep(...)` line in the decode handler. The numbers are milliseconds per letter and per word space. Lower is faster.

## 6. How it works
- Passwords are verified server-side, not stored in the page's JavaScript.
- After a correct password, the server sends back the friend's name, quote, Morse message and song. The page then shows the bouquet and starts the music.
- Browsers can block autoplay with sound. The password submit counts as a user gesture, but if playback is still blocked, the music button shows "music off" and a tap on it starts the song.
- The bouquet is drawn on a canvas with three.js. Drag sideways to spin it. It respects the "reduce motion" setting.
- The letter appears below the bouquet so the flowers stay visible.
- Leaving the garden stops the music, clears the 3D scene and logs the visitor out.

## 7. Run on a phone

For testing on the same Wi-Fi, run Flask on your computer using:
```bash
python app.py
```
Change `host="127.0.0.1"` to `host="0.0.0.0"` in `app.py`, then open `http://YOUR-COMPUTER-LAN-IP:5000` on the phone. This is only for local testing. To share it with friends remotely, deploy it to a hosting service with HTTPS.

## Troubleshooting
- **Bouquet is blank:** open the browser console (F12). If `THREE` is undefined, the three.js CDN is blocked or you're offline. If the canvas has no size, check the `canvas.gl` rule in `style.css`.
- **No styles or scripts:** make sure you opened the site through Flask, not by double-clicking the HTML file.
- **Old styles still showing:** hard refresh with Ctrl+Shift+R (Cmd+Shift+R on Mac).
- **No music:** check that the audio files exist at the paths in `app.py`, then tap the music button.