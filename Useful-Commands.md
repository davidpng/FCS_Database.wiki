Make the full filelist within a workspace
* `~/repos/FCS_Database/flowanal.py -v make_FCS_file_list /net/emc/projects/dan_herman_project/FCS_Files/ -o fcs_file_list.txt`

Make an FCS_meta_db (takes a while if filelist has 228435 files)
* `~/repos/FCS_Database/flowanal.py -v make_FCSmeta_db /net/emc/projects/dan_herman_project/FCS_Files/ -fl fcs_file_list.txt -db fcs_meta_full.db`