#Requirements
1. Python 2.7.8
2. MySQL-python

#Steps
1. Download the files to be processed to a directory. Note that you should use separate directories for the two periods; don't mix files in the same input directory.
2.Unzip the files.
3. Run the `parser_wrapper.py` script. Help for the this script can be obtained by: `python parser_wrapper.py --help`. A complete example call might look like this: `python parser_wrapper.py --input-dir “uspto_raw/1976-2001” --output-dir “uspto_parsed/1976-2001” --period 1`