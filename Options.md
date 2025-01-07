## Hash
The amount of memory in megabytes Aurora will *try* to limit itself to. If it is 0 (default), Aurora will not limit its memory usage.

## Threads
Dummy option which only exists so that Aurora works in OpenBench

## Output Level
The verbosity of the output to display during and after searches
0: only output bestmove at end of search
1: ouput bestmove and info at end of search
2: output bestmove and info at end of search and output info every 2 seconds
3: output bestmove and info at end of search and output info + verbose move stats every 2 seconds

## Exploration Factor
How much to search and explore during search rather than exploit. Aurora is strongest with the default value.

## Root Exploration Factor
How much to search and explore during search at the root rather than exploit at the root. Aurora is strongest with the default value.