---
title: "Polar Geospatial Center: Conference Banner Design"
subtitle: "Cartographic and Visual Design"
layout: page
hide: true
---

<div style="display: flex; flex-wrap: wrap; gap: 2.5em; align-items: flex-start; margin-top: 1.5em;">

  <!-- Left Column: Conference Banner Photo -->
  <div style="flex: 1 1 320px; max-width: 420px;">
    <a href="{{ '/assets/images/final_print4_reduced_size.jpg' | relative_url }}" target="_blank">
      <img src="{{ '/assets/images/final_print4_reduced_size.jpg' | relative_url }}" alt="Polar Geospatial Center Conference Banner Design featuring the Sentinel Range in the Ellsworth Mountains" style="width: 100%; height: auto; border-radius: 6px; box-shadow: 0 4px 14px rgba(0, 0, 0, 0.15); display: block;" />
    </a>
    <p style="font-size: 0.8em; color: #777; text-align: center; margin-top: 0.6em;">Click banner to view full resolution</p>
  </div>

  <!-- Right Column: Project Details -->
  <div style="flex: 2 1 350px;">
    <h3>Project Overview</h3>
    <p>Designed a large-format vertical conference banner (approximately 81" &times; 33") for the Polar Geospatial Center (PGC) to showcase the variety Arctic and Antarctic data PGC makes publicly available, including historic aerial imagery, high-resolution DEMs, and a robust map library. Following PGC's visual style guidelines, the layout pairs soft, cohesive colors and clean, rounded typography with high-resolution imagery to engage conference attendees from a distance while highlighting PGC's dedication to supporting scientific research and discovery.</p>

    <h3>Cartographic &amp; 3D Visualization Workflow</h3>
    <ul>
      <li><strong>3D Terrain &amp; Georeferencing:</strong> Georeferenced historical aerial imagery records, hosted online by PGC, over a section of the Sentinel Range in the Ellsworth Mountains, Antarctica. Built an oblique 3D scene in ArcGIS Pro using sky-model hillshading to render soft, realistic diffuse lighting across the upper terrain and highlight the region's dramatic alpine relief.</li>
      <li><strong>Custom Projection &amp; Orientation:</strong> Configured customized coordinate projection parameters in ArcGIS Pro to achieve the exact visual orientation and perspective required for the vertical banner layout. Reprojected and cropped the underlying DEM raster to match the aerial imagery extent at the new, rotated projection to eliminate jagged, pixelated edges in the final product.</li>
      <li><strong>On-Ice Field Imagery:</strong> Curated public-use background photography from the U.S. Antarctic Program (USAP) Photo Library alongside field deployment photos captured by PGC personnel on the ice.</li>
      <li><strong>Large-Format Print Production:</strong> Verified and resampled all raster, map, and photographic assets to exceed 300 DPI at full 81" &times; 33" print scale to ensure crisp linework, legibility, and zero pixelation.</li>
    </ul>

    <h3>Tools &amp; Data Sources</h3>
    <p><strong>Software:</strong> ArcGIS Pro (Georeferencing, 3D Scene &amp; Layout), Adobe Creative Suite<br>
    <strong>Data &amp; Imagery:</strong> PGC Aerial Imagery Records, USAP Photo Library, PGC Field Deployment Photography</p>
  </div>

</div>
