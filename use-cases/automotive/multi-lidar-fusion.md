---
keywords:
  - multi-lidar fusion
  - merge point clouds from multiple lidars
  - lidar extrinsic calibration refinement
  - lidar calibration
  - lidar camera colorization
  - colorize point cloud from camera images
  - 360 point cloud annotation
  - autonomous driving data labeling
  - point cloud episodes
description: >-
  Import a multi-lidar drive into Supervisely as one 360° point cloud episode:
  all lidars merged per frame, each lidar's mounting corrected from the data,
  points colored from the cameras and camera photos attached to every frame.
---

# Multi-Lidar Fusion: Label One 360° Point Cloud per Moment

A car with several lidars records each lidar on its own, in its own axes, and its calibration file often holds design values that are a degree or a few centimeters off. Upload the recording as it is, with one `calibration.json`, and Supervisely turns it into one 360° point cloud episode that is ready to label: every lidar merged into one point cloud per frame, each lidar's mounting corrected from the data itself, every point colored from the cameras, and the camera photos attached to every frame. In the drive on this page, 6 lidars and 6 cameras became one episode of 199 frames, and the worst-aligned lidar went from 10.5 cm to 0.4 cm away from the others.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-7ec5048023a78b4e593b78316df20173fce6e713%2Fmulti-lidar-driver-view-with-cameras.mp4?alt=media&autoplay=1&loop=1" %}
The merged, camera-colored episode playing in the 3D episodes labeling tool from the driver's position, with the front-left, front and front-right camera photos of each frame below.
{% endembed %}

- **One 360° point cloud per moment** — `merge_lidars` merges all lidars into one point cloud per frame in the vehicle's axes, with the vehicle's own motion taken out.
- **Calibration corrected from the data** — `refine_calibration` fits each lidar's mounting where the lidars see the same surfaces and reports every correction in degrees and centimeters.
- **Real colors from the cameras** — `colorize_from_cameras` colors every point from the camera photos, with a depth test so hidden points are not painted.
- **Camera photos on every frame** — each frame comes with the photos of that moment and their camera matrices, for 2D–3D labeling.

Each step is one flag in `calibration.json` and is off by default: you decide what the import does, and Supervisely does the rest.

{% hint style="info" %}
**About the example data.** The drive on this page is simulated in the CARLA driving simulator, with 6 lidars and 6 cameras on one car. No real vehicle or real dataset is shown. Three lidar mounts in its `calibration.json` were offset on purpose, so you can see the calibration refinement find and correct them.

Simulated with CARLA (carla.org), MIT/CC-BY.
{% endhint %}

## What you provide and what you get

| You provide | You get |
| --- | --- |
| Lidar data: a folder of `.pcd` files per lidar (one spin per file) or one Parquet table per lidar | One **Point Cloud Episodes** episode per recording, one 360° point cloud per frame |
| `calibration.json`: each sensor's data and its mount on the vehicle, plus the flags in `import_options` | Each lidar's mount fitted from the data, with the corrections in the task log and the dataset's custom data |
| Optional: camera images or videos with their intrinsics and extrinsics | Every point colored from the cameras; the photos of each moment attached to each frame |
| Optional: a vehicle pose table (`timestamp, x, y, z, qx, qy, qz, qw`) | Points moved to where they were at the frame's time, so static objects are not doubled |

All times share one clock, and file names are the times. Cameras can be image folders or videos with a `frame_timestamps` table, and images with lens distortion are undistorted when they are attached. See [Multi-lidar recording](../../data-organization/import/import/supported-formats-pointcloud-episodes/multi_lidar.md) for every key of `calibration.json`, the axes and the time rules.

## Import a multi-lidar recording step by step

{% stepper %}
{% step %}
### Prepare the folder

Put one recording in one folder: the lidar data, the camera images or videos, the vehicle poses and a `calibration.json` that points to them.

```text
📦 my_drive
├── 📂 calibration
│   └── 📜 calibration.json
├── 📂 lidar
│   ├── 📂 roof
│   │   └── 📄 1700000000.050000.pcd ...
│   └── 📂 front_bumper
│       └── 📄 1700000000.040000.pcd ...
├── 📂 camera
│   └── 📂 front
│       └── 🖼️ 1700000000.030000.jpg ...
└── 📂 ego_motion
    └── 📜 poses.csv
```
{% endstep %}

{% step %}
### Turn on the steps in `calibration.json`

Add `import_options` with the steps you want:

```json
"import_options": {
  "merge_lidars": true,
  "refine_calibration": true,
  "colorize_from_cameras": true,
  "time_unit": "s"
}
```

`time_unit` is the unit of every time in the recording: `s`, `ms`, `us` (the default) or `ns`. Without any flag, each lidar is imported as its own episode, as recorded. Further options choose the reference lidar, the lidars whose mounts you trust, the cameras used for color and a maximum point range: see [Import options](../../data-organization/import/import/supported-formats-pointcloud-episodes/multi_lidar.md#import-options).
{% endstep %}

{% step %}
### Import into a Point Cloud Episodes project

[Create a project](../../data-organization/project-dataset/create.md) of type **Point Cloud Episodes** and click **Import Data**. In **Quick Auto Import**, drag and drop the recording folder or an archive of it (`.zip`, `.tar`, `.tar.gz`). One upload can hold several recordings, each in its own folder with its own `calibration.json`.

For a large recording, upload it to Team Files first and run [Auto Import](https://ecosystem.supervisely.com/apps/main-import) on the folder: see [Import using Team Files](../../data-organization/import/import/Import-Team-Files.md).
{% endstep %}

{% step %}
### Read the corrections in the task output

The **Tasks** page shows the import's progress. When it finishes, the task output line sums up the calibration refinement (for example "3 of 6 lidar mounts corrected (up to 1.5° and 4 cm)"), and the task log lists each lidar's correction with its residual before and after. The dataset description says what was done, and the dataset's custom data keeps the corrections. Open the dataset from the link in the task card.

One episode goes into the dataset you imported into. Several recordings, or several lidars without merging, get a nested dataset each.
{% endstep %}
{% endstepper %}

The same import runs from Python: see [Multi-lidar fusion in the Python SDK](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/multi-lidar) for the format specification, the calibration conventions and an SDK example.

## The example: a simulated drive with six lidars

The videos, pictures and numbers on this page come from one simulated urban drive in CARLA 0.9.16 (map Town10HD), imported with all three flags on:

| What | Value |
| --- | --- |
| Lidars | 6: one 64-beam 360° roof lidar, one 32-beam front bumper lidar (±70°), four 32-beam corner lidars (±100°, pointing at ±45° and ±135°) |
| Cameras | 6, 1280×720 at 20 Hz |
| Drive | 20 s at 8.8 m/s, 199 frames |
| Vehicle poses | ground truth from the simulator, 100 Hz |
| Calibration | 3 lidar mounts offset on purpose (see [below](#correct-lidar-mounting-from-the-recording)) |

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-360-birds-eye-frame.jpg" alt="Bird's-eye view of one merged frame in the 3D episodes labeling tool: the six lidars' scan rings around the car form one 360° point cloud of the street, with building fronts colored from the cameras."><figcaption><p>One merged frame from above: six lidars form one 360° point cloud around the car, colored from the cameras.</p></figcaption></figure>

## Merge several lidars into one 360° point cloud per frame

With `"merge_lidars": true`, Supervisely builds one episode per recording, and every frame shows the whole scene around the car:

- One frame per spin of the reference lidar (the first lidar listed, or the one you name in `reference_lidar`).
- Each other lidar adds its spin nearest in time, if it is within half of the reference lidar's spin period. A frame where a lidar has no such spin goes without it, and the task log says so.
- Every lidar's points are moved into the vehicle frame by its mount.
- With vehicle poses, every point is moved to where it was at the frame's time, per point when the point cloud files carry per-point times, otherwise per spin. The car's own motion between the lidars' captures does not double static objects.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-1b7906fd5958a5361160e6573a147fc611efa35f%2Fmulti-lidar-360-birds-eye-view.mp4?alt=media&autoplay=1&loop=1" %}
Bird's-eye view of the merged episode playing: one 360° point cloud from six lidars follows the car through the streets, frame by frame.
{% endembed %}

Without `merge_lidars`, the import keeps the recording as it was captured: one episode per lidar, with that lidar's points in its own axes. The front bumper lidar alone sees only what is in front of the car:

<figure><img src="../../.gitbook/assets/multi-lidar-before-after-merge.jpg" alt="Left: the point cloud of one lidar imported as recorded, covering only part of the street around the simulated car. Right: the six lidars of the same moment merged into one 360° point cloud around the car."><figcaption><p>One lidar imported as recorded (left) and all six lidars merged into one 360° point cloud (right), same moment of the simulated drive.</p></figcaption></figure>

## Correct lidar mounting from the recording

The mounts in a `calibration.json` are often design values from the vehicle drawing, not measured ones. A lidar that sits a degree off its design angle tilts all of its points, and the error grows with distance. In the merged cloud, surfaces that two lidars both see do not meet: the road shows up twice, as **two grounds** at a slight angle to each other, and cuboids placed on such a cloud sit on the wrong ground.

With `"refine_calibration": true`, Supervisely fits each lidar's mount to the surfaces the other lidars see, on 10 frames spread over the recording, and merges with the fitted mounts. You get one ground and a report of what was corrected.

In the example, three mounts in `calibration.json` were offset on purpose. The refinement found all three:

| Lidar | Offset put into `calibration.json` | Correction the refinement found | Residual before → after |
| --- | --- | --- | --- |
| `front_bumper` | pitch +1.5°, 4 cm low | pitch −1.51°, z +4.0 cm | 10.5 cm → 0.4 cm |
| `front_left` | yaw +1.2° | yaw −1.20° | 0.6 cm → 0.4 cm |
| `rear_right` | roll +0.8°, 3 cm forward | roll −0.81°, x −2.8 cm | 4.7 cm → 0.4 cm |
| the other three lidars | none | within 0.01° | 0.5–1.0 cm → 0.4 cm |

The residual is the median distance from a lidar's points to the other lidars' surfaces. After the refinement it is 0.4 cm for every lidar. The fit took \~2 minutes.

<figure><img src="../../.gitbook/assets/multi-lidar-two-grounds-before-after.png" alt="Side cut of the road in the merged point cloud, before and after. Before, with the offset calibration: the front bumper lidar's ground is tilted against the other lidars' ground, so the road appears twice. After refine_calibration: the lidars' grounds coincide as one road surface."><figcaption><p>A side cut of the road: with the offset calibration the bumper lidar's ground is tilted and the road appears twice; after <code>refine_calibration</code> there is one ground.</p></figcaption></figure>

How the refinement treats your calibration:

- **Every correction is reported.** Each lidar's correction (roll, pitch, yaw in degrees; x, y, z in cm; residual before → after) is in the task log and in the dataset's custom data (`multi_lidar` → `mount_corrections`).
- **The whole rig stays in place.** The lidars are fitted to each other, which cannot tell whether the whole set of lidars is shifted, so the median correction over all lidars is taken out. If some mounts are measured and you trust them, list them in `trusted_lidars`: their given mounts are kept on average.
- **A lidar without enough overlap keeps its mount.** If a lidar's fit has fewer than 1,000 matched point pairs with the others, or would move it more than 5° or 50 cm, its given mount is kept, and the report says the correction was not applied.
- **Cameras keep their calibration.** The camera extrinsics stay as given in `calibration.json`.

## Color every point from the camera photos

Lidar points carry an intensity, not a color. Shown by intensity, a car, a hedge and a wall of the same reflectivity look alike. With `"colorize_from_cameras": true`, Supervisely gives every point an RGB color from the camera photos:

- Each camera checks which points it really sees, with a depth test. A point behind a nearer object is not colored from that camera, so the color of a car in front does not spill onto the wall behind it.
- When several cameras see a point, the camera that sees it closest to the center of its view gives the color.
- Points no camera sees keep a gray from their intensity.
- To use only some cameras for color, list them in `colorize_cameras`; the others are still attached as photos.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-348630e35ab7d87770180b4d755b3bc688daf7ae%2Fmulti-lidar-intensity-vs-camera-colours.mp4?alt=media&autoplay=1&loop=1" %}
The same frames from the driver's position twice: above in the labeling tool's Intensity color mode, below in RGB mode with the colors the import took from the cameras.
{% endembed %}

<figure><img src="../../.gitbook/assets/multi-lidar-grey-vs-colour.jpg" alt="The same merged frame of the simulated drive twice: left, every point in a shade of gray from its lidar intensity; right, the same points colored from the six camera photos."><figcaption><p>The same merged frame in intensity gray (left) and colored from the six cameras (right).</p></figcaption></figure>

{% hint style="warning" %}
If a camera sees part of your own car (hood, mirrors), give that camera a `mask` image (white = own vehicle). Otherwise points hidden behind those parts can take their color.
{% endhint %}

## Label the merged episode with camera photos

Open the episode in the [3D Point Cloud and Episodes](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md) labeling tool. Each frame is one 360° point cloud, and the photo context panel shows the camera photos of that moment: for each camera, the photo nearest in time to when its part of the cloud was captured. Each photo comes with its camera matrices, so 2D and 3D views match.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-driver-view-with-cameras.jpg" alt="The 3D episodes labeling tool at frame 148 of 198: the merged point cloud in RGB mode seen from the driver's position, with parked red cars and building fronts in their camera colors, and the front-left, front and front-right camera photos of the same moment below."><figcaption><p>Frame 148 of the merged episode from the driver's position, in RGB mode, with the three front camera photos of the same moment.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-driver-view-rgb.jpg" alt="Close view of a merged frame in RGB mode from the driver's position: the road with its yellow center line, cars ahead and a bridge across the street, all in the colors taken from the cameras."><figcaption><p>A merged frame in RGB mode: road markings, cars and the bridge ahead in their camera colors.</p></figcaption></figure>

- **See the colors.** Open **Settings**, find **Color Mode** under **Cloud Points** and choose **RGB**. See [Transferring Colors from Photo Context to 3D Point Clouds](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#transferring-colors-from-photo-context-to-3d-point-clouds) for the other modes.
- **Check an object in the photo.** In a camera's menu (**⋯**) in the photo context panel, choose **Move to camera position** to look at the cloud from that camera.
- **Label once per moment.** Place a cuboid on the merged cloud instead of once per lidar, and follow it across frames with [3D Cuboid Tracking](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-cuboid-tracking). Objects drawn on a photo can become 3D objects: see [2D to 3D Projection](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#2d-to-3d-projection).
- **Split the work.** Assign episodes to annotators and reviewers with [labeling jobs](../../labeling/jobs/README.md).

## Limits

- **Own-vehicle masks are yours to give.** Parts of your own car visible in a camera can color points hidden behind them unless you give that camera a `mask`.
- **Other moving objects can look doubled.** Where the lidars capture a moving car or pedestrian at slightly different moments, it can appear twice. Motion correction covers your own vehicle's motion, not other objects'.
- **Labels are not imported.** This format brings in points, photos and calibration; the episodes start empty.
- **Only lidars are refined.** The refinement needs at least two lidars and fits them to each other; the cameras keep their given extrinsics.

## Summary

- **One 360° point cloud per moment**: `merge_lidars` turns several lidars into one episode, one merged frame per spin of the reference lidar.
- **One ground instead of two**: `refine_calibration` fits each lidar's mount from the data and reports the correction; in the example it found the three offsets put into the calibration and brought every lidar to 0.4 cm.
- **Real colors without leaks**: `colorize_from_cameras` colors points from the cameras with a depth test; unseen points stay intensity gray.
- **Camera photos on every frame**, with their matrices, for 2D–3D labeling.
- You upload the recording with one `calibration.json` and choose the flags, all off by default; **Auto Import** does the rest in a **Point Cloud Episodes** project.

<details>

<summary>Download the example clips (MP4)</summary>

{% file src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-driver-view-with-cameras.mp4" %}
Driver's view of the merged, camera-colored episode with the front camera photos.
{% endfile %}

{% file src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-360-birds-eye-view.mp4" %}
Bird's-eye view of the merged episode.
{% endfile %}

{% file src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-intensity-vs-camera-colours.mp4" %}
Intensity color mode compared with the colors taken from the cameras.
{% endfile %}

</details>
