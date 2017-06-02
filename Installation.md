spant is a distributed as a package for the R programming language.

To use spant, first install the latest version of R from:

https://cran.rstudio.com/

If you're new to R, I also recommend you install RStudio - which gives a modern graphical interface for working with R scripts and packages:

https://www.rstudio.com/products/rstudio/download/

On starting RStudio, you will see on console window on the left side of the application window.

You can now install the stable version of spant by entering the following command in the console:

    install.packages("spant")

Alternatively, you can obtain the development version directly from GitHub (requires the devtools package):

    install.packages("devtools")
    devtools::install_github("martin3141/spant")

Once spant and all of it's dependencies have finished installing, use the following command to load the spant library (this step needs to be repeated every time a fresh R session is started):

    library(spant)

To test the if package has been correctly loaded, try running the following commands to obtain a spectral plot:

    fname <- system.file("extdata", "philips_spar_sdat_WS.SDAT", package = "spant")
    mrs_data <- read_mrs(fname, format = "spar_sdat")
    plot(mrs_data, xlim = c(5, 0.5))

The following plot should now be visible in the lower right panel:

![](https://github.com/martin3141/spant/blob/master/README-import-1.png)

At this stage the package is installed, to get a full listing of spant functions type:

    help(package=spant,help_type="html")

further help is also provided in the package vignettes:

    browseVignettes(package = "spant")