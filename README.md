# RapidPipeline-Vehicle-Workflow-Files

## Introduction

Sample files for the tutorial [From CAD Assembly to Digital Twin: A Complete Vehicle Workflow](https://docs.rapidpipeline.com/docs/vehicleWorkflow/twin-studio-vehicle-workflow), which walks through the complete [RapidPipeline Twin Studio](https://docs.rapidpipeline.com/docs/componentDocs/integrations/twin-studio-setup) workflow – from a complex sportbike CAD assembly to a render-ready and real-time-ready digital twin.

## Purpose

This repository provides the source CAD assembly as well as the intermediate result of each tutorial chapter as a USD file. This way, you can follow the tutorial from the very beginning, or jump directly into any chapter without having to repeat the previous steps.

![screenshot](04_Rendering/screenshot/Sportbike_Colors-random_chapter4.png)
*Final rendering of the fully materialized sportbike model*

## License

These sample files are exclusively available for use with RapidPipeline tutorials and RapidPipeline showcases. Any further use (including, but not limited to commercial use, modifications, training, and other use cases than the aforementioned ones) requires a separate license from DGG, and from the creator of the original CAD model.

## Overview

| Step | Preview | Files | Content |
|---------|-------------|-------------|-------------|
| [00_CAD-Source](00_CAD-Source/README.md) | [<img src="00_CAD-Source/screenshot/Sportbike_Colors-random.png" width="200">](00_CAD-Source/README.md) | [Sportbike_Colors-random.zip](00_CAD-Source/Sportbike_Colors-random.zip) (.3dm)<br>[Sportbike_Colors-random_isolated.zip](00_CAD-Source/Sportbike_Colors-random_isolated.zip) (.3dm) | Original sportbike CAD assembly, the starting point of the tutorial. The isolated version contains only a subset of the parts. |
| [01_CAD-Import-Tessellation](01_CAD-Import-Tessellation/README.md) | [<img src="01_CAD-Import-Tessellation/screenshot/Sportbike_Colors-random_chapter1.png" width="200">](01_CAD-Import-Tessellation/README.md) | [Sportbike_Colors-random_chapter1.zip](01_CAD-Import-Tessellation/Sportbike_Colors-random_chapter1.zip) (.usd) | Result of [Chapter 1: CAD Import & Tessellation](https://docs.rapidpipeline.com/docs/vehicleWorkflow/twin-studio-vehicle-workflow#chapter-1-cad-import--tessellation) – the imported and selectively re-tessellated model. |
| [02_Clean-up-Data-Preparation](02_Clean-up-Data-Preparation/README.md) | [<img src="02_Clean-up-Data-Preparation/screenshot/Sportbike_Colors-random_chapter2.png" width="200">](02_Clean-up-Data-Preparation/README.md) | [Sportbike_Colors-random_chapter2.zip](02_Clean-up-Data-Preparation/Sportbike_Colors-random_chapter2.zip) (.usd) | Result of [Chapter 2: Clean-up and Data Preparation](https://docs.rapidpipeline.com/docs/vehicleWorkflow/twin-studio-vehicle-workflow#chapter-2-clean-up-and-data-preparation) – renamed, instanced and merged parts, with invisible parts removed. |
| [03_UVs-Materials](03_UVs-Materials/README.md) | [<img src="03_UVs-Materials/screenshot/Sportbike_Colors-random_chapter3.png" width="200">](03_UVs-Materials/README.md) | [Sportbike_Colors-random_chapter3.zip](03_UVs-Materials/Sportbike_Colors-random_chapter3.zip) (.usd) | Result of [Chapter 3: UVs and Materials](https://docs.rapidpipeline.com/docs/vehicleWorkflow/twin-studio-vehicle-workflow#chapter-3-uvs-and-materials) – the fully materialized model with projection mapping UVs. |
| [04_Rendering](04_Rendering/README.md) | [<img src="04_Rendering/screenshot/Sportbike_Colors-random_chapter4.png" width="200">](04_Rendering/README.md) | – | Final rendering from [Chapter 4: Rendering](https://docs.rapidpipeline.com/docs/vehicleWorkflow/twin-studio-vehicle-workflow#chapter-4-rendering). |

The rules files, Python scripts and the custom material library used in the tutorial can be downloaded directly from the respective tutorial chapters.

## Credits

**Original CAD model:** &copy; Adi Pandžić, Ph.D. – Mechanical Engineer, Product Designer and Assistant Professor at the University of Sarajevo, Faculty of Mechanical Engineering ([LinkedIn](https://www.linkedin.com/in/adi-pax-pandzic/))

**Edits & processing (chapter files, renderings):** &copy; [DGG](https://rapidpipeline.com/en/imprint/) – [DGG Privacy Policy](https://rapidpipeline.com/en/privacy-policy/)
