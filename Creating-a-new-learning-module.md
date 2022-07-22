# Creating a new learning module

- dev/02_dev.R
- ...

## Adding it the main application

## Adding a quiz

## Storing data 
csvs and other files can be store in the /inst/extdata subdirectory. The files should be referenced using the app_sys() function. E.g. `app_sys('extdata', 'post_treatment_plants_df.csv', mustWork = TRUE)`

Any data that is going to be read by JavaScript should be stored within the web application (i.e. the /www folder). See the `estimands` module for an example. 

## Storing markdowns

## Creating d3 visualizations

## Creating scrollytells
