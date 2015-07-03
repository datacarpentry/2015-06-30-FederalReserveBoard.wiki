# Shiny lesson Notes

* Shiny overview: http://shiny.rstudio.com/tutorial/lesson1/
* Repository containing the Shiny demo: https://github.com/msmorul/datacarpentry-shiny
    Click the 'Download zip' link on the right-hand side of the page to get a local copy of the code.
* Remember, if you are running / installing this demo on your own computer inside the fed, you will have to change your CRAN mirror settings. 

## Prepare and test environment

* Install shiny package, load library
* runExample("01_hello")

## Project layout

Shiny consists of two files, a ui.R and server.R, one is used to draw the webpage that you see, the other can update elements on that page from the server. You can then run your shiny app using the runApp function.

''exercise''

* Create your own copy of ui.R and shiny.R from the example and save them into your src directory.
* Run your new shiny app by calling runApp.

## ui.R

Copy the following code to your ui.R file.
    
    library(shiny)
    gapminder <- read.csv('../data/gapminder-FiveYearData.csv')
    # Define UI for application that draws a histogram
    shinyUI(fluidPage(  
  
      # Application title
      titlePanel("Gapminder Demo"),
  
      # Sidebar with a slider input for the number of bins
      sidebarLayout(
        sidebarPanel(
              # 
              # Create a two-position slider to select a date range from all possible years.
              #
              sliderInput("year",
                  "Date",
                  #
                  # By default, sliderInput will format numbers like 1,957. Since we want to see 
                  # 1957 we have to set the seperator to be blank "". Comment out this line and restart
                  # your application to see how it changes
                  # 
                  sep="",
                  #
                  # Set the beginning and end values for the slider.
                  #
                  min = min(gapminder$year),
                  max = max(gapminder$year),
                  #
                  # Set the starting position for the draggable part of the slider. By passing a vector
                  # we can have multiple handles on a single slider
                  #
                  value=c(min(gapminder$year),max(gapminder$year))
      
                  ),
          #
          # Create a checkbox list from our contents which will be available at input$continents
          #
          checkboxGroupInput(
                "continents",
                "Continents",
                levels(gapminder$continent),
                ) 
    
        ), # end sidebarpanel
    
        # Show a plot of the generated distribution
        # We can write a plot to this at output$distPlot
    
        mainPanel(
          plotOutput("distPlot")
        )
    
      ) #End sidebarlayout
    ))

## server.R

Copy the following code to your server.R file

    library(shiny)
    library(ggplot2)
    library(plyr)

    gapminder <- read.csv('../data/gapminder-FiveYearData.csv')
    # Define server logic required to draw a histogram
    shinyServer(function(input, output) {
  
      output$distPlot <- renderPlot({
        # filter gapminde using the input$year and input$continent controls
        plot <- ggplot(data=gapminder[gapminder$year > input$year[1] & gapminder$year < input$year[2] & gapminder$continent %in% input$continents,], aes(x=year,y=lifeExp,by=country,color=continent)) + geom_line()
    
        #
        # We have to call print in order to transform our ggplot output into something which renderPlot expects
        #
        print(plot)
      })
    })
