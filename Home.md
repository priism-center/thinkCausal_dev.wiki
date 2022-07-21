# thinkCausal wiki

Welcome to the thinkCausal wiki. 

## Running the app locally

## Code guidelines

thinkCausal is a mix of 'base' R and [`tidyverse`](https://www.tidyverse.org/) code. We try to adhere to the [tidyverse style guide](https://style.tidyverse.org/) for code formatting. The easiest way to to format ~90% of your R code is `Code -> Reformat Code` within Rstudio.

We use [`roxygen2`](https://roxygen2.r-lib.org/) for documenting functions and [`testthat`](https://testthat.r-lib.org/) for unit testing. Please familiarize yourself with both and feel free to reach out with an [issue](https://github.com/gperrett/thinkCausal_dev/issues) if you have any questions.

Independent lessons should be written as [modules](https://shiny.rstudio.com/articles/modules.html). See the [wiki](https://github.com/priism-center/thinkCausal_dev/wiki/Creating-a-new-learning-module) for details.

## Dependencies

We use [`renv`](https://rstudio.github.io/renv/index.html) to manage dependencies. You can use `renv::restore()` to install all the necessary packages. Please limit adding additional packages.

## Application structure

### The `store` object

## Directory structure

