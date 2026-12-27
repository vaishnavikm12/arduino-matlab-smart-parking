# Smart parking with Arduino and MATLAB

The MATLAB script listens for vehicle events, keeps a queue of open parking records and calculates a charge when a vehicle leaves.

[Read the MATLAB script](feescoll.m.txt) · [Open the project report](smart%20parking%20slot%20system%20.pdf) · PDF

## Follow a vehicle through the system

| Event | What the script does |
| --- | --- |
| `Entry` | Assigns an ID, records the current time and loads a local image. |
| Image processing | Converts the image to grayscale, applies adaptive binarization and Canny edge detection, then overlays boundaries. |
| `Exit` | Selects the oldest open record and prompts for the duration in hours. |
| Fee calculation | Multiplies the entered hours by ₹20 and looks for a matching QR image. |

The image comes from a file. The script matches exits in arrival order without identifying a vehicle from the image.

## Run requirements

1. Save `feescoll.m.txt` as `feescoll.m` in MATLAB with the Image Processing Toolbox available.
2. Replace `COM6` with the Arduino port. Send LF-terminated `Entry` and `Exit` messages at 9600 baud.
3. Provide `image1.jpg` and the required QR images in the working directory. The Arduino sketch and image assets are absent from the repository.

## Example and limitation

Two hours cost ₹40, so the script looks for `QrCode40.png`. It chooses the smallest available denomination at or above the fee. A ₹70 charge therefore selects ₹80. The largest configured denomination is ₹100. Review this behaviour before using the example for payments.

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
