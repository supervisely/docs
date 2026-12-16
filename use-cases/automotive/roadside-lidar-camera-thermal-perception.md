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

# Roadside Lidar Annotation with RGB and Thermal Cameras

Here is an example of an intersection seen from a roadside sensor mast above the street: one lidar point cloud per frame, merged from an Ouster OS1-64 and a RoboSense Bpearl, with trams, cars and pedestrians labeled as 3D cuboids, and the RGB camera image of the same moment beside it. The data is a day and a night recording from [R-LiViT](https://arxiv.org/abs/2503.17122), a dataset recorded at three German intersections.

The day recording plays from the mast's point of view, at the speed it was labeled, with every road user in its cuboid:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/mast-view-tour.gif" alt="The day episode playing in the 3D point cloud episodes editor, seen from the roadside sensor mast: a tram, cars and pedestrians move through the intersection, each inside its cuboid."><figcaption><p>The intersection from the mast: trams, cars and pedestrians moving in their cuboids.</p></figcaption></figure>

## Try it: the night episode with both cameras

Both recordings are in the sample project [Roadside LiDAR + Camera + Thermal (R-LiViT)](https://ecosystem.supervisely.com/projects/roadside-lidar-camera-thermal-perception). The night episode shows best why a thermal camera is on the mast. The shortest path to it:

1. On the sample project's Ecosystem page, click **Get project**, choose the team and the workspace, and click **Run**.
2. Open the project, then the dataset `Sequence 0038 - night, intersection`, and click **Annotate**.
3. Go to a frame with photos, for example frame 22. In this episode the photos are on frames 2, 6, 10 and so on to 46: 12 of its 100 frames.
4. Open the **Cameras** panel (**Shift + C**) and click **All 2**. The thermal and the RGB image appear beside the cloud, with the cuboids projected on both.

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/night-both-cameras.gif" alt="Frame 22 of the night episode in the 3D point cloud episodes editor: Shift + C opens the Cameras panel, All 2 is clicked, and the thermal image and the RGB image appear beside the lidar cloud, with a car's cuboid projected on both."><figcaption><p>The night episode: Cameras, All 2, and the thermal and RGB images beside the cloud.</p></figcaption></figure>

## Roadside perception at intersections

Sensors on the infrastructure see an intersection from above, past the occlusions a single car has. Labels like these are used for:

* **Pedestrian and cyclist safety at intersections, day and night**: R-LiViT, the first roadside dataset with lidar, RGB and thermal images, focused on vulnerable road users ([Mirlach et al., 2025](https://arxiv.org/abs/2503.17122)).
* **Vehicle-infrastructure cooperative perception** for automated driving ([DAIR-V2X, Yu et al., 2022](https://arxiv.org/abs/2204.05575)).
* **Tracking and forecasting traffic participants** from the infrastructure ([V2X-Seq, Yu et al., 2023](https://arxiv.org/abs/2305.05938)).
* **Training detectors on roadside 3D labels**, which are still rare ([A9 Intersection Dataset, Zimmer et al., 2023](https://arxiv.org/abs/2306.09266)).
* **Finding pedestrians in the dark** with a thermal channel ([Hwang et al., 2015](https://openaccess.thecvf.com/content_cvpr_2015/html/Hwang_Multispectral_Pedestrian_Detection_2015_CVPR_paper.html)).

## What Supervisely covers

All of these uses need the same labels: a 3D cuboid on every road user in every lidar frame, with the same identity across frames, checked against the cameras. Supervisely covers that part of the work:

* **Storing a recording as one episode.** Each recording is a **Point Cloud Episodes** dataset: the lidar frames in order, with the RGB and thermal images of a moment attached to its frame as photo context.
* **3D cuboids with track IDs.** Each road user is one object across the frames of the episode, so a tram or a pedestrian keeps its identity while it moves.
* **Checking labels against two cameras.** On a frame with photos, the cuboids are projected onto the RGB and the thermal image through the lidar-to-camera calibration, so a label is checked in 3D and in two images in the same editor.
* **AI-placed and AI-tracked cuboids**, which a person reviews and corrects; then export and model training.

What it speeds up: one track per road user instead of a box drawn in each frame, and a label checked against both cameras without leaving the editor.

## Import the data

### The sample project

The sample project holds two episodes of 100 lidar frames each:

* `Sequence 0064 - day, intersection with trams`: 70 tracked objects (33 cars, 22 pedestrians, 7 trams, 5 motorcycles, 3 trucks). RGB and thermal images are on 24 of the 100 frames: every 4th frame from 2 to 46 and from 52 to 96.
* `Sequence 0038 - night, intersection`: 16 tracked objects (8 pedestrians, 5 cars, 2 motorcycles, 1 truck). RGB and thermal images are on 12 of the 100 frames: every 4th frame from 2 to 46.

The other frames have no photos, as in the source, so the cuboids are projected onto the images only on the frames with photos. Every object is a 3D cuboid with a `track_id` tag. The data is a subset of R-LiViT by Mirlach, Wan, Wiedholz, Eich and Keen, published on [Zenodo](https://doi.org/10.5281/zenodo.16356714) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The lidar-to-camera matrices in the sample were refined per location from the dataset's own 2D boxes, because the published matrix projected about 160 px off the images; the sample's page describes every change.

On its Ecosystem page, click **Get project**, choose the team and the workspace, and click **Run**. The project appears in the workspace with its two datasets when the task finishes:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/add-sample-project.gif" alt="The sample project's Ecosystem page: Get project opens a dialog with the team and the workspace, Run starts the task, and the new project opens with its day and night datasets of 100 lidar frames each."><figcaption><p>Adding the sample project from the Ecosystem: Get project, Run, and the project with its two datasets.</p></figcaption></figure>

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

The views open, the point size goes from 1 to 3, the track ID labels are hidden, and the timeline shows one bar per object:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/editor-tour.gif" alt="The episodes editor on the day episode: the Top, Side and Front views open beside the Perspective view, the point size goes from 1 to 3, the track ID labels are hidden, and the Objects and Tags panel shows one timeline bar per object."><figcaption><p>The views, the point size, the tag labels and the objects timeline.</p></figcaption></figure>

### RGB and thermal photo context

Each cuboid is projected onto every camera image through the lidar-to-camera calibration. The **Cameras** panel (**Shift + C**) lists the cameras of the episode; a click on a camera shows or hides its view, **All 2** shows both, and **Side strip** puts them beside the 3D view. Here the 3D view is seen from the RGB camera's position (**Move to camera position** in the photo's **⋯** menu), and the episode steps through the frames with photos from 60 to 96: the same cuboids sit on the lidar points, on the RGB image and on the thermal image.

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/rgb-thermal-context.gif" alt="Frames 60 to 96 of the day episode: the lidar cloud seen from the RGB camera position, with the thermal image above and the RGB image below, the same cuboids on trams, cars and pedestrians in all three."><figcaption><p>The same cuboids on the lidar points, the thermal image and the RGB image, frame after frame.</p></figcaption></figure>

### One road user, one track ID

An episode keeps each object's identity across frames. In the **Browse** list of the Objects & Tags panel, objects can be searched by ID, class or tag. **Alt + Enter** plays the selected object's frames, from its first to its last, and the camera follows it; **,** and **.** step one frame back or forward. Seen from above, the episode plays from frame 40, and each cuboid keeps its `track_id` label as the trams, cars and pedestrians move:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/track-through-frames.gif" alt="The day episode from above, playing from frame 40: trams, cars and pedestrians move through the intersection, each cuboid with its track_id label."><figcaption><p>Every road user keeps its track ID while the episode plays.</p></figcaption></figure>

### The same job at night

The night episode has the same structure, and a thermal camera helps find pedestrians even in the dark ([Hwang et al., 2015](https://openaccess.thecvf.com/content_cvpr_2015/html/Hwang_Multispectral_Pedestrian_Detection_2015_CVPR_paper.html)). Seen from the RGB camera's position, the frames with photos from 6 to 46 step by with the thermal and the RGB image beside the cloud, the cuboids projected on all three:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/night-scene.gif" alt="Frames 6 to 46 of the night episode: the lidar cloud seen from the RGB camera position, with the thermal image above and the RGB image below, and the pedestrians' and a motorcycle's cuboids on all three."><figcaption><p>The night episode: lidar, thermal and RGB, with the same cuboids.</p></figcaption></figure>

## AI-placed and AI-tracked cuboids

The [3D AI Assistant](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-ai-assistant) runs as an app on an agent and is class-agnostic: it works with any object, whatever its shape and point density. To show it, one pedestrian's track was removed from a copy of the day episode, so that pedestrian is unlabeled.

**Smart Lasso 3D Object Detection**, in the **AI Track** menu, places a cuboid around the points inside a circle: choose the class in the tool's bar (Pedestrian), draw a circle around the road user, and the cuboid appears in 3D and on the RGB camera image:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/ai-place-cuboid.gif" alt="Smart Lasso 3D Object Detection opened from the AI Track menu, the Pedestrian class chosen in the tool's bar, a circle drawn around an unlabeled pedestrian's points, and a new cuboid placed on them, also shown on the RGB camera image."><figcaption><p>Smart Lasso 3D places a cuboid on an unlabeled pedestrian.</p></figcaption></figure>

**Cuboid Tracking** (**Shift + T**) carries the selected cuboid to the next frames with the deployed model, so a track does not have to be placed frame by frame. Here it tracks the new cuboid 20 frames forward, and the episode then plays from frame 56 with the cuboid on the pedestrian. The tracking took about 40 seconds, which is cut from the clip:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/ai-track.gif" alt="The AI Track menu with Cuboid Tracking set to 20 frames forward with the 3D AI assistant model, then the episode playing from frame 56 with the new cuboid following the pedestrian, in 3D and on the RGB camera image."><figcaption><p>Cuboid Tracking carries the new cuboid through the next 20 frames.</p></figcaption></figure>

Cuboid Tracking gives every frame it creates the size of the cuboid it starts from: here all 21 cuboids of the new track are 1.46 × 1.46 × 1.53 m. So a size error in the first cuboid is in every frame of the track. A circle that takes in more than the road user gives such an error: in another take of the same pedestrian, the lasso took in the points of a pole next to them, and the cuboid came out 3.63 m tall on all the tracked frames. On one of them, frame 76, the top edge is dragged down in the **Side** view to 1.68 m, and the result is checked on the RGB camera image:

<figure><img src="../../.gitbook/assets/use-cases/roadside-lidar-camera-thermal-perception/adjust-cuboid.gif" alt="Frame 76: the tracked cuboid selected, 3.63 m tall in the Side and Front views; its top edge dragged down in the Side view to 1.68 m; the corrected cuboid on the RGB camera image."><figcaption><p>A person fixes the height the AI got wrong, in the Side view.</p></figcaption></figure>

A fix on one frame changes only that frame. To fix the rest of the track:

1. Fix the cuboid on the first frame where it is wrong.
2. Right-click the object in the **Objects & Tags** panel and choose **Remove after this figure**. It removes the object's cuboids after that frame (by default only the auto-generated ones).
3. Select the fixed cuboid and run **Cuboid Tracking** forward again (**Shift + T**). The new cuboids take the fixed size.
4. Step through the next frames with **.** (and back with **,**), and check each cuboid against the points in the **Side** view and, on frames with photos, on the camera images. A single frame where it drifted is fixed on that frame alone.

A new object is one object on all its frames, which is what keeps its identity; it does not get a `track_id` tag by itself. In the sample, `track_id` comes from the dataset's own labels. To give a new object one, select it and check `track_id` under **Global tags on object** in the **Definitions** panel, with a number as its value.

## Next steps

* **Try the labeling** on the [sample project](https://ecosystem.supervisely.com/projects/roadside-lidar-camera-thermal-perception): follow a pedestrian through the night episode, or place and track a cuboid with the [3D AI Assistant](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-ai-assistant) and [3D Cuboid Tracking](../../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-cuboid-tracking).
* **Prepare your own recordings** in the [episodes format](../../data-organization/import/import/supported-formats-pointcloud-episodes/supervisely.md), with each camera image and its matrices as photo context, or import them with the Python SDK: [point clouds and episodes](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/point-clouds-and-episodes) and [episodes with object tags](https://developer.supervisely.com/getting-started/python-sdk-tutorials/point-clouds/pointcloud-episodes-and-object-tags).
* **[Export](../../data-organization/import/export/export.md) the labeled project**, in Supervisely format or other formats, to train a detector, and see the [pretrained 3D models](../../labeling/labeling-with-AI/3d-point-clouds/README.md) for labeling and training.
