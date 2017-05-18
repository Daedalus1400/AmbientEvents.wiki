# Description:
The random generic generates a random number within a specified range.

Added in release version 0.2.0

# Arguments:
## type
Must be "random".

## upperbound
Accepts a number.  Default value is 0.

## lowerbound
Accepts a number.  Default value is 0.

# Example Usage:
The following example generates a random floating point value between 5.0 (inclusive) and 20.0 (exclusive):

    {"type": "random", "lowerbound": "5", "upperbound": "20"}

# Notes:
This is implemented as 

    java.util.random.nextDouble() * (upperbound - lowerbound) + lowerbound;