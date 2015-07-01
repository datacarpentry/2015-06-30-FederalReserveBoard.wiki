# Shiny lesson Notes

* Shiny overview: http://shiny.rstudio.com/tutorial/lesson1/

## Prepare and test environment

* Install shiny package, load library
* runExample("01_hello")

## Project layout

Shiny consists of two files, a ui.R and server.R, one is used to draw the webpage that you see, the other can update elements on that page from the server. You can then run your shiny app using the runApp function.

''exercise''

* Create your own copy of ui.R and shiny.R from the example and save them into your src directory.
* Run your new shiny app by calling runApp.

## replacing a plot with ggplot
    library(ggplot)
    gapminder <- read.csv('../../../Desktop/gapminder/gapminder-FiveYearData.csv')


    output$distPlot <- renderPlot({
     
        plot <- ggplot(data=gapminder, aes(x=year,y=V1,by=continent,color=continent)) + geom_plot()
        print(plot)
    })