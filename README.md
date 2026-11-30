<div align="center">
<h1>✂️ PDF TOC Splitter 📚</h1>

<p>
A cute, modern, privacy-first, 100% client-side web app to split PDFs by their Adobe Acrobat-compatible Table of Contents (bookmarks) into chapters or subchapters, with live depth preview and one-click ZIP export using sanitized, sequentially ordered filenames—without any server uploads.
</p>

<div align="center">
  <a href="http://paypal.me/R0mb0">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github.com/R0mb0/Support_the_dev_badge/blob/main/Badge/SVG/Support_the_dev_badge_Dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://github.com/R0mb0/Support_the_dev_badge/blob/main/Badge/SVG/Support_the_dev_badge_Light.svg">
      <img alt="Saved you time? Support the dev" src="https://github.com/R0mb0/Support_the_dev_badge/blob/main/Badge/SVG/Support_the_dev_badge_Default.svg">
    </picture>
  </a>
</div>

---

[![Codacy Badge](https://app.codacy.com/project/badge/Grade/a0e3f0e2071b451298223351b8c9d22d)](https://app.codacy.com/gh/R0mb0/Pdf_toc_splitter/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade)
[![pages-build-deployment](https://github.com/R0mb0/Pdf_toc_splitter/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/R0mb0/Pdf_toc_splitter/actions/workflows/pages/pages-build-deployment)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/R0mb0/Pdf_toc_splitter)
[![Open Source Love svg3](https://badges.frapsoft.com/os/v3/open-source.svg?v=103)](https://github.com/R0mb0/Pdf_toc_splitter)
[![MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/license/mit)
[![Donate](https://img.shields.io/badge/PayPal-Donate%20to%20Author-blue.svg)](http://paypal.me/R0mb0)

<h2><a href="https://r0mb0.github.io/Pdf_toc_splitter/">👉 Click here to test the app! 👈</a></h2>

[![01.png](https://github.com/R0mb0/Pdf_toc_splitter/blob/main/Readme_imgs/01.png)](https://r0mb0.github.io/Pdf_toc_splitter/)
[![02.png](https://github.com/R0mb0/Pdf_toc_splitter/blob/main/Readme_imgs/02.png)](https://r0mb0.github.io/Pdf_toc_splitter/)
[![03.png](https://github.com/R0mb0/Pdf_toc_splitter/blob/main/Readme_imgs/03.png)](https://r0mb0.github.io/Pdf_toc_splitter/)

</div>

<hr>

<h2>🚀 Features</h2>
<ul>
<li><strong>100% Local Processing</strong>: Bookmark extraction, PDF splitting, and ZIP packaging run entirely inside your browser. Your documents never leave your device!</li>
<li><strong>Adobe Acrobat Standard TOC Support</strong>: Powered by <code>pdf.js</code> and <code>pdf-lib</code>, reads standard PDF <code>/Outlines</code> (bookmarks) directly from text-based PDFs to map out the exact structure of your book.</li>
<li><strong>Customizable Split Depth</strong>: Choose exactly how deep to split your document—from top-level chapters only down to nested subchapters and sections—plus an option to include or exclude the <em>Front Matter</em>.</li>
<li><strong>Live Split Preview &amp; Re-Processing</strong>: Preview the resulting chapter list and page ranges before splitting. Want a different depth? Adjust the settings and re-process as many times as you like—the output list updates instantly.</li>
<li><strong>Smart Filenames &amp; One-Click ZIP Export</strong>: Download individual chapter PDFs, preview them in-browser, or export everything in a single <code>.zip</code> archive via <code>JSZip</code>. Every filename is automatically sanitized (removing special characters and line breaks) and sequentially numbered (<code>01_...</code>, <code>02_...</code>) to preserve the original book order.</li>
<li><strong>Cute 3D Tactile UI &amp; Fully Responsive</strong>: Designed with modern rounded claymorphism cards, tactile 3D buttons, and smooth animations that adapt seamlessly to both desktop and mobile screens.</li>
<li><strong>Automatic &amp; Manual Theme Switching</strong>: Follows your system's Light/Dark preference automatically, while letting you toggle themes manually anytime (saved via <code>localStorage</code>).</li>
<li><strong>One-Click Reset</strong>: Instantly clear the current document and generated outputs to return to the clean starting state.</li>
</ul>

<h2>🛠️ How it works</h2>
<ol>
<li>Drag and drop a <strong>PDF with an embedded Table of Contents</strong> onto the upload area, or click it to browse from your device.</li>
<li>Review the detected bookmark hierarchy and select your desired <strong>Split Depth</strong> (e.g., Chapters only, or Chapters + Subchapters).</li>
<li>Click the <strong>Split PDF</strong> button to generate all individual chapter PDFs right in your browser.</li>
<li>Inspect the generated files at the bottom of the page—if the split isn't quite right, change the depth level and run it again to update the results.</li>
<li>Download individual chapters or click <strong>Download All (ZIP)</strong> to save the complete, ordered archive. Hit <strong>Reset</strong> whenever you're ready to process a new book.</li>
</ol>

<h2>🏆 What makes it special?</h2>
<ul>
<li><strong>Zero-Backend, Single-File Architecture</strong>: Pure HTML, CSS, and JavaScript powered by <code>pdf.js</code>, <code>pdf-lib</code>, and <code>JSZip</code>—no installers, no cloud servers, and no upload size limits.</li>
<li><strong>Clean, Ordered Output</strong>: No more messy filenames or scrambled chapters—sanitized titles and incremental prefixes keep your split library neatly organized out of the box.</li>
</ul>

<h2>💡 Why use this tool?</h2>
<ul>
<li><strong>Absolute Privacy</strong>: Textbooks, manuals, research papers, and personal eBooks stay strictly on your machine with zero network transmission.</li>
<li><strong>Fast &amp; Frictionless</strong>: Ideal for students, readers, and professionals who need to break large PDFs into manageable chapters for tablets, e-readers, or study notes without bloated desktop software.</li>
</ul>

<h2>⚡ Getting Started</h2>

<h3>Online</h3>
<p>Simply visit the <a href="https://r0mb0.github.io/Pdf_toc_splitter/">Live Demo hosted on GitHub Pages</a>.</p>

<h3>Local Installation</h3>
<p>Running this tool locally is quick and easy:</p>
<ol>
<li><strong>Clone this repository</strong> or download <code>index.html</code>.</li>
<li><em>(Optional, for 100% offline use)</em> Download <code>pdf.min.js</code>, <code>pdf.worker.min.js</code>, <code>pdf-lib.min.js</code>, and <code>jszip.min.js</code> into a local <code>libs/</code> folder and update the script paths and <code>workerSrc</code> in <code>index.html</code>.</li>
<li>Serve the folder over <code>localhost</code> using a local web server (such as VS Code's <strong>Live Server</strong> or <code>python3 -m http.server 8000</code>)—recommended by modern browsers to load the PDF.js Web Worker cleanly without CORS restrictions.</li>
<li>Open the local URL in your browser and start splitting your PDFs!</li>
</ol>

<a href="https://github.com/R0mb0/Crafted_with_AI">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://github.com/R0mb0/Crafted_with_AI/blob/main/Badge/SVG/CraftedWithAIDark.svg">
<source media="(prefers-color-scheme: light)" srcset="https://github.com/R0mb0/Crafted_with_AI/blob/main/Badge/SVG/NotMadeByAILight.svg">
<img alt="Crafted with AI" src="https://github.com/R0mb0/Crafted_with_AI/blob/main/Badge/SVG/NotMadeByAIDefault.svg">
</picture>
</a>
