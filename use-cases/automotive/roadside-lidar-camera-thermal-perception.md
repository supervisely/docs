---
keywords:
  - roadside lidar annotation
  - infrastructure perception
  - lidar camera thermal fusion
  - point cloud episodes
  - 3d object tracking
  - vulnerable road users
  - 3d cuboid annotation
  - thermal pedestrian detection
  - V2X dataset annotation
description: >-
  Annotate and track pedestrians, cars and trams in roadside lidar with RGB and
  thermal photo context, day and night, from a one-click sample project.
---

# Roadside LiDAR, Camera and Thermal Annotation with Tracking

## Roadside perception at intersections

Here is an example of an intersection seen from a roadside sensor mast above the street: one lidar point cloud per frame, merged from an Ouster OS1-64 and a RoboSense Bpearl, with trams, cars and pedestrians labeled as 3D cuboids, and the RGB camera image of the same moment beside it. The data is a day and a night recording from [R-LiViT](https://arxiv.org/abs/2503.17122), a dataset recorded at three German intersections.

Watch the cloud from the mast, then the tram tracks from above, then the same cuboids drawn on the RGB camera image:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/mast-view-tour.gif" alt="An intersection in the 3D point cloud episodes editor, seen from a roadside sensor mast: the lidar cloud with cuboids on trams, cars and pedestrians, a top view of the tram tracks, and the RGB camera image with the same cuboids projected on it."><figcaption><p>The intersection from the mast: lidar cuboids in 3D and on the RGB camera image.</p></figcaption></figure>

Sensors mounted on the infrastructure see an intersection from above, past the occlusions a single car has. This data is used for:

* **Safety of pedestrians and cyclists at intersections, day and night.** R-LiViT is the first dataset to combine lidar, RGB and thermal images from a roadside perspective, with a focus on vulnerable road users: 10,000 lidar frames and 2,400 aligned RGB and thermal images across 150 traffic scenarios, for object detection and tracking ([Mirlach et al., 2025](https://arxiv.org/abs/2503.17122)).
* **Vehicle-infrastructure cooperative perception for automated driving.** DAIR-V2X provides 71,254 lidar frames and 71,254 camera frames from real scenes, with 3D annotations, to locate and identify 3D objects from both the vehicle and the infrastructure ([Yu et al., 2022](https://arxiv.org/abs/2204.05575)).
* **Tracking and forecasting traffic participants from the infrastructure.** V2X-Seq uses infrastructure and vehicle data from 28 intersection areas to track road users and forecast their behavior, which improves decision-making and safety in autonomous driving ([Yu et al., 2023](https://arxiv.org/abs/2305.05938)).
* **Training detectors on roadside labels, which are rare.** The A9 Intersection Dataset notes that high-quality 3D labels of lidar point clouds from the infrastructure view of an intersection are still rare; its sensors sit on gantry bridges over the intersection ([Zimmer et al., 2023](https://arxiv.org/abs/2306.09266)).
* **Finding pedestrians in the dark.** A thermal channel helps pedestrian detection even in a dark environment, where a color camera alone struggles ([Hwang et al., 2015](https://openaccess.thecvf.com/content_cvpr_2015/html/Hwang_Multispectral_Pedestrian_Detection_2015_CVPR_paper.html)).

## What Supervisely covers

All of these uses need the same labels: a 3D cuboid on every road user in every lidar frame, with the same identity across frames, checked against the cameras. Supervisely covers that part of the work:

* **Storing a recording as one episode.** Each recording is a **Point Cloud Episodes** dataset: the lidar frames in order, with the RGB and thermal images of each moment attached to their frame as photo context.
* **3D cuboids with track IDs.** Each road user is one object across the frames of the episode, so a tram or a pedestrian keeps its track ID while it moves.
* **Checking labels against two cameras.** The cuboids are projected onto the RGB and the thermal image through the lidar-to-camera calibration, so a label is checked in 3D and in two images in the same editor.
* **AI-placed and AI-tracked cuboids**, which a person reviews and corrects; then export and model training.

What it speeds up: one track per road user instead of a box drawn in each frame, and a label checked against both cameras without leaving the editor.

## Import the data

### The sample project

The fastest way to try everything on this page is the sample project [Roadside LiDAR + Camera + Thermal (R-LiViT)](https://ecosystem.supervisely.com/projects/roadside-lidar-camera-thermal-perception). It holds two episodes of 100 lidar frames each:

* `Sequence 0064 - day, intersection with trams`: 70 tracked objects (33 cars, 22 pedestrians, 7 trams, 5 motorcycles, 3 trucks), with RGB and thermal images on 24 frames.
* `Sequence 0038 - night, intersection`: 16 tracked objects (8 pedestrians, 5 cars, 2 motorcycles, 1 truck), with RGB and thermal images on 12 frames.

Every object is a 3D cuboid with a `track_id` tag. The images come about every 4th lidar frame, as in the source, so most frames have no image. The data is a subset of R-LiViT by Mirlach, Wan, Wiedholz, Eich and Keen, published on [Zenodo](https://doi.org/10.5281/zenodo.16356714) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The lidar-to-camera matrices in the sample were refined per location from the dataset's own 2D boxes, because the published matrix projected about 160 px off the images; the sample's page describes every change.

On its Ecosystem page, click **Get project**, choose the team and the workspace, and click **Run**. The project appears in the workspace with its two datasets when the task finishes:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/add-sample-project.gif" alt="The sample project's Ecosystem page: Get project opens a dialog with the team and the workspace, Run starts the task, and the new project opens with its day and night datasets of 100 episodes each."><figcaption><p>Adding the sample project from the Ecosystem: Get project, Run, and the project with its two datasets.</p></figcaption></figure>

### Other ways in

**Import more data** on a project opens the import page:

* **Quick Auto Import**: drag and drop files, folders or an archive, and Supervisely detects the format. For point cloud episodes it reads `.pcd` point clouds and the [Supervisely](../../data-organization/import/import/supported-formats-pointcloud-episodes/supervisely.md), [Lyft](../../data-organization/import/import/supported-formats-pointcloud-episodes/lyft.md), [nuScenes](../../data-organization/import/import/supported-formats-pointcloud-episodes/nuscenes.md) and [KITTI-360](../../data-organization/import/import/supported-formats-pointcloud-episodes/kitti360.md) formats, and [plain point clouds](../../data-organization/import/import/supported-formats-pointcloud-episodes/point_clouds_episodes.md).
* **Apps from Ecosystem**: import apps for point cloud episodes in Supervisely format with photo context, PCD and PLY point clouds, KITTI 3D, KITTI-360 and LAS/LAZ files.
* **Cloud Storage**: a connected AWS S3, Google Cloud Storage or Azure Blob Storage bucket, or a file system, with the same format detection. With **Import as Links**, the data stays in the bucket and is not uploaded again, so it is not duplicated. See [Import from Cloud](../../data-organization/import/import/import-from-cloud.md) to connect a bucket.

Camera images go with each frame as photo context, each with its extrinsic (lidar-to-camera) and intrinsic matrices in its meta; the [episodes format](../../data-organization/import/import/supported-formats-pointcloud-episodes/supervisely.md#photo-context-image-annotation-file) describes the files. That is what lets the editor project a cuboid onto each image.

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/import-options.gif" alt="The import page of a point cloud episodes project: the Quick Auto Import upload area with the supported formats, the list of other import options, and the Cloud Storage option with its providers and the Import as Links switch."><figcaption><p>The import page: Quick Auto Import and its formats, then Cloud Storage.</p></figcaption></figure>

## The 3D point cloud episodes editor

The [3D Point Cloud and Episodes](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md) editor opens an episode with the Perspective view, the camera images and the **Objects & Tags** panel. For roadside data, where many road users are far from the mast, these settings matter:

* the **Top, Side and Front views** beside the Perspective view;
* the **point size**, set separately for the Perspective view and for the Top, Side and Front views ([Adjusting Point Size](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#adjusting-point-size)), so a distant pedestrian is a readable shape;
* the switch that hides the tags drawn next to the objects, to clear a crowded scene;
* the **Objects & Tags** panel, where each object is a bar on the timeline of the episode.

Watch the views open, the point size go up, the tag labels disappear, and the timeline bars:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/editor-tour.gif" alt="The episodes editor on the day episode: the Top, Side and Front views open beside the Perspective view, the point size goes from 1 to 4, the track ID labels are hidden, and the Objects and Tags panel shows one timeline bar per object."><figcaption><p>The views, the point size, the tag labels and the objects timeline.</p></figcaption></figure>

### RGB and thermal photo context

Each cuboid is projected onto every camera image through the lidar-to-camera calibration. The **Cameras** panel (**Shift + C**) lists the cameras of the episode; a click on a camera shows or hides its view, and the layout puts the views beside the 3D view. With the thermal camera added, the same cuboids sit on the RGB image and on the thermal image of frame 80:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/rgb-thermal-context.gif" alt="Frame 80 of the day episode: the RGB camera image with the cuboids projected, then the Cameras panel opened with Shift+C, the thermal camera added as a second view, and both images showing the same cuboids."><figcaption><p>The RGB camera, then the thermal camera added as a second view: the same cuboids on both.</p></figcaption></figure>

### One road user, one track ID

An episode keeps each object's identity across frames. In the **Browse** list of the Objects & Tags panel, objects can be searched by ID, class or tag. **Alt + Enter** plays the selected object's frames, from its first to its last, and the camera follows it; **,** and **.** step one frame back or forward. Here a tram and then a pedestrian are played, and the pedestrian keeps its `track_id` from frame to frame:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/track-through-frames.gif" alt="A tram selected in the Browse list and played with Alt+Enter while the camera follows it, then a pedestrian selected and played, stepped back frame by frame, with its track_id tag shown in the object's panel."><figcaption><p>A tram and a pedestrian followed through the episode by their track IDs.</p></figcaption></figure>

### The same job at night

The night episode has the same structure, and a thermal camera helps find pedestrians even in the dark ([Hwang et al., 2015](https://openaccess.thecvf.com/content_cvpr_2015/html/Hwang_Multispectral_Pedestrian_Detection_2015_CVPR_paper.html)). With **All 2** in the Cameras panel, the RGB and the thermal view of frame 22 are side by side, with the cuboids projected on both:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/night-scene.gif" alt="Frame 22 of the night episode: the lidar cloud of the intersection, then the Cameras panel with both cameras shown, and the RGB and thermal images side by side with a car's cuboid projected on both."><figcaption><p>The night episode with the RGB and the thermal camera side by side.</p></figcaption></figure>

## AI-placed and AI-tracked cuboids

The [3D AI Assistant](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-ai-assistant) runs as an app on an agent and is class-agnostic: it works with any object, whatever its shape and point density. To show it, one pedestrian's track was removed from a copy of the day episode, so that pedestrian is unlabeled.

**Smart Lasso 3D Object Detection**, in the **AI Track** menu, places a cuboid around the points inside a circle: choose the class (Pedestrian), draw a circle around the road user, and the cuboid appears, in 3D and on the RGB camera image:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/ai-place-cuboid.gif" alt="The Pedestrian class chosen, Smart Lasso 3D Object Detection opened from the AI Track menu, a circle drawn around an unlabeled pedestrian's points, and a new cuboid placed on them, also shown on the RGB camera image."><figcaption><p>Smart Lasso 3D places a cuboid on an unlabeled pedestrian.</p></figcaption></figure>

**Cuboid Tracking** (**Shift + T**) carries the selected cuboid to the next frames with the deployed model, so a track does not have to be placed frame by frame. Here it tracks the new cuboid 20 frames forward, and the frames are stepped through afterwards. The tracking wait is sped up in the clip:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/ai-track.gif" alt="The AI Track menu with Cuboid Tracking set to 20 frames forward and the 3D AI assistant model, AI Track Object started on the new cuboid, then the next 20 frames stepped through with the cuboid on the pedestrian in each."><figcaption><p>Cuboid Tracking carries the new cuboid through the next 20 frames.</p></figcaption></figure>

The AI does the bulk, and a person corrects it. In this recording the lasso took in the points of a pole next to the pedestrian, so the cuboid came out 3.63 m tall and stayed that tall through the tracked frames. On frame 76 the top edge is dragged down in the **Side** view to 1.68 m, and the result is checked on the RGB camera image:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/adjust-cuboid.gif" alt="Frame 76: the tracked cuboid selected, 3.63 m tall in the Side and Front views; its top edge dragged down in the Side view to 1.68 m; the corrected cuboid on the RGB camera image."><figcaption><p>A person fixes the height the AI got wrong, in the Side view.</p></figcaption></figure>

## From labels to safer intersections

Back to the uses this data serves:

* **Pedestrian and cyclist safety at intersections**: every road user is a cuboid with a track ID across the episode, checked against the RGB and thermal cameras, day and night. Smart Lasso 3D and Cuboid Tracking place and carry new tracks, so a person reviews and corrects instead of drawing a box in each frame.
* **Cooperative perception**: the roadside cuboids are stored per frame with the camera calibration, the input a vehicle-infrastructure detection model is trained on.
* **Tracking and forecasting**: the track IDs give each road user's position frame by frame, the trajectories that tracking and forecasting models learn from.
* **Detection in the dark**: the night episode carries the same labels on the RGB and the thermal image, so a detector can be trained and checked on both.

Next steps:

* [Export](../../data-organization/import/export/export.md) the labeled project, in Supervisely format or other formats.
* [3D AI Assistant](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-ai-assistant) and [3D Cuboid Tracking](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-cuboid-tracking) in the editor's docs, and the [pretrained 3D models](../../labeling/labeling-with-AI/3d-point-clouds/README.md) for labeling and training.
* The Python SDK for [point clouds and episodes](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/point-clouds-and-episodes) and [episodes with object tags](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/pointcloud-episodes-and-object-tags), to import a recording like this one with code.
