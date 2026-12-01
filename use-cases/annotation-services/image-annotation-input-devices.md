---
keywords:
  - image annotation input device
  - graphics tablet for annotation
  - pen tablet labeling
  - mouse vs stylus segmentation
  - touchscreen annotation
  - trackball
  - annotation hotkeys
  - mask annotation
  - bounding box annotation
  - Supervisely
description: >-
  How input devices compare for boxes, polygons and masks, from published
  studies, and the Supervisely tools and hotkeys for each kind of work.
---

# Mouse, Pen, Trackball or Touch for Image Annotation

## Pointing and tracing: the motor work in image annotation

Here is an example of a litter photo from [TACO](https://arxiv.org/abs/2003.06975) (Proença & Simões, 2020): a paper cup and a crushed can on dark soil, next to a wire fence and small debris. A box around the cup takes two well-placed clicks. An outline of the cup's curved side is one long, steady stroke. A thin part like the fence wire needs a close zoom and precise points.

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/litter-scene.gif" alt="A TACO litter photo in the image editor: a zoom on the paper cup with the mouse wheel, a right-drag pan to the can, then Alt+F to fit the image"><figcaption><p>A TACO litter photo: zoom, pan and fit. Data: Proença &#x26; Simões 2020, CC BY 4.0.</p></figcaption></figure>

Manual image annotation is two kinds of motor work, and published studies compare input devices on both:

* **Pointing** places box corners and polygon vertices, where accuracy on small targets counts. On a tabletop display, touch reached targets faster than the mouse, but missed more often: 9.8% errors against 2.1% ([Sasangohar, MacKenzie and Scott, 2009](https://www.yorku.ca/mack/hfes2009.html)). Among mouse, stylus with tablet and trackball, the stylus processed information fastest in pointing, the mouse led in dragging, and the trackball ranked third in both ([MacKenzie, Sellen and Buxton, 1991](https://www.yorku.ca/mack/CHI91.html)). Pointing throughput was 4.9 bits/s for the mouse and 3.0 bits/s for the trackball in [MacKenzie, Kauppinen and Silfverberg (2001)](https://www.yorku.ca/mack/CHI01.htm).
* **Tracing** follows a long boundary, as in outlines and masks. Tracing a shape took 9.81 s by touch, 15.10 s with a pen and 23.00 s with a mouse, with comparable errors ([Zabramski, 2011](https://uu.diva-portal.org/smash/get/diva2%3A410059/FULLTEXT01.pdf)).
* **Manual segmentation** in medical imaging adds the same evidence. Eleven radiologists outlined lesions with lower contour error and in less time with a graphics tablet than with a mouse, with no difference in area error ([Chen et al., 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3046792/)). Tracing heart walls on cardiac MRI took 206 s with a stylus against 308 s with a mouse for the left ventricle, and 225 s against 353 s for the right ([Taslakian et al., 2018](https://doi.org/10.1007/s00330-018-5435-x)).

These figures come from specific tasks and devices: a tapping test on a tabletop, one traced shape, lesion and heart wall outlines. They show which device suits which kind of work, not a single winner.

## What Supervisely covers

* **Any pointing device.** The image editor runs in the browser, so a mouse, a pen tablet, a trackball or a touchscreen works as the operating system provides it.
* **Tools for pointing**: [Bounding Box](../../labeling/labeling-tools/bounding-box-rectangle-tool.md) and [Polygon](../../labeling/labeling-tools/polygon-tool.md). **Tools for tracing**: [Mask Pen](../../labeling/labeling-tools/mask-pen-tool.md) and [Brush](../../labeling/labeling-tools/brush-tool.md). And the [Smart Tool](../../labeling/labeling-tools/smart-tool.md), where a model draws the mask.
* **Number hotkeys** for every tool and a searchable **Hotkeys** list. Tablet drivers can map those keystrokes to pen and tablet buttons, for one application only: see [Wacom application-specific settings](https://101.wacom.com/userhelp/en/AppSpecificSettings_Full.htm) and [Huion press key and pen button functions](https://support.huion.com/en/support/solutions/articles/44001909702-how-to-customize-press-keys-and-digital-pen-button-functions-for-specific-software). For a browser editor, the application is the browser.

## Import the data

### The sample project

The photos on this page are a ready Supervisely project in the Ecosystem: [TACO Litter: Boxes and Masks](https://ecosystem.supervisely.com/projects/taco-litter-boxes-and-masks). It is the way to try every tool below without data of one's own. It holds one dataset of 20 TACO photos of litter in real scenes, chosen to have large shapes (cups, bottles, cans, cartons) next to thin parts (straws, caps, pop tabs, cigarettes), and the 10 litter classes, with no labels. The photos come from TACO: Trash Annotations in Context ([Proença & Simões, 2020](https://arxiv.org/abs/2003.06975), [tacodataset.org](http://tacodataset.org/)), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The project's README credits each photo with its source.

To add it, open **App Ecosystem**, search for the sample, hover its card and click **GET PROJECT**. The project goes into the current team and workspace under the name given in the dialog. The copy runs as a task, and its output links to the new project.

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/add-sample-project.gif" alt="App Ecosystem search for TACO Litter, GET PROJECT on the TACO Litter: Boxes and Masks card, the Add project from ecosystem dialog, the task, and the new project with its ds0 dataset"><figcaption><p>Adding the sample project.</p></figcaption></figure>

### Other ways in

A project's **Add** menu opens **Import data**:

* **Quick Auto Import** takes images by drag and drop (`.jpg`, `.png`, `.tiff`, `.webp`, `.heic` and more), alone or with annotations in a detected format: [Supervisely](../../data-organization/import/import/supported-formats-images/supervisely.md), [COCO](../../data-organization/import/import/supported-formats-images/coco.md), [YOLO](../../data-organization/import/import/supported-formats-images/yolo.md), [Pascal VOC](../../data-organization/import/import/supported-formats-images/pascal.md), [Cityscapes](../../data-organization/import/import/supported-formats-images/cityscapes.md), [images with masks](../../data-organization/import/import/supported-formats-images/masks.md) and others.
* **Apps from Ecosystem** for images, such as [Import Images](https://ecosystem.supervisely.com/apps/import-images), [Import COCO](https://ecosystem.supervisely.com/apps/import-coco) and [Import images from cloud storage](https://ecosystem.supervisely.com/apps/import-images-from-cloud-storage). See [Import with apps](../../data-organization/import/import/import-apps.md).
* **Cloud Storage**: images in a cloud bucket (AWS S3, Google Cloud Storage, Azure) can be linked to Supervisely instead of uploaded, so they are not duplicated. See [Import from Cloud](../../data-organization/import/import/import-from-cloud.md).
* **Command line interface (CLI)**, **Python** and the **API**, for imports from code: see the [Developer Portal](https://developer.supervisely.com/).

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/import-options.gif" alt="The Import to Project page: the drag-and-drop area of Quick Auto Import, Cloud Storage, and the list of image import apps"><figcaption><p>Import to Project: upload, cloud storage and import apps.</p></figcaption></figure>

## The image editor

The editor is described in [Images](../../labeling/images/README.md), and each tool has its own page under [Labeling Tools](../../labeling/labeling-tools/README.md). For choosing a device, these parts matter.

**Tools and their keys.** The left toolbar holds the tools, and hovering one opens its help card with its gestures. Each tool has a number key: `5` Bounding Box, `7` Polygon, `8` Brush, `9` Mask Pen, `0` Smart Tool. A number key is one keystroke, so a pen or tablet button mapped to it switches tools without the keyboard. The mouse wheel zooms at the cursor, a right-drag pans, `Alt+F` fits the image, and **Opacity** sets how much the labels cover the photo. **Undo** and **Redo** are in the top bar (`Ctrl+Z`, `Ctrl+Shift+Z`).

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/editor-tour.gif" alt="The left toolbar with the help cards of Bounding Box, Polygon, Brush, Mask Pen and Smart Tool, then Opacity, the zoom controls, Undo and Redo"><figcaption><p>The tools, their help cards, and the view controls.</p></figcaption></figure>

**The Hotkeys list.** **Hotkeys** in the top bar opens every shortcut in one list, grouped by Tools, Snapping, Image, Objects, Tags, Editing and Jobs, with a search field. It is the source for a tablet driver profile: the search finds an action's keys, and the driver assigns them to a button. An option there adjusts the default hotkeys to the AZERTY keyboard layout.

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/hotkeys-panel.gif" alt="The Hotkeys list searched for undo and then brush, and the AZERTY layout option"><figcaption><p>The Hotkeys list: search, and the AZERTY option.</p></figcaption></figure>

## Pointing work: boxes and polygon vertices

**Bounding boxes.** With a class chosen and `5` pressed, a box takes two clicks: one corner, then the opposite corner. A corner can be dragged to fit the box tighter, and `Alt` with the arrow keys moves the selected box one image pixel per press.

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/boxes-two-clicks.gif" alt="Boxes around a can, a bottle and a carton, two clicks each, then a corner dragged and the carton box moved with Alt and the arrow keys"><figcaption><p>Three boxes, a corner fitted, and a keyboard nudge.</p></figcaption></figure>

**Polygons.** With `7`, each click places a vertex, and `Space` finishes the polygon. A vertex can be dragged to a better place, and `Shift` with a click removes it. Holding `Shift` and dragging places the points along the stroke instead of one click at a time, which suits a round object like a bottle cap.

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/polygon-vertices.gif" alt="A bottle outlined with polygon clicks and finished with Space, a vertex dragged and another removed with Shift and a click, then a bottle cap outlined with one Shift and drag stroke"><figcaption><p>Vertices placed, moved and removed, then a cap traced with Shift and a drag.</p></figcaption></figure>

This is the work the pointing studies measure: many small targets, where a miss costs a correction. Those studies favour the mouse over touch for accuracy ([Sasangohar et al., 2009](https://www.yorku.ca/mack/hfes2009.html)), and put the trackball behind the mouse ([MacKenzie et al., 2001](https://www.yorku.ca/mack/CHI01.htm)).

## Tracing work: Mask Pen and Brush

**Mask Pen.** With `9`, clicks place the corners of straight edges, and one press-and-drag stroke follows a curve. `Space` finishes the mask. The cup below takes four clicks along its rim and base and one stroke along its curved side.

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/mask-pen-trace.gif" alt="A paper cup masked with Mask Pen: four clicks on its corners, one drag along the curved side, and Space to finish"><figcaption><p>Clicks for the straight edges, one stroke for the curve.</p></figcaption></figure>

**Brush.** With the mask selected and `8` pressed, the Brush paints onto it. `[` and `]` change the brush size. Holding `Shift` while painting erases, and `Space` finishes. Below, the Brush fills the strip of the cup's edge the mask missed, and the part of the stroke that ran onto the ground is erased with `Shift` held.

<figure><img src="../../.gitbook/assets/use-cases/image-annotation-input-devices/brush-cleanup.gif" alt="The cup mask selected, the brush made smaller with the left bracket key, a stroke along the missed edge, the overshoot onto the ground erased with Shift held, and Space to finish"><figcaption><p>Brush size, a missed edge painted, a spill erased with Shift.</p></figcaption></figure>

This is the work the tracing studies measure: long continuous strokes and cleanup on thin parts, where a pen or a finger follows the edge faster than a mouse ([Zabramski, 2011](https://uu.diva-portal.org/smash/get/diva2%3A410059/FULLTEXT01.pdf)), and a tablet gave lower contour error in lesion outlines ([Chen et al., 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3046792/)).

## Smart Tool: a box instead of a traced outline

The [Smart Tool](../../labeling/labeling-with-AI/smart-tool-labeling/README.md) runs an interactive segmentation model. On this page that model is SAM 2.1, served by [Serve Segment Anything 2.1](https://ecosystem.supervisely.com/apps/serve-segment-anything-2); without a running model the editor says the Smart Tool is not available. With `0`, two clicks set the corners of a box around the object, and the model returns a mask of what is inside. A click adds a positive point, `Shift` with a click adds a negative point to take something out, and `Space` finishes.

<!-- GIF to add: smart-tool-box.gif (Smart Tool box, mask, negative point). -->

The model does the bulk, and a person corrects the edge. The mask is edited with the same Brush as above: a stroke adds a missed part, a stroke with `Shift` held erases a spill, and `Ctrl+Z` undoes a stroke.

<!-- GIF to add: smart-tool-correct.gif (Brush correction of the Smart Tool mask, undo and redo). -->

The tracing becomes pointing: two corners of a box and a few points, followed by a short cleanup with the Brush.

## Matching the device to the work

* **Box- and vertex-heavy projects** (detection boxes, polygons with many vertices): the mouse, which missed small targets less often than touch ([Sasangohar et al., 2009](https://www.yorku.ca/mack/hfes2009.html)) and led in dragging ([MacKenzie et al., 1991](https://www.yorku.ca/mack/CHI91.html)). In Supervisely: Bounding Box and Polygon, with the keyboard nudge for the last pixel.
* **Long outlines and mask cleanup**: a pen, faster than the mouse in tracing ([Zabramski, 2011](https://uu.diva-portal.org/smash/get/diva2%3A410059/FULLTEXT01.pdf)) and in heart wall segmentation ([Taslakian et al., 2018](https://doi.org/10.1007/s00330-018-5435-x)), with lower contour error in lesion outlines ([Chen et al., 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3046792/)). In Supervisely: Mask Pen strokes and the Brush, with tool keys mapped to pen buttons.
* **Large silhouettes**: touch, the fastest in shape tracing ([Zabramski, 2011](https://uu.diva-portal.org/smash/get/diva2%3A410059/FULLTEXT01.pdf)), though less accurate on small targets.
* **Limited desk space**: a trackball, which needs no room to move but ranked behind the mouse in pointing throughput ([MacKenzie et al., 2001](https://www.yorku.ca/mack/CHI01.htm)).
* **The Smart Tool** turns tracing into pointing, so the device matters less: a box and a few points, then a correction.

Next steps: team labeling with [Labeling Jobs](../../labeling/jobs/README.md), [export](../../data-organization/import/export/export.md) of the labeled project, and model training on the [Experiments](../../neural-networks/training/experiments.md) page.
