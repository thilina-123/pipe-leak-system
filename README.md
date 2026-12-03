# Pipe Network Leak Intelligence Monitoring System

GIS web system: leak heatmap, hotspot analysis, pipe diameter layers, pipe replacement (tender) reports in Excel, KML export for Google Earth.

**Live site:** https://thilina-123.github.io/pipe-leak-system/

## Voice assistant (Voice-controlled data retrieval)

Header එකේ **Voice assistant** button එක (හෝ map එකේ රතු mic button එක, shortcut **Alt+V**) click කරලා ඉංග්‍රීසියෙන් කියන්න:

- "Show all 32 mm pipelines"
- "Export 40 mm pipeline data to Excel" / "… to PDF" / "… as KML"
- "Calculate the total length of 110 mm pipes"
- "Generate a pipe replacement report for 32 mm and 40 mm pipelines"
- "Export selected pipelines as KML"
- "Generate a complete pipeline inventory report"
- "Calculate the total pipeline length for each diameter"
- Filters: "… in Wellawaya", "… PVC", "… installed before 1995", "… older than 30 years"

Scheme / area නම් (Buttala, Badalkumbura, Sewanagala, Thanamalwila, Sooriya Ara, Bibile, Medagama, Monaragala, Okkampitiya, Madulla, Wellawaya, Siyabalanduwa, Scheme 12) ටිකක් වැරදියට ඇහුණත් fuzzy / phonetic matching එකෙන් හඳුනාගන්නවා. විශ්වාස නැත්නම් "Did you mean …?" කියලා අහනවා. Accent එක (LK/IN, UK, US) voice bar එකෙන් තෝරන්න පුළුවන්.

Voice එකට Chrome හෝ Edge ඕනේ (microphone permission දෙන්න). Commands type කරන්නත් පුළුවන්.

## Data update කරන විදිහ (code වෙනස් කරන්න ඕනේ නැහැ)

System එක data කියවන්නේ `data/network.zip` file එකෙන්.

1. අලුත් shapefiles (`.shp`, `.dbf`, `.prj`, `.cpg`, `.shx`) ZIP එකකට දාලා ඒකට **`network.zip`** කියලා නම දෙන්න.
   - Lines → pipe network, Points → leak points, Polygons → boundaries (ස්වයංක්‍රීයව හඳුනාගන්නවා)
2. GitHub එකේ `data` folder එකට යන්න → **Add file → Upload files** → අලුත් `network.zip` එක drag කරන්න → **Commit changes**.
3. විනාඩි 1–2 කින් website එක අලුත් data එක්ක update වෙනවා (browser එක refresh කරන්න).

Field names (DIAMETER, INSTALLATI, SCHEME, OIC, DMA …) ස්වයංක්‍රීයව map වෙනවා. වෙනස් නම් තියෙනවා නම් site එකේ **Data** tab එකෙන් වෙනස් කරන්න පුළුවන්.

## Files
- `index.html` – system එක (HTML + JavaScript, server එකක් ඕනේ නැහැ)
- `data/network.zip` – pipe network + leak points shapefiles
