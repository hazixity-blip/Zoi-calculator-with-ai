# Zone of Inhibition Measurement Tool

A browser-based utility for measuring and analyzing Zones of Inhibition (ZOI) from images of petri plates, used in antimicrobial susceptibility testing.

## Features

- **Client-Side Image Processing:** Upload an image of your petri plate directly in the browser; no data leaves your machine.
- **Disk-Based Calibration:** Calibrate the pixel-to-millimeter scale by defining the diameter of a standard antibiotic disk.
- **Manual Zone Measurement:** Graphically add zones of inhibition by marking the center and adjusting the diameter.
- **Auto Detection (Mock):** An illustrative example of how automated zone detection could be integrated.
- **Repositionable Labels:** Easily drag measurement labels on the canvas to prevent overlap and improve clarity.
- **Data Export (CSV):** Export all measured zone data (ID, coordinates, diameter, method) to a CSV file.
- **Annotated Image Export (PNG):** Save the annotated canvas with sample information and measurement statistics embedded.

## Project Structure

- `index.html`: Contains the entire application (HTML structure, CSS styling, and JavaScript logic).

## How To Use

1. **Upload:** Click 'Upload Petri Plate Image' to load an image of your plate.
2. **Set Scale:** Enter the physical diameter of your antibiotic disks. Click 'Set Scale' and then click on two opposite edges of a single disk in the image to calibrate.
3. **Add Zones:**
    - Click 'Add Manual Zone', then click the center of a zone. Use the sliders or +/- buttons to adjust its diameter.
    - Click 'Auto Detect' to visualize an example of automated detection.
4. **Manage:** Click on any zone to select it for deletion or diameter adjustment.
5. **Export:** Use 'Export CSV' for raw data and 'Save Image' for a shareable annotated image.

## Setup & Local Development

This is a standalone single-page application. You can run it by simply opening `index.html` in any modern web browser.

For local development with an HTTP server, you can use Python's built-in module:

```bash
python -m http.server 8080
