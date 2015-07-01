# Day 2 R Schedule

## Create script

Create a new file called gapminder.R. In that file place the following:

    CRAN Configuration
    gapminder <- read.csv('../../Desktop/gapminder-FiveYearData.csv')

## Review subsetting

**Show info about a dataframe**

    str(gapminder)

**select by index, full column**

    head(gapminder[3])

**select rows by index**

    head(gapminder[1:3],)
Remember: items are returned in order requested by vector

    head(gapminder[c(1,3,5),)

**Ordered results**

This will return the indexes of what we want sorted.

    order(gapminder$year)
This result list of indexes can be used to pull results in any order

    gapminder[order(gapminder$year),]

**select by name**

    gapminder$country
    
**filtering**

    gapminder[gapminder$country == "Zambia"]
    gapminder[gapminder$country == "Zambia" & gapminder$year < 1980]

**Exercises**

* Extract all observations from 1957
* Sort those results by country

## ggplot

**Exercises**

* Show life expectency for 'Zambia' and 'Canada'
* Change to geom_line

