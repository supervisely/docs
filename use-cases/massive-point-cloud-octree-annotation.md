---
keywords:
  - large point cloud annotation
  - point cloud octree
  - massive lidar annotation
  - scan to bim annotation
  - building point cloud segmentation
  - area of interest point cloud
  - point cloud pen
  - building lidar scan
description: >-
  Explore and annotate billion-point LiDAR scans in Supervisely. Stream 3D
  detail as you work, inspect the scene with panoramas, and save millions of
  selected points as a single octree annotation.
---

# Annotate Massive Point Clouds with Octree Geometry

Use the [3D point cloud editor](../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md) to inspect a building-scale scan, isolate a structure, and save its selected points as one octree annotation. The example in this guide uses a single building scan with **2,090,815,411 points** and **379 panoramas**.

For an overview of the workflow, see [Massive Point Cloud Annotation: Billions of Points in Your Browser](https://supervisely.com/blog/massive-point-cloud-annotation/).

## Set how many streamed points the editor draws

The editor streams the parts of the scan needed for the current view. Use **Point budget of the streamed cloud** to control how much detail is displayed. Available detail and performance depend on your browser and computer.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/point-budget-manual.png" alt="A building-scale point cloud with 2,090,815,411 total points in the Supervisely editor; the streamed-cloud dialog shows a manual 3.10 million point budget, 3.08 million resident and drawn points,"><figcaption><p>A 2.09-billion-point scene with a manual streamed-cloud budget of 3.10 million points.</p></figcaption></figure>

- **Auto** uses GPU timing to adjust the point budget as you navigate.
- **Manual** keeps the budget at the value you select. Increase it when you need more visible detail at a boundary, or lower it if navigation slows down.

In the close-up below, the editor shows **budget-limited** at a manual budget of 10.1 million points. The current view could show more detail at a higher budget.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/point-budget-10m-detail.png" alt="A close view inside a 2.09-billion-point scene in the Supervisely editor with a manual streamed-cloud point budget of 10.1 million points; the top bar reports 10.1M of 10.1M and budget-limited"><figcaption><p>A close inspection with a 10.1-million-point manual budget; the current view still asks for more detail than the budget allows.</p></figcaption></figure>

{% hint style="info" %}
The point budget controls the detail streamed and drawn for the current view. Source points, saved annotations, and exported point counts are preserved.
{% endhint %}

### Points you have already loaded stay cached

On top of the point budget, the editor keeps a cache of the points the views no longer need. The cache is as large as the point budget and holds at least 16 million points. When you pan back, orbit around the scene, or zoom out and in again, the points come from this cache instead of being downloaded again. In a [labeling job made for an area](#who-sees-which-objects-in-an-area-job), the area's points stay in the cache too, so zooming inside the area does not download them again while they fit.

## Switch between RGB and Intensity

Open **Settings**, then use **Cloud points** ? **Color mode** to switch between **RGB** and **Intensity** when the scan includes both attributes.

- **RGB** shows the colors captured at the site. Use it to recognize painted columns, pipes and equipment and match them to what you see in the panorama.
- **Intensity** colors points by the strength of the LiDAR return. Use the contrast to spot boundaries between surfaces that look similar in RGB, for example where a column meets the floor or where a pipe passes in front of a wall. Distance and scan angle also affect intensity, so use the panorama to check what you are looking at before tracing the boundary.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/rgb-vs-intensity.webp" alt="The same mechanical room in RGB on the left and LiDAR intensity on the right. In intensity mode, the columns and floor show different return strengths."><figcaption><p>The same scan in RGB (left) and Intensity (right). Compare the columns, floor and pipes from the same viewpoint.</p></figcaption></figure>

## Walk through the scan with panoramas

If the scan was captured together with panoramic photos, the editor can show them next to the points. The annotator can then move through the building from one panorama to the next, much like walking along a street in a map service, instead of orbiting the whole cloud from outside.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/panorama-walkthrough.gif" alt="Moving from one panorama to the next along a row of red columns in the Perspective view of the Supervisely point cloud editor, with the Top, Side and Front views on the left and the camera panel on the right"><figcaption><p>Walking through the scan panorama by panorama in View in 3D.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/panorama-markers.png" alt="Blue panorama markers on the floor of a mechanical room in the Supervisely point cloud editor; the top bar shows Panoramas 379 and the camera panel on the right shows the current panorama photo"><figcaption><p>Panorama markers show where each of the 379 panoramas was captured in the scan.</p></figcaption></figure>

At the top of the Perspective view:

- the counter, for example **329 / 379**, shows the current panorama and the total; the arrows on both sides switch to the previous or next one;
- **Show panoramas** (the marker icon) shows or hides the panorama markers in the scene.

The camera panel on the right shows the current panorama:

| Control | What it does |
| --- | --- |
| **View in 3D** | Look around this panorama in the Perspective view, from inside the cloud. |
| **Follow clicks** | A click on the cloud or on a selected object in the 3D views shows the panorama that sees it best, turned toward it. |
| Camera icon | Shows the points visible from the current camera. |

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/panorama-view-in-3d.png" alt="The Perspective view of the Supervisely point cloud editor showing panorama 329 of 379 from inside the cloud: a mechanical room with blue tanks, pipes and a red wall"><figcaption><p>View in 3D: panorama 329 of 379 seen from inside the cloud in the Perspective view.</p></figcaption></figure>

Use the panorama to check in the photo what a structure is and where its boundary lies before labeling it.

## Why one annotation can contain millions of points

A seating tier, floor slab or facade can span a large part of the scan and contain millions of points while remaining one structure. An octree annotation keeps the selected points for the component together so you can review it as one object.

## Isolate the structure with Area of Interest

In a dense building scan, several surfaces can fall on top of one another in a projection. Looking at a seating tier from the side may also show the level above it, columns behind it and part of the roof. Area of Interest narrows the working region to the component being labeled.

Select **Area of Interest** in the left toolbar and place the box in the Perspective view. Move, resize and rotate the box until it contains the component but excludes as much neighboring geometry as possible. The same area appears in the Perspective, Top, Side and Front views.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/area-of-interest-column.png" alt="An Area of Interest box of 0.60 by 0.61 by 3.73 meters around a red column in the Supervisely point cloud editor, with move arrows in the Perspective view, the same box in the Top, Side and Front views, and the Area of Interest toolbar at the bottom"><figcaption><p>An Area of Interest around one column, shown in all four views; the toolbar for the box is at the bottom.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/area-of-interest-setup.gif" alt="Creating and resizing an Area of Interest box around part of the scan, then turning off Surroundings to hide points outside the box."><figcaption><p>Set the Area of Interest and hide the surrounding points (2? speed).</p></figcaption></figure>

### Area of Interest toolbar

While the tool is active, a toolbar at the bottom of the Perspective view controls the box:

| Button | What it does |
| --- | --- |
| **Surroundings** | Shows or hides the points outside the box. |
| **Outline** | Keeps a thin box around the area while another tool is active. |
| **Reset box** | Resets the box. |
| **Save as area** | Saves the box as a named area object of the cloud (a cuboid of an area class), listed in the **Areas** panel. |
| **Delete** | Removes the working box. |

### Save the box as an area

**Save as area** opens a dialog with two fields: **Class**, an existing area class or a new one, and **Name**, for example `Area 1`. After saving, the box becomes a cuboid of that class: an area of the cloud, listed in the **Areas** panel, that a [labeling job](../labeling/jobs/README.md) can be made for. This lets the team split work on a large scan by area.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/area-save-as-area.gif" alt="The Save as area dialog with Work area selected and Tank group entered, followed by the saved area appearing in the Areas panel."><figcaption><p>Save the box as Tank group and find it in the Areas panel (1.5? speed).</p></figcaption></figure>

### Hide or show the surroundings

**Surroundings** controls whether points outside the box remain visible:

- switch it **off** to hide outside points and work on the local structure without visual clutter;
- switch it **on** when the surrounding geometry is needed for orientation or for checking where the component meets its neighbors.

This setting changes visibility. The source scan and point labels are preserved.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/area-show-surroundings-off.png" alt="Area of Interest around mechanical equipment in the Supervisely point cloud editor with Show surroundings off; the tooltip states that points outside the box are hidden"><figcaption><p>Show surroundings off: points outside the Area of Interest are hidden to reduce visual clutter.</p></figcaption></figure>

### Keep the area outline visible with another tool

Turn **Outline** on to leave a thin box around the Area of Interest while another annotation tool is active. The outline is useful when Point Cloud Pen, Lasso or another tool is being used: the annotator can still see the intended working region without returning to the Area of Interest tool.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/area-show-outline-on.png" alt="A thin orange Area of Interest outline around mechanical equipment in the Supervisely point cloud editor while another tool is active; the Show outline tooltip is visible"><figcaption><p>Show outline on: a thin box keeps the working region visible while another tool is active.</p></figcaption></figure>

## Split a scan into work units for labeling jobs

Use **Split into work units** to automatically divide a large scan into areas that your team can annotate and review separately. For example, in a warehouse, you can assign one annotator an aisle and another the ceiling above it. Each area is a 3D box in the same source scan, so the team can work in parallel without exporting separate point cloud files.

1. Open **AI Assistance Tools** from the dropdown next to **Smart 3D Lasso**, then select **Split into work units**. With **Area of Interest** off, the tool works on the whole scan. With it on, the tool splits only the active area.
2. Open the **Areas & QA** panel to review the generated areas, such as aisles, ceiling sections, or zones.
3. Create a separate [labeling job](../labeling/jobs/README.md) for each area you want to assign. The job opens in its assigned area, so annotators and reviewers can go straight to their part of the scan.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/split-into-work-units.gif" alt="Reviewing automatically generated work units in the Areas panel, inspecting one zone in 3D, and creating labeling jobs for the areas."><figcaption><p>Review the generated work units and create labeling jobs from the Areas panel (2? speed, processing wait removed).</p></figcaption></figure>

You can also create the area jobs from the [labeling job](../labeling/jobs/README.md) form: select **Split by areas: one job per area of the point clouds**, pick the area classes and check the areas. The form makes one job per checked area, of its point cloud alone and locked to the area, and the area classes are read-only in the jobs.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/split-by-areas-job-form.png" alt="The Data to annotate section of the labeling job form with Split by areas: one job per area of the point clouds selected, the Work area class picked, eight areas checked from Zone 1 to Mezzanine Zone 4 with 296 to 689 million points each, and the note 8 jobs, one per checked area"><figcaption><p><strong>Split by areas</strong> in the job form: eight checked work areas of the scan make eight jobs.</p></figcaption></figure>

### Who sees which objects in an area job

The job's **Labeler sees figures** setting also applies to jobs made for an area:

| Labeler sees figures | What the labeler of an area job sees |
| --- | --- |
| **Only own (view, edit, remove)** (default) | Only their own objects, the area and the job's read-only area classes. Other labelers' objects are hidden and locked, but they keep their points: a Pen or 3D Brush stroke at the edge of the area never removes points from another labeler's object, even in **Overwrite** mode. |
| **Edit only own (view, edit own, remove own)**, **Edit all objects (view, edit, remove own)** or **All (view, edit, remove)** | Everyone's objects, with the usual meaning of each option. |

Jobs created from the **Areas** panel use **Only own**. The reviewer of an area job sees all objects.

In an area job, the **Objects** panel lists only the segmentations that touch the job's area, so a labeler is not distracted by objects from other parts of the scan.

## Use AI assistance to label the scan

In **Smart 3D Lasso**, draw a rough outline around an object and use **Smart Lasso 3D Object Detection** to create a cuboid or select the object's points. **Smart Auto-Fit** fits newly placed cuboids to detected objects.

For enterprise workflows, outline a rack row with **Rack row** and use the custom **Rack Decompose** tool to create separate annotations for uprights, beams, decking, support bars, and guards.

## Select the structure's points

Select the target class and mark the structure with the [Point Cloud Pen](../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#3d-point-cloud-pen): single clicks place polygon points along straight edges, and click-and-drag paints over irregular areas. The same tool adds or removes points when the boundary needs correction.

In a dense scan, structures stand in front of each other. The Pen takes only the **first depth layer** of points inside the outline, so outlining a rack upright does not also take the wall behind it. While the outline is open, `[` `]` and `,` `.` move the depth band, `\` takes every layer, and `I` takes what lies outside the outline instead. See [Depth layers](../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#depth-layers) for details.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-ead240e730da47a3e0754f024b54e8691738c538%2Fpoint-cloud-pen-depth-layers.mp4?alt=media&autoplay=1&loop=1" %}
In a small test scene, the Pen outline covers a crate and the barrel and cabinet behind it, and takes only the crate, the first depth layer: the orbit at the end shows the objects behind it still unlabeled.
{% endembed %}

{% hint style="info" %}
One outline reads at most 8 million points. In a very large scan, draw a smaller outline, limit it with an [Area of Interest](#isolate-the-structure-with-area-of-interest), or select the structure's object first to narrow the depth. The [3D Brush](../labeling/3D-Point-Clouds/3D-point-cloud-episodes-2/README.md#id-3d-brush) works on point clouds loaded whole, so use the Pen on streamed scans.
{% endhint %}

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/pen-outline-8m-limit.webp" alt="A Point Cloud Pen outline over a pipe with the whole depth of the view; a warning says the outline crosses parts of the point cloud that hold 18.0 million points, more than one outline reads (8.0 million), and suggests a smaller outline, the area of interest, or selecting the object to narrow the depth"><figcaption><p>An outline through the whole depth of the room crosses 18 million points: the editor applies nothing and says how to narrow it.</p></figcaption></figure>

To keep a neighboring structure from losing its points while you label next to it, hide it with its eye in the **Objects** panel: the Pen never takes points from hidden objects, even in **Overwrite** mode.

### Select an object with Point Click

In **Smart 3D Lasso**, choose **Point Click** and click the object in the scan to select its points. Use positive clicks to include missed parts of the object and negative clicks to exclude neighboring surfaces. Check the updated highlight and select **Done** when it covers the object.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/point-click-annotation.gif" alt="Using Point Click in Smart 3D Lasso to refine a magenta point selection around a pump in a mechanical room."><figcaption><p>Selecting and refining the points of a pump with Point Click (2? speed).</p></figcaption></figure>

The photo context panel in the lower right shows the corresponding 2D image. Annotations stay synchronized between the 3D view and the photo, so you can check the pump's outline in both views as you refine the selection.

## Keep the result as one octree annotation

Save the selection as a single octree annotation (`point_cloud_octree`). You can review the entire component as one object and convert the annotation to regular point cloud geometry when a training script, BIM tool, or engineering pipeline needs that format.

<figure><img src="../.gitbook/assets/use-cases/massive-point-cloud-octree/octree-wall-annotation.png" alt="A wall section highlighted in magenta as one octree annotation in the Supervisely point cloud editor; its box measures 4.72 by 2.10 by 0.44 meters in a scene of 2,090,815,411 points"><figcaption><p>One octree annotation holds a 4.72 × 2.10 m wall section in the 2.09-billion-point scene.</p></figcaption></figure>

<details>

<summary>Download the clips (MP4)</summary>

{% file src="../.gitbook/assets/3d-pc-episode/point-cloud-pen-depth-layers.mp4" %}
Point Cloud Pen depth layers: only the first layer inside the outline is taken.
{% endfile %}

</details>
