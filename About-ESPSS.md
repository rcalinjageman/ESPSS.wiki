ESPSS is a project to bring the estimation approach to SPSS.

## What is the estimation approach?
What is the estimation approach (aka the "New Statistics")?  It is a way of doing inferential statistics that emphasizes effect sizes, confidence intervals, meta-analysis, sample-size planning, and open science.  The estimation approach is built on the same mathematical foundation as null-hypothesis significance testing (p values; ugh!), but it provides more information to help you make better inferences about the data you have collected.  Want to know more?  Here's an undergrad-level textbook that presumes no prior knowledge of statistics:  [Introduction to the New Statistics](https://www.amazon.com/Introduction-New-Statistics-Estimation-Science-ebook/dp/B01LZDQBS8/ref=sr_1_1?ie=UTF8&qid=1495558841&sr=8-1&keywords=calin-jageman).

## What is ESPSS
ESPSS is a set of extension modules for SPSS.  That is, they are add-ons which, once installed into SPSS give you new menu commands and new syntax commands.  The extensions are written in Python but also rely on a healthy dose of good old fashioned SPSS syntax.  The current extension modules within ESPSS are:
- ETTEST - for estimating the difference between two independent means.  In the NHST world, this is an independent-samples t-test.  What's different about ETTEST?  Well, it emphasizes what you should really care about, the difference between the two means and the confidence interval for this difference.  In addition, it calculates a standardized effect size measure, Cohen's d, and its confidence interval, giving you a way of comparing the difference you found to other results using different measurement scales.  The ETTEST routine does report the standard t, df, and p for the NHST approach...but you'd be better off ignoring that.
- EPAIRED - for estimating the difference between two related means.  In the NHST world, this is a paired samples t-test.  Similar to ETTEST, EPAIRED emphasizes the difference between the means and their CI and provides Cohen's d and its CI.

## Still to come
Correlations, Proportions, One-sample tests, one-way ANOVA...

## Credits
I'll compile a list of sources here soon.






