This description explains how to (1) install R, (2, 3) two helper packages, (4) finally the SSM software itself on Windows and (5) how to run it.

#### Short procedure
1. Install [R](https://cloud.r-project.org/)
2. Install [Rtools](https://cran.r-project.org/bin/windows/Rtools/). 
3. Open R as administrator and run `install.packages("devtools")`
4. Run `library(devtools)`, and then `install_github("blosloos/SSM")` 
5. Run `library(SSM)`


#### Detailed instructions and troubleshooting

1. The SSM software is a package which runs in the freely available R statistical environment. To use it, you first need to install the latest version of R from the its [project web page](https://cloud.r-project.org/). Use the `base distribution` (i.e., install R for the first time), and if you have not installed it already on your computer. During installation, you may accept most of the suggested options, as well as the path to which R and its components is installed. When using Windows, you may then simply use the R Desktop icon to open this R programming environment (which consists of a so-called console where you can type in commands or copy-paste in longer code scripts).

2. Install the latest version of [Rtools](https://cran.r-project.org/bin/windows/Rtools/). This set of tools allows to convert the human-readable R code of SSM into machine-readable compiled code during the step 4.

3. Install the devtools package, which allows to download the current SSM version from GitHub and to install it. To do so, open R as administrator (right-click on desktop icon, and select this option), and close all other R session that you may have running. Then type or copy-paste the command `install.packages("devtools")` into the R console and press Enter. You may be asked for the mirror from which to install or similar - simply accept the suggested options. Stop if the option `install into a personal library instead` appears: you forgot to run R as administrator.

4. In the already opened R console, type or copy-paste the commands `library(devtools)`, and then `install_github("blosloos/SSM")`. As with the the previous step, this should be done with admin rights.

5. Finally, type or copy-paste the command `library(SSM)` into the opened R console. This loads the SSM package so that its functions/commands can be used in R. You may type in `?SSM` to show the help and description notes of the package in your web browser.

#### Updates

Once in a while, a new version of SSM might be released on GitHub (having loaded the SSM library in R with `library(SSM)`, you can check the current version and release date with `?SSM`). For updating to a new version, close all openend R sessions and simply repeat the above installation steps 4 and 5.


