# A Bouquet for You

A responsive Flask website with two password-protected bouquet pages. Each friend gets their own glowing 3D bouquet, a background song, a quote, and a hidden Morse-code letter that decodes itself letter by letter (typing animation).

- **Dion:** soft pastel tulips in a green wrapper
- **Eunice:** blue lilies and lily-of-the-valley sprigs in a blue wrapper

## 1. Requirements

- Python 3.9+
- Flask
- Gunicorn (for production deployment)
- An internet connection in the browser (Three.js and fonts load from a CDN)

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

For local development, you can also install Flask directly:

```bash
python -m pip install flask
```

## 2. Project Structure

```text
flower_bouquet_gift/
├── app.py
├── requirements.txt
├── render.yaml
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   ├── app.js
│   ├── bouquet3d.js
│   └── songs/
│       ├── dion.mp3
│       └── eunice.mp3
└── cloudflared/
    └── cloudflared.exe
```

## 3. Set Your Passwords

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

Then visit:

```text
http://127.0.0.1:5000
```

Do not deploy with sample passwords or a sample Flask secret key. For public deployment, use HTTPS, a production WSGI server, secure cookie settings, and environment variables managed by your hosting provider.

## 4. Personalize the Bouquets

In `app.py`, edit each friend's entry:

- `name`: the name shown in "for ___,"
- `quote`: the line under the title
- `message`: the hidden message converted into Morse code
- `song`: path to the audio file

Put your audio files in `static/audio/`:

- `static/audio/dion.mp3`
- `static/audio/eunice.mp3`

Use audio files you have permission to use.

## 5. Customize the Look

**Flower colors and glow** are in `static/bouquet3d.js`:

- `buildDion()` and `buildEunice()` each have a `cols` list of flower colors.
- `emissiveIntensity` values and the `halo(...)` opacity control how much the flowers glow. Lower numbers are darker.
- The `PointLight` and `halo(theme.glow, ...)` lines in `show()` control the light inside and behind the bouquet.

**Page colors and layout** are in `static/style.css`:

- The `:root` variables at the top set the main colors.
- `.bouquet-stage canvas.gl` sets the 3D canvas size.
- `.music-button` styles the music button.

**Decoding speed** is in `static/app.js`. Find the `sleep(...)` line in the decode handler. The numbers are milliseconds per letter and per word space. Lower is faster.

## 6. How It Works

- Passwords are verified server-side, not stored in the page's JavaScript.
- After a correct password, the server sends back the friend's name, quote, Morse message, and song.
- The page then shows the bouquet and starts the music.
- Browsers can block autoplay with sound. If playback is blocked, the music button shows "music off" and a tap on it starts the song.
- The bouquet is drawn on a canvas with Three.js. Drag sideways to spin it. It respects the "reduce motion" setting.
- The letter appears below the bouquet so the flowers stay visible.
- Leaving the garden stops the music, clears the 3D scene, and logs the visitor out.

## 7. Run Locally

To run the Flask application locally:

```bash
python app.py
```

By default, the application runs at:

```text
http://127.0.0.1:5000
```

Keep the terminal running while using the website.

## 8. Run on a Phone (Local Network)

For testing on the same Wi-Fi:

1. Change `host="127.0.0.1"` to `host="0.0.0.0"` in `app.py`.
2. Run Flask:

```bash
python app.py
```

3. Find your computer's local IP address using:

```cmd
ipconfig
```

4. Open this address on your phone:

```text
http://YOUR-COMPUTER-LAN-IP:5000
```

This is only for local network testing.

## 9. Cloudflare Tunnel (Temporary Public URL)

Cloudflare Tunnel allows the locally running Flask application to be accessed through a temporary public HTTPS URL.

The `cloudflared.exe` executable is stored inside the project's `cloudflared/` folder, so it can be launched directly without installing it system-wide or adding it to Windows PATH.

**Step 1. Start Flask**

Open a terminal in the project root and run:

```bash
python/py app.py 
```

Keep this terminal open.

**Step 2. Open a second terminal**

Navigate to the project root, where the `cloudflared` folder is located.

**Step 3. Start Cloudflare Tunnel**

Run:

```powershell
 .\cloudflared.exe tunnel --url http://localhost:5000
```

**Step 4. Copy the generated URL**

Cloudflare will generate a temporary public URL similar to:

```text
https://random-name.trycloudflare.com
```

Open the URL on another device to access the local Flask application.

**Important:**

- Flask and Cloudflare Tunnel must both remain running.
- Your computer must stay powered on and connected to the internet.
- The temporary URL may change when the tunnel is restarted.
- Quick Tunnels are intended for testing and are not a permanent hosting solution.
- This tunnel exposes your local Flask application, not your Render deployment.

## 10. Render Deployment

The project is also deployed using Render, which hosts the Flask application online without requiring your computer to remain running.

Deployment configuration files:

- `requirements.txt`: contains the Python dependencies.
- `render.yaml`: defines the Render web service, build command, start command, and environment variables.

**requirements.txt**

```text
Flask
gunicorn
```

**render.yaml**

```yaml
services:
  - type: web
    name: bouquet-gift
    runtime: python
    plan: free

    buildCommand: pip install -r requirements.txt
    startCommand: gunicorn app:app

    envVars:
      - key: PYTHON_VERSION
        value: 3.11.11
      - key: FLASK_SECRET_KEY
        generateValue: true
      - key: DION_PASSWORD
        sync: false
      - key: EUNICE_PASSWORD
        sync: false
```

**Deployment steps:**

1. Push the project to GitHub.
2. Open [Render](https://render.com/).
3. Connect the GitHub repository.
4. Create a Blueprint using the project's `render.yaml`, or create a Web Service manually.
5. Configure the required environment variables.
6. Deploy the application.

After successful deployment, Render provides a public URL similar to:

```text
https://bouquet-gift.onrender.com
```

**Render vs. Cloudflare Tunnel:**

| Feature | Render | Cloudflare Tunnel |
|---|---|---|
| Hosting | Cloud-hosted | Uses your local computer |
| Public URL | Persistent service URL | Temporary URL |
| Computer required to stay on | No | Yes |
| HTTPS | Included | Included |
| Best for | Sharing the website permanently | Local testing and temporary access |

## 11. Troubleshooting

- **Bouquet is blank:** Open the browser console (F12). If `THREE` is undefined, the Three.js CDN is blocked or you're offline. If the canvas has no size, check the `canvas.gl` rule in `style.css`.
- **No styles or scripts:** Make sure you opened the site through Flask, not by double-clicking the HTML file.
- **Old styles still showing:** Hard refresh with Ctrl+Shift+R (Cmd+Shift+R on Mac).
- **No music:** Check that the audio files exist at the paths in `app.py`, then tap the music button.
- **Flask won't start:** Check that your virtual environment is activated and dependencies are installed.
- **Cloudflare Tunnel won't connect:** Make sure Flask is running on port 5000 and that the `cloudflared.exe` path is correct.
- **Render deployment fails:** Check the build logs and verify that `requirements.txt`, `render.yaml`, and the Flask application entry point are correct.