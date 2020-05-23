The automated build includes two method of testing the PRNG's randomness.

## Accord.NET machine learning framework
The [statistical analysis](http://accord-framework.net/docs/html/N_Accord_Statistics_Analysis.htm) tools of Accord.NET have been very useful. Specifically the following thest for significant deviations from uniform continuous distributions:

* [Kolmogorov-Smirnov](http://accord-framework.net/docs/html/T_Accord_Statistics_Testing_KolmogorovSmirnovTest.htm)
* [Shapiro-Wilk](http://accord-framework.net/docs/html/T_Accord_Statistics_Distributions_Univariate_ShapiroWilkDistribution.htm)
* [Lilliefors](http://accord-framework.net/docs/html/T_Accord_Statistics_Testing_LillieforsTest.htm)

## Chi-squared test
This uses [John Walker's](https://www.fourmilab.ch/random/) ent tool to assert that the PRNG's output falls within acceptable randomness limits. Chi-square is sensitive to sample size, so the test uses 100MBs of random output.