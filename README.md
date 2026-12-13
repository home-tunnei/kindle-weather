# Kindle weather station: Brent, London

Turns a Kindle Paperwhite 3 (7th gen, firmware 5.16.2.1.1) into a wall-mounted weather display.

How it works:

1. `index.html` gets the forecast from Open-Meteo (free, no account) and draws a 1072×1448 dashboard.
2. A GitHub Action opens that page in headless Chrome every 30 minutes, turns it into a grayscale PNG
   and publishes it at `https://<your-github-username>.github.io/kindle-weather/dashboard.png`.
3. On the jailbroken Kindle, **kindle-dash** downloads that PNG on a schedule, shows it and sleeps.

To change the place, edit `PLACE`, `LAT` and `LON` at the top of the script in `index.html`.

---

## Part 1: Publish the image (about 10 minutes, on your Mac)

1. Create a free GitHub account if you don't have one.
2. Create a new **public** repository called `kindle-weather`. Free GitHub Pages needs a public repository.
   It contains only this code and a rough location (Brent), nothing personal.
3. Upload `index.html`, `README.md` and the `.github` folder, keeping the `.github/workflows/render.yml` path.
4. In the repository, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
5. Go to **Actions → Render Kindle weather → Run workflow**. After about a minute, open
   `https://<your-github-username>.github.io/kindle-weather/dashboard.png` to check the image.

Note: GitHub pauses scheduled workflows in a repository that has had no activity for 60 days. It emails you first.
Click the link in that email, or make any small commit, to keep it running.

## Part 2: Jailbreak the Kindle

Follow the WinterBreak guide at **https://kindlemodding.org** for the Paperwhite 3. Before you start:

- Charge it to at least 50%.
- When the guide says so, install the **hotfix** and **KUAL** (Kindle Unified Application Launcher).

## Part 3: Install kindle-dash on the Kindle

1. Download the latest release of **kindle-dash** (github.com/pascalw/kindle-dash) for your Kindle.
2. Plug the Kindle into the Mac and copy the `dashboard` folder to the root of the Kindle drive.
3. Open `dashboard/local/fetch-dashboard.sh` and replace the example URL with your image URL from Part 1.
4. Open `dashboard/local/env.sh` and set:
   - `TIMEZONE="Europe/London"`
   - `REFRESH_SCHEDULE="*/30 * * * *"` (every 30 minutes, to match the GitHub job)
5. Eject the Kindle and start kindle-dash as its README describes.

Since this Kindle isn't used for reading, you can leave it plugged into a USB charger on the wall and forget about the battery.
On battery alone, kindle-dash sleeps between refreshes, so a charge should last a couple of weeks.

## Preview locally

Open `index.html` in Chrome on the Mac. Resize the window to roughly 1072×1448 to see the exact layout.
