# Safety study

This is a general outline of changes to the Python hVeto to handle safety studies.
 
* There will be a command line option to put hVeto into "safety – study" mode.
* Segments will be define à la the O2 Gravity Spy runs.
  * We create a CSV file with [at least] the times of injections.  It would be nice if the injector created the file with Frequency and SNR
  * A program creates segments with a fixed, settable window around each injection
* The unsafe channel list will be ignored. Thus the same configuration file can be used.
* The configuration file will have two additional parameters
  * Unsafe cut off significance (safety_cutoff)
  * Number of unsafe plots (safety_plot_count)
* The hVeto processing rounds will proceed normally except
  * At the end of the round the winning channel will be removed like an unsafe channel but the glitches identified will not be removed.
  * If the number of unsafe plots has been satisfied the round will be listed but additional plots will not be created.
* The process terminates when the most significant channel has a significance less than or equal to the minimum.
* Omega scans will be staged as usual for all the rounds with plots.
