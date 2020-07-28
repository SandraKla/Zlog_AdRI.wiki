**Welcome to the Zlog_AdRI wiki!**

<img src="https://github.com/SandraKla/Zlog_AdRI/blob/master/www/Logo.svg" width="225px" height="150px" align="right"/>

This Shiny App computes for each age group the zlog values of the preceding and the subsequent age group for different analytes. If the zlog value deviates significantly, the reference intervals should possibly be renewed with the Shiny App [Age-dependent-Reference-Intervals](https://github.com/SandraKla/Age-dependent-Reference-Intervals) in order to obtain age-dependent reference intervals. 

The lower and upper reference limits _LL_ and _UL_ can transform any result x into a zlog value using the following equation:

zlog = (log(x)–(log(LL)+log(UL))/2) * 3.92/(log(UL)–log(LL)) ⋅

## Versions 

* [R](https://www.r-project.org): Version 3.6.1 (_Action of the Toes_)
* [DT](https://cran.r-project.org/web/packages/DT/index.html): Version 0.11
* [shiny](https://cran.r-project.org/web/packages/shiny/index.html): Version 1.4.0

## Contact

Please contact the developer under the Email-adress: _sandrakla97@web.de_, if you have any questions or problems.

## References

David A Colantonio, Lianna Kyriakopoulou, Man Khun Chan, Caitlin H Daly, Davor Brinc, Allison A Venner, Maria D Pasic, David Armbruster, Khosrow Adeli, Closing the Gaps in Pediatric Laboratory Reference Intervals: A CALIPER Database of 40 Biochemical Markers in a Healthy and Multiethnic Population of Children, Clinical Chemistry, Volume 58, Issue 5, 1 May 2012, Pages 854–868, [https://doi.org/10.1373/clinchem.2011.177741](https://doi.org/10.1373/clinchem.2011.177741)

Hoffmann, G., Klawonn, F., Lichtinghagen, R., & Orth, M. (2017). Der zlog-Wert als Basis für die Standardisierung von Laborwerten, Journal of Laboratory Medicine, 41(1), 23-32. [https://doi.org/10.1515/labmed-2016-0087](https://doi.org/10.1515/labmed-2016-0087)