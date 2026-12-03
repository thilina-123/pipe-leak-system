# Pipe Network Leak Intelligence Monitoring System

GIS web system: leak heatmap, hotspot analysis, pipe diameter layers, pipe replacement (tender) reports in Excel, KML export for Google Earth.

**Live site:** https://thilina-123.github.io/pipe-leak-system/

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
