# Creating a new learning module

Learning modules should be structured as Shiny modules and follow the `golem` framework. The overall process to create a new module is:
1. Use the `dev/02_dev.R` script to create a new module template
2. Write your learning module
3. Integrate the module into the main application by placing it in the `R/app_ui.R` and `R/app_server.R` files

## Adding it the main application

* `app_ui.R`: Add code in two places. Follow the pattern in the dashboard body [here](https://github.com/priism-center/thinkCausal_dev/blob/master/thinkCausal/R/app_ui.R#L44) and dashboard sidebar [here](https://github.com/priism-center/thinkCausal_dev/blob/master/thinkCausal/R/app_ui.R#L138)
* `app_server.R`: Add code in the server following the pattern [here](https://github.com/priism-center/thinkCausal_dev/blob/master/thinkCausal/R/app_server.R#L42)
* Store the module ID in the module_ids object established in the `R/utils_global.R` file

## Adding a quiz

{TODO}

## Storing data 
csvs and other files can be store in the /inst/extdata subdirectory. The files should be referenced using the app_sys() function. E.g. `app_sys('extdata', 'post_treatment_plants_df.csv', mustWork = TRUE)`

Any data that is going to be read by JavaScript should be stored within the web application (i.e. the /www folder). See the `estimands` module for an example. 

## Storing markdowns

{TODO}

## Creating d3 visualizations

{TODO}

## Creating scrollytells

{TODO}