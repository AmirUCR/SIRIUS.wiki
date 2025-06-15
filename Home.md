# Instructions
There are two ways to run SIRIUS. First, on the command line, pass your protein sequences as the first argument, and the desired number of gene sequences second. For example:

`./sirius MALEEINENSTERN 6`

When finished, a new folder will be created by the name "sirius_out" inside of which there will be two text files. The `sequences` file contains your designed gene sequences. The `length_counts` file contains sorted fragment lengths and their number of occurrences within pairs of sequences. You may supply `--quiet=true`, for example `./sirius MALEEINENSTERN 6 --quiet=true` to suppress all SIRIUS messages. 

The second way to run SIRIUS is by simply running the program interactively with `./sirius` which will then prompt you to input your protein, number of desired sequences, and other parameters.

SIRIUS does not replace/overwrite your previous results. New outputs will have a counter added to the end of the folder name.
