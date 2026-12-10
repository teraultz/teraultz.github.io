---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
cv_pdf: /assets/pdf/example_pdf.pdf
description: You can download my CV below.
---

<p>
  <a href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener noreferrer" class="btn btn-sm z-depth-0" role="button">
    <i class="fa-solid fa-file-pdf"></i> Download PDF
  </a>
</p>

<div class="cv-pdf-preview mb-4">
  <object
    data="{{ page.cv_pdf | relative_url }}#view=FitH"
    type="application/pdf"
    width="100%"
    style="height: 85vh; border: 1px solid var(--global-divider-color); border-radius: 6px;"
  >
    <p>
      Your browser can't display PDFs inline.
      <a href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener noreferrer">Open the CV (PDF)</a>.
    </p>
  </object>
</div>