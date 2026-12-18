---
title: "Indoor GIS: 360 Imagery Viewer"
subtitle: "Asset Management and Workflow Design"
layout: project
hide: true
---

<!-- Single-column layout: Full-width hero image above project details -->
<div style="margin-top: 1.5em;">

  <!-- Top Section: Full-Width Application Screenshot -->
  <div style="width: 100%; margin-bottom: 2em;">
    <a href="{{ 'assets/images/GIS8501_FloorAware360Imagery.png' | relative_url }}" target="_blank">
      <img src="{{ 'assets/images/GIS8501_FloorAware360Imagery.png' | relative_url }}" alt="360 Indoor Imagery Experience Builder Application" style="width: 100%; height: auto; border-radius: 6px; box-shadow: 0 4px 14px rgba(0, 0, 0, 0.15); display: block;" />
    </a>
    <p style="font-size: 0.8em; color: #777; text-align: center; margin-top: 0.6em;">Click image to view full resolution</p>
  </div>

  <!-- Bottom Section: Project Details -->
  <div style="font-size: 0.9em; line-height: 1.6;">
    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Project Overview:</h3>
    <p style="margin-bottom: 1.2em;">As part of GIS 8501 (GIS Project Management &amp; Professional Development), I worked on a five-person project team that partnered with the University of Minnesota U-Services GIS department to build a proof-of-concept indoor imagery viewer web application for the Humphrey School of Public Affairs. Designed for facilities and campus space management professionals, the tool combines a floor-aware web map with an interactive oriented 360 imagery pane so specialized staff can view building floor plans, locate photo capture points, and rotate selected imagery for clearer inspection.</p>

    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Techniques &amp; Skills Implemented:</h3>
    <ul style="margin-bottom: 1.2em; padding-left: 1.2em;">
      <li style="margin-bottom: 0.5em;"><strong>Project Management &amp; Team Leadership:</strong> Assumed the role of project manager for our five-member team—leading weekly team meetings, maintaining action-item checklists, and delegating tasks to ensure our final deliverable was completed properly and on schedule.</li>
      <li style="margin-bottom: 0.5em;"><strong>Stakeholder Outreach &amp; Access Coordination:</strong> Proactively contacted multiple university departments occupying private office spaces within Humphrey to coordinate entry permissions, ensuring the team collected comprehensive indoor imagery coverage for U Services.</li>
      <li style="margin-bottom: 0.5em;"><strong>Geodatabase Management:</strong> Served as the primary geodatabase manager, structuring spatial datasets, domains, and floor-aware attributes to maintain clean data integrity from field capture through web deployment.</li>
      <li style="margin-bottom: 0.5em;"><strong>Field Data Collection:</strong> Configured a web map accessible and editable via ArcGIS Field Maps so the team could efficiently capture imagery, record accurate positional information, and standardize attribute fields across a multi-level campus building.</li>
      <li style="margin-bottom: 0.5em;"><strong>Oriented Imagery Migration &amp; Consolidation:</strong> Organized and executed the data migration and consolidation pipeline, converting raw Field Maps point layers into a single unified Oriented Imagery layer capable of supporting directional viewing and viewshed rotation in the web map.</li>
      <li style="margin-bottom: 0.5em;"><strong>Cartographic Design &amp; Symbology:</strong> Designed a clear, decipherable indoor web map featuring room unit labels and unique value classifications based on room usage-type so facilities staff can quickly orient themselves in the space.</li>
      <li style="margin-bottom: 0.5em;"><strong>Spatial Context Enhancements:</strong> Proposed and implemented polygon overlays with attribute notes to flag inaccessible or restricted areas directly on the floor plan, giving reviewers immediate operational context alongside the imagery.</li>
      <li style="margin-bottom: 0.5em;"><strong>Workflow Documentation:</strong> Authored a comprehensive start-to-end workflow document detailing project setup, field data collection, geodatabase management, layer migration, imagery attachment, QA/QC, and publishing procedures to support future replication and building expansion by U Services.</li>
    </ul>

    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Tools &amp; Data Sources:</h3>
    <p style="margin-bottom: 1.2em;"><strong>Software:</strong> ArcGIS Pro, ArcGIS Field Maps, ArcGIS Online, ArcGIS Experience Builder<br>
    <strong>Hardware:</strong> Insta360 X4 Camera<br>
    <strong>Data &amp; Imagery:</strong> University of Minnesota U Services — campus floor plan data, team-collected indoor imagery</p>

    <p style="font-size: 0.85em; color: #666; font-style: italic; border-top: 1px solid #e0e0e0; padding-top: 0.8em; margin-bottom: 0;">
      <strong>Note on Data Sensitivity &amp; Access:</strong> Because campus floor plans and interior facility layouts contain sensitive institutional information, the underlying geodatabase, web map, and interactive application remain private property of the University of Minnesota and are not publicly accessible. Written approval was granted by U Services GIS to share a representative screenshot of the viewer interface for portfolio purposes.
    </p>
  </div>

</div>
