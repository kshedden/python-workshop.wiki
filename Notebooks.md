Data management and analysis in Python
======================================

This is a collection of IPython notebooks demonstrating a variety of techniques for data management and analysis.

## Language and library basics

This section contains notebooks that are not tied to specific data sets.

* [Indexing and slicing](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/Basic/Indexing_arrays_and_matrices.ipynb)

## US 2012 Medicare payment data

The data can be obtained [here](http://www.cms.gov/Research-Statistics-Data-and-Systems/Statistics-Trends-and-Reports/Medicare-Provider-Charge-Data/Physician-and-Other-Supplier.html).  The first script below can be used to produce state-level data files that are used in the subsequent scripts.

* [Subset data by state](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/Medicare/state_subset.ipynb)

* [Drill-down: identify providers receiving very high payments](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/Medicare/high_payment_providers.ipynb)

* [Compare provider types by state](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/Medicare/compare_provider_types_state.ipynb)

* [Associations between provider type and service type](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/Medicare/provider_service_assoc.ipynb)

## Comparison of gene expression in ulcerative colitis and Chron's disease patients

The data are available from the NCBI Gene Expression Omnibus (GEO) [here](http://www.ncbi.nlm.nih.gov/sites/GDSbrowser?acc=GDS1615).

* [Differential expression analysis]
(http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/GDS1615/differential_expression.ipynb)

## Analysis of nation-level fertility trends

The data are available from the World Bank [here](http://data.worldbank.org/indicator/SP.DYN.TFRT.IN).

* [PCA]
(http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/WB-Fertility/WB_fertility_factor.ipynb)

## National Health and Nutrition Examination Survey (NHANES)

The data are available from the NHANES web site: http://www.cdc.gov/nchs/nhanes.htm

* [Scatterplot smoothing](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/NHANES/smoothing.ipynb)

* [Linear regression](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/NHANES/linear_regression.ipynb)

## Births and deaths of notable individuals

The raw data are available from the supplementary materials of [this](http://www.sciencemag.org/content/345/6196/558.full) article.

* Small data conversion [script](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/Cultural_history/convert_to_csv.ipynb)

* Several [analyses](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/Cultural_history/births_deaths.ipynb) of the dataset

## Global Surface Network weather data

The raw data are available [here](ftp://ftp.ncdc.noaa.gov/pub/data/ghcn/daily/).

* [Script](http://nbviewer.ipython.org/github/kshedden/python-workshop/blob/master/NCDC/annual_series.ipynb) to generate plots of annual series of climate variables