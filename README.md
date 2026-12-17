# Thorax · Surgical education

An interactive 3D teaching app for thoracic surgery anatomy and procedures. The whole app is a single HTML file that runs in the browser, with no install, no server and no network requests.

> Educational prototype. The content has not been clinically reviewed and every case is fictional. It is not meant for patient care or clinical decision making.

## What's inside

Explore a 3D model of the chest and toggle anatomy layers such as the lobes, bronchopulmonary segments, pulmonary arteries and veins, the aorta and its branches, the thoracic duct, the ribs and the chest wall muscles. Structures can be searched, isolated and viewed from saved camera positions.

Scroll through a real CT scan in the CT workstation with a matched segmentation overlay, or switch to direct volume rendering.

Work through guided simulations of a right upper lobectomy, a wedge resection, a thymectomy and a giant paraesophageal hernia repair. Each one steps through the operative phases, highlights the structures at risk and lets you compare the anatomy before and after.

Compare resection extents across a wedge, a segmentectomy and a lobectomy, and look at anatomical variations such as an aberrant right subclavian artery, an accessory pulmonary vein and a duplicated thoracic duct.

Review complications including anastomotic leak, gastric conduit ischemia, bronchial fistula, hemothorax and hernia recurrence, each tied to the anatomy involved.

Test yourself with fictional clinical cases and attending-style questions. A five-minute briefing mode, learning levels and progress tracking with review reminders support studying over time.

## Getting started

Download `Thorax.html` and open it in a recent desktop browser with WebGL support. The CT data, 3D models and fonts are all embedded in the file, so it works offline too. The file is about 26 MB, so the first load can take a few seconds.

## Built with

React, three.js, Lucide icons and the Inter typeface.

## Data and attribution

The 3D anatomy is adapted from [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html), © The Database Center for Life Science, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Mesh groups were simplified and transformed.

The CT scan and segmentation are case s0392 from [TotalSegmentator v2.0.1](https://doi.org/10.5281/zenodo.10047292) (Jakob Wasserthal, University Hospital Basel, 2023), obtained through the [TotalSegmentator-CT-Lite](https://huggingface.co/datasets/YongchengYAO/TotalSegmentator-CT-Lite) dataset by YongchengYAO and licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The CT and segmentation were cropped, and surface models were extracted with marching cubes, then smoothed and simplified.

Wasserthal J, et al. TotalSegmentator: Robust Segmentation of 104 Anatomic Structures in CT Images. Radiology: Artificial Intelligence. 2023. https://doi.org/10.1148/ryai.230024

Neither source endorses this project. The app includes a full asset register listing every source and change, along with the clinical guidelines and studies it cites.
