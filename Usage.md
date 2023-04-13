#### How to use R

You can type in any of the commands shown below in `grey` into the R program console and then press the Enter key on your keyboard to make R execute the command. Since this is not very convenient, you can of course also copy+paste longer commands into R. However, and because this makes changing any input parameters impossible, you may also first copy+paste the below example commands into a [text editor](https://notepad-plus-plus.org/), where you can modify (and also save) it before copying it into the R console. Some users may also prefer to use [RStudio](https://www.rstudio.com/categories/rstudio-ide/), which directly integrates the editing of longer R command texts (i.e., scripts) and their R execution.

#### Functions, arguments and variables

The functionalities SSM provides are available as so-called R functions. These are basically commands followed by brackets; the brackets contain arguments which tell the function on which data and in which way to work. Apart from executing functions, R can also be used to define simple and more complicated variables (using the assignment operator `<-`), which can then also be used as function arguments. All such is used in the grey code areas of the below usage examples.

#### Function `wrap_table`

Wrapper function on [calc_load()](http://127.0.0.1:14051/library/SSM/help/calc_load) to calculate minimum and maximum loads and concentrations of a compound in a river network from an input table containing information on sewage treatment plants (STPs) and lake nodes. STP_scenario_year allows simulations for different stages of advanced treatment or a rerouting of STPs.