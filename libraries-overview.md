Python libraries
----------------

Python itself is not very useful for scientific work.  However by using Python together with some powerful libraries, many things become possible.

The Python ecosystem is a loosely coupled association between the core Python interpreter and a set of libraries.  This is in contrast to, say, R where the linear algebra and graphics capabilities are "baked" into the core language.

An advantage of the "loosely coupled" approach is that it will be possible, as needed, to experiment with alternative libraries, even for fundamental things like array processing.  A disadvantage of this approach is that sometimes the core Python syntax does not allow data structures to be manipulated in the most natural way.

Here are the libraries we will discuss in this workshop:

__Numpy__ : array processing, front end to a subset of Lapack, provides functionality similar to Matlab and R (but with some different syntax).

__Matplotlib__ : base graphics, more an API than a high-level graphing environment

__Pandas__ : library for data management and manipulation

__Statsmodels__ : library of statistical capabilities

__Scipy__ : miscellaneous numerical capabilities such as integration, optimization, and special functions