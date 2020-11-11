**Welcome to the Zlog_AdRI Wiki!**

<img src="https://github.com/SandraKla/Zlog_AdRI/blob/master/www/Logo.svg" width="225px" height="150px" align="right"/>

This Shiny App computes the zlog values of the preceding and the subsequent reference interval for different analytes for each age group. If the zlog value deviates significantly from -1.96 to 1.96, the reference intervals should possibly be renewed. 

For example with the Shiny App [Age-dependent-Reference-Intervals](https://github.com/SandraKla/Age-dependent-Reference-Intervals) in order to obtain age-dependent reference intervals. 

***

The lower reference limits (LL) and upper reference limits (UL) can transform any result x into a zlog value using the following equation: 

<img src="https://render.githubusercontent.com/render/math?math={zlog=(log(x) - \frac{log(UG) %2B log(OG)}{2}}) * \frac{3.92}{log(OG) - log(UG)}" align="center">

***

The [CALIPER](https://caliper.research.sickkids.ca/#/) dataset with age-dependent reference intervals has been implemented into this Shiny App. For this purpose, the data was brought into the appropriate shape for the analysis from the table [Supplemental Table 2](https://academic.oup.com/clinchem/article/58/5/854/5620695#supplementary-data) from Age-Specific and Sex-Specific Pediatric Reference Intervals for 40 Biochemical Markers.
For new data use the CALIPER-Dataset as [template](https://github.com/SandraKla/Zlog_AdRI/blob/master/data/CALIPER.csv) with the columns, like in the CALIPER-Dataset in row 25: `Calcium  mmol/L   M year       0        1       2.13       2.74`: 

* **CODE**: Name of the analyte ("Calcium") 
* **LABUNIT**: Unit of the analyte ("mmol/L")
* **SEX**: "M" for male and "F" for female
* **UNIT**: Unit of the age range in "year", "month", "week" or "day"
* **AgeFrom**: Start of the age range 
* **AgeUntil**: End of the age range 
* **LowerLimit**: Start of the reference interval (LL)
* **UpperLimit** Start of the reference interval (UL)



## Versions 

* [R](https://www.r-project.org): ≥ 3.6.1 
* [DT](https://cran.r-project.org/web/packages/DT/index.html): ≥ 0.13
* [shiny](https://cran.r-project.org/web/packages/shiny/index.html): ≥ 1.4.0

## Contact

Please contact the developer under the email address _sandrakla97@web.de_ if you have any questions or problems.

## References

David A Colantonio, Lianna Kyriakopoulou, Man Khun Chan, Caitlin H Daly, Davor Brinc, Allison A Venner, Maria D Pasic, David Armbruster, Khosrow Adeli, Closing the Gaps in Pediatric Laboratory Reference Intervals: A CALIPER Database of 40 Biochemical Markers in a Healthy and Multiethnic Population of Children, Clinical Chemistry, Volume 58, Issue 5, 1 May 2012, Pages 854–868, [https://doi.org/10.1373/clinchem.2011.177741](https://doi.org/10.1373/clinchem.2011.177741)

Hoffmann, G., Klawonn, F., Lichtinghagen, R., & Orth, M. (2017). Der zlog-Wert als Basis für die Standardisierung von Laborwerten, Journal of Laboratory Medicine, 41(1), 23-32. [https://doi.org/10.1515/labmed-2016-0087](https://doi.org/10.1515/labmed-2016-0087)