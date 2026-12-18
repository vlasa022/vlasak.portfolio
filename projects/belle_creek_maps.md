---
title: "Archaeological Remote Sensing & NRHP Nomination Maps"
subtitle: "Geophysical Survey & Mapping Cultural Resources - Bell Creek Site Complex"
layout: project
hide: true
---
<!-- Used gemini to help write the code for the photo slidedeck -->
<!-- Single-column layout: Interactive photo slideshow deck above project details -->
<div style="margin-top: 1.5em;">

  <!-- Top Section: Interactive Photo Slideshow Deck -->
  <div id="field-school-carousel" tabindex="0" aria-label="Project photo slideshow" style="position: relative; width: 75%; max-width: 100%; margin: 0 auto 2em auto; outline: none;">
    
    <!-- Slides Container -->
    <div style="position: relative; overflow: hidden; border-radius: 6px; box-shadow: 0 4px 14px rgba(0, 0, 0, 0.15); background: #1e1e1e;">
      
      <!-- Slide 1 (Replace src and alt with your actual photos) -->
      <div class="carousel-slide" style="display: block;">
        <img src="{{ 'assets/images/BelleCreekDig.JPG' | relative_url }}" alt="Students digging excavation units at the Belle Creek site complex" style="width: 100%; height: auto; display: block;" />
        <p style="margin: 0; padding: 0.65em 1em; background: rgba(0, 0, 0, 0.72); color: #f1f1f1; font-size: 0.8em; text-align: center;">
          Slide 1: Archaeological fieldwork at the Belle Creek Site Complex during the Summer 2024 field season. Digging excavation units.
        </p>
      </div>

      <!-- Slide 2 -->
      <div class="carousel-slide" style="display: none;">
        <img src="{{ 'assets/images/BelleCreekElectromagneticResist.JPG' | relative_url }}" alt="Electromagnetic resistivity equipment" style="width: 100%; height: auto; display: block;" />
        <p style="margin: 0; padding: 0.65em 1em; background: rgba(0, 0, 0, 0.72); color: #f1f1f1; font-size: 0.8em; text-align: center;">
          Slide 2: Setting up electromagnetic resistivity survey equipment.
        </p>
      </div>

      <!-- Slide 3 -->
      <div class="carousel-slide" style="display: none;">
        <img src="{{ 'assets/images/BelleCreek_XUs.HEIC' | relative_url }}" alt="Belle Creek open excavation units" style="width: 100%; height: auto; display: block;" />
        <p style="margin: 0; padding: 0.65em 1em; background: rgba(0, 0, 0, 0.72); color: #f1f1f1; font-size: 0.8em; text-align: center;">
          Slide 3: Open excavation units at the beginning of Summer 2024.
        </p>
      </div>

      <!-- Slide 4 -->
      <div class="carousel-slide" style="display: none;">
        <img src="{{ 'assets/images/BelleCreekThermalDrone.JPG' | relative_url }}" alt="Thermal drone operation" style="width: 100%; height: auto; display: block;" />
        <p style="margin: 0; padding: 0.65em 1em; background: rgba(0, 0, 0, 0.72); color: #f1f1f1; font-size: 0.8em; text-align: center;">
          Slide 3: Thermal drone organic material density feature spot identification and analysis. 
        </p>
      </div>

      <!-- Slide 5 -->
      <div class="carousel-slide" style="display: none;">
        <img src="{{ 'assets/images/BelleCreekBurin.JPG' | relative_url }}" alt="Lithic artifact: Burin" style="width: 100%; height: auto; display: block;" />
        <p style="margin: 0; padding: 0.65em 1em; background: rgba(0, 0, 0, 0.72); color: #f1f1f1; font-size: 0.8em; text-align: center;">
          Slide 3: Lithic artifact found at Belle Creek in Spring of 2024: burin. 
        </p>
      </div>

      <!-- Slide 6 -->
      <div class="carousel-slide" style="display: none;">
        <img src="{{ 'assets/images/BelleCreekDecoratedPottery.JPG' | relative_url }}" alt="Ceramic artifact: Decorated Pottery" style="width: 100%; height: auto; display: block;" />
        <p style="margin: 0; padding: 0.65em 1em; background: rgba(0, 0, 0, 0.72); color: #f1f1f1; font-size: 0.8em; text-align: center;">
          Slide 3: Ceramic artifact found at Belle Creek in Spring of 2024: decorated pottery sherd. 
        </p>
      </div>

      <!-- Previous / Next Arrow Buttons -->
      <button type="button" onclick="changeSlide(-1)" aria-label="Previous photo" style="position: absolute; top: 45%; left: 12px; transform: translateY(-50%); background: rgba(0, 0, 0, 0.55); color: #fff; border: none; border-radius: 50%; width: 38px; height: 38px; font-size: 1.1em; cursor: pointer; display: flex; align-items: center; justify-content: center;">&#10094;</button>
      <button type="button" onclick="changeSlide(1)" aria-label="Next photo" style="position: absolute; top: 45%; right: 12px; transform: translateY(-50%); background: rgba(0, 0, 0, 0.55); color: #fff; border: none; border-radius: 50%; width: 38px; height: 38px; font-size: 1.1em; cursor: pointer; display: flex; align-items: center; justify-content: center;">&#10095;</button>
    </div>

    <!-- Dot Indicators & Keyboard Hint -->
    <div style="text-align: center; margin-top: 0.7em;">
      <span class="carousel-dot" onclick="goToSlide(0)" style="display: inline-block; width: 9px; height: 9px; margin: 0 4px; background: #6f6962; border-radius: 50%; cursor: pointer;"></span>
      <span class="carousel-dot" onclick="goToSlide(1)" style="display: inline-block; width: 9px; height: 9px; margin: 0 4px; background: #ccc; border-radius: 50%; cursor: pointer;"></span>
      <span class="carousel-dot" onclick="goToSlide(2)" style="display: inline-block; width: 9px; height: 9px; margin: 0 4px; background: #ccc; border-radius: 50%; cursor: pointer;"></span>
      <p style="font-size: 0.78em; color: #777; margin-top: 0.35em; margin-bottom: 0;">Use arrows or &larr; / &rarr; keys to browse photos</p>
    </div>
  </div>

  <!-- Bottom Section: Project Details -->
  <div style="font-size: 0.9em; line-height: 1.6;">
    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Project Overview:</h3>
    <p style="margin-bottom: 1.2em;">In Summer 2024, I participated in an archaeological field school hosted by Minnesota State University, Mankato in partnership with the Prairie Island Indian Community—the Tribal landowners and descendant community—at the Bell Creek site complex. Pursuing a geospatial specialization within archaeology, I selected this field school specifically for the opportunity to work hands-on with newly grant-funded geophysical remote sensing equipment, including electromagnetic resistivity and magnetometry instruments. In the following spring of my senior year, I built upon this fieldwork for my undergraduate capstone project, preparing a formal National Register of Historic Places (NRHP) nomination package and supporting cartographic figures for the Bell Creek site complex.</p>

    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Techniques &amp; Skills Implemented:</h3>
    <ul style="margin-bottom: 1.2em; padding-left: 1.2em;">
      <li style="margin-bottom: 0.5em;"><strong>Near-Surface Geophysical Remote Sensing:</strong> Operated electromagnetic resistivity and magnetometry instrumentation alongside Tribal partners and academic researchers to non-invasively detect and map subsurface archaeological features across the survey area.</li>
      <li style="margin-bottom: 0.5em;"><strong>Tribal Collaboration &amp; Cultural Stewardship:</strong> Worked directly alongside members of the Prairie Island Indian Community on Tribally owned ancestral land, prioritizing non-destructive survey methods aligned with descendant community goals.</li>
      <li style="margin-bottom: 0.5em;"><strong>Archaeological Field Survey &amp; Spatial Recording:</strong> Established survey grids, recorded spatial control points, and documented surface and subsurface findings in accordance with Minnesota archaeological field standards.</li>
      <li style="margin-bottom: 0.5em;"><strong>NRHP Nomination Research &amp; Regulatory Documentation:</strong> Synthesized field survey results, geophysical interpretations, archival records, and historical context during my senior capstone to draft a National Register of Historic Places application for the Bell Creek site complex.</li>
      <li style="margin-bottom: 0.5em;"><strong>Regulatory Cartography &amp; Map Design:</strong> Produced publication-grade GIS maps illustrating survey boundaries, geophysical anomalies, and site context formatted to federal NRHP and Minnesota State Historic Preservation Office (MN SHPO) standards.</li>
    </ul>

    <h3 style="margin-bottom: 0.4em; font-size: 1.25em;">Tools &amp; Data Sources:</h3>
    <p style="margin-bottom: 1.2em;"><strong>Software:</strong> ArcGIS Pro, Geophysical Processing Software<br>
    <strong>Field Instrumentation:</strong> Electromagnetic Resistivity Meter, Magnetometer, Survey-Grade GPS<br>
    <strong>Data &amp; Archives:</strong> Prairie Island Indian Community &amp; MSU Mankato geophysical survey datasets, MN SHPO archaeological site records, historical archival documentation</p>

    <p style="font-size: 0.85em; color: #666; font-style: italic; border-top: 1px solid #e0e0e0; padding-top: 0.8em; margin-bottom: 0;">
      <strong>Note on Archaeological Site Confidentiality:</strong> To protect cultural resources from looting or disturbance—and because the National Register of Historic Places application has not yet been formally submitted or published through the Minnesota State Historic Preservation Office (MN SHPO)—all exact site coordinates, boundary maps, and sensitive locational data for the Bell Creek site complex remain confidential and are omitted from this portfolio.
    </p>
  </div>

</div>

<!-- Slideshow & Keyboard Arrow Navigation Script -->
<script>
  (function() {
    let currentSlide = 0;
    const slides = document.querySelectorAll('#field-school-carousel .carousel-slide');
    const dots = document.querySelectorAll('#field-school-carousel .carousel-dot');

    window.goToSlide = function(index) {
      if (!slides.length) return;
      currentSlide = (index + slides.length) % slides.length;
      slides.forEach((slide, i) => {
        slide.style.display = (i === currentSlide) ? 'block' : 'none';
      });
      dots.forEach((dot, i) => {
        dot.style.background = (i === currentSlide) ? '#6f6962' : '#ccc';
      });
    };

    window.changeSlide = function(step) {
      goToSlide(currentSlide + step);
    };

    document.addEventListener('keydown', function(e) {
      if (e.key === 'ArrowLeft') {
        changeSlide(-1);
      } else if (e.key === 'ArrowRight') {
        changeSlide(1);
      }
    });
  })();
</script>
