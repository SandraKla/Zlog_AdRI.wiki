**Welcome to the Zlog_AdRI Wiki!**

<img src="https://github.com/SandraKla/Zlog_AdRI/blob/master/www/Logo.svg" width="225px" height="150px" align="right"/>

This Shiny App computes the zlog values of the preceding and the subsequent reference interval for different analytes for each age group. If the zlog value deviates significantly from -1.96 to 1.96, the reference intervals should possibly be renewed. The lower reference limits (LL) and upper reference limits (UL) can transform any result x into a zlog value using the following equation: 

zlog(x) = (log(x)–(log(LL)+ log(UL))/2)*3.92/(log(UL)–log(LL))

The [CALIPER](https://caliper.research.sickkids.ca/#/) dataset with age-dependent reference intervals has been implemented into this Shiny App. For this purpose, the data was brought into the appropriate shape for the analysis from the table [Supplemental Table 2](https://academic.oup.com/clinchem/article/58/5/854/5620695#supplementary-data) from *Age-Specific and Sex-Specific Pediatric Reference Intervals for 40 Biochemical Markers*.
For new data use the CALIPER-Dataset as [template](https://github.com/SandraKla/Zlog_AdRI/blob/master/data/CALIPER.csv) with the columns: 

* **CODE**: Name of the analyte ("Calcium") 
* **LABUNIT**: Unit of the analyte ("mmol/L")
* **SEX**: "M" for male, "F" for female and "MF" for both
* **UNIT**: Unit of the age range in "year", "month", "week" or "day"
* **AgeFrom**: Start of the age range 
* **AgeUntil**: End of the age range 
* **LowerLimit**: Start of the reference interval (LL)
* **UpperLimit** Start of the reference interval (UL)

Link to the publication: [A zlog-based algorithm and tool for plausibility checks of reference intervals](https://www.degruyter.com/document/doi/10.1515/cclm-2022-0688/html)

<img src="https://github.com/SandraKla/Zlog_AdRI/blob/master/docs/shiny.png"/>
<img src="https://github.com/SandraKla/Zlog_AdRI/blob/master/docs/table.png"/>

## Versions 

* [R](https://www.r-project.org) ≥ 4.1.2
* [DT](https://cran.r-project.org/web/packages/DT/index.html) ≥ 0.21
* [shiny](https://cran.r-project.org/web/packages/shiny/index.html) ≥ 1.7.1
* [shinydashboard](https://cran.r-project.org/web/packages/shinydashboard/index.html) ≥ 0.7.2

Older versions may also work, but full functionality is not guaranteed.

## Contact

You are welcome to:
- Submit suggestions and Bugs at: https://github.com/SandraKla/Zlog_AdRI/issues
- Make a pull request on: https://github.com/SandraKla/Zlog_AdRI/pulls
- Write an Email with any questions and problems to: s.klawitter@ostfalia.de

## References

David A Colantonio, Lianna Kyriakopoulou, Man Khun Chan, Caitlin H Daly, Davor Brinc, Allison A Venner, Maria D Pasic, David Armbruster, Khosrow Adeli, Closing the Gaps in Pediatric Laboratory Reference Intervals: A CALIPER Database of 40 Biochemical Markers in a Healthy and Multiethnic Population of Children, Clinical Chemistry, Volume 58, Issue 5, 1 May 2012, Pages 854–868, [10.1373/clinchem.2011.177741](https://doi.org/10.1373/clinchem.2011.177741)

Hoffmann, G., Klawonn, F., Lichtinghagen, R. & Orth, M. (2017). The zlog value as a basis for the standardization of laboratory results. LaboratoriumsMedizin, 41(s1), 20170135. [10.1515/labmed-2017-0135](https://doi.org/10.1515/labmed-2017-0135)