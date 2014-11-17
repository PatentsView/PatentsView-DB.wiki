#Requirements
1. Python 2.7.8
2. MySQL-python 1.2.5
3. Mechanize (installed using easy_install)

#Steps
1. Download the files to be processed to a directory. Get the files from [here](http://www.google.com/googlebooks/uspto-patents-class.html). You want the mcfpat.zip and the ctaf.zip files.
2. Unzip the files.
3. Run the  parser_wrapper.py  script to parse the raw files into CSV files.
  1. Help for the this script can be obtained by:  python parser_wrapper.py --help .
  2. A complete example call might look like this:  D:\PatentsView-DB\Scripts\Raw_Data_Parsers> python parser_wrapper.py --uspc-create 1 --uspc-input-dir d:/data/smalltest/raw_class
4. Run the  parser_wrapper.py  script to load the data from the CSV files into a MySQL database.
  1. E.g.:  python parser_wrapper.py --uspc-upload 1 --uspc-upload-dir d:/data/smalltest/raw_class --mysql-host name_or_address_of_host --mysql-username your_username --mysql-passwd your_password --appdb target_apps_database --patdb target_grants_database  
5. Run the parser_wrapper.py script to load the CPC current class data into a MySQL database.
  1. E.g.: python parser_wrapper.py --cpc-upload 1 --cpc-upload-dir d:/data/smalltest/cpc_class --mysql-host name_or_address_of_host --mysql-username your_username --mysql-passwd your_password --appdb target_apps_database --patdb target_grants_database 
