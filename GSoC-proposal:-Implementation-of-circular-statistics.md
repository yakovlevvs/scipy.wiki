# GSoC proposal: Implementation of circular statistics
## Abstract
The goal of the project is to implement circular statistics functionality
in scipy.stats. Circular stats is an important particular case of mathematical statistisc. It is widely used in astronomy, biology and other fields of sciense. Despite of this, existing in scipy.stats functionality for it is insufficient.

There exist several Python packages related to this theme, but most of them
has some shortcomings. Also, it will be very conveniently to have this
functionality in SciPy. It will simplify users work because they will not
have to search and install other packages.

Related issues: [#6644](https://github.com/scipy/scipy/issues/6644), [#4598](https://github.com/scipy/scipy/issues/4598)

## Overview of existing toolboxes:
* astropy.stats
* https://github.com/circstat/pycircstat
* http://josef-pkt.github.io/pages/packages/circularstats/circular.html

## Circular statistics specificity:
* One of the most significant characteristics of distribution is pdf. In circular statistics it is a periodic function: pdf(x+2*pi*k) = pdf(x)
* Wrapping. Wrapped disribution is a distribution with cdf satisfying the next condition:
![1](https://github.com/yakovlevvs/scipy/blob/f8f0ad9d69b8dfe877b77ae7853aa8530f4a9787/1.png) . The question about methods of summation is now open. I am looking for any assymptotic methods for known distributions.

## Planned functionality:
1) Base class rv_circular that will provide infrastructure for distributions
characteristics. List of supposed characteristics:

* pdf - probability density function,
* cdf - cumulative distribution function,
* moments,
* mean,
* dispersion,
* standard deviation,
* percentiles,
* median,
* rvs
* entropy,
* kurtosis,
* skewness.



2) Derived classes for distributions. Methods for calculating values of
characteristics can be redefined in this classes. List of supposed
distributions:

* Uniform distribution,

* Triangular distribution,

* Cardioid distribution,

* Wrapped distributions: Cauchy, Normal, Von Mises.



3) Functions for statistical tests:

* Tests of uniformity and Goodness-of-Fit.

* Tests related to Von Mises distribution: tests for mean and concentration
parameters, multi-sample tests.

* Some non-parametric tests.

This is a little prototype of future functionality:

https://github.com/yakovlevvs/Circular-Statistics

It is very raw and will be rewritten; I created this just to demonstrate my
vision of how it will be arranged.



## Approximate timeline:

April: Reading books, understanding related mathematics;

May – June, 20: Implementing rv_circular class, documentation and tests for
it;

June, 20 – July, 10: Implementing distribution classes;

July, 10 – August, 20: Implementing statistical tests and point estimations;



## Related literature:

Kanti V. Mardia, Peter E. Jupp: Directional statistics, 2000.

Jammalamadaka, S. Rao. Topics in circular statistics / S. Rao
Jammalamadaka, A. SenGupta.

## About me:

Name: Vladislav Iakovlev

E-mail: iavlaserg@gmail.com

University: HSE, Moscow, Russia.