# GSoC proposal: Implementation of circular statistics
## Contact information:

Name: Vladislav Iakovlev

E-mail: iavlaserg@gmail.com

Phone: +79169411871

## About me:

My name is Vladislav Iakovlev, I am a master student of Department of Applied Mathematics, HSE, Moscow, Russia. I have experience in using Python to solve some problems in my scientific work. Also, I have knowledge of C, C++ and MATLAB.  


## Abstract
The goal of the project is to implement circular statistics functionality
in scipy.stats. This will be a subpackage `scipy.stats.circular`. Circular stats is an important particular case of mathematical statistisc. It is widely used in astronomy, biology and other fields of science. Despite of this, existing in `scipy.stats` functionality for it is insufficient.

There exist several Python packages related to this theme, but most of them
are translations of other toolboxes or are private. Also, it will be very conveniently to have this
functionality in SciPy. It will simplify users work because they will not
have to search and install other packages.

Related issues: [#6644](https://github.com/scipy/scipy/issues/6644), [#4598](https://github.com/scipy/scipy/issues/4598)

## Overview of existing toolboxes:
* https://github.com/circstat/pycircstat
* http://josef-pkt.github.io/pages/packages/circularstats/circular.html
* [astropy.stats](http://docs.astropy.org/en/stable/stats/index.html#module-astropy.stats)

## Circular statistics specificity:
* The most significant characteristics of every distribution are `pdf` (probability density function) and `cdf` (cumulative distribution function). In circular statistics it satisfy the next special conditions: 

pdf(x+2*pi*k) = pdf(x)

cdf(x+2*pi)-cdf(x) = 1
* Wrapping. Wrapped disribution is a distribution with cdf satisfying the next condition:
![1](https://github.com/yakovlevvs/scipy/blob/f8f0ad9d69b8dfe877b77ae7853aa8530f4a9787/1.png) . The question about methods of summation is now open. I am looking for any assymptotic methods for known distributions.

## Structure of package:
1) Base class `rv_circular`. This is an analogous to other rv_* class that provide infrastructure for distribution
characteristics. This class contains the following methods:
`__init__`, `pdf`, `_pdf`, `cdf`, `_cdf`,  
* cdf - cumulative distribution function,
* moments,
* mean,
* dispersion,
* standard deviation,
* percentiles,
* median,
* rvs,
* entropy,
* kurtosis,
* skewness.



2) Derived classes for distributions. Methods for calculating values of
characteristics can be redefined in this classes. List of supposed
distributions:

* Uniform distribution,

* Triangular distribution,

* Cardioid distribution,

* Wrapped distributions: Cauchy, Normal, Von Mises, exponential, assymetric Laplase.

3) Infrastrusture for frozen distributions.

4) Functions for statistical tests:

* Tests of uniformity and Goodness-of-Fit: Rao's test, Rayleigh test, V test, Ajne test.

* Tests related to Von Mises distribution: tests for mean and concentration
parameters, multi-sample tests.


This is a short draft of the future functionality:

https://github.com/yakovlevvs/Circular-Statistics




## Timeline:

### Community bonding period (May 05 - May 29):
* Reading of literature on circular statistics;
* Discussion with the mentors about implementation details;
### Week 1 (May 30 - June 05)
* Implement initiation method in `rv_circular` class;
* Create basic documentation for it;
### Weeks 2-3 (June 06 - June 19)
* Implement methods of `rv_circular`: `pdf`, `cdf`, ... (listed above);
* Testing of these methods;
### Week 4 (June 20 - June 26)
This period coincides with the examination session at my university.
* Create documentation to all methods of `rv_circular`;
### Weeks 5-6 (June 27 - July 10)
* Implement classes for distributions (listed above), documentation and tests;
### Weeks 7-8 (July 11 - July 24)
* Implement infrastructure for frozen distributions;
### Weeks 9-10 (July 27 - August 7)
* Implement one-sampled statistical tests, unit-test and documentation for it;
### Weeks 11-12 (August 8 - August 21)
* Implement multi-sampled statistical tests, unit-test and documentation for it;


## Related literature:

Kanti V. Mardia, Peter E. Jupp: Directional statistics, 2000.

Jammalamadaka, S. Rao. Topics in circular statistics / S. Rao
Jammalamadaka, A. SenGupta.
