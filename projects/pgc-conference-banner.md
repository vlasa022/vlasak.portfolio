---
title: "Polar Geospatial Center: Conference Banner Design"
subtitle: "3D Terrain Visualization & Cartographic Design"
layout: project
hide: true
---
<!-- Column style layout designed with Gemini coding support -->
<div style="display: flex; flex-wrap: wrap; gap: 2.5em; align-items: flex-start; margin-top: 1.5em;">

  <!-- Left Column: Conference Banner Photo -->
  <div style="flex: 1 1 320px; max-width: 420px;">
    <a href="{{ 'assets/images/final_banner_reduced_size.jpg' | relative_url }}" target="_blank">
      <img src="{{ 'assets/images/final_banner_reduced_size.jpg' | relative_url }}" alt="Polar Geospatial Center Conference Banner Design featuring the Sentinel Range in the Ellsworth Mountains" style="width: 100%; height: auto; border-radius: 6px; box-shadow: 0 4px 14px rgba(0, 0, 0, 0.15); display: block;" />
    </a>
    <p style="font-size: 0.8em; color: #777; text-align: center; margin-top: 0.6em;">Click banner to view full resolution</p>
  </div>

  <!-- Right Column: Project Details -->
  <div style="flex: 2 1 350px; font-size: 0.85em; line-height: 1.55;">
    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Project Overview</h3>
    <p style="margin-bottom: 1.1em;">Designed a large-format vertical conference banner (approximately 81" &times; 33") for the Polar Geospatial Center (PGC) to showcase the variety of Arctic and Antarctic data PGC makes publicly available, including historic aerial photography, high-resolution DEMs, and a robust map library. Following PGC's visual style guidelines, the layout combines cohesive colors and clean typography with high-resolution imagery to engage conference attendees from a distance while highlighting PGC's dedication to supporting scientific research and discovery.</p>

    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Spatial and Cartographic Techniques and Skills Implemented:</h3>
    <ul style="margin-bottom: 1.1em; padding-left: 1.2em;">
      <li style="margin-bottom: 0.45em;"><strong>3D Terrain & Georeferencing:</strong> Georeferenced historical aerial photography over a section of the Sentinel Range in the Ellsworth Mountains, Antarctica. Used publicly available PGC DEM data to customize a sky-model hillshade to render soft, realistic lighting across the upper terrain to highlight the region's dramatic alpine surface. Built an oblique 3D scene in ArcGIS Pro to achieve the proper perspective.</li>
      <li style="margin-bottom: 0.45em;"><strong>Orientation & Re-Projection:</strong> Configured customized coordinate projection parameters in ArcGIS Pro to achieve the exact visual orientation and perspective required for the vertical banner layout. Reprojected and cropped the underlying DEM raster to match the aerial imagery extent at the new, rotated projection to eliminate jagged, pixelated edges in the final product.</li>
      <li style="margin-bottom: 0.45em;"><strong>Custom Map Layout:</strong> Although the PGC Map Catalog hosts many maps, there were no georeferenced maps at the proper scale for this specific project. As a result, a custom map was created to represent the public PGC Map Catalog and private map-making services PGC provides to it's user community.</li>
      <li style="margin-bottom: 0.45em;"><strong>Public Domain Imagery Selection:</strong> Curated public-use background photography from the archived U.S. Antarctic Program (USAP) Photo Library alongside on-ice photos captured by deployed PGC personnel.</li>
      <li style="margin-bottom: 0.2em;"><strong>Large-Format Printing Requirements:</strong> Verified that all map and photographic assets equal or exceed 300 DPI for the full 81" &times; 33" print scale to ensure crisp linework, legibility, and zero pixelation.</li>
    </ul>

    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Tools & Data Sources</h3>
    <p style="margin-bottom: 0;"><strong>Software:</strong> ArcGIS Pro (Georeferencing, 3D Scene &amp; Layout), Adobe Creative Suite<br>
    <strong>Data & Imagery:</strong> PGC Aerial Photography Records, PGC Reference Elevation Model of Antarctica (REMA), Archived USAP Photo Library, PGC Field Deployment Photography</p>
  </div>

</div>
