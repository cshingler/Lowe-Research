Spring2024
================
2026-02-12

\#Loading files into R

\#Changing variables to numerics - consent and ibdiplo - 1 = Yes, 0 =
No - prolif_safer and ww2 - converted to scale 1-5 with 1 being Strongly
disagree and 5 being Strongly agree - us_child - scale of 1-3 - 1 =
“Yes, the United States and US territories *only*” - 2 = “Yes, but I
*also* grew up in at least one country outside the United States” - 3 =
“No, I grew up in a country or countries outside the United States”

\#January 2024

\#Summary Stats for Jan 2024, correlation between prolif_safer and ww2

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##     1.0     1.0     1.0     1.5     2.0     4.0       1

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   1.000   3.000   4.000   3.636   4.500   5.000       2

    ##    Length     Class      Mode 
    ##        13 character character

    ## [1] 0.1930468

![](Spring2024_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

    ## `geom_smooth()` using formula = 'y ~ x'

![](Spring2024_files/figure-gfm/unnamed-chunk-6-2.png)<!-- -->

\#April 2024

# Summary Statistics of April 2024 data, correlation between prolif_safer and ww2

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##    1.00    1.00    1.50    1.75    2.00    5.00       1

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   1.000   1.000   2.000   1.909   2.000   4.000       2

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##    0.00    5.00   20.00   20.92   30.00   50.00

    ## [1] 0.5138915

![](Spring2024_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

    ## `geom_smooth()` using formula = 'y ~ x'

![](Spring2024_files/figure-gfm/unnamed-chunk-9-2.png)<!-- -->

\#Paired t-test

    ## 
    ## ============================
    ## Variable: prolif_safer 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = -1.2423, df = 10, p-value = 0.2425
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -1.2698260  0.3607351
    ## sample estimates:
    ## mean difference 
    ##      -0.4545455 
    ## 
    ## 
    ## ============================
    ## Variable: ww2 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = 5.2372, df = 9, p-value = 0.0005367
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  0.9088996 2.2911004
    ## sample estimates:
    ## mean difference 
    ##             1.6 
    ## 
    ## 
    ## ============================
    ## Variable: nuc_risk 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = 1.1232, df = 12, p-value = 0.2833
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -2.602723  8.141184
    ## sample estimates:
    ## mean difference 
    ##        2.769231 
    ## 
    ## 
    ## ============================
    ## Variable: abstract 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = -1.4771, df = 12, p-value = 0.1654
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.38077896  0.07308666
    ## sample estimates:
    ## mean difference 
    ##      -0.1538462 
    ## 
    ## 
    ## ============================
    ## Variable: concrete_human 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = 0, df = 12, p-value = 1
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.246702  0.246702
    ## sample estimates:
    ## mean difference 
    ##               0 
    ## 
    ## 
    ## ============================
    ## Variable: concrete_material 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = -1.4771, df = 12, p-value = 0.1654
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.38077896  0.07308666
    ## sample estimates:
    ## mean difference 
    ##      -0.1538462 
    ## 
    ## 
    ## ============================
    ## Variable: concrete_societal 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = 2.3094, df = 12, p-value = 0.03952
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  0.01739888 0.59798573
    ## sample estimates:
    ## mean difference 
    ##       0.3076923 
    ## 
    ## 
    ## ============================
    ## Variable: environment 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = 1.4771, df = 12, p-value = 0.1654
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.07308666  0.38077896
    ## sample estimates:
    ## mean difference 
    ##       0.1538462 
    ## 
    ## 
    ## ============================
    ## Variable: concrete_security 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = 1.8974, df = 12, p-value = 0.0821
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.0342312  0.4957697
    ## sample estimates:
    ## mean difference 
    ##       0.2307692 
    ## 
    ## 
    ## ============================
    ## Variable: location 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = 0.56195, df = 12, p-value = 0.5845
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.2213251  0.3751712
    ## sample estimates:
    ## mean difference 
    ##      0.07692308 
    ## 
    ## 
    ## ============================
    ## Variable: cant_imagine 
    ## 
    ##  Paired t-test
    ## 
    ## data:  spring_2024_merged[[paste0(v, "_pre")]] and spring_2024_merged[[paste0(v, "_post")]]
    ## t = NaN, df = 12, p-value = NA
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  NaN NaN
    ## sample estimates:
    ## mean difference 
    ##               0

\#Important

correlation between prolif_safer and ww2 is 0.1930468 in January,
increases to 0.5138915 in April. Change is +0.3208447.

Looking at t-test results, changes in ww2 and concrete_societal are
significant at the 0.05 level, concrete_security is significant at the
0.10 level.
