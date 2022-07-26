# Deploying


## shinyapps.io

Pushes (and successful pull requests) to the master branch will trigger a deploy to shinyapps.io. This is kicked off by a [GitHub Actions workflow](https://github.com/priism-center/thinkCausal_dev/blob/master/.github/workflows/deploy-shinyapps.yml). You can manually deploy to shinyapps.io by either manually triggering this workflow under the [Actions](https://github.com/priism-center/thinkCausal_dev/actions/workflows/deploy-shinyapps.yml) tab or by running `rsconnect::deployApp()` within your R console.


## Local package
