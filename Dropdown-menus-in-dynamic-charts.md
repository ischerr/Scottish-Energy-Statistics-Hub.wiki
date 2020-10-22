For any charts that require drop down menus which are automatically populated, for example [Operational Capacity by Local Authority](https://ischerr.shinyapps.io/Reorganised/?Section=RenLowCarbon&Subsection=RenElec&Chart=RenElecCapacity), the categories should be loaded in the [Global.R](https://github.com/ischerr/Scottish-Energy-Statistics-Hub/blob/master/Structure/Global.R) file. 

**Example for Operational Capacity by Local Authority**

*[Global.R](https://github.com/ischerr/Scottish-Energy-Statistics-Hub/blob/master/Structure/Global.R) code:*

`LARenCap <- read_delim("Processed Data/Output/Renewable Capacity/LAOperationalRenCap.txt", 
                       "\t", escape_double = FALSE, trim_ws = TRUE)`

*[RenElecCapacity.R ](https://github.com/ischerr/Scottish-Energy-Statistics-Hub/blob/master/Structure/2%20-%20Renewables/Electricity/RenElecCapacity.R) - UI Selectors code:*

`selectInput(ns("YearSelect"), "Year:", c(max(LARenCap$Year):min(LARenCap$Year)), selected = max(LARenCap$Year), multiple = FALSE,
                                             selectize = TRUE, width = NULL, size = NULL)`

`selectInput(ns("TechSelect"), "Tech:", c(unique(names(LARenCap[4:10]))), selected = "Total Renewable", multiple = FALSE,
                                             selectize = TRUE, width = "300px", size = NULL)`
 

*[RenElecCapacity.R ](https://github.com/ischerr/Scottish-Energy-Statistics-Hub/blob/master/Structure/2%20-%20Renewables/Electricity/RenElecCapacity.R) - 
Server variable code:* 

`Year = as.numeric(input$YearSelect)`

`Tech = as.character(input$TechSelect)`


For small files, it is fine to just load them in their entirety. However, for large files that may be too much of a memory drain, it would be preferable to load only the category names you require as a list.