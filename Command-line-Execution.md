# Introduction

Rather than using the GUI, it is quite often easier to use the command-line for executing classifiers. The same holds true for the collective classifiers. The execution is similar to the other Weka classifiers. Use the -h option to list all options for a classifer.

# Example

Here is a command-line for executing the YATSI classifier, just using a single dataset, the UCI dataset anneal:

    java \
      -cp ./collective-classification-2013.5.3.jar:./weka.jar:./packageManager.jar \
      weka.classifiers.collective.meta.YATSI \
      -t ./anneal.arff

The following output is generated:

    Correctly Classified Instances         771               98.4674 %
    Incorrectly Classified Instances        12                1.5326 %
    Kappa statistic                          0.93
    Mean absolute error                      0.032
    Root mean squared error                  0.116
    Relative absolute error                 14.4233 %
    Root relative squared error             34.9038 %
    Coverage of cases (0.95 level)         100      %
    Mean rel. region size (0.95 level)      56.1941 %
    Total Number of Instances              783

# NB

* You need to adjust the paths of the JAR files and of the dataset that you are using.
* Also, this command-line is for a Linux bash terminal, breaking the command into several lines using the backslash ("\") at the end of each line. If you are using Windows, you need to skip the backslashes and put everything on the same line.
