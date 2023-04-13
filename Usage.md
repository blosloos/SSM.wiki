#### How to use R

You can type in any of the commands shown below in `grey` into the R program console and then press the Enter key on your keyboard to make R execute the command. Since this is not very convenient, you can of course also copy+paste longer commands into R. You can also copy in several commands at once and separate them using a semicolon `;`. However, and because this makes changing any input parameters impossible, you may also first copy+paste the below example commands into a [text editor](https://notepad-plus-plus.org/), where you can modify (and also save) it before copying it into the R console. Some users may also prefer to use [RStudio](https://www.rstudio.com/categories/rstudio-ide/), which directly integrates the editing of longer R command texts (i.e., scripts) and their R execution.

#### Functions, arguments and variables

The functionalities SSM provides are available as so-called R functions. These are commands with different names, and are followed by brackets; the brackets contain arguments which tell the function on which data and in which way to work. Apart from executing functions, R can also be used to define simple and more complicated variables (using the assignment operator `<-`), which can then also be used as function arguments. All such is used in the grey code areas of the below usage examples.

***

#### Function `wrap_table`

This is the main function of the SSM package, and most likely the one you will want to work with. It calculates minimum and maximum loads and concentrations of a compound in a river network from an input table containing information on sewage treatment plants (STPs) and lake nodes. Moreover, the argument `STP_scenario_year` allows simulations for different stages of advanced treatment or a rerouting of STPs. The below script shows a step-by-step example procedure on how to use `wrap_table`. For a full documentation of all its options, please check its help site by typing `?wrap_table` into the R console.

##### 1. load the SSM R package for usage
> `library(SSM)`

##### 2. define `input_table`
A main function argument is an example `input_table` which contains information on sewage treatment plants (STPs) from Switzerland and neighbouring countries, as well as swiss lakes. Check `?input_table` for its full description. The table is shipped as Excel-spreadsheet along with the SSM package folder; to detect its location use

> `file.path( system.file("extdata", package = "SSM"), "model_inputs.xlsx")`

You may copy this Excel file from this package location to another location (e.g., `"C:/my_projects/SSM/model_inputs.xlsx"`) and modify/save it, and then load its relevant spreadsheet into R with commands (the first three table rows are only explanatory and thus skipped):

> `my_path <- `"C:/my_projects/SSM/model_inputs.xlsx"``
> `input_table <- openxlsx:::read.xlsx(xlsxFile = my_path , sheet = "model_inputs", startRow = 3)`






> ##### Output-Pfad setzen:
> `path_out <- "C:/Projects/VSA/round_fin/example_outputs"`










