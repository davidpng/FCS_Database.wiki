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
 * Inputs:
     * Clinical Annotation [optional]
     * db ($mscdb)
     * hdf5 ($Hodgkin_features)


