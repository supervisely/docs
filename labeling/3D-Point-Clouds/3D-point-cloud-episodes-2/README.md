---
description: >-
  This article about the new labeling interface for 3D Point Clouds in
  Supervisely that introduces a significantly enhanced workflow, offering
  extended functionality and improved usability.
---

# 3D Point Cloud and Episodes

The 3D Point Cloud labeling tool in Supervisely is designed for visualizing, annotating, and managing complex 3D data collected from sensors such as LiDAR and RADAR. It supports key tasks like object detection and segmentation across static scenes and sequential episodes, making it ideal for applications like autonomous driving.

The latest version introduces a completely redesigned interface that unifies both **single-frame** and **episode-based** workflows. It brings a more streamlined and powerful experience with features such as:

* **Optimized visualization** and interaction with extremely large point clouds - **up to 50 million points per frame** - enabling smooth annotation and review even for high-resolution lidar scans.
* **AI-assisted tools** for faster and more accurate labeling
* **Auto Labeling with Cuboid Tool**
* Interactive **3D Object Detection**
* 3D Point Cloud **Ground Segmentation**
* **Cuboid Tracking**
* **Cuboid view tools**: orbit around the selected object, XYZ move arrows, edge dimensions and cuboid vicinity
* **Synchronized 2D–3D annotation** using photo context images
* **Timeline navigation** for working with sequential frames
* **Flexible, resizable UI layout** tailored to your workflow
* **Definitions Panel** for convenient class management and quick object editing
* **Advanced settings** for customizing visual styles and display preferences

Together, these enhancements provide an integrated and efficient workspace for working with large-scale 3D datasets.

## Quickstart video

If you want a fast end-to-end walkthrough of the 3D point cloud workflow, this quickstart covers import, supported formats, the difference between single-frame point clouds and point cloud episodes, manual tools, AI-assisted tools, object tracking, specialized labeling workflows, and export options.

{% embed url="https://youtu.be/L3o6aE9JI7s" %}

Difference between 3D Point Cloud and 3D Point Cloud Episodes:

**3D Point Cloud**: A static representation of a scene captured at a single moment in time.

**3D Point Cloud Episodes**: A dynamic representation consisting of multiple point clouds collected over time, enabling the analysis of movement and change in the scene.

## 3D AI Assistant

Supervisely's 3D AI assistant is a universal tool for automating 3D point cloud labeling. It covers all types of labeling scenarios for 3D point clouds: 3D object detection, ground segmentation, 3D cuboid tracking, transfer of 2D annotations from photo context images to original 3D point clouds. This tool is class-agnostic - it means that it works with any type of objects regardless of their shape and point density.

### Automatic Сuboid Adjustment

* Automatically adjusts manually created cuboids.

**To use the Auto Labeling, follow these steps:**

1. Open the **Auto Labeling tab**. Toggle the _**Highlight object by click**_ option to enable it.
2. Make sure a Point Cloud view panel is active or click on one of the 3D view panels to activate it (Top, Side, Front, Perspective).
3. Select the **Cuboid tool** from the toolbar or press the `3` key on your keyboard to activate the Cuboid tool.
4. Click on a target object in the 3D scene.
5. Let the AI assistant adjust the cuboid for selected object.

* The Auto Labeling tool will detect the full object in the point cloud and fit a cuboid around it using its internal logic.
* This minimizes manual adjustment and ensures accurate object boundaries.

6. Continue labeling more objects.

* The labeled object will now be **selected automatically**.
* The **Select Figure tool** becomes active by default, while the Cuboid auto-labeling tool remains enabled in the background.
* To label the next object, press `Space` to deselect the current object - the **Cuboid tool reattaches** to your cursor and you're ready to click on the next group of points.

This loop allows for rapid labeling of multiple objects in sequence with minimal effort.

{% embed url="https://youtu.be/ysin0aIet5c" %}

### Interactive 3D Object Detection with Smart Tool

Nowadays interactive data labeling approach is getting more and more recognition. Inspired by success of Meta's Segment Anything Model - interactive model for labeling of images, we decided to develop interactive model for labeling of 3D point clouds. 3D AI assistant proposes simple method of interaction with user: user circles the object - model predicts 3D bounding box for the circled area. Unlike many other 3D object detection models, 3D AI assistant does not require any finetuning in order to perform well on unseen data - it can detect any objects in any environment.

Select **Smart tool** in left side bar and circle target object. It will automatically generate a 3D cuboid around the selected object.

{% embed url="https://youtu.be/8iQj4GNvp5U" %}

### 3D Point Cloud Ground Segmentation

Ground segmentation is one of the most important parts of 3D environments perception. 3D AI assistant allows to do it in fast and convenient way.

* Detects and annotates the ground level in the 3D scene.
* Fits a horizontal surface through point clusters and creates a flat figure with a `ground` class.
* Useful for scene normalization and filtering.

Click on auto labeling tab and press "Ground segmentation".

{% embed url="https://youtu.be/XcLOjhXbBGQ" %}

3D AI assistant proposes several ground segmentation algorithms: Patchwork++, GndNet, quantile filtering, ground plane fitting, grid-based slope filtering - user can select the one which fits current dataset best.

In order to find out which ground segmentation algorithm fits user's data best, user can preview performance of each algorithm in app UI:

{% embed url="https://youtu.be/fdAkOeApzMI" %}

[**Patchwork++**](https://arxiv.org/pdf/2207.11919.pdf) is a **self-adaptive**, **non-learning-based** approach for **3D point cloud ground segmentation**.\
Patchwork++ segments ground points in 3D point clouds by dividing the space into **concentric square rings** and performing **progressive plane fitting** from the center outward.\
It improves upon the original Patchwork by introducing **adaptive plane modeling** and better handling of **non-flat terrain** using **hierarchical spatial partitioning** and **local elevation statistics**.\
Patchwork++ also includes mechanisms to handle **sparse or occluded regions** and improves **computational efficiency**, making it suitable for **real-time applications** in **autonomous driving** and **robotics**.

[**GndNet**](https://inria.hal.science/hal-02927350/document) is a **neural network architecture** for **ground plane estimation**, trained on the **SemanticKITTI** dataset.\
GndNet first performs **point cloud discretization** into a **2D grid**, then converts the point cloud into a **sparse pseudo-image** via a **pillar encoding feature network**,\
and finally processes this pseudo-image via a **2D convolutional encoder-decoder network** to generate a **high-level representation** of ground elevation per cell.

[**Ground plane fitting**](https://www.researchgate.net/publication/318325507_Fast_Segmentation_of_3D_Point_Clouds_A_Paradigm_on_LiDAR_Data_for_Autonomous_Vehicle_Applications) divides the input point cloud into **several segments** and detects ground points in each of them.\
To find ground points, it extracts **sets of points with low Z-coordinate values** and uses them to estimate an initial **plane model** of the ground surface.\
For each point in a segment, the **distance to its orthogonal projection** on the candidate plane is computed.\
This distance is compared to a **user-defined threshold** to determine whether the point belongs to the ground.\
Selected ground points are then used as **seeds** for a refined plane estimation, repeating the process iteratively.\
In the final step, ground points from all segments are **concatenated** to form the full ground plane.

**Quantile filtering** is a simple algorithm that separates ground from non-ground points based on the **probability distribution** of their **Z-coordinates** (height).\
The **optimal quantile value** can be selected using a **ground segmentation preview**.

**Grid-based slope filtering** divides point cloud space into **grid cells**, finds the **lowest point** in each cell, computes **local slopes**, and **rejects steep points**.\
If the **approximate ground level** is known, an **adaptive slope threshold** can be used to improve segmentation accuracy.

### Measure Distance

The **Measure Distance** tool is a precision measurement instrument that allows you to measure distances along a path in the 3D point cloud scene. This tool is essential for:

* **Object dimension verification**: Measure the actual size of objects in the scene to ensure annotation accuracy
* **Distance calculations**: Determine the distance between different objects or features in the point cloud
* **Quality control**: Verify that annotated objects match real-world dimensions
* **Scene understanding**: Better understand spatial relationships and scale within the 3D environment

**How to use:**

1. Select the **Measure Distance** tool from the instruments panel
2. Click on the first point in the 3D scene where you want to start measuring
3. Click on the next point to create the first segment
4. Continue clicking to add more points if you want to measure a multi-segment route
5. The tool updates all measurements in real time as you extend the ruler

**What the ruler shows:**

* **Point coordinates** — each selected point displays its `X, Y, Z` coordinates above the marker.
* **Segment length** — each ruler segment shows the distance between the current point and the previous one.
* **Cumulative distance** — the blue value shows the total measured distance from the first point to the current point along the full path.
* **Polyline path** — the ruler is drawn as a connected line, so you can follow curved roads, building edges, or other non-linear routes instead of measuring only a straight line.

To see the size of a cuboid without measuring it point by point, use [Cuboid Dimensions on Edges](#cuboid-dimensions-on-edges).

<figure><img src="../../../.gitbook/assets/3d-pc-episode/3d-pc-measure-tool.jpg" alt="Measure Distance tool showing point coordinates, per-segment distance, and cumulative path length on a point cloud scene"><figcaption></figcaption></figure>

### 3D Point Cloud Pen

The **Point Cloud Pen** is a versatile tool designed for direct point-level editing in 3D space. It intelligently combines two annotation modes in one seamless workflow:

**How it works:**

* **Single clicks** - Create polygon points by clicking at different locations. The tool draws straight lines between points to define precise boundaries.
* **Click and drag** - Hold down the mouse button and draw freeform strokes, similar to a brush. Perfect for painting over irregular shapes and organic areas.

<figure><img src="../../../.gitbook/assets/car.gif" alt=""><figcaption></figcaption></figure>

Both modes work together in the same tool without switching - simply use clicks for edges and drag for fills.

**Practical example - Annotating vehicles:**

When labeling a car, click around the vehicle body to create a clean polygon outline with straight edges that precisely follow the car's geometry. Then, without closing the polygon, hold and drag your mouse to paint over complex areas like wheels, mirrors, or irregular sections. This combination efficiently captures both the structured body and detailed components in one workflow.

**Usage scenarios:**

As an **editing** tool - to add or remove points from an existing point cloud object.

{% embed url="https://youtu.be/egdhoPKd10A" %}

As a **creation** tool - to define and create a new object.

{% embed url="https://youtu.be/sLefC2-0r3w" %}

This combined freeform and polygon approach makes the **Point Cloud Pen** tool especially useful for refining segmentations, fixing noisy detections, or manually annotating small or complex areas within a scene. Switch between modes depending on whether you need quick coverage or precise boundary control.

**Closing and cancelling an outline:**

* `Enter` closes the outline with a straight line to its first point (three points or more). `Space` closes it as well.
* `Esc` drops the outline being drawn.
* `Backspace` takes back the last point of the outline.
* Hold `Shift` to remove points from the selected object instead of adding them.
* Double-click a point to select the object under it, grown over the points connected to it.

#### Depth layers

The Pen does not take every point inside an outline through the whole depth of the view. It splits the points inside the outline into **depth layers** along the view and adds only the **first layer** by default, so outlining a rack upright or a column does not also take the wall behind it. A live preview shows exactly which points the outline will take, and the bottom edge of the view shows the current depth band. A remove (`Shift`) takes the selected object's points through the whole depth.

While the outline is being drawn, move the depth band with these keys or with the mouse wheel:

| Key | What it does |
| --- | --- |
| `[` / `]` | Moves the back of the depth band a layer nearer / deeper |
| `,` / `.` | Moves the front of the depth band a layer nearer / deeper |
| `\` | Takes every depth layer inside the outline, or goes back to the layers. The choice stays for the next outlines |
| `I` | Takes what lies outside the outline instead (see [Inside / Outside](#inside-outside)) |

The layer keys work only while an outline is being drawn, so the brackets never step the timeline at the same time. Every key can be rebound in the **Hotkeys** dialog.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-ead240e730da47a3e0754f024b54e8691738c538%2Fpoint-cloud-pen-depth-layers.mp4?alt=media&autoplay=1&loop=1" %}
A crate, a barrel and a cabinet stand one behind the other, and the Pen outline covers all three: watch the preview and the result take only the crate, the first depth layer, while the orbit at the end shows the barrel and the cabinet behind it still unlabeled.
{% endembed %}

#### Inside / Outside

The **Inside / Outside** button in the tool options picks the side of the outline a stroke takes; `I` flips it for the outline being drawn.

* **Inside** (default) - the outline takes what lies inside it.
* **Outside** - an add takes the points around the outline on its layers, and a remove keeps the inside of the selected object and removes the rest.

The preview shows what the outline will take before you close it.

#### Draw modes and Visible only

The draw mode decides what happens to points that other objects already hold. Set it in the tool options, or hold its key as the outline closes:

| Draw mode | What it does |
| --- | --- |
| **Unlabeled only** (default) | Takes only points that no other object holds |
| **Overwrite** (hold `Alt`) | Takes any point; other objects lose the points the outline takes |
| **Overlay** | Adds the points; other objects keep theirs |

**Unlabeled only** and **Overlay** have no key by default; you can assign one from the draw mode picker or the **Hotkeys** dialog.

**Visible only** in the tool options makes the outline select only the points the view shows in front, instead of every point inside it through depth.

#### Hidden objects keep their points

A hidden object (an object, figure or class whose eye is off) never loses its points to a Pen or 3D Brush stroke, even in **Overwrite** mode: you cannot see what the stroke would paint over, so in **Unlabeled only** and **Overwrite** the stroke skips those points and they stay with the hidden object (**Overlay** never removes points from other objects). Under the Pen outline or the brush disc, the points of hidden objects are drawn dimmed, so you can see which points the stroke will skip. The first time a stroke skips such points, a short hint, _Points of hidden objects are kept_, appears next to the cursor.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-1931b1eb1aa171f5443f31041a5916cc2d5c6b6e%2Fpoint-cloud-pen-hidden-objects-kept.mp4?alt=media&autoplay=1&loop=1" %}
The yellow barrel is hidden, an Overwrite outline for the cyan cabinet goes over it, and when the barrel is shown again it still holds all its points: the cabinet took only the points around and behind it.
{% endembed %}

### 3D Brush

The **3D Brush** (the Brush tool of the point cloud toolbar, key `7`) paints points into the selected segmentation with a disc that follows the cursor.

* **Drag** to paint. Hold `Shift` to erase points from the selected object.
* The disc takes only the **first depth layer** of points under it, and while you drag it keeps to the layer it painted last, so a stroke down a rack upright never paints the wall behind it.
* Before you press, the points the disc would take are shown in the class color (red while erasing).
* `[` and `]` make the brush smaller and larger. The size is the disc's diameter: in screen pixels with **Use zoom independent brush size** on, or in centimeters of the cloud when it is off.
* The brush uses the same draw modes as the Pen: **Unlabeled only** (default), **Overwrite** (hold `Alt`) and **Overlay**. Each press is one undo step.

{% hint style="info" %}
The 3D Brush works on point clouds that are loaded whole. For streamed (octree) clouds, use the [Point Cloud Pen](#id-3d-point-cloud-pen).
{% endhint %}

### Scissors: Cut a Segmentation into Pieces

The **Scissors Tool** (`Alt` + `S`) cuts a point cloud segmentation: select a segmentation object, then draw an outline over it in a 3D view. The selected object's points inside the outline become an object of their own, of the same class and with the original's tags.

After the cut, a bar next to the cut piece offers what to do with it:

| Button | What it does |
| --- | --- |
| **New object** | Keeps the piece as a separate object (default) |
| **Keep together** | Keeps the piece in the original object |
| **Into…** (`I`) | Adds the piece to an object you click |
| **Class** | Changes the class of the piece |
| **Discard** | Deletes the piece |
| **Next piece** (`Tab`) | Acts on the next piece alone |

The cut and the choice are one undo step. If you ignore the bar, the pieces stay as they are. Cuboids, points and lines cannot be cut. On camera photos, the same tool cuts 2D polygons and masks.

### Merge Objects

To join several segmentations into one, select them with the **Select** tool (`Ctrl` or `Shift` + click, or in the objects list), then right-click and choose **Merge into** followed by the class name (for example, **Merge into Column**), or press `Shift` + `M`.

* The points of the selected segmentations are combined into the target figure (the one you right-clicked, or the current one). It keeps its object, class and tags; the other objects are removed.
* If the selected figures have different classes, the tool asks which class to keep (**Choose a class…**).
* The whole merge is one undo step.
* Cuboids cannot be merged.

### 3D Cuboid Tracking

The **3D Cuboid Tracking** tool allows you to automatically propagate annotations from one frame to the next. You can choose to track:

* A **single selected object**, or
* **All objects** in the current scene (if no object is selected)

**Steps to use the tool:**

1. **Select the target(s)**
   * To track **one specific object**, simply **select it** in the scene.
   * To track **all annotated objects**, make sure **no object is selected** in the current frame.
2. **Open tracking settings**
   * Click the **arrow icon** on the **`Track All on Screen`** button (if no object is selected),\
     or on the **`Track Selected`** button (if one or more objects are selected).
   * In the settings popup choose how many frames the annotations should be propagated to. Select the **direction**: forward, backward, or both.
3. **Run the tracking**
   * Click the main **`Track All on Screen`** or **`Track Selected`** button to start tracking.
   * The annotation propagation process will be visualized on the **timeline**.
   * The **progress percentage** will be shown on the button itself.
   * When it reaches **100%**, the tracking is complete.

{% embed url="https://youtu.be/nDlaDzJkoRk" %}

Unlike learning-based approaches, the **3D AI Assistant** focuses on calculating the offset between neighboring point clouds using **Point Cloud Registration Algorithms**. It does **not** require any additional training to track 3D objects across unseen point cloud sequences.

**Point Cloud Registration Algorithms** are designed to find the transformation that aligns a pair of point clouds - originally located in different coordinate systems - into a shared coordinate space.

Below is a visualization of two neighboring point clouds displayed in the same scene **before** applying registration: you can clearly observe a spatial shift between them.

{% embed url="https://youtu.be/1kiMWHekwok" %}

After applying a **Point Cloud Registration Algorithm**, we obtain a **transformation matrix** that can be used to align the source point cloud with the target point cloud.

By applying this transformation to the **source point cloud**, the spatial shift between the source and target is minimized, resulting in much better alignment.

{% embed url="https://youtu.be/nGAp3KqzCko" %}

### 2D to 3D Projection

The photo context panel is now an interactive part of the 3D labeling workspace.

You can annotate context images directly using standard image labeling tools. These annotations are automatically synchronized with the 3D space and become part of the same object instance.\
2D and 3D annotations now coexist at the same level - edits or creation in one view are instantly reflected in the other. This improves labeling precision and scene understanding, especially when certain features are more visible in 2D.

Let's walk through how to use each image annotation tool:

*   **Bounding Box Tool**

    We'll start with the **Bounding Box Tool**:

    1. **Activate the image window** by clicking directly on a photo context image.
    2. In the **left sidebar**, select the **Bounding Box Tool**.\
       If you don't have a class created yet for this geometry type, a modal window will open - configure and create a new class, then close the modal.
    3. **Draw a bounding box** around the desired object in the image window.\
       A rectangular shape (2D mask) will appear and be added to the **Definitions panel** and the **timeline**.
    4. Click the **arrow icon** on the **Auto Labeling** button and select\
       **Create 3D Objects from 2D Objects on Camera**.\
       A new **3D cuboid** will be generated based on your 2D annotation, along with a new 3D class linked to the original 2D class.

{% hint style="info" %}
**Note**: In the tool settings, you can switch between filled or transparent rectangle display styles.
{% endhint %}

{% embed url="https://youtu.be/f6m7WJxMCAM" %}

<br>

*   **Polygon Tool**

    The Polygon tool works similarly to other image annotation tools that support 2D-to-3D conversion. You can draw a polygon directly on the photo context image, and later convert it into a 3D object using the **Auto Labeling** option.

    As for the tool itself, you can hover over it in the 3D Point Clouds and Episodes labeling interface to see helpful **tooltips**. For example, you might see tips like...

    > _"When working with polygons, you can also create holes inside shapes. To do this, hold `Shift` and click to start a polygon hole. Holes can be edited just like regular polygons. To delete a hole, hover over it and press `Delete`."_

<br>

*   **Brush Tool**

    The Brush tool includes a variety of settings. You can outline the target object on the image using the brush, and then use the Fill tool, which is nested inside the Brush tool.

    Instead of manually painting the interior, simply click inside the outlined area - the entire enclosed region will be filled automatically.

    You can also separate a part of an already drawn mask using the Brush tool. To split off a section of the mask, use the **Split Polygon** tool, which is located inside the Brush tool. This allows you to divide a single mask into separate segments directly on the image.

    <br>
*   **Smart Tool**

    The steps for using the **Smart Tool** are the same as for the Bounding Box tool:

    1. **Activate the image window** by clicking on a photo context image.
    2. In the **left sidebar**, select the **Smart Tool**.\
       If you don't have a bitmap class created yet, a modal window will open - configure and create a new class of type bitmap, then close the modal.
    3. **Draw the mask** over the desired object using your mouse.\
       The SmartTool will automatically detect the object shape and generate a **bitmap mask**.\
       The new annotation will appear in the **Definitions panel** and on the **timeline**.
    4. Click the **arrow icon** on the **Auto Labeling** button and select\
       **Create 3D Objects from 2D Objects on Camera**.\
       A new **3D cuboid** will be generated in the point cloud based on the 2D bitmap mask, and a corresponding 3D class will be created.

{% embed url="https://youtu.be/sbo9FbyPza0" %}

### 3D Point Cloud Geometric Features Analysis

Supervisely also has algorithms for 3D point cloud geometric features analysis (verticality, planarity, linearity, etc). For some domains, a decent prelabeling can be created based on this features. For example, points of poles and building tend to have high verticality scores, while ground points usually have low verticality scores:

{% embed url="https://youtu.be/3WqjGbkqqfU" %}

## Timeline Support

A full timeline component has been added, similar to the one used in video annotation tools:

* Enables navigation across sequential 3D point cloud frames (episodes).
* Supports annotation and review of dynamic scenes (episodes) across frame sequences.
* Provides a comprehensive overview of frame availability, object presence, and annotation density.

## Modular and Resizable UI Layout

The new interface allows full layout customization:

* Panels such as photo context, camera views, and definitions can be moved and docked anywhere.
* Users can arrange the workspace to fit their own workflow and screen space.
* This flexibility improves usability and efficiency during annotation.

{% embed url="https://youtu.be/TwpyWbaLfZY" %}

## Definitions Panel

The **Definitions** panel is now available in the 3D interface, as in image and video tools:

* Provides quick access to classes, tags, tool settings, and object styles.
* Helps manage large taxonomies and maintain consistency across projects.

### Working with Tags

1. To create a new tag, click the **plus icon** next to the Definitions panel in the top-right corner of the screen.\
   From the drop-down menu, select **Create Tag**.
2. A modal window will open where you can configure the tag settings.\
   Specify the name, possible values, color, and other options, then click **Create**.

In 3D Point Cloud episodes, tags are associated only with individual **objects**.

To apply a tag to an object:

1. Find the object in the **Objects and Tags** panel.
2. Select it by clicking on it.
3. After selecting the object, two tagging options will appear in the Definitions panel:

* **Global Tags on Object** - if enabled, the tag will apply to this object across all frames/episodes where the object exists.
* **Frame Based Tags on Object** - if enabled, the tag will apply only on the currently active frame (the one open in the selected viewport).

These options allow flexible tagging behavior depending on whether the attribute is persistent or specific to a certain moment in time.

**Editing**

To change the class of a selected object:

1. Click _**Select Figure**_ tool.
2. Select the object in any of the view panels.
3. In the **Definition panel**, in the row of the selected class, click the mini-icon with two arrows to change the class.

## Objects Panel

In the 3D Point Cloud tool, **Definitions** is a tab next to **Objects** in the sidebar (**Objects | Definitions**).

### Group Objects

A scene with hundreds of objects is easier to review when the list is grouped. Click **Group** at the top of the **Objects** panel and choose **Group objects by**:

* **None** - a flat list
* **Class**
* **Tag** - choose the tag whose values become the groups
* **Shape**
* **Author**
* **Review status** - when the objects have a review status

In the same menu, **Show empty classes** adds a header for classes with no objects, **Order groups** sorts the groups by object count or by class order, and **Expand all** / **Collapse all** open or close every group. The choice is kept for the project.

A group row has the same buttons and menu as an object row and acts on all objects of the group, for example, hide a whole class or the color of its objects on their points.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M4BHwRbuyIoH-xoF3Gv%2Fuploads%2Fgit-blob-942033031e2a2900707b8ce03b36ed8fbc0cd308%2Fpoint-cloud-objects-group-hide.mp4?alt=media&autoplay=1&loop=1" %}
The Objects panel grouped by Class, then the barrel class hidden with the eye of its group row: both barrels disappear from the view.
{% endembed %}

### Visibility and Color Toggles

The eye (visibility) and color-on-points buttons of a row appear on hover while they are in their default state. Once you turn one off, it stays visible, dimmed and crossed out, so you can see at a glance which objects or classes are hidden and turn them back on without hovering over every row.

## Settings Panel

In addition to repositioning view panels, the Settings panel provides advanced customization options - such as adjusting cuboid thickness, customizing class appearance, controlling point cloud display settings, toggling object IDs, and more.

### Adjusting Point Size

For example, by default, point clouds are displayed with the smallest point size. However, in some cases, increasing the point size can improve visibility and make labeling easier.

You can adjust the point size in the **Settings** panel. Each Viewpoint can have its own individual point size setting, as shown in the illustration below.

### Transferring Colors from Photo Context to 3D Point Clouds

The Color Mode setting enables the transfer of color information from photo context images onto your 3D point clouds and point cloud episodes.

To enable this feature:

1. Go to the **Settings** tab.
2. Scroll down to the **Cloud Points** section.
3. Find the **Color Mode** setting.
4. Click it - in the dropdown menu, you will see the following options:
   * **Z Code Height** _(default)_ - uses a gradient based on point height (Z coordinate).
   * **RGB** - displays points using their original RGB values (if available), for example the colors a [multi-lidar import](../../../use-cases/automotive/multi-lidar-fusion.md) takes from the cameras.
   * **Distance From Center** - colors points based on their distance from the scanning device.
   * **Camera Device** - transfers real image colors from the photo context to the 3D point cloud.

When **Camera Device** is selected, colors from the photo context are projected onto the 3D points across **all frames** of a point cloud episode, not just the current one.

This makes it easier to visually inspect and annotate the scene with realistic color information, especially when working with multi-frame episodes.

To align your 3D perspective view with the photo context, click the small **camera icon** labeled **Match Camera Position** in the top-right corner of the photo context panel.\
This will automatically adjust the 3D perspective to match the exact camera position of the photo.\
As a result, you'll be able to clearly see how the photo has been projected onto the point cloud in the **Perspective** view.

{% embed url="https://youtu.be/oqXPLMAwz5M" %}

## Navigation Behavior

**When the `Move tool` is activated:**

* **All viewports except Perspective**:
  * Move the scene by holding **left or right mouse button**.
* **Perspective viewport**:
  * **Right mouse button** - pan the scene.
  * **Left mouse button** - rotate the scene.
  * **Mouse scroll** - zoom in/out.

Additionally, navigation inside the **Perspective Viewport** is also available using **keyboard shortcuts**, as shown in the illustration below.

**When the `Select tool` is activated:**

* **All viewports except Perspective**:
  * Move the scene only by holding the **right mouse button**.
* **Perspective viewport**:
  * Navigation works **the same** as in **Move tool** mode:
    * **Right mouse button** - pan.
    * **Left mouse button** - rotate.
    * **Mouse scroll** - zoom.

**With any tool active** (Pen, 3D Brush, Cuboid, Smart 3D Lasso and others), in the **Perspective** view:

* `Ctrl` + left drag orbits the camera. The drag never draws, so it leaves no stroke and no undo step. A `Ctrl` + click without a drag still goes to the tool.
* A middle mouse button drag orbits the camera around the selected object.

Both can be rebound in the **Hotkeys** dialog.

**Zooming into a surface:** when you scroll the mouse wheel into the cloud, the camera stops just past the point under the cursor instead of flying on through the cloud, and scrolling back zooms out right away.

To rotate the camera around a selected object instead of the scene, see [Orbit Around the Selected Object](#orbit-around-the-selected-object).

## Cuboid View Tools

Below the **Cuboid** tool in the left toolbar there is a group of four buttons for inspecting and adjusting the **selected cuboid**. The buttons are available whichever tool is active:

1. [**Lock camera on object**](#orbit-around-the-selected-object) - orbit and zoom around the selected object.
2. [**XYZ arrows**](#move-a-cuboid-with-xyz-arrows) (`Shift` + `G`) - move the cuboid along one axis.
3. [**Dimensions on edges**](#cuboid-dimensions-on-edges) - show the length of each cuboid edge.
4. [**Cuboid vicinity**](#cuboid-vicinity) - show only the points near the cuboid.

Select a cuboid first, then click a button to turn its mode on. The active button is highlighted in blue. Hover over a button to see its tooltip.

### Orbit Around the Selected Object

By default, the left mouse button in the **Perspective** view rotates the whole scene, so a small object easily drifts out of view and you have to pan back to it after each turn.

The **Lock the camera onto the selected object** button makes the selected object the center of the camera:

* The object **stays in the center** of the Perspective view.
* **Left mouse button** orbits around the object, so you can look at it from every side.
* **Mouse scroll** zooms in and out on the object.

Use it to check that a cuboid fits its points from all sides: front and back, left and right, top and bottom.

<figure><img src="../../../.gitbook/assets/3d-pc-episode/3d-pc-cuboid-lock-camera.png" alt="The Lock the camera onto the selected object button below the Cuboid tool, with its tooltip"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/3d-pc-episode/3d-pc-cuboid-orbit.gif" alt="With the camera locked on a selected cyclist cuboid, the Perspective view orbits around it while the cuboid stays in the center"><figcaption></figcaption></figure>

### Move a Cuboid with XYZ Arrows

The **XYZ arrows** button (`Shift` + `G`) replaces the drag handles of the selected cuboid with axis arrows in the **Perspective** view: **red** for X, **green** for Y and **blue** for Z.

Drag an arrow to move the cuboid along that axis only. This is useful when the cuboid is already placed correctly on two axes and needs a shift on the third one, for example, moving it up or down along Z to sit on the ground without shifting it sideways.

<figure><img src="../../../.gitbook/assets/3d-pc-episode/3d-pc-cuboid-xyz-arrows.png" alt="Red, green and blue XYZ arrows on a selected cuboid in the Perspective view, with the button tooltip: Move the selected cuboid with XYZ arrows instead of the drag handles, Shift + G"><figcaption></figcaption></figure>

### Cuboid Dimensions on Edges

The **Measure the selected cuboid along its edges** button labels the edges of the selected cuboid with their lengths in meters:

* Each projection view (**Top**, **Side**, **Front**) shows the two dimensions visible in it, for example, length and width in the Top view.
* The **Perspective** view shows all three dimensions: length, width and height.

Use it to check an object's size at a glance, for example, to make sure a pedestrian cuboid is not 3 meters tall, or to compare the size of objects of the same class. Unlike the [Measure Distance](#measure-distance) tool, it needs no clicks: the sizes come from the cuboid itself.

<figure><img src="../../../.gitbook/assets/3d-pc-episode/3d-pc-cuboid-dimensions.png" alt="Edge lengths of a selected cuboid in the Top, Side and Perspective views: 1.89 m, 0.53 m and 1.59 m"><figcaption></figcaption></figure>

### Cuboid Vicinity

The **Show only points near the selected cuboid** button hides the points that are far from the selected cuboid. Walls, vegetation and other objects in front of or behind the object no longer overlap it in the projections, so its edges are easier to see and fit.

When the button is on, the **Cuboid vicinity** panel opens next to it:

* **Cuboid vicinity** slider - how far from the cuboid the points are still shown, from 0 to 10. Move it to the left to cut the scene tighter around the object, and to the right to show more of its surroundings.
* **Apply in Perspective too** - by default, the filter applies to the **Top**, **Side** and **Front** views only. Select this checkbox to apply it to the **Perspective** view as well.

<figure><img src="../../../.gitbook/assets/3d-pc-episode/3d-pc-cuboid-vicinity.png" alt="Cuboid vicinity panel with the slider set to 4.4 and the Apply in Perspective too checkbox; the Side and Front views show only the points around the selected cuboid"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/3d-pc-episode/3d-pc-cuboid-vicinity.gif" alt="Moving the Cuboid vicinity slider and turning on Apply in Perspective too: the Perspective view is cut down to the points around the selected cuboid and expands again"><figcaption></figcaption></figure>

## Hotkeys

To work faster and more efficiently, explore the list of available **hotkeys** in the labeling tool.

Hotkeys let you:

* Quickly switch between tools (like Select, Move, Cuboid, Brush, etc.)
* Speed up editing actions (copy, paste, delete, undo, redo)
* Add and remove tags, change tag values.

Using keyboard shortcuts helps reduce mouse clicks and saves time during large-scale annotation tasks.

You can always view the full list of hotkeys by clicking the **Hotkeys** button in the top-right corner of the tool interface.

## Import and Export of 3D Point Clouds

Supervisely provides flexible tools for importing and exporting 3D point clouds, including annotations and related images (e.g., photo context images), in various formats.

For a general overview, see the [Import Overview page](https://docs.supervisely.com/import-and-export/import).

By default, **AutoImport** automatically detects and supports the following formats out of the box:

* [Supported formats for single point clouds (PCD, PLY, LAS, LAZ, etc.)](https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointclouds)
* [Supported formats for point cloud episodes](https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes)
* [Multi-lidar recordings](../../../data-organization/import/import/supported-formats-pointcloud-episodes/multi_lidar.md): several lidars on one vehicle imported as one 360° point cloud per frame, optionally with refined lidar calibration and points colored from the cameras. See [Multi-Lidar Fusion](../../../use-cases/automotive/multi-lidar-fusion.md) for a walkthrough.

AutoImport supports a **wider range of formats** than individual apps and does **automatic format detection**, which makes it the recommended method for most users.

However, for more control or special cases, you can use dedicated Supervisely Apps to import point clouds from specific formats such as **KITTI**, **ROS bag**, **PLY**, and more.

Similarly, you can export your labeled point cloud data into various formats using standard Supervisely Export Apps. These apps support exporting annotations, projects, or specific point cloud formats including **KITTI 3D**, **SemanticKITTI**, **ROS Bag**, and others.

You can find all available import and export apps in the **Import → Pointclouds** and **Export → Pointclouds** categories in the [Supervisely Ecosystem](https://ecosystem.supervisely.com).

For more details about Supervisely's native format for 3D point cloud episodes, see the [Supervisely Point Cloud Episode Annotation Format](https://docs.supervisely.com/customization-and-integration/00_ann_format_navi/07_supervisely_format_pointcloud_episode).

## Summary

The updated interface for 3D Point Cloud annotation combines powerful capabilities:

* Integrated 2D and 3D annotation tools
* Time-based navigation and frame control
* Modular UI layout with dockable panels
* Built-in AI Assistant for autolabeling, tracking, and segmentation

It offers a complete workspace for multi-modal annotation with high accuracy and scalability. Whether working with static point clouds or dynamic 3D sequences, the new tool provides clarity, control, and performance required for modern annotation workflows.

{% hint style="info" %}
**Note**: The [older version of the 3D Point Cloud tool](https://docs.supervisely.com/labeling/labeling-toolbox/3d-point-clouds-episodes-1) remains available under **legacy** status.

* Users can switch back using the **Switch to Legacy Tool** button.
* Legacy version has a static layout and lacks support for definitions, timeline, and 2D–3D synchronization.
* Further development will focus solely on the new interface.
{% endhint %}

<details>

<summary>Download the clips (MP4)</summary>

{% file src="../../../.gitbook/assets/3d-pc-episode/point-cloud-pen-depth-layers.mp4" %}
Point Cloud Pen depth layers: only the first layer inside the outline is taken.
{% endfile %}

{% file src="../../../.gitbook/assets/3d-pc-episode/point-cloud-pen-hidden-objects-kept.mp4" %}
A hidden object keeps its points under an Overwrite outline.
{% endfile %}

{% file src="../../../.gitbook/assets/3d-pc-episode/point-cloud-objects-group-hide.mp4" %}
Objects grouped by class, one class hidden from its group row.
{% endfile %}

</details>
