## Hash
The amount of memory in megabytes Aurora will *try* to limit itself to. If it is 0 (default), Aurora will not limit its memory usage.

## TTHash
The amount of memory in megabytes to assign to the Transposition Table. If it is 0 (default), Aurora will assign some portion of the memory in the Hash option to the transposition table, meaning the max total memory usage will be the value of Hash in megabytes. Otherwise, TTHash uses extra memory separate from the Hash option, meaning the max total memory usage will be the value of Hash in megabytes + the value of TTHash in megabytes.

## Threads
Dummy option which only exists so that Aurora works in OpenBench

## Output Level
The verbosity of the output to display during and after searches
* -1: don't output anything (you probably never need to use this)
* 0: only output bestmove at end of search
* 1: ouput bestmove and info at end of search
* 2: output bestmove and info at end of search and output info every 2 seconds (default)
* 3: output bestmove and info at end of search and output info + verbose move stats every 2 seconds

## Other
For best playing strength, all other options should be left untouched.