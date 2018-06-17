Welcome to the apex-plugin-multilegend wiki!

# Purpose

The multilegend plugin allows to create an apex region with a JET legend. 
This legend can show several independent sections. 
Often a section will map to a single data dimension.

# datasources and connectivity

The datasource for the Apex 5.1 version of the plugin is a SQL statement. it is planned to extend this to other datasources like JSON in case of APEX 18.1

The legend plugin can store multiple versions of the same datasource for different purposes. 
The attribute "legend data only" = TRUE/FALSE influences this behaviour. 

The legend itself only needs the title and text information of the section data. 

It can serve as a data provider for other charts.
Other charts are allowed to bind to the legend section data.


# demo/examples

# 