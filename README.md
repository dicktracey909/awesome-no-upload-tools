# Awesome No-Upload Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of free web tools that work on your files inside the browser. The file stays on your device: nothing is uploaded to a server.

Most "online converters" upload your file, process it on their server and send back the result. That is a problem for contracts, medical records, ID scans, client data and anything else you would not email to a stranger. The tools below do the work on your own device, with WebAssembly, JavaScript and the browser's own APIs. Most also work offline once the page has loaded.

## Contents

- [PDF & Documents](#pdf--documents)
- [Images](#images)
- [Barcodes, QR & Labels](#barcodes-qr--labels)
- [Audio & Video](#audio--video)
- [Maps & GIS](#maps--gis)
- [Email & Office Files](#email--office-files)
- [Text, Code & Data](#text-code--data)
- [Privacy & Metadata](#privacy--metadata)
- [Toolkits](#toolkits)
- [How to check a tool does not upload](#how-to-check-a-tool-does-not-upload)

---

## PDF & Documents

Convert, merge, compress, read and OCR PDFs.

- [TIFF to PDF](https://tiff2pdf.app/) - Converts TIFF and TIF files, including multi-page and fax TIFFs, to PDF in batches of any size. Runs in the browser.
- [Images to PDF](https://imagestopdf.app/) - Combines JPG, PNG, HEIC and WebP images into one PDF in the order you set; JPEGs are copied without re-compression. Runs in the browser.
- [Markdown to PDF](https://markdowntopdf.app/) - Converts Markdown to PDF with tables, code blocks, images and page numbers. No watermark or daily limit. Runs in the browser.
- [Compare Documents](https://comparedocuments.app/) - Compares two Word files, PDFs or texts side by side, as a redline or as a list of changes. Runs in the browser.
- [BentoPDF](https://www.bentopdf.com/) - Merge, split, compress, convert, sign and edit PDFs. Files are processed in your browser and never uploaded. Open source.
- [PDF.js Viewer](https://mozilla.github.io/pdf.js/web/viewer.html) - Mozilla's PDF viewer: open a local PDF to read, search, annotate and print it. Rendering happens in your browser. Open source.
- [Breeze PDF](https://breezepdf.com/) - PDF editor with text, signatures, merge, split and export to DOCX. Runs in your browser with no uploads or signup, and works offline.
- [LocalPDF](https://localpdf.online/) - Edit, merge, OCR, compress and split PDFs. Processing runs in your browser through WebAssembly. Free tier allows 3 downloads a day.
- [PDF Mergy](https://pdfmerge.w69b.com/) - Merge and reorder PDF files. Files are processed on your device and do not leave it.
- [Ghostscript PDF Compress](https://laurentmmeyer.github.io/ghostscript-pdf-compress.wasm/) - Shrink a PDF with Ghostscript compiled to WebAssembly. Compression runs in your browser. Open source.
- [Scribe OCR](https://scribeocr.com/) - OCR scanned PDFs and images, proofread the text and export searchable PDFs. The whole program runs in your browser. Open source.
- [OCR PDFs and images](https://tools.simonwillison.net/ocr) - Extract text from a PDF or image with Tesseract.js and PDF.js. Runs in your browser with no uploads. Open source.

## Images

Edit, convert, compress, upscale and clean up images.

- [Combine Images](https://combineimages.app/) - Joins JPEG, PNG, WebP and HEIC images side by side, stacked or in a grid. No watermark. Runs in the browser.
- [PNG to ICO](https://pngtoico.app/) - Converts a PNG to a Windows ICO file with sizes from 16 to 256 px, keeping transparency. Runs in the browser.
- [Extract Text from Image](https://extracttextfromimage.app/) - OCR for pictures, screenshots and scanned PDFs; copy the text or save a .txt file. Runs in the browser.
- [Flag Creator](https://flagcreator.app/) - Makes a flag from layouts, stars, symbols and text and exports SVG or PNG. Runs in the browser.
- [Squoosh](https://squoosh.app/) - Compress and resize images and compare codecs side by side. Images never leave your device. Open source.
- [Photopea](https://www.photopea.com/) - Layered photo editor that opens PSD, XCF, Sketch and common image files. Runs on your device using your CPU and GPU; files are not uploaded. Free with ads.
- [miniPaint](https://viliusle.github.io/miniPaint/) - Image editor with layers, filters, crop and resize. Works in the browser and sends nothing to a server. Open source.
- [JS Paint](https://jspaint.app/) - A remake of MS Paint that opens and saves image files. Runs in the browser. Open source.
- [Graphite](https://editor.graphite.art/) - Vector and raster graphics editor with a node-based workflow. The Rust engine is compiled to WebAssembly and runs in your browser. Open source.
- [SVGOMG](https://jakearchibald.github.io/svgomg/) - Web interface for SVGO: shrink SVG files and preview each optimisation. Runs in the browser. Open source.
- [SVG-Edit](https://svgedit.netlify.app/) - Edit SVG files in a browser-based vector editor. Runs in the browser. Open source.
- [VTracer](https://www.visioncortex.org/vtracer/) - Convert raster images (JPG, PNG) to SVG vectors. Runs in your browser through WebAssembly. Open source.
- [heic2any](https://alexcorvi.github.io/heic2any/) - Convert iPhone HEIC/HEIF photos to JPEG, PNG or GIF. Conversion happens client-side in the browser. Open source.
- [Bulk Resize Photos](https://bulkresizephotos.com/) - Resize, compress and convert one image or a batch. Images are processed in the browser with no uploading.
- [Inpaint-web](https://inpaintweb.lxfater.com/) - Remove objects from photos and upscale images. Runs in your browser with WebGPU and WebAssembly. Open source.
- [Image Background Remover](https://bg.addy.ie/) - Remove the background from a photo with Transformers.js. Files are processed locally and never leave your device. Open source.
- [Real-ESRGAN Web](https://upscale.chino.icu/) - Upscale images with Real-ESRGAN and Real-CUGAN models. Runs in your browser with WebGL or WebGPU; images never leave your device. Open source.
- [Tesseract.js Demo](https://tesseract.projectnaptha.com/) - Pull text out of an image with the Tesseract OCR engine compiled to WebAssembly. Recognition runs in your browser. Open source.
- [The Face Report: Face Shape Detector](https://thefacereport.com/tools/face-shape) - Maps 478 MediaPipe facial landmarks on a portrait to classify face shape and measure proportions. Landmark detection runs locally in your browser; photos are not uploaded.

## Barcodes, QR & Labels

Make and read barcodes and QR codes, and preview label printer code.

- [Barcode Reader](https://barcodereader.app/) - Reads barcodes and QR codes from the camera, an image file or a pasted screenshot. Runs in the browser.
- [Data Matrix Generator](https://datamatrixgenerator.app/) - Makes Data Matrix ECC 200 codes at an exact print size in mm, one or many at once, as SVG, PDF or PNG. Runs in the browser.
- [UPC Generator](https://upcgenerator.app/) - Draws the UPC-A barcode for a number, adding or checking the check digit, as SVG, PDF or PNG. Runs in the browser.
- [ZPL Viewer](https://zplviewer.app/) - Renders ZPL code or .zpl files as Zebra labels at 152 to 600 dpi and saves them as PNG or PDF. Runs in the browser; the ZPL is not sent to a server.
- [Mini QR](https://mini-qr-code-generator.vercel.app/) - Design styled QR codes and scan them from the camera or an image. Generation and scanning run in the browser. Open source.
- [QR Toolkit](https://qrcode.antfu.me/) - Generate, compare and scan QR codes, including AI-styled ones. Detection and decoding run locally in your browser through WebAssembly. Open source.
- [QR Code Styling](https://qr-code-styling.com/) - Make QR codes with a logo, colours and dot styles, and download PNG or SVG. Generated in the browser. Open source.
- [QR Scanner](https://nimiq.github.io/qr-scanner/demo/) - Scan QR codes from a webcam or an image file. Decoding runs in a web worker in the browser. Open source.
- [ZXing JS Demo](https://zxing-js.github.io/library/) - Read QR, Data Matrix, Aztec and 1D barcodes from the camera or an image. Decoding runs in the browser. Open source.
- [bwip-js](https://metafloor.github.io/bwip-js/demo/demo.html) - Generate over 100 barcode types, from Code 128 and EAN to PDF417 and Data Matrix. Rendered in your browser. Open source.
- [JsBarcode Generator](https://lindell.me/JsBarcode/generator/) - Make CODE128, EAN, UPC, CODE39, ITF and other 1D barcodes. Drawn in the browser. Open source.
- [QiFi](https://qifi.org/) - Make a QR code that joins a Wi-Fi network. The code is rendered in your browser, so the password is not sent anywhere. Open source.
- [ZPLr](https://zplr.de/editor) - Open, edit and preview Zebra ZPL label files and export PNGs. Labels are rendered on your device with no remote render API. Open source.

## Audio & Video

Trim, convert and transcribe audio and video files.

- [Sound Trimmer](https://soundtrimmer.app/) - Trims audio on a waveform, adds fades and saves MP3, WAV, M4A or an M4R ringtone. Runs in the browser.
- [AudioMass](https://audiomass.co/) - Audio and waveform editor with effects, multitrack and recording. Runs locally in the browser with no backend and keeps working offline. Open source.
- [Wavacity](https://wavacity.com/) - The Audacity audio editor compiled to WebAssembly. Editing runs in your browser. Open source.
- [Omniclip](https://omniclip.app/) - Video editor with timeline, transitions and export. Runs in your browser with WebCodecs and never uploads your files. Open source.
- [gifcap](https://gifcap.dev/) - Record your screen and save it as a GIF. Everything runs client-side and nothing is uploaded. Open source.
- [Whisper Web](https://huggingface.co/spaces/Xenova/whisper-web) - Transcribe an audio file or a recording with OpenAI's Whisper models. Speech recognition runs in your browser with Transformers.js.
- [Video Compressor](https://tools.simonwillison.net/video-compressor) - Encode smaller versions of a video for the web. Encoding uses FFmpeg compiled to WebAssembly in your browser; nothing is uploaded. Open source.
- [ffmpeg-online](https://ffmpeg-online.vercel.app/) - Run ffmpeg commands on audio and video files from a web page. Uses ffmpeg.wasm; files are processed in the browser, not uploaded.
- [Works Offline Audio Converter](https://worksoffline.app/audio-converter/) - Convert audio files between formats. Converts with FFmpeg in the browser without uploading to a server. Open source.
- [Browser Audio Tools](https://browser-audio-tools.d3sox.me/) - Convert, retag, trim and visualise audio files. Runs in your browser with ffmpeg.wasm; files never leave your device. Open source.

## Maps & GIS

Open and convert map and GPS files.

- [KML Viewer](https://kmlviewer.app/) - Shows KML, KMZ, GPX and GeoJSON files on a map with their folders, styles, icons and data. Runs in the browser.
- [geojson.io](https://geojson.io/) - Draw, edit and convert map data (GeoJSON, KML, CSV, Shapefile). Editing happens in the browser. Open source.
- [Mapshaper](https://mapshaper.org/) - Simplify, clip, join and convert Shapefile, GeoJSON, TopoJSON, KML and CSV. All processing is done in the browser. Open source.
- [kepler.gl](https://kepler.gl/demo) - Visualise large CSV and GeoJSON location datasets on a map. Client-side application with no server backend; data stays in your browser. Open source.
- [gpx.studio](https://gpx.studio/) - View, edit, merge and plan GPX routes with elevation and stats. Files open from your computer into the browser. Open source.
- [GeoTIFF.io](https://app.geotiff.io/) - View and analyse GeoTIFF rasters, including band math. Runs in the browser and sends none of your data anywhere. Open source.
- [PMTiles Viewer](https://pmtiles.io/) - Inspect a PMTiles map archive dropped from disk or loaded from a URL. Reads the file in the browser. Open source.
- [gdal3.js](https://gdal3.js.org/) - Convert raster and vector geospatial files between formats and coordinate systems with GDAL compiled to WebAssembly. Runs in the browser. Open source.

## Email & Office Files

Open email, Outlook and Office files without the desktop software.

- [MSG Viewer](https://msgviewer.app/) - Opens Outlook MSG and EML files without Outlook, saves attachments and prints the message to PDF. Runs in the browser.
- [Courier EML Viewer](https://www.courier.com/tools/eml-viewer) - Open an .eml file to read the message, headers, authentication results and attachments. Parsed in your browser; nothing is uploaded.
- [Loops EML Viewer](https://loops.so/tools/eml-viewer) - Read the headers, body and attachments of an .eml file. The file is read in your browser and never uploaded.
- [msg-reader](https://rasalas.github.io/msg-reader/) - Open Outlook .msg and .eml files with HTML content and inline images. Parsed locally in your browser. Open source.
- [GoldFynch PST Viewer](https://goldfynch.com/goldfynch-pst-viewer) - Open Outlook PST and OST files without Outlook and read the emails. Runs locally in your browser; the file never leaves your computer.
- [SheetJS Live Demo](https://oss.sheetjs.com/) - View XLSX, XLS, ODS, CSV and other spreadsheet files as tables. Parsing and rendering happen in your browser. Open source.
- [docx-preview](https://volodymyrbaydalka.github.io/docxjs/) - Render a Word .docx file as HTML to read it. Rendering happens in the browser. Open source.

## Text, Code & Data

Query, convert, compare and view data files and code.

- [HTML Viewer](https://htmlviewer.app/) - Opens an HTML file, a folder or a ZIP, or pasted HTML, and renders the page; scripts run only if you allow them. Runs in the browser.
- [JSON Crack](https://jsoncrack.com/editor) - Turn JSON, YAML, CSV or XML into an interactive graph, and format or query it. Data is processed in your browser, not on their servers. Open source.
- [JSON Editor Online](https://jsoneditoronline.org/) - View, edit, format, repair, compare and query JSON. Work stays in your browser unless you choose to save to their cloud. Open source editor.
- [jqkungfu](https://jqkungfu.com/) - A jq playground for querying and transforming JSON. jq is compiled to WebAssembly and runs in the browser. Open source.
- [Datasette Lite](https://lite.datasette.io/) - Explore and query CSV, JSON, Parquet and SQLite files with Datasette. The Python app runs in your browser through Pyodide and WebAssembly. Open source.
- [DuckDB Shell](https://shell.duckdb.org/) - Run SQL on local CSV, Parquet and JSON files. DuckDB runs entirely in your browser through WebAssembly. Open source.
- [SQLite Viewer](https://sqliteviewer.app/) - Browse tables and run queries on a SQLite database file. The file is read client-side and never leaves your browser.
- [SQLite Viewer (inloop)](https://inloop.github.io/sqlite-viewer/) - Open a SQLite file and browse or query its tables. No file is uploaded; it is read with the browser's FileReader. Open source.
- [Sqlime](https://sqlime.org/) - SQLite playground that opens local or remote database files. SQLite is compiled to WebAssembly and there is no server. Open source.
- [CSVJSON](https://csvjson.com/) - Convert CSV to JSON and JSON to CSV, with TSV and custom separators. Conversion runs in your browser; nothing is uploaded or stored. Open source.
- [Markdown Live Preview](https://markdownlivepreview.com/) - Write or paste Markdown and see the rendered HTML as you type. Runs in the browser. Open source.
- [pandoc.wasm](https://pandoc.org/app/) - Convert between Markdown, DOCX, HTML, LaTeX, EPUB and other formats with pandoc. Pandoc runs in your browser as WebAssembly; nothing goes to the server. Open source.
- [RAWGraphs](https://app.rawgraphs.io/) - Turn spreadsheet data into vector charts and export SVG. Data is processed only by the browser with no server-side storage. Open source.

## Privacy & Metadata

Remove hidden metadata, redact images and encrypt files before you share them.

- [EXIF Remover](https://exifremover.app/) - Shows the GPS position, camera serial number and dates stored in photos and saves copies without them, with no quality loss. Runs in the browser.
- [Image Scrubber](https://everestpipkin.github.io/image-scrubber/) - Remove EXIF data from photos and blur or paint over faces and details before sharing. All processing happens in the browser and works offline. Open source.
- [exifree](https://exifree.com/) - Strip GPS, device and date metadata from JPEG, PNG and WebP photos. Runs in the browser with zero server upload. Open source.
- [Redact.photo](https://redact.photo/) - Blur, pixelate or black out parts of an image. All editing happens in your browser and no data is uploaded.
- [Facepixelizer](https://facepixelizer.com/) - Detect and pixelate faces, or blur text, in a photo. Images never leave your browser and are never sent over the network.
- [Hat.sh](https://hat.sh/) - Encrypt and decrypt files with a password or key pair using libsodium. Runs locally in your browser and sends no data. Open source.

## Toolkits

Sites with many client-side tools in one place.

- [VERT](https://vert.sh/) - Convert images, audio and documents between formats. Processing uses WebAssembly on your device; video conversion uses their server unless you self-host it. Open source.
- [OmniTools](https://omnitools.app/) - Image, video, audio, PDF, text and list tools in one place. All files are processed client-side and never leave your device. Open source.
- [CyberChef](https://gchq.github.io/CyberChef/) - GCHQ's tool for encoding, decoding, encryption, compression and file analysis, chained into recipes. No server-side component; data stays in the browser. Open source.
- [IT Tools](https://it-tools.tech/) - Developer utilities: hashes, encoders, converters, UUIDs, JWT and more. A static web app with no backend. Open source.
- [Online Tools](https://emn178.github.io/online-tools/) - Hash, checksum, encode and encrypt text or local files (SHA, MD5, CRC, Base64, AES). Files are processed in your browser and not uploaded.
- [Kit subtitle and media tools](https://kit.chcbz.net/collections/media/) - Check SRT timing, convert subtitle encodings and export WebVTT in the browser without uploading input files.
- [SnapShrink](https://snapshrink-tools.pages.dev) - Compresses, converts, resizes, crops and edits images across 186 browser-only tools, including 300 DPI passport photos and social media image sizes. Processing happens in the browser and the PWA works offline.

## How to check a tool does not upload

You do not have to take a site's word for it.

1. Open the browser's developer tools (F12, or Cmd+Option+I on a Mac) and choose the **Network** tab.
2. Load the tool and wait for the page to finish loading.
3. Use the tool on a file. If no request carrying your file appears, and the transferred size stays small, the file was processed locally.
4. For a stricter test, turn off Wi-Fi after the page has loaded and try again. A tool that runs in the browser still works.

Open-source tools let you read the code as well. The entries above say which are open source.

## Contributing

Suggestions are welcome, including your own tool. Read the [contribution guidelines](contributing.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
