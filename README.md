# ADTi 45MP 45L Surveyor Mapping Camera

The ADTi 45L is an ADTi self-developed 45 MP full-frame camera module using a Sony IMX366 sensor with a Socionext Milbeaut imaging processor, in a lightweight, compact all-aluminum design. ADTi can open the SDK control protocol to users. It uses customized surveying/mapping lenses and a customized mechanical global intermirror shutter; the lens is not interchangeable.

## Highlights

- Full-frame Sony IMX366 back-illuminated CMOS sensor, 44.7 MP
- Mechanical shutter with fixed-focus lenses (21 / 40 / 56 mm, f/5.6), non-interchangeable
- Built-in multi-interface hot shoe output for PPK
- Direct geotagging with Pixhawk — requires the ADTi POS & CTRL unit (purchased separately)
- Ethernet port for live video stream
- 179 g with 40/56 mm lens (190 g with 21 mm)

## Key data

| Item | Value |
| --- | --- |
| Power | 12–28 V DC |
| Dimensions | 70 × 57 × 80 mm |
| Weight | 179 g with 40/56 mm lens; 190 g with 21 mm lens |

Full data: [Camera specifications](specifications/adti-45l-specifications.md)

## Documentation

| Task | Resource |
| --- | --- |
| Compare lens options and check electrical data | [Camera specifications](specifications/adti-45l-specifications.md) |
| Connect to ArduPilot / PX4 and set trigger parameters | [Flight controller connection guide](guides/flight-controller-connection.md) |
| Set camera parameters and view video in QGroundControl | [QGroundControl guide](guides/qgroundcontrol.md) |
| Configure trigger parameters in Mission Planner | [Mission Planner guide](guides/mission-planner.md) |
| Desktop software introduction | [Camera Assistant](software/README.md) |

## Official product page

Product information, options and purchasing are maintained on the
ADTi website: [ADTi 45MP 45L Surveyor Mapping Camera](https://www.adti.camera/products/adti-45mp-45l-surveyor-drone-mapping-cameras)

## Power warning

Power the camera from a clean 12–28 V DC supply; do not exceed the
rated range. Avoid noisy, unregulated wall AC-DC adapters; use a
low-noise supply or the aircraft power system.

[Documentation history](CHANGELOG.md)
