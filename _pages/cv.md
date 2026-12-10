---
layout: cv
permalink: /cv/
title: CV
nav: true
nav_order: 5
cv_pdf: /assets/pdf/example_pdf.pdf # you can also use external links here
cv_format: rendercv # options: rendercv, jsonresume
description: This is a description of the page. You can modify it in '_pages/cv.md'. You can also change or remove the top pdf download button.
toc:
  sidebar: left
---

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