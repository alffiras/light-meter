# Light

A room light meter for iPhone, as a home-screen web app. It estimates illuminance (lux) using only the phone's camera.

## How it works

Safari doesn't let a page read the camera's exposure from live video, so each reading takes a real photo with
`ImageCapture.takePhoto()`. The app reads the photo's EXIF (shutter time, ISO and the actual aperture, which matters on
cameras with a variable aperture such as the iPhone 18 Pro's) and measures the photo's mean linear brightness in the area
shown in the on-screen box. It then works out:

- EV100 = log2(N²/t) − log2(S/100)
- luminance L = (10/0.65)/100 · 2^EV100 · (m/0.18), from the ISO 12232 definition of ISO speed
- illuminance E = π·L/ρ, with ρ = 0.85 for white printer paper ("On a surface") or 0.18 for a whole room

A photo picked from the library works too (the Photo button), because the library keeps the camera's EXIF.

## Use

1. Open `index.html` over https in Safari (GitHub Pages works), then Share › Add to Home Screen.
2. Allow the camera.
3. For the most accurate reading, lay white paper on the surface, fill the box with it and tap Measure.

Uncalibrated readings can be off by a third or more, like any phone light meter. With a real lux meter, measure the same
paper with both and type its number under Settings › Real meter says; the app then matches that meter.
