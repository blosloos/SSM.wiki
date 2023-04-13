This description explains how to (1) install R, (2) a helper package, and (3) finally the SSM software itself on Windows.

#### In short:
1. Install [R](https://cloud.r-project.org/)
2. Open R as administrator and run `install.packages("devtools")`
3. Then run `library(devtools)`, `install_github("blosloos/SSM")` and finally `library(SSM)`


#### Detailed instructions and troubleshooting:

1. The SSM software is a package which runs in the freely available R statistical environment. To use it, you first need to install R from the its [project web page](https://cloud.r-project.org/). Use the `base distribution` (i.e., install R for the first time), and if you have not installed it already on your computer. During installation, you may accept most of the suggested options, as well as the path to which R and its components is installed. When using Windows, you may then simply use the R Desktop icon to open this R programming environment (which consists of a so-called console where you can type in commands or copy-paste in longer code scripts).

2. Install the devtools package, which allows to download the current SSM version from GitHub and to convert the human-readable SSM code into machine-readable compiled code. To do so, open R as administrator (right-click on desktop icon, and select this option), and close all other R session. Then type or copy-paste the command `install.packages("devtools")` into the R console and press Enter. You may be asked for the mirror from which to install or similar - simply accept the suggested options. Stop if the option `install into a personal library instead` appears: you forgot to run R as administrator.


