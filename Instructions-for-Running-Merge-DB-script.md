# Requirements
1. Python 2.7.8
2. MySQL-python 1.2.5

# Steps
1. Run the parser_wrapper.py script to merge source DBs into one target DB (source DBs must be provided comma-separated).
  1. E.g.: python parser_wrapper.py --merge-db 1 --sourcedb app_db_1,app_db_2 --targetdb app_db_all