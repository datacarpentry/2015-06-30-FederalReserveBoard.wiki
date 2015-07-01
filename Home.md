## Data Carpentry Workshop
### Federal Reserve Board
**Location: **

**June 30th - July 1st, 2015**

<br>**Time:** 8:30am - 4:30pm

Etherpad: [https://datacarpentry.etherpad.mozilla.org/69](https://datacarpentry.etherpad.mozilla.org/69)

1. [General Information](#general) <br>
   1.1 [Planning team](#team) <br>
   1.2 [About](#about) <br>
   1.3 [Logistics](#logistics) <br>
   1.4 [Data and Materials](#materials)<br>
   1.5 [Schedule](#schedule) <br>
2. [Before the workshop](#before) <br>
    2.1 [Setup Instructions](#setup) <br>
    2.2 [Workshop Survey](#surveys) <br>
3. [Workshop materials](#materials)

## <a name="general"></a>General Information 

Data Carpentry's aim is to teach researchers basic concepts, skills, and tools for working with data so that they can get more done in less time, and with less pain.

Our curriculum includes: [more detailed schedule](#schedule)
* Day 1 morning: Data organization in spreadsheets and data cleaning with OpenRefine
* Day 1 afternoon: Introduction to R
* Day 2 morning: Data analysis and visualization in R
* Day 2 afternoon: Data management in SQL

The concepts, skills, and tools we teach are domain-independent, but example problem cases and datasets will be taken from organismal and evolutionary biology, biodiversity science, ecology, and environmental science.

Data Carpentry's teaching is hands-on, so participants are required to bring their own laptops. (We will provide instructions on setting up the required software several days in advance) There are no pre-requisites, and we will assume no prior knowledge about the tools.

### <a name="team"></a>Planning team
**Organizer:** Alice Allen
**Instructors:** Mike Smorul (SESYNC) and Tracy Teal (Data Carpentry)

### <a name="about"></a>About
**Who:** The course is aimed at graduate students, postdocs, research staff, and other researchers. 
<br> **Skill Level:** Beginner. There are no pre-requisites, and we will assume no prior knowledge about the tools. 
<br> **Requirements:** Participants must bring a laptop with a few specific software packages installed. If you will be travelling from out of town, you will need to make your own travel arrangements.
<br> **Contact:** Please email <a href=mailto:tkteal@datacarpentry.org>tkteal@datacarpentry.org</a> for questions and information not covered here.
<br> **Twitter:** @datacarpentry
<br> **Registration:** Prior registration is required for attending this workshop

## <a name="logistics"></a>Logistics

**Workshop Location:** 

Any other logistics information - lunch, internet, etc will be included here. 


<a name="materials"></a>
###Schedule and Workshop Materials

#### About the Data
In this workshop, we will be using a subset of the Gapminder dataset [http://www.gapminder.org](http://www.gapminder.org). This is world wide statistical data collected and curated to allow for 
a 'fact based worldview'. This data includes things like employment rates, birth rates, death rates, % of GDP that's Agriculture and many, many more data types. There are currently 519 overall, with time series for each. 

In this workshop we're going to be focusing just on
- Country
- Continent
- Year data was collected
- Life expectancy at birth
- Total population
- per-capita GDP

We'll work with this data as a spreadsheet and read it in to R and SQL. It is also available as an R package
[https://github.com/jennybc/gapminder](https://github.com/jennybc/gapminder)
and there are some nice summary statistics and visualizations. 

There's also a great TED talk by Hans Rosling on this dataset and some awesome statistics.  
[http://www.ted.com/talks/hans_rosling_shows_the_best_stats_you_ve_ever_seen?language=en](http://www.ted.com/talks/hans_rosling_shows_the_best_stats_you_ve_ever_seen?language=en)

**Downloading the data**  
Download the data for this workshop from [https://www.dropbox.com/s/t6b8z6h0ib8uw02/gapminder.zip?dl=0](https://www.dropbox.com/s/t6b8z6h0ib8uw02/gapminder.zip?dl=0)  
The data includes
* Messy spreadsheet data - gapminder-messy.xls or gapminder-messy.xlsx
* Messy data for cleaning in OpenRefine - gapminder-messy-openrefine.csv
* Clean data for R and SQL - gapminder-FiveYearData.csv

**Lesson materials**
* [Spreadsheet lessons](http://tracykteal.github.io/gapminder-spreadsheet/)
* [OpenRefine lessons](https://github.com/tracykteal/openrefine-gapminder/blob/gh-pages/00-starting-with-OpenRefine.md)
* [R lessons](http://tracykteal.github.io/r-novice-gapminder/)
* [SQL lessons]

<a name="schedule"></a>
### Day 1
<table>
<tr><td>8:30</td><td>Welcome and Introduction</td></tr>
<tr><td>9:00</td><td><a href=http://tracykteal.github.io/gapminder-spreadsheet/>Data organization in spreadsheets</a></td></tr>
<tr><td>10:15</td><td>Coffee</td></tr>
<tr><td>10:45</td><td><a href=https://github.com/tracykteal/openrefine-gapminder/blob/gh-pages/00-starting-with-OpenRefine.md>OpenRefine for data cleaning</a></td></tr>
<tr><td>12:00</td><td>Lunch</td></tr>
<tr><td>1:00</td><td>
Introduction to RStudio and R<br>
- <a href=http://tracykteal.github.io/r-novice-gapminder/01-rstudio-intro.html>RStudio Introduction</a><br>
- <a href=http://tracykteal.github.io/r-novice-gapminder/02-project-intro.html>Setting up a project in RStudio</a><br>
- <a href=http://tracykteal.github.io/r-novice-gapminder/03-seeking-help.html>Getting help</a>
</td></tr>
<tr><td>2:30</td><td>Coffee</td></tr>
<tr><td>2:45</td><td>Data types in R<br>
- <a href=http://tracykteal.github.io/r-novice-gapminder/04-data-structures-part1.html>Data structures part 1</a><br>
- <a href=http://tracykteal.github.io/r-novice-gapminder/05-data-structures-part2.html>Data structures part 2</a><br>
- <a href=http://tracykteal.github.io/r-novice-gapminder/06-data-subsetting.html>Data subsetting</a><br>
</td></tr>
<tr><td>4:00</td><td>Wrap up</td></tr>
</table>

### Day 2
<table>
<tr><td>8:30</td><td>Introducing Day 2</td></tr>
<tr><td>8:45</td><td>Functions and plotting in R<br>
- Review dataframes
- <a href=http://tracykteal.github.io/r-novice-gapminder/08-plot-ggplot2.html>ggplot for Plotting</a>
- <a href=http://www.cookbook-r.com/Graphs/>R Cookbook for Plotting</a>
- <a href=http://tracykteal.github.io/r-novice-gapminder/11-writing-data.html>Writing data</a><br>
</td></tr>
<tr><td>10:15</td><td>Coffee</td></tr>
- <a href=http://tracykteal.github.io/r-novice-gapminder/07-functions.html>Functions</a><br>
<tr><td>10:45</td><td>Control flow, writing data and using plyr for subsetting<br>
- <a href=http://tracykteal.github.io/r-novice-gapminder/10-control-flow.html>Control flow - if, else, while, for</a><br>

- <a href=http://tracykteal.github.io/r-novice-gapminder/12-plyr.html>plyr for subsetting data</a><br>
- <a href=http://tracykteal.github.io/r-novice-gapminder/13-wrap-up.html>Wrap up</a><br>
</td></tr>
<tr><td>12:00</td><td>Lunch</td></tr>
<tr><td>1:00</td><td>SQL for data management
</td></tr>
<tr><td>2:30</td><td>Coffee</td></tr>
<tr><td>3:00</td><td>SQL, R and capstone</td></tr>
<tr><td>4:00</td><td>Wrap up</td></tr>
</table>

#### Additional Materials

### <a name="before">Before the Workshop

### <a name="setup"></a>Setup and Software Installation

To participate in this Data Carpentry workshop, you will need working copies of the software described at the setup page. For this workshop, it will be in a computer lab and the software has already been installed. For information on what was installed and how to install it on different operating systems, information is here:

[Setup Instructions](http://datacarpentry.github.io/2015-06-30-FederalReserveBoard/install.html)

### <a name="surveys"></a>Workshop surveys

You will receive a post-workshop survey after the workshop so you can provide feedback and help us gauge the effectiveness of the materials. 