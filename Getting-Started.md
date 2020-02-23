This is project is managed through [renv](https://rstudio.github.io/renv/articles/renv.html). Assuming you have R and RStudio installed, you should be able to get started by simply cloning the repo and using renv to install all necessary packages.

## Clone the repo

In your terminal

```bash
git clone https://github.com/charraig/bes_policy_shift.git
```

## Install necessary packages

In RStudio, open `policy_shift.Rproj` and then in the console

```r
install.packages('renv')
renv::restore
```
```