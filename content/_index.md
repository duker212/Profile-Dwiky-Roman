+++
title = "Beranda"
+++

<img src="https://drive.google.com/thumbnail?id=1pwDbHUCQr9dttBnR8qRvOC2j2HeM8F5i&sz=w1200" alt="Sampul Dwiky Roman" class="cover-photo">

**Data & GIS Analyst | Remote Sensing, WebGIS & Automation**

Mengubah data geospasial dan analitik menjadi *insight* visual serta solusi berbasis peta yang interaktif.

### Pilih Kategori Portofolio
* **[GIS & Pemetaan](https://duker212.github.io/Profile-Dwiky-Roman/portofolio/gis-pemetaan/)** — Peta tematik (JPG) dan video demonstrasi WebGIS & analisis spasial.
* **[Data Science & Statistik](https://duker212.github.io/Profile-Dwiky-Roman/portofolio/data-science/)** — Eksperimen Google Colab, Google Apps Script, dan otomatisasi Google Spreadsheet.
* **[Sertifikat](https://duker212.github.io/Profile-Dwiky-Roman/sertifikat/)** — Kumpulan sertifikat pelatihan, bahasa, dan workshop.

### Pengalaman Magang (PPIT BIG)
Pernah melaksanakan **Praktik Kerja Lapangan (PKL) / Magang** di **Pusat Pemetaan dan Integrasi Tematik (PPIT), Badan Informasi Geospasial (BIG)** pada **29 Januari 2024 s.d. 24 Mei 2024** (durasi 4 bulan) dengan fokus pada pemetaan mangrove, pengolahan data geospasial, dan validasi lapangan.

<div class="video-container">
  <iframe src="https://drive.google.com/file/d/1hQ_HyrqSCsUYkMzrD10y0_ESFhcEblTO/preview" allowfullscreen></iframe>
</div>

* [Buka Surat Keterangan PKL PPIT BIG di Tab Baru (PDF)](https://drive.google.com/file/d/1hQ_HyrqSCsUYkMzrD10y0_ESFhcEblTO/view?usp=drivesdk)

### Pratinjau Portofolio (PDF)

<div class="pdf-slider">
  <div class="pdf-controls">
    <button id="prev-page" type="button">&larr; Sebelumnya</button>
    <span id="page-info">Halaman <span id="page-num">1</span> / <span id="page-count">-</span></span>
    <button id="next-page" type="button">Berikutnya &rarr;</button>
  </div>
  <canvas id="pdf-render"></canvas>
</div>

* [Unduh / Buka Portofolio di Tab Baru (PDF)](https://drive.google.com/file/d/1hNwomg7Zm5X0HbeWwVfb4HSJKks627dp/view)

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script>
  const url = "https://drive.google.com/uc?export=download&id=1hNwomg7Zm5X0HbeWwVfb4HSJKks627dp";
  pdfjsLib.GlobalWorkerOptions.workerSrc = "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

  let pdfDoc = null, pageNum = 1, pageRendering = false, pageNumPending = null;
  const canvas = document.getElementById("pdf-render");
  const ctx = canvas.getContext("2d");

  function renderPage(num) {
    pageRendering = true;
    pdfDoc.getPage(num).then(page => {
      const viewport = page.getViewport({ scale: 1.5 });
      canvas.height = viewport.height;
      canvas.width = viewport.width;
      const renderTask = page.render({ canvasContext: ctx, viewport: viewport });
      renderTask.promise.then(() => {
        pageRendering = false;
        if (pageNumPending !== null) {
          renderPage(pageNumPending);
          pageNumPending = null;
        }
      });
    });
    document.getElementById("page-num").textContent = num;
  }

  function queueRenderPage(num) {
    if (pageRendering) pageNumPending = num;
    else renderPage(num);
  }

  document.getElementById("prev-page").addEventListener("click", () => {
    if (pageNum <= 1) return;
    pageNum--;
    queueRenderPage(pageNum);
  });

  document.getElementById("next-page").addEventListener("click", () => {
    if (pageNum >= pdfDoc.numPages) return;
    pageNum++;
    queueRenderPage(pageNum);
  });

  pdfjsLib.getDocument(url).promise.then(pdfDoc_ => {
    pdfDoc = pdfDoc_;
    document.getElementById("page-count").textContent = pdfDoc.numPages;
    renderPage(pageNum);
  });
</script>


### Fokus Utama
* **Geospatial & Remote Sensing:** QGIS, ArcGIS, Google Earth Engine (GEE), Sentinel-2, *Random Forest*, qgis2web, WebGIS.
* **Data Analytics & Automation:** Python (GeoPandas, Pandas, NumPy, Matplotlib), R Studio, SPSS, Microsoft Excel & Power BI, Google Apps Script, AppSheet.
* **Lainnya:** Analisis laporan keuangan emiten/ESG & pemetaan tematik pertambangan serta perkebunan.

### Tautan & Portofolio
* **WebGIS Demo:** [Peta Pabrik Kelapa Sawit](https://duker212.github.io/Pabrik-Kelapa-Sawit-/)
* **GitHub:** [github.com/duker212](https://github.com/duker212)
* **LinkedIn:** [linkedin.com/in/dwiky-roman-31433018b](https://www.linkedin.com/in/dwiky-roman-31433018b/)
