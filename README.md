# Light

A room light meter for iPhone, as a home-screen web app. It estimates illuminance (lux) using only the phone's camera.

## How it works

Safari doesn't let a page read the camera's exposure from live video, so each reading takes a real photo with
`ImageCapture.takePhoto()`. The app reads the photo's EXIF (shutter time, ISO and the actual aperture, which matters on
cameras with a variable aperture such as the iPhone 18 Pro's) and measures the photo's mean linear brightness in the area
shown in the on-screen box. It then works out:

- EV100 = log2(N²/t) − log2(S/100)
- luminance L = (10/0.65)/100 · 2^EV100 · (m/0.18), from the ISO 12232 definition of ISO speed
- illuminance E = π·L/ρ, with ρ = 0.85 for white printer paper ("On a surface")

### Whole room

One photo only shows the luminance of whatever it is pointed at, so a single-photo room reading changes with where the
phone looks: a dark ceiling, a wooden shelf and a lit TV gave 4, 61 and 230 lux in the same room. "Whole room" therefore
scans. It takes a few photos around and above the phone (three around plus the ceiling with the 0.5× lens, five plus the
ceiling with the main lens), lays every pixel's luminance onto a coarse map of the sphere using the phone's motion
sensors, and adds the map up:

- E = ∫ L·cosθ dΩ over the upper hemisphere: the light on a table at that spot, what a lux meter lying flat reads

No reflectance is assumed, and a screen or a lamp counts by the room it really takes up in the view. A dot on the preview
shows where to aim and each photo is taken by itself; without motion sensors the app asks for the same directions in
words. A photo picked from the library is read on its own (screens and lamps taken out) and marked as dependent on where
it looks.

Tested on simulated iPhone photos of 44 real rooms (HDR panoramas) and a dark room lit by a TV: readings from different
starting directions agree within about ±15 % (they differed eightfold before), and 84 % are within a factor of two of the
true level (42 % before). Where bare lamps are in view the photos clip them, the reading comes out low, and the app says
so. The scan has not been checked against a lux meter on a real phone: use Calibration for that.

A photo picked from the library works too (the Photo button), because the library keeps the camera's EXIF.

## Use

1. Open `index.html` over https in Safari (GitHub Pages works), then Share › Add to Home Screen.
2. Allow the camera.
3. For the most accurate reading, lay white paper on the surface, fill the box with it and tap Measure.
4. For a room, choose Whole room, tap Measure and follow the dot once around and up to the ceiling. Allow Motion & Orientation when asked.

Uncalibrated readings can be off by a third or more, like any phone light meter. With a real lux meter, measure the same
paper with both and type its number under Settings › Real meter says; the app then matches that meter.
