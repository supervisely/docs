---
description: >-
  Import a multi-lidar recording (several lidars, optional cameras and vehicle
  poses, described by one calibration.json) as point cloud episodes, with
  optional lidar merging, extrinsic calibration refinement and camera
  colorization.
---

# Overview

{% hint style="success" %}
Import a drive recorded by several lidars on one vehicle, with optional cameras and vehicle poses, as point cloud episodes. One `calibration.json` describes the recording. Three optional steps, all off by default, merge the lidars into one 360° point cloud per frame, refine each lidar's mounting from the data, and color the points from the camera photos.
{% endhint %}

A recording is one vehicle drive: several lidars, optionally cameras and the vehicle's motion, over one stretch of time. One recording is one folder with a `calibration.json`. **Auto Import** detects the format in a **Point Cloud Episodes** project.

Without any options, each lidar becomes its own episode with its points as recorded. Turn on the options in `calibration.json` to get:

- **`merge_lidars`** — one episode per recording; every frame is all lidars merged into one 360° point cloud in the vehicle frame.
- **`refine_calibration`** — each lidar's mounting is fitted from the recording, where the lidars see the same surfaces, and the corrections are reported per lidar in degrees and centimeters.
- **`colorize_from_cameras`** — every point gets an RGB color from the cameras, with a depth test so that a point hidden behind something else is not colored from it. Points no camera sees keep a gray from their intensity.

For a walkthrough with before and after pictures, see [Multi-Lidar Fusion: Label One 360° Point Cloud per Moment](../../../../use-cases/automotive/multi-lidar-fusion.md). To run the same import from Python, see the [developer portal](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/multi-lidar).

# Format description

**Supported point cloud formats:** `.pcd` files, one lidar spin per file (ascii, binary or binary_compressed), or one Parquet table per lidar with one Draco-encoded point cloud per spin<br>
**Supported camera data:** a folder of images, or a video with a table of its frame times<br>
**Vehicle poses (optional):** a `.csv` or `.parquet` table<br>
**With annotations:** no, the episodes start empty<br>
**Grouped by:** recording (each folder with a `calibration.json`)<br>
**Data structure:** Information is provided below.

{% hint style="info" %}
With the Python SDK, install the extra dependencies of this format with `pip install "supervisely[multi-lidar]"` (scipy, pyarrow, DracoPy, and python-neo-lzf for compressed PCD files). The format name in the SDK is `multi_lidar`.
{% endhint %}

# Input files structure

Both directory and archive (`.zip`, `.tar`, `.tar.gz`) are supported. An upload may hold several recordings, each in its own folder.

The names of files and folders are free: `calibration.json` points to them. Each sensor can use either layout.

```text
📦 my_drive
├── 📂 calibration
│   └── 📜 calibration.json             the key file (it may also sit at my_drive/calibration.json)
├── 📂 lidar
│   ├── 📂 roof                         option A: a folder of PCD files, one spin per file
│   │   ├── 📄 1700000000.050000.pcd    file name = the spin's time (middle of the spin)
│   │   └── 📄 ...
│   └── 📄 front.parquet                option B: one Parquet table, one row per spin
├── 📂 camera
│   ├── 📂 front                        option A: a folder of images
│   │   ├── 🖼️ 1700000000.030000.jpg    file name = capture time
│   │   └── 🖼️ ...
│   └── 📂 rear
│       ├── 🎬 rear.mp4                 option B: a video ...
│       └── 📜 rear.timestamps.parquet  ... and its frame times, one row per video frame, in order
└── 📂 ego_motion
    └── 📜 poses.csv                    optional: vehicle poses (.csv or .parquet)
```

Paths in `calibration.json` are relative to the recording folder. The recording folder is the folder of `calibration.json`, or its parent when `calibration.json` is inside a folder named `calibration`.

**Detection rule:** a file named exactly `calibration.json` whose `lidars` object is not empty and where every lidar has `extrinsics_lidar_to_vehicle`.

# `calibration.json`

```json
{
  "import_options": {
    "merge_lidars": false,
    "refine_calibration": false,
    "colorize_from_cameras": false,
    "time_unit": "us"
  },
  "lidars": {
    "roof": {
      "points": "lidar/roof",
      "extrinsics_lidar_to_vehicle": {"quaternion_xyzw": [0, 0, 0, 1], "translation_m": [0.0, 0.0, 1.95]}
    },
    "front": {
      "points": "lidar/front.parquet",
      "point_time_tick_us": 2.0,
      "extrinsics_lidar_to_vehicle": {"matrix": [[1,0,0,2.55],[0,1,0,0],[0,0,1,0.55],[0,0,0,1]]}
    }
  },
  "cameras": {
    "front": {
      "images": "camera/front",
      "intrinsics": {"width": 1280, "height": 720, "fx": 762.7, "fy": 762.7, "cx": 640.0, "cy": 360.0,
                     "distortion": [-0.08, 0.01, 0.0, 0.0, 0.0]},
      "extrinsics_camera_to_vehicle": {"quaternion_xyzw": [0.5213, -0.5213, 0.4777, -0.4777], "translation_m": [1.3, 0.0, 1.6]},
      "mask": "camera/front_vehicle_mask.png"
    },
    "rear": {
      "video": "camera/rear/rear.mp4",
      "frame_timestamps": "camera/rear/rear.timestamps.parquet",
      "intrinsics": {"fx": 762.7, "fy": 762.7, "cx": 640.0, "cy": 360.0},
      "extrinsics_camera_to_vehicle": {"quaternion_xyzw": [-0.4777, -0.4777, 0.5213, 0.5213], "translation_m": [-1.6, 0.0, 1.6]}
    }
  },
  "ego_motion": "ego_motion/poses.csv"
}
```

Other keys in the file, such as a vehicle name or notes, are ignored.

## Top-level keys

| Key | What it is |
| --- | --- |
| `lidars` | Required, not empty. One entry per lidar; the key is the lidar's name. |
| `cameras` | Optional. One entry per camera; the key is the camera's name. |
| `ego_motion` | Optional. Path to the vehicle pose table. Without it, the only `.parquet` or `.csv` file in `ego_motion/` is used, if there is one. |
| `import_options` | Optional. The steps and settings of the import: see [Import options](#import-options). |

## Lidar keys

| Key | What it is |
| --- | --- |
| `points` | A folder of PCD files (one spin per file) or a `.parquet` table (one spin per row). |
| `extrinsics_lidar_to_vehicle` | Required. The lidar's mounting: lidar frame to vehicle frame. See [Coordinate conventions](#coordinate-conventions). |
| `point_time_tick_us` | Optional, for Parquet spins: the unit of the per-point time counter, in microseconds. See [Times](#times). |

## Camera keys

| Key | What it is |
| --- | --- |
| `images` | A folder of images; each file name is the capture time. |
| `video` | A video file, instead of `images`. |
| `frame_timestamps` | With `video`: a `.parquet` or `.csv` table with one row per video frame, in order. The column used is `import_options.camera_time_column` (default `timestamp`). |
| `intrinsics` | OpenCV pinhole `fx`, `fy`, `cx`, `cy` in pixels. Optional `width` and `height`: the image size the intrinsics are for (read from the image when missing; when the images have another size, the intrinsics are scaled to it). Optional `distortion`. |
| `extrinsics_camera_to_vehicle` | The camera's mounting: camera frame to vehicle frame. |
| `mask` | Optional. An image of the parts of your own vehicle the camera sees (white = own vehicle), drawn on the original image. Points under the mask are not colored from this camera. |

# Coordinate conventions

- **Vehicle frame**: one frame for all sensors. Recommended: x forward, y left, z up, in meters (right-handed), with the origin, for example, on the ground under the rear axle or at the vehicle center. The merged point cloud is in this frame.
- **`extrinsics_*_to_vehicle`**: sensor to vehicle, `p_vehicle = R · p_sensor + t`. Give either `quaternion_xyzw` (4 numbers, x y z w, normalized on read) with `translation_m` (3 numbers, meters), or `matrix` (4×4 or 3×4; the rotation must be orthonormal).
- **Lidar frame**: the frame its points are stored in, in its PCD files or Parquet table.
- **Camera frame**: the OpenCV optical frame: x right, y down, z forward (the looking direction).
- **Intrinsics**: OpenCV pinhole `fx`, `fy`, `cx`, `cy` in pixels. `distortion` holds OpenCV coefficients: 4, 5, 8, 12 or 14 numbers (k1 k2 p1 p2 [k3 [k4 k5 k6 ...]]).

# Times

- **One clock** for the whole recording: lidars, cameras and vehicle poses. Any epoch works, for example Unix time or seconds since the start of the clip. All times are in `import_options.time_unit`: `s`, `ms`, `us` (default) or `ns`.
- **Missing times** are skipped: a spin, point, image or video frame whose time is blank or not a number is left out. Hidden files (names starting with `.`, such as the `._` files macOS adds to archives) are ignored.
- **PCD spin time** is the file name, a number such as `12.350000.pcd` or `1700000000123456.pcd`. Use the middle of the spin, or any fixed point of the spin, the same for all lidars.
- **Image time** is the file name.
- **Per-point time** (optional) enables motion correction point by point. In a PCD file, give either the field `timestamp` (absolute, same clock and unit; use a float64 field, SIZE 8, for large values) or `time_offset` (relative to the file's time, same unit).
- **Parquet spins**: columns `spin_start_timestamp`, `spin_end_timestamp` (the spin time is their middle) and `draco_encoded_pointcloud` (a Draco-encoded point cloud, points in the lidar frame, in meters). If the Draco cloud has a color attribute with at least 1 channel, channel 0 is the intensity (0–255). With at least 3 channels, channels 1 (low byte) and 2 (high byte) are the point's time since the spin start as a 16-bit counter: in units of `point_time_tick_us` when the lidar entry gives it; otherwise the counter is taken to span the spin (its largest value is the spin end).
- **Camera video frame times**: a `.parquet` or `.csv` table with one row per video frame, in order; the column used is `import_options.camera_time_column` (default `timestamp`).
- **Vehicle poses** (`.parquet` or `.csv`): columns `timestamp, x, y, z, qx, qy, qz, qw`, the vehicle-to-world pose at that time (positions in meters, in any fixed world frame). Optional `vx, vy, vz` (body-frame velocity, m/s): when present, positions are integrated from the velocity and pulled to the logged positions over \~1 s, which smooths position noise.
- **PCD files**: ascii, binary or binary_compressed; fields `x y z` are required, `intensity` is optional.

{% hint style="warning" %}
The default `time_unit` is `us`. If your file names and tables are in seconds, set `"time_unit": "s"`.
{% endhint %}

# Import options

All keys of `import_options` are optional. Unknown keys or wrong types are refused with a message naming the key.

| Key | Default | What it does |
| --- | --- | --- |
| `merge_lidars` | `false` | `true`: one episode per recording; every frame is all lidars merged into one 360° point cloud in the vehicle frame. `false`: one episode per lidar, its points as recorded (PCD files are uploaded unchanged). |
| `refine_calibration` | `false` | `true`: fit each lidar's mount from the recording, where the lidars see the same surfaces, and use the fitted mounts. The corrections per lidar (roll, pitch, yaw in degrees; x, y, z in cm; the share of points within 5, 10 and 20 cm of the other lidars, before → after) are reported in the task log, the task output line and the dataset's custom data. Needs at least 2 lidars. Needs vehicle poses covering at least 3 frames: without them the mounts are kept as given and the task log says why. |
| `colorize_from_cameras` | `false` | `true`: give every point an RGB color from the cameras (PCD field `rgb`; in the labeling tool, **Color Mode** → **RGB**). Points no camera sees keep a gray from their intensity. |
| `time_unit` | `"us"` | The unit of every time in the recording: `s`, `ms`, `us`, `ns`. |
| `reference_lidar` | the first lidar listed | The lidar whose spins set the merged episode's frames, one frame per spin. |
| `trusted_lidars` | none | Lidars whose given mounts the refinement holds exactly; the other lidars are fitted to them. By default, the reference lidar is held. |
| `camera_time_column` | `"timestamp"` | Which column of a video's frame-time table to use. |
| `colorize_cameras` | all cameras | Names of the cameras used for coloring. The other cameras are still attached as photos. |
| `max_range_m` | none | Drop points farther than this from their lidar (removes far noise). |

# What the import creates

- **`merge_lidars` off**: an episode (dataset) per lidar, named after the lidar (`<recording> <lidar>` when there are several recordings). Its frames are the lidar's spins in time order, with the points in the lidar's own frame. The cameras are attached to every frame, with extrinsics into that lidar's frame.
- **`merge_lidars` on**: one episode named after the recording folder, with one frame per spin of the reference lidar. Each other lidar contributes its spin nearest in time if it is within half a reference period; otherwise the frame goes without it, and this is logged. With vehicle poses, every point is moved to where it was at the frame's time: per point when the points have their own times, otherwise per spin. The PCD fields are `x y z intensity`, plus `rgb` when coloring is on.
- **Cameras** (both modes): for every frame, each camera's image nearest in time to when the points it sees were captured (within half a spin or half a camera period) is attached as a related image (photo context), with the extrinsic matrix (point cloud frame to camera, including the vehicle's motion between the two times) and the intrinsic matrix. Images with lens distortion are undistorted to a pinhole with square pixels; the focal length is the geometric mean of the ones that keep the full width and the full height of the middle lines.
- **Datasets**: a single episode goes into the dataset you import into; several episodes get a nested dataset each. If an episode fails, its dataset is removed; episodes finished before it stay.
- **Dataset description and custom data**: the description says what was done. The dataset's custom data holds `multi_lidar` = `{recording, lidar, flags, mount_corrections}`.

# How the steps work

**Merging.** Frames follow the reference lidar's spins. For each other lidar, the spin nearest in time within ±½ period is moved into the vehicle frame by its mount. With vehicle poses, each point is moved to the frame's time: `p(t_ref) = Pose(t_ref)⁻¹ · Pose(t_point) · p`. **In practice:** a static object that several lidars capture at slightly different moments while the vehicle moves lands in one place in the merged frame.

**Calibration refinement.** The fit uses 10 frames spread over the recording. Each lidar's points (2–60 m, 30,000 sampled) are aligned to the other lidars' points (vehicle frame, motion-corrected, thinned on a 0.2 m voxel grid, with normals from 16 neighbors, planar neighborhoods only) by point-to-plane ICP (Gauss–Newton, Huber 5 cm, a weak prior toward the given mount proportional to the number of pairs). It runs 15 iterations per lidar and 3 rounds over all lidars, starting from the one that disagrees most, with match distances shrinking from 1 m to 0.15 m. The trusted lidars, or else the reference lidar, are held exactly as given. A lidar whose fit lacks overlap (fewer than 1,000 pairs), moves more than 5° or 50 cm, or lines it up worse with the others keeps its given mount and is reported as not applied, and the others are fitted again without it. **In practice:** surfaces seen by several lidars, such as the road, line up into one surface instead of two.

**Coloring.** Each camera gets a depth image at 2-pixel cells. A point is visible to a camera if it is no farther than the nearest depth within ±6 pixels plus a tolerance (0.25 m + 3% of the depth + a term for the ground's slope across the window). Points under the vehicle `mask` or outside the undistorted image are not colored by that camera. The camera that sees the point closest to its optical axis gives the color. Unseen points get gray = 70 + 0.7 × intensity (intensity 0–255; intensity in 0–1 is scaled). **In practice:** the color of a car in front is not painted onto the wall behind it.

# Limits

- There is no automatic own-vehicle mask: parts of your own vehicle visible in a camera (hood, mirrors) can color points hidden behind them unless a `mask` is given.
- Moving objects can still look doubled where the lidars capture them at different moments. Motion correction fixes the vehicle's own motion, not other objects' motion.
- Labels are not imported by this format: the episodes start empty.
- The refinement fits the lidars to each other; the cameras keep their given extrinsics.

# Minimal example

Two lidars with PCD spins, one camera, no vehicle poses, with all three steps on. Times are Unix seconds, so `time_unit` is `s`.

```text
📦 my_drive
├── 📜 calibration.json
├── 📂 lidar
│   ├── 📂 roof
│   │   ├── 📄 1700000000.050000.pcd
│   │   ├── 📄 1700000000.150000.pcd
│   │   └── 📄 ...
│   └── 📂 front
│       ├── 📄 1700000000.040000.pcd
│       ├── 📄 1700000000.140000.pcd
│       └── 📄 ...
└── 📂 camera
    └── 📂 front
        ├── 🖼️ 1700000000.030000.jpg
        ├── 🖼️ 1700000000.080000.jpg
        └── 🖼️ ...
```

```json
{
  "import_options": {
    "merge_lidars": true,
    "refine_calibration": true,
    "colorize_from_cameras": true,
    "time_unit": "s"
  },
  "lidars": {
    "roof": {
      "points": "lidar/roof",
      "extrinsics_lidar_to_vehicle": {"quaternion_xyzw": [0, 0, 0, 1], "translation_m": [0.0, 0.0, 1.95]}
    },
    "front": {
      "points": "lidar/front",
      "extrinsics_lidar_to_vehicle": {"matrix": [[1,0,0,2.55],[0,1,0,0],[0,0,1,0.55],[0,0,0,1]]}
    }
  },
  "cameras": {
    "front": {
      "images": "camera/front",
      "intrinsics": {"fx": 762.7, "fy": 762.7, "cx": 640.0, "cy": 360.0},
      "extrinsics_camera_to_vehicle": {"quaternion_xyzw": [0.5213, -0.5213, 0.4777, -0.4777], "translation_m": [1.3, 0.0, 1.6]}
    }
  }
}
```

The result is one episode named `my_drive`, one frame per `roof` spin, each frame holding both lidars' points in the vehicle frame, colored from the front camera, and the front camera's nearest photo attached to each frame.
