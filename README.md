# Automated Spatial Data Cleaning & Conflation (Python + GeoPandas)

This project demonstrates a simple geospatial workflow using Python, GeoPandas, Shapely, and Matplotlib. It performs automated noise reduction, deduplication, geometry validation, and basic conflation between two simulated GIS data sources, all inside a Google Colab notebook.

✅ Key Features

Load and inspect world polygon dataset

Simulate noisy/low-value spatial features

Remove duplicates and tiny polygons

Repair invalid shapes using buffer(0)

Merge two data sources via attribute-based dissolve

Export cleaned and conflated datasets as GeoJSON

Include before/after visualizations & QA summary

🧰 Technologies Used

Python

GeoPandas

Shapely

Matplotlib

Google Colab

📊 Summary Metrics

Original features: 182

After cleaning: 163

Noise removed: 19

Conflated output features: 8

📂 Output Files

cleaned_data.geojson

conflated_data.geojson

📜 Note

World-scale conflation may display minor visual artifacts due to polygons crossing the 180° meridian—this is expected in global datasets.
