Using Python for data analysis in the cloud
-------------------------------------------

* [https://www.wakari.io](Wakari) -- a commercial service provided by Continuum Analytics.  They provide free accounts, but these are often unusable during busy times of day, and their free system is too slow for most real analyses.  However it is quite useful for learning, teaching, and training.  The system exclusively uses the IPython notebook.  It is fairly easy to configure your own environment (e.g. loading non-standard Python libraries).

* [https://cloud.sagemath.com](Sage math cloud) -- this service seems to have more capacity than Wakari but is a bit harder to use.  They use both the IPython notebook and their own notebook format.  It is possible, but a bit tricky to configure beyond the defaults.

* The SCS servers (scs.itd.umich.edu) -- a U-M internal service, the "old school cloud" is a set of Linux servers.  To use this system, you need to learn how to use ssh to connect to a remote machine, and use terminal tools like text editors (Emacs or Vim).  These machines currently lack an updated Python distribution with all the libraries discussed here, but it is possible to install everything in "userspace".