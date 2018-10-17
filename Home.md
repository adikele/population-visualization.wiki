Welcome to the population-visualization wiki! updated: 9.10.2018

When describing and comparing population growth in countries, it is useful to see the data as plots. This project is born out of my curiosity to understand current demographic trends and a desire to present these trends graphically. As such, this project will provide different visualization aids to plot population data of user-entered countries. 

Program plots the population of user-entered countries by using a population tracker website's APIs:
http://api.population.io The project uses Bokeh library for the plots.The documentation for Bokeh 
can be found here: https://bokeh.pydata.org/en/latest/

The project has started with the creation of a simple visual aid, that is, a population graph for a single country. Over the next few weeks, the project will progress by the addition of functions to the program that will provide increased detail while visually presenting population data across a group of countries. 

Finally, the nature of this project is participatory, so please join in with your criticism, suggestions and code! Through this wiki, the reader will be able to see the results of running the latest features of the project. The reader can experiment by entering their own choice of countries for comparing population data between different types of countries.

NOTE: Currently, you need to download the project file and install python3.7 and other dependencies to run the program, but a transition to a website is being planned.

PROJECT PLAN: The planned phases of this project are detailed below. 
(At the time of writing this note, the project had completed phase 1a).

Phase 1a: Program finds the population given the following conditions:
(i) for a user-entered country
(ii) during a specific range of years (2013 - 2018)
and plots the results as a graph
Status: Program working and tested. Program file: one_country_plot.py

Phase 1b): Program finds the population given the following conditions:
(i) for a user-entered country
(ii) for user-entered number of years (starting from 2013)
and plots the results as a graph

Phase 2: Program finds the population given the following conditions:
(i) for 3 user-entered countries
(ii) during a specific range of years (2013 - 2018)
and plots the results as a graph

Phase 3: Program plots population statistics, showing the number of
living persons for different age-groups: 
(i) for 3 user-entered countries
(ii) during a specific range of years (2013 - 2018)