# Smart parking with Arduino and MATLAB

MATLAB reads vehicle events from an Arduino over a serial connection. The script records entry and exit times and calculates a parking fee.

[Open the project report](smart%20parking%20slot%20system%20.pdf) · PDF

## Explore the MATLAB script

1. Save [feescoll.m.txt](feescoll.m.txt) as `feescoll.m` locally.
2. Change `COM6` to the Arduino port. The script expects `Entry` and `Exit` messages at 9600 baud with LF line endings.
3. Supply `image1.jpg` or update the image path before testing an entry event.

The Arduino sketch and sample image are absent as standalone files. The report describes the broader parking and payment system.
