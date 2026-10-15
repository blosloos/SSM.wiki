#### How to use R

You can type in any commands (for instance those highlighted in grey in the below sections) into the R program console and then press the Enter key on your keyboard to make R execute the command. 

Since this is not very convenient, you can of course also copy+paste longer commands into R. You can also copy in several commands at once and separate them using a semicolon `;`. 

However, and because this makes changing any input parameters impossible, you may also first copy+paste the below example commands into a [text editor](https://notepad-plus-plus.org/), where you can modify (and also save) it before copying it into the R console. Some users may also prefer to use [RStudio](https://www.rstudio.com/categories/rstudio-ide/), which directly integrates the editing of longer R command texts (i.e., scripts) and their R execution.

#### Functions, arguments and variables

The functionalities SSM provides are available as so-called R functions. These are commands with different names, and are followed by brackets. The brackets contain arguments which tell the function on which data and in which way to work. 

Apart from executing functions, R can also be used to define simple and more complicated variables (using the assignment operator `<-`), which can then also be used as function arguments. All such is used in the grey code areas of the below usage examples.

***

#### Function `wrap_table`

This is the main function of the SSM package, and most likely the one you will want to work with. It calculates minimum and maximum loads and concentrations of a compound in a river network from an input table containing information on sewage treatment plants (STPs) and lake nodes. Moreover, the argument `STP_scenario_year` allows simulations for different stages of advanced treatment or a rerouting of STPs. The below script shows a step-by-step example procedure on how to use `wrap_table`. For a full documentation of all its options, please check its help site by typing `?wrap_table` into the R console. You may also use the exemplary [script shipped with the package](https://github.com/blosloos/SSM/blob/main/inst/run_SSM_script.r).


##### 1. load the SSM R package for usage
> `library(SSM)`


##### 2. define `input_table`
A main function argument is an example `input_table` which contains information on sewage treatment plants (STPs) from Switzerland and neighbouring countries, as well as swiss lakes. Check `?input_table` for its full description. The table is shipped as Excel-spreadsheet along with the SSM package folder. To detect its location use

> `file.path( system.file("extdata", package = "SSM"), "model_inputs.xlsx")`

You may copy this Excel file from this package location to another location (e.g., `"C:/my_projects/SSM/model_inputs.xlsx"`) and modify/save it, and then load its relevant spreadsheet into R with the following commands (the first three table rows are only explanatory and must therefore be skipped with `startRow = 3`):

> `my_path <- "C:/my_projects/SSM/model_inputs.xlsx"`

> `input_table <- openxlsx:::read.xlsx(xlsxFile = my_path , sheet = "model_inputs", startRow = 3)`

Otherwise, and if you do not require any modifications to it, the example `input_table` is already loaded per default into R when you start the SSM package.


##### 3. select columns
Specifiy the `input_table` names for minimum and maximum columns to be used for

> `use_columns_local_discharge <- c("Q347_L_s_min", "Q347_L_s_max")` 

and for

> `use_columns_STP_elimination_rate <- c("STP_elimination_min", "STP_elimination_max")`


##### 4. define output path
Similar to the table input, you must define an output path, to which results from `wrap_table` should be written. For example, this could be the same folder as for the Excel table:

> `path_out <- "C:/my_projects/SSM"`


##### 5. define compound properties
Now, specify the properties of the compound for which you want to simulate the degradation. Let`s start with the name of the compound:

> `compound_name <- "Diclofenac"`

... and its daily load discharged per capita (for range calculations, the lower and higher estimates need to be provided):

> `compound_load_gramm_per_capita_and_day <- c(600 * 1E-6, 900 * 1E-6)`

... and finally its elimination ranges for the different STP stages (mind the `=c( , )` syntax for each of the entries to this data frame variable; the below are only exemplary values which may not necessarily represent the best estimates for this compound):

> `compound_elimination_STP <- data.frame(COD_treatment = c(0.4, 0.5), nitrification = c(0.3, 0.6), denitrification = c(0.15, 0.2), P_elimination = c(0.1, 0.2), GAC = c(0, 0.15), combi = c(0, 0.05), ozonation = c(0.4, 0.7), PAC = c(0, 0.3), undefined = c(0, 0.12))`


##### 6. run `wrap_table`
Using the above variables as function arguments, and some additional arguments defined directly in the function call, execute `wrap_table`:

> `wrap_table(input_table = input_table, STP_scenario_year = 2030, STP_reroute = TRUE, STP_filter_steps = TRUE,	STP_discharge_method = "inhabitants", STP_discharge_per_capita = 375,	 compound_name = compound_name, compound_load_gramm_per_capita_and_day = compound_load_gramm_per_capita_and_day, compound_elimination_method = "compound_specific", compound_elimination_STP = compound_elimination_STP, with_lake_elimination = FALSE, add_absolute_load = FALSE, use_columns_local_river_discharge = use_columns_local_discharge, use_STP_elimination_rate = use_columns_STP_elimination_rate, add_columns_from_input_table = c("ID_next", "X_position", "Y_position"), scenario_name = compound_name, path_out = path_out, overwrite = TRUE, write_csv = TRUE, use_sep_csv = ",")`

After having run the function (i.e., the R command prompt `>` appears gain), check your `path_out`-folder for an csv output file named after your compound. Check the `Value` section at `?wrap_table` for a documentation of this output file.

Apart from what is used above, there are numerous other options for running `wrap_table` (e.g., on lake elimination, or adding absolute loads, or using STP- instead of compound-specific elimination rates, STP_discharge_method = "inhabitants", ...), which are fully documented at `?wrap_table`.


***












