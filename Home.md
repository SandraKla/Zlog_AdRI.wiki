**Welcome to the Zlog_AdRI wiki!**

<img src="https://github.com/SandraKla/Zlog_AdRI/blob/master/www/Logo.svg" width="225px" height="150px" align="right"/>

This Shiny App computes the zlog values of the preceding and the subsequent reference interval for different analytes for each age group. If the zlog value deviates significantly from -1.96 to 1.96, the reference intervals should possibly be renewed with the Shiny App [Age-dependent-Reference-Intervals](https://github.com/SandraKla/Age-dependent-Reference-Intervals) in order to obtain age-dependent reference intervals. 

The lower and upper reference limits LL and UL can transform any result x into a zlog value using the following equation: 

`zlog = (log(x)–(log(LL)+log(UL))/2) * 3.92/(log(UL)–log(LL))` 

For new data use the [Template](https://github.com/SandraKla/Zlog_AdRI/blob/master/data/CALIPER.csv) with the columns: **CODE** (name of the analyte); **CODE2** (details of the analyte); **LABUNIT** (unit of the analyte); **SEX**; **UNIT** (unit of the age range in year/month/week/day); **AgeFrom** and **AgeUntil** (age range); **LowerLimit** and **UpperLimit** (reference intervals).

## Data from the CALIPER Study

The [CALIPER](https://caliper.research.sickkids.ca/#/) dataset with age-dependent reference intervals has been implemented into this Shiny App. For this purpose, the data was brought into the appropriate shape for the analysis from the table [Supplemental Table 2](https://academic.oup.com/clinchem/article/58/5/854/5620695#supplementary-data) from Age-Specific and Sex-Specific Pediatric Reference Intervals for 40 Biochemical Markers.

## Versions 

* [R](https://www.r-project.org): Version 3.6.1 (_Action of the Toes_)
* [DT](https://cran.r-project.org/web/packages/DT/index.html): Version (0.11) | 0.13 | 0.15
* [shiny](https://cran.r-project.org/web/packages/shiny/index.html): Version 1.4.0 | 1.4.0.2

## Contact

Please contact the developer under the email address _sandrakla97@web.de_ if you have any questions or problems.

## References

David A Colantonio, Lianna Kyriakopoulou, Man Khun Chan, Caitlin H Daly, Davor Brinc, Allison A Venner, Maria D Pasic, David Armbruster, Khosrow Adeli, Closing the Gaps in Pediatric Laboratory Reference Intervals: A CALIPER Database of 40 Biochemical Markers in a Healthy and Multiethnic Population of Children, Clinical Chemistry, Volume 58, Issue 5, 1 May 2012, Pages 854–868, [https://doi.org/10.1373/clinchem.2011.177741](https://doi.org/10.1373/clinchem.2011.177741)

Hoffmann, G., Klawonn, F., Lichtinghagen, R., & Orth, M. (2017). Der zlog-Wert als Basis für die Standardisierung von Laborwerten, Journal of Laboratory Medicine, 41(1), 23-32. [https://doi.org/10.1515/labmed-2016-0087](https://doi.org/10.1515/labmed-2016-0087)