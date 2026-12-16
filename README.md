# Spatial Data Science: Code-First Spatial Pipeline Automation

**Replacing repetitive desktop GIS mouse-clicking with automated, reproducible Python and AI-assisted pipelines.**

This repository houses the curriculum outlines, live demonstration scripts, prompt-engineering chains, and sample slide decks for the **Applied Spatial Data Science** training program—a modular, 3-tier learning pathway built for domain specialists, researchers, students, and engineering teams across agriculture, climate science, surveying, urban planning, logistics, and remote sensing.

## Why Code-First? (The Click-Count Reality)

Traditional desktop GIS tools excel at visual inspection, but they become an operational bottleneck whenever workflows repeat across regions or require last-minute revisions:

* **The Manual GUI Trap:** Filtering an all-India vector dataset for a single district, styling markers, configuring basemaps, framing the viewport, and exporting a shareable map takes roughly **8–12 mouse clicks per region**. Across dozens of districts, an analyst loses an entire workday—and any last-minute request to add a road layer or adjust symbology forces the entire manual cycle to repeat from scratch.

* **The Python Automation Payoff:** Changing a single parameter—or looping across a list of districts—regenerates interactive maps, computes bounding boxes dynamically, and outputs clean cartographic deliverables in seconds.

## Can Non-Programmers Build This in 30 Hours?

**Yes—because we do not teach rote API memorization.**

Modern spatial engineers do not memorize hundreds of method signatures across `fiona`, `folium`, `shapely`, or `geopandas`. Instead, trainees master three practical pillars:

1. **Core Python Fundamentals:** Variables, loops, conditionals, dictionaries, functions, and clean file I/O.

2. **Module Awareness:** Knowing *which* library solves *which* spatial problem (`fiona` for reading/writing vector records, `shapely` for geometric operations, `pyproj` for CRS transformations, `geopandas` for spatial tables, `rasterio` for satellite grids, and `folium` for interactive web maps).

3. **Prompt-Driven Development & Doc Verification:** Guiding AI tools step by step through a structured prompt chain, then reading official library documentation to verify parameters, axis orders, and edge cases.

Explore the [`prompts/`](./prompts) and [`scripts/`](./scripts) directories to trace the exact progression—from a two-line plain-English prompt to a complete, repeatable district-mapping script.

## The 3-Tier Curriculum Architecture (90 Hours Total)

Each tier is an intensive **30-hour hands-on module** that can be taken independently based on current skill level or completed sequentially from foundational scripting to planetary-scale GeoAI:

| Tier | Program Title | Duration | Core Stack & Focus | Detailed Syllabus | 
| ----- | ----- | ----- | ----- | ----- | 
| **Tier 1** | **Programmatic Spatial Foundations** | 30 Hours | `Python`, `NumPy`, `Pandas`, `Shapely`, `Fiona`, `Folium`, `Pyproj`, `GeoPandas`, `Cartopy`, `Rasterio, Geopy, ` | [View Tier 1 ToC](./curriculum/tier_1_programmatic_spatial_foundations.md) | 
| **Tier 2** | **Desktop & Spatial Engine Control** | 30 Hours | `QGIS`, `Python OOP`, `PyQGIS`, `GDAL/OGR`, `PostGIS / Spatial SQL`, `Leafmap`, `samgeo` | [View Tier 2 ToC](./curriculum/tier_2_desktop_and_spatial_engine_control.md) | 
| **Tier 3** | **Cloud-Native Spatial Engineering & Spatial AI** | 30 Hours | `STAC`, `GeoParquet`, `COGs / TiTiler`, `Xarray / Dask`, `GeoDjango`, `Google Earth Engine`, `Agentic Coding / Spatial RAG` | [View Tier 3 ToC](./curriculum/tier_3_cloud_native_spatial_engineering_and_spatial_ai.md) | 

## Program Highlights & Career Outcomes

* **End-to-End Capstone Project:** Automate a complete spatial vector and raster analysis pipeline from raw GPS/CSV tables and multi-band satellite imagery all the way to zonal statistics and publication-ready cartographic outputs.

* **GitHub Portfolio Development:** Graduate with a structured, public GitHub repository showcasing clean, reproducible Jupyter Notebooks, modular Python scripts, and documented spatial data pipelines ready to share with recruiters and research labs.

* **Multi-Source Spatial Data Acquisition:** Learn how to programmatically discover, fetch, clean, and fuse spatial datasets from diverse real-world sources—including tabular GPS logs (CSV/Excel), government and open vector portals (Shapefiles/GeoJSON), OpenStreetMap extracts, PostGIS spatial databases, and cloud-hosted satellite catalogs (Sentinel/Landsat via STAC and Google Earth Engine).

* **AI-Assisted Prototyping Without Lock-In:** Use AI coding assistants as productivity multipliers while retaining first-principles control over Coordinate Reference Systems (CRS), spatial indexing, and data validation.

## Repository Structure

```
├── README.md                                              # Program overview, philosophy, and quickstart guide
├── curriculum/
│   ├── tier_1_programmatic_spatial_foundations.md         # Tier 1 syllabus (30 Hours)
│   ├── tier_2_desktop_and_spatial_engine_control.md       # Tier 2 syllabus (30 Hours)
│   └── tier_3_high_performance_gis_and_spatial_ai.md      # Tier 3 syllabus (30 Hours)
├── scripts/
│   └── generate_district_map.py                           # Fiona + Folium automation demo (single & batch runs)
├── prompts/
│   ├── 01_initial_map.md                                  # Seed prompt: plotting India dataset on Folium
│   ├── 02_filter_region.md                                # Narrowing scope to a specific district/city
│   └── 03_layers_and_polish.md                            # Adding Esri basemaps, LayerControl, and dynamic fit_bounds
└── slides/
    └── sample_deck.pdf                                    # Sample slides illustrating the code-first pedagogy

```

## Quickstart: Running the Spatial Automation Demo

### 1. Install Dependencies

```
pip install fiona folium

```

### 2. Prepare Local Vector Data

Place your vector shapefile (e.g., `education_facilities_points.shp` along with its `.shx`, `.dbf`, and `.prj` sidecar files in `EPSG:4326`) inside a local `india_edu_facilities/` folder. *(Raw shapefiles and large rasters are excluded via `.gitignore`.)*

### 3. Execute the Pipeline

Set your target region (`addr_city` or district filter) inside `scripts/generate_district_map.py` and run:

```
python scripts/generate_district_map.py

```

The script filters features programmatically, computes the exact geographic bounding box, adds toggleable Esri Light Gray and World Street layers, and exports a standalone interactive HTML map (`education_facilities_pune.html`).

## About the Instructor

**Santanu** — Training Strategist & Data Science Consultant

* **25+ Years of Experience** spanning Python, Data Science, Machine Learning, Statistical Computing, Linux/Systems Programming, and Functional Programming (Haskell).

* **10,000+ Professionals Trained** across 100+ organizations, including corporate enablement batches for **TomTom** (Python/GIS spatial workflow automation), **Brose Automotive** (AI-assisted Python prototyping), and **G10X / H-E-B** (building a production Haskell engineering team).

* Open-source advocate and curriculum architect focused on empowering domain specialists with first-principles computational skills since 2002.

## Inquiries & Licensing

The curriculum outlines, demonstration scripts, prompt chains, and sample slides in this repository are shared for educational evaluation and workshop reference. For university workshops, startup bootcamps, or customized corporate training batches, feel free to connect via LinkedIn or open an issue in this repository.
This is not an indication that the programmes are theoretical. In these courses, the code is developed and modified progressively during delivery and is closely integrated with the discussion, examples and questions that arise in the classroom. A single notebook may therefore span multiple concepts, return to earlier code, or evolve while introducing a later topic. The relationship between the presentation material and the working code is consequently part of the instructional process rather than a fixed collection of independent artefacts. 

The repository is intended to document the **scope, philosophy and evolution of the programmes**, while the complete instructional and hands-on material forms part of the professional training engagement. 
