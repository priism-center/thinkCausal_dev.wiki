# thinkCausal wiki

Welcome to the thinkCausal wiki. thinkCausal is federally funded project devoted to building scaffolded causal inference software implementing Bayesian Additive Regression Trees. You can find a live, beta version [here](https://apsta.shinyapps.io/thinkCausal/) and a live version of the development branch [here](https://apsta.shinyapps.io/thinkCausal-dev/).

If you would like to contribute, please seeing the [contributing guidelines](https://github.com/priism-center/thinkCausal_dev/blob/master/.github/CONTRIBUTING.md).

<br>

## Running the app in a local developer environment

Clone the repository to your machine use `git clone` in terminal. Run `renv::restore()` in R to download the dependencies. Run `/thinkCausal/dev/run_dev.R` script to launch the app.

To instead install the latest code as a package, use: 
```
remotes::install_github('priism-center/thinkCausal_dev', subdir = 'thinkCausal')
thinkCausal::run_app()
```

<br>

## Code guidelines

thinkCausal is a mix of 'base' R and [`tidyverse`](https://www.tidyverse.org/) code. We try to adhere to the [tidyverse style guide](https://style.tidyverse.org/) for code formatting. The easiest way to to format ~90% of your R code is `Code -> Reformat Code` within Rstudio.

We use [`roxygen2`](https://roxygen2.r-lib.org/) for documenting functions and [`testthat`](https://testthat.r-lib.org/) for unit testing. Please familiarize yourself with both and feel free to reach out with an [issue](https://github.com/gperrett/thinkCausal_dev/issues) if you have any questions.

Independent lessons should be written as [modules](https://shiny.rstudio.com/articles/modules.html). See the [wiki](https://github.com/priism-center/thinkCausal_dev/wiki/Creating-a-new-learning-module) for details.

<br>

## Dependencies

We use [`renv`](https://rstudio.github.io/renv/index.html) to manage dependencies. You can use `renv::restore()` to install all the necessary packages. Please limit adding additional packages. Do not add `thinkCausal` as a dependency even if `renv` suggests it.

<br>

## Application structure

The application is built on [R Shiny](https://mastering-shiny.org/index.html) and uses the [`golem`](https://thinkr-open.github.io/golem/) opinionated framework. Each page is its own [Shiny module](https://mastering-shiny.org/scaling-modules.html) which enables it to have its own namespace. 

### golem

It is encouraged to read the [`golem site`](https://thinkr-open.github.io/golem/) and the [Engineering Shiny](https://engineering-shiny.org/golem.html) book to understand the framework. `golem` is an opinionated framework that builds shiny apps as R packages. Structuring your code as modules are highly encouraged. 

At a minimum, be familiar with the `thinkCausal/dev/02_dev.R` script and `thinkCausal/dev/run_dev.R`. The former keeps a record of adding new modules, tests, functions, etc. The latter should be sourced when running the app for development purposes.

### The `store` object

Any data that needs to passed between the main server and modules or between modules should be saved to the `store` object. This is equivalent to ["stratégie du petit" in the Engineering Shiny book](https://engineering-shiny.org/structuring-project.html?q=petit#b.-the-strat%C3%A9gie-du-petit-r).

### Branching model

**master branch** - Production branch. Is deployed on push/pull to apsta.shinyapps.io/thinkCausal  
**dev branch** - Primary developer branch. Is deployed on push to apsta.shinyapps.io/thinkCausal-dev  
**gh-pages branch** - Automatically created branch from the /_site@master folder that builds to a static website  
**{other} branch** - Unique branches for new features or individual developer work  

When adding a new feature, it is recommended to create your own branch and then PR into the dev. This will deploy the app to [apsta.shinyapps.io/thinkCausal-dev/](apsta.shinyapps.io/thinkCausal-dev/) for testing. Then PR from dev into master. For small fixes, working directly off the dev branch is recommended.

### Directory structure

    .
    ├── LICENSE
    ├── README.md
    ├── scratch/                  Scratch work
    ├── screenshot.png
    ├── _site/                    Static website that builds priism-center.github.io/thinkCausal_dev/
    ├── student_work/             Store for student's work
    ├── thinkCausal
    │   ├── app.R                 App for pushing to shinapps.io
    │   ├── DESCRIPTION
    │   ├── dev/                  Scripts for developing the app via the `golem` framework
    │   │   ├── 01_start.R
    │   │   ├── 02_dev.R
    │   │   ├── 03_deploy.R
    │   │   └── run_dev.R
    │   ├── inst/                 Content to build in the R package including the web application
    │   │   ├── app
    │   │   ├── extdata           Store for external data such as csvs
    │   │   ├── golem-config.yml
    │   │   ├── reproduce
    │   │   └── WORDLIST
    │   ├── LICENSE
    │   ├── LICENSE.md
    │   ├── man
    │   ├── NAMESPACE
    │   ├── R/                    All R functions and modules
    │   ├── renv
    │   ├── renv.lock
    │   ├── tests
    │   └── thinkCausal.Rproj
    └── writing/                  Store for various writing such as vignette prototyping

