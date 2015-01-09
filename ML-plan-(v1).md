# Data set level (e.g., SCCA HemePath)
## Steps
1. Make file list
 * Subcommands: make_FCS_file_list
 * Output: $fl (flat text file)
1. Make meta-db
 * Database with the relevant "non-data" information from the FCS files in $fl
 * Subcommands: make_FCSmeta_db
 * Output: $mdb (sqlitedb)
1. STEP 3: Make meta_stats-db
 * This is the meta database plus QC stats (TubeStats, PmtStats, PmtHistos, PmtCompCorr)
 * Subcommands: add_FCSstats_db
 * Output: $msdb (sqlitedb)
1. STEP 4: Make meta_stats_clinical-db
 * This the meta database plus QC stats plus clinical data
 * Subcommand: add_clinical_db [_NOT built yet_]
 * Output: $mscdb (sqlite db)

# Project level (e.g.Hodgkin Lymphoma)
## Steps
1. Extract features
 * Approach:
     * Query $mscdb with broad criteria to identify all case_tube_idx's that should be part of potential experiments
     * $mscdb returns case/case_tube_idx/filepath
     * For each .fcs
         * Load into FCS_object
         * Select Antigens of interest [_NOT implemented_]
         * Process data (transform, normalize, filter saturation [_?implemented?_], filter at bottom, gate on viable, gate on singlet)
         * Bin using method (ND, 2D, 1D) and criteria (N=?)
         * Store results in $Hodgkins_features
 * Input: $mscdb (meta-stats-clinical db)
 * Subcommands: make_features
 * Ouptut: $Hodkin_features (HDF5 object)
     * Data:
         * data/case_tube_idx/____
         * failed case_tube_idx list
         * version
         * bin/method information
 * Methods
     * I/O
1. Build clinical annotation: [_NOT implemented_]
 * Inputs: Clinical db + Query options
 * Subcommand: db_make_annotations
     * built atop query_db with df output option
 * Output: Text file with annotations with primary key of case_number
1. Merge data
 * Subcommand: make_ML_data (modeled off of run_ML_analysis)
 * Inputs:
     * Clinical Annotation ($ca)
     * db ($mscdb)
     * hdf5 ($Hodgkin_features)
 * Process:
     * Get list of cases in $CA and case_tube_idx's in HDF
     * Choose cases/case_tube_idxs [1:1]
         * Cases must be in $CA, $mscdb
         * Case_tube_idx must be in $Hodgkin_features
         * Method: first, just pick the most recent case_tube_idx for each case
         * Future methods: incorporate QC information to filter case_tube_idx's
     * Get df of case, HDF5_data(cti) through query of HDF_obj
     * Get df of case, annotations from $CA filtered by case_list
     * Push df of failed [case_number, str(e)]
     * Push method/version information from HDF5_features + current version
 * Output:
     * HDF5 object ($Hodgkin_ML_input)
         * Data:
             * feature_df
             * annotation_df
             * failed_cases + error_message
             * method/bin/version + version
          * Methods:
             * I/O each data Q

1. flow_ML
 * Input: $hodgkin_ML_input
 * Output:
     * features, weights, statistics, pretty pictures, knowledge