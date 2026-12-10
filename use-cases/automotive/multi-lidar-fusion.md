---
keywords:
  - multi-lidar fusion
  - merge point clouds from multiple lidars
  - lidar extrinsic calibration
  - lidar camera colorization
  - 360 point cloud annotation
  - point cloud episodes
  - autonomous driving data labeling
  - 3d cuboid annotation
description: >-
  Raw multi-lidar drives in Supervisely: lidars merged into one 360° cloud per
  frame, mounts corrected from the data, points colored from cameras.
---

# Multi-Lidar Fusion: One 360° Point Cloud per Frame

A vehicle with several lidars and cameras records each sensor separately. Supervisely imports the raw recording as one 360° point cloud per frame, corrects the lidar mounts from the data, colors the points from the cameras, and the merged drive is then labeled with cuboids that are tracked across frames.

## Multi-lidar vehicles in the real world

Here is one moment of a drive recorded by six lidars and six cameras, merged into one point cloud: the whole street around the car, in the colors of the camera photos.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/merged-drive-overview.gif" alt="A merged 360° point cloud of a street in the 3D episodes labeling tool, seen from above, then orbited to a three-quarter view and played for a few frames."><figcaption></figcaption></figure>

Vehicles built to collect driving data carry several lidars because one sensor does not see everything around the car:

* **Full coverage around the car.** The A2D2 dataset was recorded with six cameras and five lidars that together give full 360° coverage, time-synchronized and registered to each other ([Geyer et al., 2020](https://arxiv.org/abs/2004.06320)). PandaSet combines a 360° spinning lidar with a forward-facing long-range lidar and six cameras ([Xiao et al., 2021](https://arxiv.org/abs/2112.12610)).
* **Training perception models.** Large sets of synchronized, calibrated lidar and camera data with 3D labels are what self-driving detection and tracking models are trained and evaluated on ([Waymo Open Dataset, Sun et al., 2019](https://arxiv.org/abs/1912.04838)).
* **Calibration between the lidars.** Several lidars only help when their mounts are known precisely: imprecise extrinsics hurt localization and perception, which is why target-free methods calibrate multiple lidars from the scene itself ([Jiao et al., 2019](https://arxiv.org/abs/1905.04912)).
* **Camera–lidar fusion.** Projecting lidar points into the camera images adds what the camera sees to each point, and improves 3D object detection ([PointPainting, Vora et al., 2019](https://arxiv.org/abs/1911.10150)).

## What Supervisely covers

Supervisely turns a raw multi-lidar recording into an episode that is ready to label:

* **One 360° point cloud per frame.** The lidars are merged in the vehicle frame, with the vehicle's own motion compensated, so one frame shows the whole street at one moment.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/one-lidar-vs-merged.gif" alt="Top view of frame 148: first the front bumper lidar alone, as recorded, covering part of the street; then the same moment with all six lidars merged into one 360° cloud."><figcaption></figcaption></figure>

* **Lidar mounts corrected from the data.** Each lidar's mount is fitted to the surfaces the other lidars see, and every correction is reported in degrees and centimeters. A lidar mounted 1.5° off its design angle puts a second, tilted ground under the road; after the refinement there is one. In the clip, the side view of the road ahead first with the design calibration, then with the refined one:

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/two-grounds-vs-one.gif" alt="Side view of the road ahead at frame 100: with the design calibration a second ground line slopes away under the road; with the refined calibration there is one ground line."><figcaption></figcaption></figure>

* **Points colored from the cameras**, with a depth test, so a point hidden behind a nearer object is not painted from that camera. The camera photos of each moment are attached to every frame.
* **Then the labeling work:** cuboids, tracking across frames, review in [labeling jobs](../../labeling/jobs/README.md) and [export](../../data-organization/import/export/export.md).

What it speeds up: no fusion scripts and no hand calibration before labeling, and one cuboid per object per moment instead of one per lidar.

## Import a multi-lidar recording

### The sample project

The fastest way to try the workflow without data of one's own is the sample project [Multi-Lidar Urban Drive (Simulated)](https://ecosystem.supervisely.com/projects/multi-lidar-fusion-urban-drive). It holds one point cloud episode of 30 merged 360° frames (frames 120–149 of the drive), each with about 207,000 points colored from the cameras and the six camera photos with their calibration attached. It has no classes and no labels. Click **Get project**, choose the team and the workspace, and click **Run**: the project appears in the workspace.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/add-sample-project.gif" alt="The sample project's Ecosystem page: Get project, the dialog with the team and workspace, Run, then the finished task on the Tasks page and the new project with its 30 episodes."><figcaption></figcaption></figure>

The drive was simulated by Supervisely in the open-source [CARLA simulator](https://carla.org/) 0.9.16, map Town10HD ([Dosovitskiy et al., 2017](https://arxiv.org/abs/1711.03938)). CARLA's code is MIT-licensed and its assets CC-BY; the sample project is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with credit to CARLA. Three of the six lidar mounts in the simulated calibration were offset on purpose, to show the refinement.

### A raw recording

A recording is one folder per drive: the lidar data (a folder of `.pcd` files or a Parquet table per lidar), the camera images or videos, the vehicle poses, and a `calibration.json` with each sensor's mount on the vehicle. Three flags in its `import_options` decide what the import does, and all are off by default:

```json
"import_options": {
  "merge_lidars": true,
  "refine_calibration": true,
  "colorize_from_cameras": true,
  "time_unit": "s"
}
```

Without the flags, each lidar is imported as its own episode, as recorded. Every key of `calibration.json`, the axes, the time rules and the further options are in [Multi-lidar recording](../../data-organization/import/import/supported-formats-pointcloud-episodes/multi_lidar.md) (see [Import options](../../data-organization/import/import/supported-formats-pointcloud-episodes/multi_lidar.md#import-options)).

The recording goes into a **Point Cloud Episodes** project with **Import Data**: dragged into **Quick Auto Import** from the browser ([Import using Web UI](../../data-organization/import/import/Import-using-Web-UI.md)), or, for a large recording, uploaded to Team Files first and imported from there ([Import using Team Files](../../data-organization/import/import/Import-Team-Files.md)). The clip shows the recording folder in Team Files, the `import_options` in its `calibration.json`, a new Point Cloud Episodes project, and the import started from Team Files:

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/import-from-team-files.gif" alt="Team Files with the recording folder (calibration, camera, ego_motion, lidar), calibration.json opened with import_options merge_lidars, refine_calibration and colorize_from_cameras set to true, a new Point Cloud Episodes project, Import Data from Team Files, and the Auto Import task starting on the Tasks page."><figcaption></figcaption></figure>

The import of the full 199-frame drive takes a few minutes. When it finishes, the task output on the **Tasks** page sums up the refinement, "3 of 6 lidar mounts corrected (up to 1.5° and 4 cm)", and the dataset opened from the task card says in its description what was done:

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/import-report.gif" alt="The Tasks page with the finished Auto Import task and its output line, 3 of 6 lidar mounts corrected, then the imported project with its dataset and the dataset description."><figcaption></figcaption></figure>

Each lidar's correction, with the share of its points within 5, 10 and 20 cm of the other lidars before and after, is in the task log and in the dataset's custom data (`multi_lidar` → `mount_corrections`). For the simulated drive:

| Lidar | Correction found | Points within 5 cm of the other lidars, before → after |
| --- | --- | --- |
| `front_bumper` | pitch −1.51°, z +3.9 cm | 14% → 92% |
| `front_left` | yaw −1.20° | 75% → 95% |
| `rear_right` | roll −0.81°, x −2.8 cm | 54% → 95% |
| `front_right`, `rear_left` | within 0.01° | 88–92% → 95% |
| `roof_center` | held as given: the reference lidar | 77% → 92% |

Data kept in a cloud bucket (AWS S3, Azure Blob Storage, Google Cloud Storage or another S3-compatible storage) is imported straight from the bucket once the storage is connected to the team, without downloading it first: see [Import from Cloud](../../data-organization/import/import/import-from-cloud.md). The same import runs from Python: see [Multi-lidar fusion in the Python SDK](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/multi-lidar).

## The 3D episodes labeling tool for merged drives

The merged episode opens in the [3D Point Cloud and Episodes](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md) labeling tool. Two controls matter most for this data:

* **The Color chip** in the Perspective header. The points show the colors the import took from the cameras; the chip switches them to **Height**, **Distance** or **Cameras** coloring.
* **The Cameras menu** (**Shift+C**). It chooses which camera photos are shown next to the cloud and how they are laid out. Here the front_left, front and front_right photos are set as a bottom strip under the cloud.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/editor-colors-and-cameras.gif" alt="The Color chip opened with Height, Distance and Cameras, then the Cameras menu with front_left and front_right added and the Bottom strip layout chosen, and the drive played with the three photos under the cloud."><figcaption></figcaption></figure>

To check an object against its photo, **Move to camera position** in a photo's **More controls** menu shows the cloud from that camera, so the points and the photo line up:

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/view-from-camera.gif" alt="The front camera photo's More controls menu with Move to camera position; the cloud is then seen from the front camera, and the cursor points at the parked red car in the cloud and then in the photo."><figcaption></figcaption></figure>

## AI-placed cuboids and tracking

The [3D AI Assistant](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-ai-assistant) is class-agnostic and needs no training for new data. With its [Smart tool](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#interactive-3d-object-detection-with-smart-tool), an object is circled and the model fits a cuboid around it.

The clip below shows the other way to place a box with one click, the **Cuboid** tool's click to fit. It is geometric, not AI: the tool takes the connected points under the cursor, without the ground, and sizes the box to them. Here it fits a 4.69 × 1.80 × 1.32 m box to a parked car.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/ai-cuboid-on-merged-cloud.gif" alt="Top view zoomed on parked cars: the car class is chosen, the Cuboid tool is selected with 3, and one click on a parked car places a box fitted to its points, shown in the Top, Side and Front views and on the front camera photo."><figcaption></figcaption></figure>

The tool does the bulk, and the person corrects. The **Select** tool selects the box, **F** frames it, an arrow on a face moves that face in or out, and **End** drops the box onto the ground under it. **G**, **R** and **T** move, turn and scale a selected box from the keyboard.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/adjust-cuboid.gif" alt="The cuboid is selected, framed with F, its front face is dragged out to the bumper, and End drops it onto the ground."><figcaption></figcaption></figure>

**AI Track** carries a cuboid into the next frames. It registers neighboring point clouds to find how the object moved, with no training ([3D Cuboid Tracking](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-cuboid-tracking)). The arrow next to **AI Track** sets how many frames to track, here 30 frames forward; the timeline shows how far it went. Tracking 30 frames took about half a minute, which the clip shortens.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/ai-track-across-frames.gif" alt="The AI Track menu with 30 frames set, AI Track started, the object's lane on the timeline growing from frame 148 to 178, then a few frames stepped through with the cuboid following the parked car as the vehicle drives past."><figcaption></figcaption></figure>

## From merged recordings to perception data

Back to the real-world uses:

* **Full-coverage rigs** get one 360° frame per moment instead of one episode per lidar, so each object is labeled once per moment.
* **Calibration** is checked against the data at import: the mounts are corrected and the corrections reported, instead of fixed by hand before labeling.
* **Camera–lidar work** gets points in the cameras' colors and the photos of each moment on every frame, with their calibration.
* **Detection and tracking datasets** get cuboids tracked across frames.

<figure><img src="../../.gitbook/assets/use-cases/multi-lidar-fusion/labeled-drive-playback.gif" alt="The merged drive played from frame 140 with the tracked car cuboid and the front_left, front and front_right camera photos below."><figcaption></figcaption></figure>

Next steps: split the labeling and review across a team with [labeling jobs](../../labeling/jobs/README.md), [export](../../data-organization/import/export/export.md) the episodes, [train a model](../../getting-started/how-to-train-models.md) on them, or script the import with the [Python SDK](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/multi-lidar).
