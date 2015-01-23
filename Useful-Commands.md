Using Profiler
* `python -m cProfile -o output.profile` *.py (example flowanal.py)
* `python -m pstats output.profile`

Make the full filelist within a workspace
* `~/repos/FCS_Database/flowanal.py -v make_FCS_file_list /net/emc/projects/dan_herman_project/FCS_Files/ -o fcs_file_list.txt`

Make an FCS_meta_db (takes a while if filelist has 228435 files)
* `~/repos/FCS_Database/flowanal.py -v make_FCSmeta_db /net/emc/projects/dan_herman_project/FCS_Files/ -fl fcs_file_list.txt -db fcs_meta_full.db`



`~/repos/FCS_Database/flowanal.py -vvv make_features /home/local/AMC/ngdavid/clinical_cHL_cases/ -db fcs_meta.db --feature-hdf5 fcs_features.hdf5 --date 2013-01-01 2013-01-30`

`~/repos/FCS_Database/flowanal.py -v make_ML_input -db fcs_meta.db --feature-hdf5 fcs_features.hdf5 -annot ../HodgkinCase_Anno.txt -ml-hdf5 ML_input.hdf5`

`~/repos/FCS_Database/flowanal.py -v add_FCSstats_db /net/emc/projects/dan_herman_project/FCS_Files/ -db fcs_meta_full.db -outdb fcs_stats_full.db`