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
  - 3d cuboid annotation
  - lidar object tracking
description: >-
  Import raw multi-lidar drives: Supervisely merges the lidars into one 360°
  cloud, corrects their mounts from the data and colors points from your cameras.
---

# Multi-Lidar Fusion: Import Raw Multi-Lidar Recordings as One 360° Point Cloud

You have raw recordings from a vehicle with several lidars and cameras. Import them into Supervisely as they are, and the platform takes care of the rest: it merges every lidar into one 360° point cloud per frame, compensates the vehicle's motion, checks your lidar mounting calibration against the data itself and corrects it, and colors every point from your cameras. You don't write fusion scripts and you don't fix calibration by hand. You upload the drive, choose the steps you want, and get an episode that is ready to label.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-d17211f3ab785f7af643555b0f034874f33e6d25%2Fmulti-lidar-driver-view-with-cameras.mp4?alt=media&autoplay=1&loop=1" %}
The merged, camera-colored episode playing in the 3D episodes labeling tool from the driver's position, with the front-left, front and front-right camera photos of each frame below. Simulated drive, 6 lidars and 6 cameras.
{% endembed %}

What Supervisely does with your recording:

- **Merges all lidars into one 360° point cloud per frame**, in the vehicle's axes, with the vehicle's own motion compensated.
- **Checks and corrects each lidar's mounting from the data**, where the lidars see the same surfaces, and reports every correction in degrees and centimeters.
- **Colors every point from the camera photos**, with a depth test so hidden points are not painted.
- **Attaches the camera photos to every frame**, with their camera matrices, for 2D–3D labeling.

Each step is one flag in your `calibration.json`, and each is off by default: you choose what the import does, and Supervisely does the work. In the drive on this page, 6 lidars and 6 cameras became one episode of 199 frames, and the worst-aligned lidar went from 14% to 92% of its points within 5 cm of the others. To try it without data of your own, start with the [sample project](#try-it-on-the-sample-project).

## Why vehicles carry several lidars

One lidar does not see everything around a car, so vehicles built to collect driving data carry several, together with cameras:

- **Full coverage.** The A2D2 dataset was recorded with five lidars and six cameras that together cover the whole surroundings of the car ([Geyer et al., 2020](https://arxiv.org/abs/2004.06320)). PandaSet pairs a 360° spinning lidar with a forward-facing long-range lidar and six cameras ([Xiao et al., 2021](https://arxiv.org/abs/2112.12610)).
- **Training perception models.** Detection and tracking models for self-driving are trained and evaluated on synchronized, calibrated lidar and camera data with 3D labels ([Waymo Open Dataset, Sun et al., 2019](https://arxiv.org/abs/1912.04838)).
- **Calibration between the lidars.** Several lidars help only when their mounts are known precisely: imprecise mounts hurt localization and perception, which is why researchers calibrate multiple lidars from the scene itself ([Jiao et al., 2019](https://arxiv.org/abs/1905.04912)).
- **Camera–lidar fusion.** Adding what the cameras see to each lidar point improves 3D object detection ([PointPainting, Vora et al., 2019](https://arxiv.org/abs/1911.10150)).

The sections below show what Supervisely does for each: merging, calibration, color from the cameras, and labeling with cuboids tracked across frames.

## One 360° point cloud for every moment

A car with several lidars records each lidar on its own, in its own axes. With `"merge_lidars": true`, Supervisely builds one episode per recording, and every frame shows the whole scene around the car.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-0d1d6ae627369c97165d5d272925db26af0ee115%2Fmulti-lidar-360-birds-eye-view.mp4?alt=media&autoplay=1&loop=1" %}
Bird's-eye view of the merged episode playing in the 3D episodes labeling tool: one 360° point cloud from six lidars, colored from the cameras, follows the car through the streets frame by frame.
{% endembed %}

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-c6100ad8b47e1aaeda75cc985dad5ac6429fcd64%2Fmulti-lidar-one-lidar-vs-merged.mp4?alt=media&autoplay=1&loop=1" %}
The same frames of the drive twice, from the same viewpoint: on the left, one lidar's episode as recorded covers only the street ahead; on the right, `merge_lidars` puts all six lidars into one 360° point cloud around the car.
{% endembed %}

How the merge works:

- One frame per spin of the reference lidar (the first lidar listed, or the one you name in `reference_lidar`).
- Each other lidar adds its spin nearest in time, if it is within half of the reference lidar's spin period. A frame where a lidar has no such spin goes without it, and the task log says so.
- Every lidar's points are moved into the vehicle frame by its mount.
- With vehicle poses, every point is moved to where it was at the frame's time, per point when the point cloud files carry per-point times, otherwise per spin. The car's own motion between the lidars' captures does not double static objects.

Without `merge_lidars`, the import keeps the recording as it was captured: one episode per lidar, with that lidar's points in its own axes.

<figure><img src="../../.gitbook/assets/multi-lidar-before-after-merge.jpg" alt="Top view of one moment of the simulated drive. Left: the point cloud of the front bumper lidar imported as recorded, covering only the street ahead of the car. Right: the six lidars of the same moment merged into one 360° point cloud around the car, colored by lidar."><figcaption><p>One moment from above: the front bumper lidar as recorded (left) and all six lidars merged (right), colored by lidar.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-360-birds-eye-frame.jpg" alt="Bird's-eye view of one merged frame in the 3D episodes labeling tool: the six lidars' scan rings around the car form one 360° point cloud of the street, with building fronts colored from the cameras."><figcaption><p>One merged frame from above: six lidars form one 360° point cloud around the car, colored from the cameras.</p></figcaption></figure>

## Lidar calibration checked and corrected from the data

The mounts in a `calibration.json` are often design values from the vehicle drawing, not measured ones. A lidar that sits a degree off its design angle tilts all of its points, and the error grows with distance. In the merged cloud, surfaces that two lidars both see do not meet: the road shows up twice, as **two grounds** at a slight angle to each other, and cuboids placed on such a cloud sit on the wrong ground.

With `"refine_calibration": true`, Supervisely fits each lidar's mount to the surfaces the other lidars see, on 10 frames spread over the recording, and merges with the fitted mounts. You get one ground and a report of what was corrected.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-d3ebe464a5ec5a0ad0f3ab83104c80ba5a3ca4d9%2Fmulti-lidar-design-vs-refined-calibration.mp4?alt=media&autoplay=1&loop=1" %}
The merged episode seen from the side, with the height exaggerated 6×. Above, with the design calibration: the front bumper lidar was set 1.5° off on purpose for this demo, and its road surface drops away below the others. Below, after `refine_calibration`: all lidars lie on one road.
{% endembed %}

<figure><img src="../../.gitbook/assets/multi-lidar-two-grounds-before-after.png" alt="Side cut of the road in the merged point cloud, before and after. Before, with the deliberately offset calibration: the front bumper lidar's ground is tilted against the other lidars' ground, so the road appears twice. After refine_calibration: the lidars' grounds coincide as one road surface."><figcaption><p>A side cut of the road: with the calibration offset on purpose, the bumper lidar's ground is tilted and the road appears twice; after <code>refine_calibration</code> there is one ground.</p></figcaption></figure>

To show the correction, three mounts in the example's `calibration.json` were offset on purpose. The refinement found all three:

| Lidar | Offset put into `calibration.json` on purpose | Correction the refinement found | Points within 5 cm, before → after |
| --- | --- | --- | --- |
| `front_bumper` | pitch +1.5°, 4 cm low | pitch −1.51°, z +3.9 cm | 14% → 92% |
| `front_left` | yaw +1.2° | yaw −1.20° | 75% → 95% |
| `rear_right` | roll +0.8°, 3 cm forward | roll −0.81°, x −2.8 cm | 54% → 95% |
| the other three lidars | none | within 0.01° | 77–92% → 92–95% |

The share counts a lidar's points that lie within 5 cm of the surfaces the other lidars see. After the refinement it is 92–95% for every lidar. The fit took about 2.5 minutes.

How the refinement treats your calibration:

- **Every correction is reported.** Each lidar's correction (roll, pitch, yaw in degrees; x, y, z in cm; the share of points within 5, 10 and 20 cm of the other lidars, before → after) is in the task log and in the dataset's custom data (`multi_lidar` → `mount_corrections`).
- **The whole rig stays in place.** The lidars are fitted to each other, which cannot tell whether the whole set of lidars is shifted, so one lidar is held exactly as given: the reference lidar, or the lidars you list in `trusted_lidars` if some mounts are measured and you trust them. The others are fitted to it.
- **A lidar the fit cannot improve keeps its mount.** If a lidar's fit has fewer than 1,000 matched point pairs with the others, would move it more than 5° or 50 cm, or would line it up worse with the others, its given mount is kept, the report says the correction was not applied, and the other lidars are fitted again without it.
- **Vehicle poses are needed.** Without vehicle poses covering at least 3 frames, the car's own movement between the lidars' spins cannot be told from a mount error, so the mounts are kept as given and the task log says why.
- **Cameras keep their calibration.** The camera extrinsics stay as given in `calibration.json`.

## Real colors from your cameras

Lidar points carry an intensity, not a color. Shown by intensity, a car, a hedge and a wall of the same reflectivity look alike. With `"colorize_from_cameras": true`, Supervisely gives every point an RGB color from the camera photos.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-348630e35ab7d87770180b4d755b3bc688daf7ae%2Fmulti-lidar-intensity-vs-camera-colours.mp4?alt=media&autoplay=1&loop=1" %}
The same frames from the driver's position twice: above in the labeling tool's Intensity color mode, below in RGB mode with the colors the import took from the cameras.
{% endembed %}

<figure><img src="../../.gitbook/assets/multi-lidar-grey-vs-colour.jpg" alt="The same merged frame of the simulated drive twice: left, every point in a shade of gray from its lidar intensity; right, the same points colored from the six camera photos."><figcaption><p>The same merged frame in intensity gray (left) and colored from the six cameras (right).</p></figcaption></figure>

- Each camera checks which points it really sees, with a depth test. A point behind a nearer object is not colored from that camera, so the color of a car in front does not spill onto the wall behind it.
- When several cameras see a point, the camera that sees it closest to the center of its view gives the color.
- Points no camera sees keep a gray from their intensity.
- To use only some cameras for color, list them in `colorize_cameras`; the others are still attached as photos.

{% hint style="info" %}
If a camera sees part of your own car (hood, mirrors), give that camera a `mask` image (white = own vehicle), and points behind those parts are not colored from it.
{% endhint %}

## Try it on the sample project

The sample project [Multi-Lidar Urban Drive (Simulated)](https://ecosystem.supervisely.com/projects/multi-lidar-fusion-urban-drive) holds one **Point Cloud Episodes** episode of 30 merged frames of the drive on this page (frames 120–149). Each frame has about 207,000 points colored from the cameras, with the six camera photos and their calibration attached. It has no classes and no labels, so it is ready for the labeling steps [below](#label-the-merged-episode-with-camera-photos).

On its Ecosystem page, click **Get project**, choose the team and the workspace, and click **Run**. The project appears in the workspace when the task finishes.

## Import a multi-lidar recording step by step

| You provide | You get |
| --- | --- |
| Lidar data: a folder of `.pcd` files per lidar (one spin per file) or one Parquet table per lidar | One **Point Cloud Episodes** episode per recording, one 360° point cloud per frame |
| `calibration.json`: each sensor's data and its mount on the vehicle, plus the flags in `import_options` | Each lidar's mount fitted from the data, with the corrections in the task log and the dataset's custom data |
| Optional: camera images or videos with their intrinsics and extrinsics | Every point colored from the cameras; the photos of each moment attached to each frame |
| Optional: a vehicle pose table (`timestamp, x, y, z, qx, qy, qz, qw`) | Points moved to where they were at the frame's time, so static objects are not doubled |

All times share one clock, and file names are the times. Cameras can be image folders or videos with a `frame_timestamps` table, and images with lens distortion are undistorted when they are attached. See [Multi-lidar recording](../../data-organization/import/import/supported-formats-pointcloud-episodes/multi_lidar.md) for every key of `calibration.json`, the axes and the time rules.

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

All three flags are off by default. `time_unit` is the unit of every time in the recording: `s`, `ms`, `us` (the default) or `ns`. Without any flag, each lidar is imported as its own episode, as recorded. Further options choose the reference lidar, the lidars whose mounts you trust, the cameras used for color and a maximum point range: see [Import options](../../data-organization/import/import/supported-formats-pointcloud-episodes/multi_lidar.md#import-options).
{% endstep %}

{% step %}
### Import into a Point Cloud Episodes project

[Create a project](../../data-organization/project-dataset/create.md) of type **Point Cloud Episodes** and click **Import Data**. In **Quick Auto Import**, drag and drop the recording folder or an archive of it (`.zip`, `.tar`, `.tar.gz`). One upload can hold several recordings, each in its own folder with its own `calibration.json`.

For a large recording, upload it to Team Files first and run [Auto Import](https://ecosystem.supervisely.com/apps/main-import) on the folder: see [Import using Team Files](../../data-organization/import/import/Import-Team-Files.md).

Data kept in a cloud bucket (AWS S3, Azure Blob Storage, Google Cloud Storage or another S3-compatible storage) is imported straight from the bucket once the storage is connected to your team, without downloading it first: see [Import from Cloud](../../data-organization/import/import/import-from-cloud.md).
{% endstep %}

{% step %}
### Read the corrections in the task output

The **Tasks** page shows the import's progress. When it finishes, the task output line sums up the calibration refinement (for example "3 of 6 lidar mounts corrected (up to 1.5° and 4 cm)"), and the task log lists each lidar's correction with its alignment before and after. The dataset description says what was done, and the dataset's custom data keeps the corrections. Open the dataset from the link in the task card.

One episode goes into the dataset you imported into. Several recordings, or several lidars without merging, get a nested dataset each.
{% endstep %}
{% endstepper %}

The same import runs from Python: see [Multi-lidar fusion in the Python SDK](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/multi-lidar) for the format specification, the calibration conventions and an SDK example.

## Label the merged episode with camera photos

Open the episode in the [3D Point Cloud and Episodes](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md) labeling tool. Each frame is one 360° point cloud, and the photo context panel shows the camera photos of that moment: for each camera, the photo nearest in time to when its part of the cloud was captured. Each photo comes with its camera matrices, so 2D and 3D views match.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-driver-view-with-cameras.jpg" alt="The 3D episodes labeling tool at frame 148 of 198: the merged point cloud in RGB mode seen from the driver's position, with parked red cars and building fronts in their camera colors, and the front-left, front and front-right camera photos of the same moment below."><figcaption><p>Frame 148 of the merged episode from the driver's position, in RGB mode, with the three front camera photos of the same moment.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-driver-view-rgb.jpg" alt="Close view of a merged frame in RGB mode from the driver's position: the road with its yellow center line, cars ahead and a bridge across the street, all in the colors taken from the cameras."><figcaption><p>A merged frame in RGB mode: road markings, cars and the bridge ahead in their camera colors.</p></figcaption></figure>

- **See the colors.** The points open in the colors the import took from the cameras. The **Color** chip in the Perspective header switches them to **Height**, **Distance** or **Cameras**. In **Cameras** mode the cloud is colored live from the photos: in the **Cameras** menu (**Shift+C**), on its **Colors** tab, pick one camera, several or all of them. See [Transferring Colors from Photo Context to 3D Point Clouds](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#transferring-colors-from-photo-context-to-3d-point-clouds) for more.
- **Choose the photos.** The **Cameras** menu also sets which camera photos are shown next to the cloud and how they are laid out, for example the front-left, front and front-right photos as a strip under the cloud.
- **Check an object in the photo.** In a photo's **More controls** menu (**⋯**), choose **Move to camera position** to look at the cloud from that camera, so the points and the photo line up.
- **Label once per moment.** Place one cuboid per object on the merged cloud instead of one per lidar that sees it: see [Place cuboids and track them](#place-cuboids-and-track-them).
- **Split the work.** Assign episodes to annotators and reviewers with [labeling jobs](../../labeling/jobs/README.md).

## Place cuboids and track them

- **Fit a box with one click.** With the **Cuboid** tool (**3**), click an object: the tool takes the connected points under the cursor, leaves out the ground and sizes the box to them. This fit is geometric, not AI.
- **Or let the AI place it.** The [3D AI Assistant](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-ai-assistant) is class-agnostic and needs no training on your data. With its [Smart tool](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#interactive-3d-object-detection-with-smart-tool), circle an object and the model places a cuboid around it.
- **Correct what the tool got wrong.** Select the box with the **Select** tool and press **F** to frame it. Drag the arrow on a face to move that face in or out, and press **End** to drop the box onto the ground under it. **G**, **R** and **T** move, turn and scale a selected box from the keyboard.
- **Track it through the drive.** **AI Track** carries the cuboid into the next frames: it registers neighboring point clouds to find how the object moved, so it needs no training ([3D Cuboid Tracking](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-cuboid-tracking)). The arrow next to **AI Track** sets how many frames to track, and the object's lane on the timeline shows how far it went. With no object selected, it tracks every object in the frame. Check the result and fix a box where it drifted.
- **From 2D to 3D.** Objects drawn on a camera photo can become 3D objects in the cloud: see [2D to 3D Projection](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#2d-to-3d-projection).

## The example drive on this page

The videos, pictures and numbers on this page come from one urban drive simulated in the CARLA driving simulator (version 0.9.16, map Town10HD), imported with all three flags on. No real vehicle or real dataset is shown.

| What | Value |
| --- | --- |
| Lidars | 6: one 64-beam 360° roof lidar, one 32-beam front bumper lidar (±70°), four 32-beam corner lidars (±100°, pointing at ±45° and ±135°) |
| Cameras | 6, 1280×720 at 20 Hz |
| Drive | 20 s at 8.8 m/s, 199 frames |
| Vehicle poses | ground truth from the simulator, 100 Hz |
| Calibration | 3 lidar mounts offset on purpose to show the refinement (see [above](#lidar-calibration-checked-and-corrected-from-the-data)) |

Simulated with CARLA (carla.org), MIT/CC-BY.

## Limits

- **Own-vehicle masks are yours to give.** Parts of your own car visible in a camera can color points hidden behind them unless you give that camera a `mask`.
- **Other moving objects can look doubled.** Where the lidars capture a moving car or pedestrian at slightly different moments, it can appear twice. Motion compensation covers your own vehicle's motion, not other objects'.
- **Labels are not imported.** This format brings in points, photos and calibration; the episodes start empty.
- **Only lidars are refined.** The refinement needs at least two lidars and fits them to each other; the cameras keep their given extrinsics.

## Summary

- **One 360° point cloud per moment**: `merge_lidars` turns several lidars into one episode, one merged frame per spin of the reference lidar, with the vehicle's motion compensated.
- **One ground instead of two**: `refine_calibration` fits each lidar's mount from the data and reports the correction; in the example it found the three offsets put into the calibration on purpose and brought every lidar to 92–95% of its points within 5 cm of the others.
- **Real colors without leaks**: `colorize_from_cameras` colors points from the cameras with a depth test; unseen points stay intensity gray.
- **Camera photos on every frame**, with their matrices, for 2D–3D labeling, and the cloud colored live from one, several or all cameras in the labeling tool.
- **Cuboids in one click, tracked with AI Track** through the frames, no training needed.
- You upload the recording with one `calibration.json` and choose the flags, all off by default; **Auto Import** does the rest in a **Point Cloud Episodes** project.

Next steps: try it on the [sample project](#try-it-on-the-sample-project), split labeling and review across a team with [labeling jobs](../../labeling/jobs/README.md), [export](../../data-organization/import/export/export.md) the episodes, [train a model](../../getting-started/how-to-train-models.md) on them, or script the import with the [Python SDK](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/multi-lidar).

<details>

<summary>Download the example clips (MP4)</summary>

{% file src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-driver-view-with-cameras.mp4" %}
Driver's view of the merged, camera-colored episode with the front camera photos.
{% endfile %}

{% file src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-360-birds-eye-view.mp4" %}
Bird's-eye view of the merged episode.
{% endfile %}

{% file src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-one-lidar-vs-merged.mp4" %}
One lidar as recorded next to all six lidars merged.
{% endfile %}

{% file src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-design-vs-refined-calibration.mp4" %}
Side view with the design calibration and after refine_calibration.
{% endfile %}

{% file src="../../.gitbook/assets/use-cases/multi-lidar-fusion/multi-lidar-intensity-vs-camera-colours.mp4" %}
Intensity color mode compared with the colors taken from the cameras.
{% endfile %}

</details>
