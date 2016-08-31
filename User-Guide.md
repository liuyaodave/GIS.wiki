Welcome to the GIS wiki!

# 1. Environment Installation and Configuration
- MAMP : install Apache Sever, PHP
- DB: install MongoDB
- Python: install python programming language including python packages (Pykml, PyMongodb,xlrd)
- Google Earth Client installation
- Liquid Galaxy installation

# 2. Data Storage
- prepare the excel files and put these files in to sourceDataToDB file
- under this file, run data_to_db.py
- all the data source can be stored to MongoDB

# 3. Data Generated
- generate the KML file from excel : run kmlGeneratorForExcel.py
- generate the KML file from database: kmlGeneratorForDB.py

# 4. KML Template for Data Vualization
- Server Template: clientOrMatser.kml
- Client Template: clientOrMatser.kml
- Histogram Template: histogram.kml
- Html Template:html.kml
- Tour Template: tour.kml
- Timeline Template: timeline.kml

# 5. Data Query
- Data query interface: data_query.kml
- run propertyPrice.php script to generate propertyPrice.html in the server
