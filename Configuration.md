The configuration class is responsible for parsing two data streams. The first one is passed in as an argument of type `Scanner` and contains information about what is known and/or expected on election day, such as the length of the election day, acceptable wait times, etc. The data in this file should begin with a two line header. Line one should contain the following whitespace-delimited integer values:

    random number seed
    election day length in hours
    best guess mean voting time in seconds
    minimum number of voters to accept
    maximum number of voters to accept
    maximum time it is acceptable for a voter to wait (minutes)
    "number of iterations to perform" (as of yet uncertain of meaning; lifted directly from documentation provided)

Line two should contain `|election day length in hours| + 1` real valued numbers on the interval `[0, 100]`, representing the percent of voters which voted in advance as well as the percent of voters which arrive during each hour of the election day.

The second input file is (as of start of assignment) hard coded into the `configuration.cc` file and is opened as a `Scanner`. It contains the data reflecting what *actually* happens on election day. The significance of the values is as of yet unclear, but they should be one non-negative integer value per line in non-decreasing order.

----------

As of the start of this assignment, `Configuration` makes all of these data available to the other classes by using public variables.