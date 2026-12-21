# Virtual Reality Assignments 4 & 5 — Submission Guide

## Live Project Links
- **GitHub Repository:** https://github.com/Kamal54680/vr-room
- **Public GitHub Pages URL (HTTPS):** https://kamal54680.github.io/vr-room/
- **QR Code File:** `VR_QR.png` (saved in this folder, points to `https://kamal54680.github.io/vr-room/`)

## Files Prepared in This Folder
- **`week07-backup.html`** — Original Week 07 virtual room backup (beige armchair + round coffee table, A-Frame 1.8.0, UTF-8).
- **`index.html`** — Final personalized Assignment 05 interactive VR room (keeps the original armchair & coffee table, adds design buttons, `#backWall` & `#chair` IDs, responsive control bar, split-screen stereo VR, and smartphone orientation tracking, UTF-8).
- **`VR_QR.png`** — Generated 512×512 QR code pointing to `https://kamal54680.github.io/vr-room/`.

## Git History Already Published on GitHub
1. `Assignment 4: Initial Week 07 virtual room` (`week07-backup.html` uploaded as `index.html`)
2. `Assignment 4 Step 6: Update back wall color to Warm Sand`
3. `Assignment 5: Add interactive design controls and mobile VR mode` (currently live on GitHub Pages)

---

## Step-by-Step GitHub Publishing (No Coding Needed)

### Part A — Practical Assignment 4 (Week 07)
1. Sign in to your **own GitHub account** at https://github.com.
2. Click **New repository** (`https://github.com/new`):
   - **Repository name:** `vr-room`
   - **Visibility:** **Public**
   - Click **Create repository**.
3. Upload the starter room file:
   - Rename a copy of `week07-backup.html` to `index.html` (do **not** overwrite the Assignment 05 `index.html` in this folder).
   - On GitHub, click **Add file → Upload files**, drag that `index.html` into the **root** folder (not inside a subfolder), and click **Commit changes**.
4. Turn on GitHub Pages:
   - Go to **Settings → Pages**.
   - Under **Build and deployment**, set **Source** = `Deploy from a branch`, **Branch** = `main`, **Folder** = `/(root)`, then click **Save**.
   - Wait 1–2 minutes and copy your live link: `https://<your-username>.github.io/vr-room/`
5. Open the link in a browser, confirm the room loads and mouse look + WASD work, and take a screenshot.
6. Make a quick update (for Assignment 4 Step 6): click `index.html` on GitHub → click the **pencil icon (Edit this file)** → change a wall color or the armchair X position → **Commit changes** → reopen the live link to verify.
7. Generate **`VR_QR.png`**:
   - Paste your **public** `https://<your-username>.github.io/vr-room/` link (not the `github.com/...` repo link) into Chrome/Edge's QR share option or a QR generator, and save it as `VR_QR.png`.
   - Scan `VR_QR.png` with a phone to confirm it opens the live room.

**Assignment 4 Submission Checklist:**
- [x] Public GitHub Pages URL (`https://kamal54680.github.io/vr-room/`)
- [ ] Screenshot of the published VR room
- [x] Saved QR image (`VR_QR.png`)
- [ ] Screenshot or short note confirming the QR code opens the room on a phone

---

### Part B — Assignment 05 (Week 08)
1. Open the **same** `vr-room` repository on GitHub.
2. Click **Add file → Upload files**, drag the **Assignment 05 `index.html`** from this folder into the root folder (replacing the old `index.html`), and click **Commit changes**.
3. Wait 1–2 minutes for GitHub Pages to redeploy.
4. **Desktop test:** Open your public HTTPS link in a **separate browser**, test every button (`Terracotta Chair`, `Navy Chair`, `Layout A`, `Layout B`, `Warm Sand Wall`, `Sage Green Wall`, `Reset`), test mouse look + WASD, and capture **screenshots of two different design alternatives**.
5. **Smartphone VR test:**
   - Open the same HTTPS URL on a smartphone.
   - Hold the phone **horizontally (landscape)** and tap **Enter VR**.
   - Allow motion/orientation access if prompted.
   - Confirm two side-by-side eye views appear. Slowly turn left/right, look up/down, and tilt the phone to confirm the view follows rotation.
   - Tap **Recenter** while facing forward, then tap **Exit VR** and confirm the single view and design buttons return.
   - Take a screenshot of the **split-screen VR mode**.
   - *If tracking fails on your phone:* do **not** claim it succeeded. Record:
     - **Phone model:** `[fill in]`
     - **Browser & version:** `[fill in]`
     - **Status message shown on screen:** `[fill in]`

**Assignment 05 Submission Checklist:**
- [x] Final `index.html` file
- [x] Public GitHub Pages URL (`https://kamal54680.github.io/vr-room/` — test in a separate browser)
- [ ] Screenshot of Design Alternative 1 (e.g. Terracotta Chair + Layout A + Warm Sand Wall)
- [ ] Screenshot of Design Alternative 2 (e.g. Navy Chair + Layout B + Sage Green Wall)
- [ ] Screenshot of split-screen VR mode (or unsupported-device evidence)
- [x] Written explanations below

---

## Ready-to-Submit Written Explanations (Assignment 05)

### 1. Why the Chosen Alternatives Suit the Interior Space
I kept the warm walnut floor (`#7A5A3E`), dark gray side walls (`#4A4D52`), detailed armchair, and round coffee table from Week 07, and personalized the design comparison controls with cohesive interior-design palettes:
- **Chair Upholstery:** *Terracotta* (`#B85D43`) adds a warm, mid-century focal point that pairs naturally with the walnut wood floor and sand wall. *Navy Blue* (`#2B4C6F`) provides a calm, high-contrast alternative that balances the warmth of the wood. Subtle coordinated shades are applied to the seat cushion, rounded rolls, and lumbar pillow so the chair reads realistically rather than as a flat color block.
- **Back Wall Finishes:** *Warm Sand* (`#E6D8C3`) brightens the compact room and reflects more perceived light than dark gray. *Sage Green* (`#8FA391`) introduces a calming biophilic accent that complements both terracotta and warm wood tones.
- **Layout Coordinates:** Instead of pushing the chair to `x = ±1.5`, I refined the positions to **`x = -1.35` (Layout A)** and **`x = 1.35` (Layout B)** at `z = -3`. Because the armchair is 1.50 m wide and the room spans from `-2.45` to `+2.45` inside the walls, `±1.35` maintains a comfortable **0.35 m breathing gap** from each side wall with no clipping against the back wall or coffee table.

### 2. How the Buttons Change Properties
Each button calls a JavaScript function using `onclick`:
- **Chair color buttons (`Terracotta Chair`, `Navy Chair`)** call `setChairTheme(...)`, which calls `color(c)` to update every `.chairColor` part via `setAttribute('color', c)` and updates the matching cushion (`.chairCushion`), rounded trim (`.chairRoll`), and pillow (`.chairPillow`) parts.
- **Layout buttons (`Layout A`, `Layout B`)** call `moveChair(x)`, which selects `#chair` and calls `setAttribute('position', { x, y: 0, z: -3 })`.
- **Wall finish buttons (`Warm Sand Wall`, `Sage Green Wall`)** call `wall(c)`, which selects `#backWall` and calls `setAttribute('color', c)`.
- **Reset** restores the original Week 07 warm beige armchair, centered position (`x = 0`), and dark gray back wall (`#4A4D52`).

### 3. How the Two Eye Views Are Created
When **Enter VR** is active, the script overrides `renderer.render(world, camera)` and uses a `THREE.StereoCamera` with an inter-pupillary distance of **`eyeSep = 0.064` m** (6.4 cm, average human eye spacing) and **`aspect = 0.5`**. On every frame:
1. It updates the stereo camera pair (`stereo.cameraL` and `stereo.cameraR`) from the main scene camera.
2. It enables WebGL scissor testing (`renderer.setScissorTest(true)`).
3. It renders the **left eye camera** to the left half of the canvas (`0` to `w`), then the **right eye camera** to the right half (`w` to `size.x - w`).
4. It disables scissor testing and restores the full viewport so the rest of rendering stays intact. The tiny horizontal offset between the left and right viewpoints creates stereoscopic depth.

### 4. How Phone Orientation Controls the Camera
After checking that the page is served over **HTTPS** (`window.isSecureContext`), that `DeviceOrientationEvent` exists, and requesting sensor permission on iOS when `requestPermission()` is present, the script listens to the `deviceorientation` event (`alpha`, `beta`, `gamma` angles):
1. It converts the degrees to radians and builds an Euler rotation (`YXZ` order).
2. It converts that Euler angle into a **quaternion** and applies fixed corrections for the device orientation axis and the current screen rotation angle (`screen.orientation.angle` / `window.orientation`).
3. The first valid reading is saved as a `reference` orientation (and updated whenever **Recenter** is tapped).
4. Every update computes the relative rotation from `reference` to `raw` and applies it on top of the saved starting camera rotation (`view.object3D.quaternion`), smoothly rotating the virtual view with the phone. Normal mouse `look-controls` and `wasd-controls` are disabled while VR mode is active and restored on **Exit VR**.

### 5. Difference Between 3DoF and 6DoF
- **3DoF (Three Degrees of Freedom)** tracks **rotation only** — yaw (turning left/right), pitch (looking up/down), and roll (tilting side-to-side). This smartphone prototype is 3DoF when looking around in VR mode.
- **6DoF (Six Degrees of Freedom)** tracks **both rotation and physical position** (moving forward/back, left/right, and up/down in real space), allowing you to lean closer to the chair or walk around the coffee table naturally.

### 6. One Limitation of This Prototype
In smartphone VR mode, the prototype only supports **3DoF rotational tracking** (via the phone's orientation sensors), so physically walking or leaning forward does not move the camera closer to the armchair or table. Additionally, `DeviceOrientationEvent` sensors require HTTPS and explicit browser permission on iOS, and are unavailable on standard desktop computers and some mobile browsers.
