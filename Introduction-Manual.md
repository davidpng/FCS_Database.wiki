## Initial Startup
* Setup environment `source FCS_Database-env/bin/activate`

* Setup version     `python setup.py -h`

##Entry Points
###Wrapper Scripts (in /dev/)
1. prototype_production_run.sh
2. test_run_custom2.sh
3. test_run.sh
4. test_make_metadb.sh
5. test_run_custom.sh

##Manual
* Database search/parsers arguments:
         * -tubes - selects tubetypes/tubenames from database
         * -antigens
         * -dates
         * -cases
         * -outfile
         * -table-format

* Make .fcs file list 
    * example `./flowanal.py -v make_FCS_file_list home/local/AMC/ngdavid/clinical_cHL_cases/ [-n 30]`
* Make FCS db 
    * example: `./flowanal.py make_FCSmeta_db /home/local/AMC/ngdavid/clinical_cHL_cases/`
    * example: `./flowanal.py make_FCSmeta_db '/mnt/hgfs/archive/' --ex 'archive2' 'Duplicate data' '~snapshot' 'test' 'MISC archive files' 'FC500' --fl 'db/NewFileList.txt'`
    * arguments: 
         * dir - base directory where FCS files are  
         * --ex - list of directories to EXCLUDE [default: empty]
         * --fl - pre-generated file list from make_FCS_file_list [default: make filelist from directory]

* Export and Import Tube types data
    * Export example:  `./flowanal.py tube_types -export`
    * Import example: `./flowanal.py tube_types -load`
    * Default load and save location is: `db/tube_types.tmp`

* Add QC stats to metainfo database
    * example: `./flowanal.py add_FCSstats_db /home/local/AMC/ngdavid/clinical_cHL_cases/ -tubes Hodgkin Hodgkins`
    * arguments:
         * dir - base directory of the FCS files that the database was generated on
         * --db - location of the database that drives search [default db/fcs_meta.db]
         * -outdb - location of a new (copied) database containing statistics info in addition to meta info
         * _N.B.: Takes Database search/parsers arguments_

* Do something with QC stats 
    * example: `./flowanal.py -v process_FCSstats -tubes Hodgkin Hodgkins --table-format tall [--testing]`
    * arguments:
         * --db - location of the database that drives search [default db/fcs_meta.db]
         * -tubes - tube type for search
         * -dates
         * -cases
         * -antigens - location of a new (copied) database containing statistics info in addition to meta info
         * _N.B.: DOES NOT take Database search/parsers arguments_

* Extract and Put Features into HDF5 object
    * example: `./flowanal.py -vvv /home/local/AMC/ngdavid/clinical_cHL_cases/ -db fcs_meta.db -hdf5 Hodgkin_Features.hdf5'
    * arguments: 
         * dir - base directory of the FCS files that the database was generated on [required]
         * -db - name and location of the database that drives search [default db/fcs_meta.db]
         * -hdf5 - name and location of the hdf5 file that will store the feature extracted dataset
         * -method - Feature Extraction method to use [default: Full, 2D]


* Query FCS db for 
    * Hodgkin tube example: `./flowanal.py query_db --tubes Hodgkins --daterange 2012-01-01 2013-01-01 --outfile db/cases.tmp`
    * arguments:
         * --db - location of the database that drives search [default db/fcs_meta.db]
         * -o - <str> - File to export query to [optional]
         * -gf - <bool> - Query database to get set of files
         * -gti - <bool> -Query database to get information about available .fcs files")
         * -etype - <str> - Specify whether to capture data as dictionary or pandas dataframe [default: 'dict_dict', 'df']
         * -gf - <bool> - 
         * _N.B.: Takes Database search/parsers arguments_

* Template for querying FCS db and doing something with results 
    * example: `./flowanal.py template-query_do /home/local/AMC/ngdavid/clinical_cHL_cases/ -tubes Hodgkins -dates 2013-1-1 2013-1-10`
    * arguments: 
         * same as query_db

