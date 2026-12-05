# gist604b-python-fa26

**Student:** Liz Fellinger  
**Course:** GIST 604B – Open Source GIS  
**Module:** Module 3 - Python GIS and Containerization  
**University of Arizona**

## Project Description
This project focused on developing Python programming skills for GIS data analysis using pandas, GeoPandas, and Rasterio. Through Jupyter Notebooks and Python scripts, the assignment explored tabular, vector, and raster data workflows, including data processing, spatial analysis, remote sensing, and automated code testing.

## Tools and Technologies
- Python
- Pandas
- Geopandas
- Rasterio
- Jupyter Notebooks  

## What I Did
- Used pandas to load, explore, filter, summarize, and join tabular environmental datasets.  
- Used GeoPandas to process spatial vector data, transform coordinate reference systems, perform geometry operations, spatial joins, and overlay analysis.  
- Developed reusable Python functions and validated implementations using pytest.  
- Performed raster and remote sensing analysis with Rasterio, including satellite imagery retrieval, NDVI calculations, spatial masking, and time-series visualization.  
- Managed project development through GitHub and Codespaces, using version control to commit and push completed notebooks and scripts.  

## How to View / Run
- View Jupyter Notebooks: Navigate to the notebooks/ directory in the repository and select any .ipynb file to preview it directly in GitHub. To run the notebooks, open the repository in GitHub Codespaces or JupyterLab.  
- Run Python Scripts: Navigate to the src/ directory to view the completed Python scripts. To execute a script, open a terminal in the project environment and run python src/filename.py.  
- Run Tests: From the project directory, run uv run pytest -v in the terminal to execute the automated tests for the pandas and GeoPandas functions.  

## Repository Structure
.  
├── notebooks/  
│   ├── pandas/  
│   │   ├── 01_load_and_explore_data.ipynb  
│   │   ├── 02_filter_environmental_data.ipynb  
│   │   ├── 03_calculate_station_statistics.ipynb  
│   │   └── 04_join_station_data.ipynb  
│   ├── geopandas/  
│   │   ├── 01_load_spatial_data.ipynb  
│   │   ├── 02_explore_geometries.ipynb  
│   │   ├── 03_coordinate_systems.ipynb  
│   │   ├── 04_function_geometry_operations.ipynb  
│   │   ├── 05_function_spatial_relationships.ipynb  
│   │   ├── 06_function_spatial_joins.ipynb  
│   │   └── 07_function_overlay_and_visualize.ipynb  
│   └── rasterio/  
│       └── remote_sensing_workflow.ipynb  
├── src/  
│   ├── pandas_basics.py  
│   ├── geopandas_basics.py  
│   └── download_real_data.py  
├── tests/  
│   ├── test_pandas_basics.py   
│   ├── test_geopandas_basics.py  
├── data/  
│   ├── cities/  
│   │   └── ne_cities_us.geojson  
│   ├── ecoregions/  
│   │   └── epa_level3_western_us.geojson  
│   ├── protected_areas/  
│   │   └── national_parks_major.geojson  
│   ├── neighborhood_samples.geojson  
│   ├── temperature_readings.csv  
│   └── weather_stations.csv  
├── .devcontainer  
│   ├── devcontainer.json  
│   └── DockerFile  
├── .gitignore  
├── pyproject.toml  
├── uv.lock  
└── README.md  
