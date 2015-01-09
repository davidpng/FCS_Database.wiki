# Data set level (e.g., SCCA HemePath)
## Steps
1. Make file list ($fl)
 * Subcommands: make_FCS_file_list
1. Make meta-db (database with the relevant "non-data" information from the FCS files in $fl
 * Subcommands: make_FCSmeta_db
1. STEP 3: Make meta_stats-db
 * This is the meta database plus QC stats (TubeStats, PmtStats, PmtHistos, PmtCompCorr)
 * Subcommands: add_FCSstats_db
1. STEP 4: Make meta_stats_clinical-db
 * This the meta database plus QC stats plus clinical data
 * Subcommand: add_clinical_db [_NOT built yet_]


# Project level (e.g.Hodgkin Lymphoma)
## STEP 1: 



