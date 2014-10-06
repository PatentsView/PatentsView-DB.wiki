#Requirements
1. Python 2.7.8
2. MySQL-python 1.2.5

#Steps
1. Download the files to be processed to a directory. Note that you should use separate directories for the two periods; don't mix files in the same input directory.
2. Unzip the files.
3. Run the `parser_wrapper.py` script to parse the raw files into CSV files.
  1. Help for the this script can be obtained by: `python parser_wrapper.py --help`.
  2. A complete example call might look like this: `D:\PatentsView-DB\Scripts\Raw_Data_Parsers> python parser_wrapper.py --input-dir d:/data/smalltest/raw_1976-2001 --output-dir d:/data/smalltest/parsed_1976-2001 --period 1`
  3. Note that files that already exist in the output directory will be appended to with the new data; the files are not replaced.
4. Repeat the prior step as needed to get all the desired files parsed.
5. Run the `parser_wrapper.py` script to load the data from the CSV files into a MySQL database.
  1. E.g.: `python parser_wrapper.py --mysql 1 --mysql-input-dir "uspto_parsed/1976-2001" --mysql-host name_or_address_of_host --mysql-username your_username --mysql-passwd your_password --mysql-dbname target_database`