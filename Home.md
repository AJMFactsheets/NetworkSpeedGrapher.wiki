Welcome to the NetworkSpeedGrapher wiki!

Note! Python and the Borne-Again Shell (BASH) are required to execute the code. It is recommended to run on a Linux distro.

To install the speedtest-cli library:

`pip install speedtest-cli`

To run the "collectData.sh" shell script. Insure that there are 2 arguments which are separated by spaces. The first argument is the name of the output file to save results (for example, "results.dat") and the second argument is the number of data sets you want to collect. In the future there may be a third argument which will be the number of seconds to sleep the program for. An example would be:

`./collectData.sh output.dat 24`

This runs the script for 1 day and saves the results to a file called "output.dat".