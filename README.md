# ACER_pH_DO
Code repository for manuscript "Deoxygenation elicits greater change in Acropora cervicornis physiology and gene expression than acidification".

Includes files for the Main Experiment (manipulative 10-day experiment) and the post-hoc Incubations on a subset of genotypes. Note that code files for the gene expression analyses can be found at: https://github.com/seabove7/Pezner_ACER_RNA

Files for the Main Experiment include:
-
- Acer_MS.Rmd : R-markdown code file for analysis and visualization of water quality and coral physiology data presented in main MS and Supplementary file
- calcDOatsat.R : R code file used to calculate dissolved oxygen solubility in seawater
- Data files:
    - Acer Genotype Collection Locations.xlsx : metadata on coral genotype and collection location
    - apex_all_qc.rda : continuous water quality data from each tank (temperature, pH, dissolved oxygen (DO))
    - BottleSamples_R.xlsx : discrete water sample data for carbonate chemistry analyses (pH and total alkalinity)
    - BuoyantWeight.csv : coral buoyant weight data
    - DailyTankMeasurements_final.csv : discrete daily water quality measurements (temperature, pH, DO, salinity)
    - Geno_Loc_new.csv : metadata on coral genotype and Florida Keys region location (Upper, Middle, Lower)
    - PAM_AM_qc.rda : daily dark-adapted photosynthetic yield data, pre-sunrise only
    - PAM_PM_qc.rda : daily dark-adapted photosynthetic yield data, post-sunset only
    - PAM_qc.rda : daily dark-adapted photosynthetic yield data, all data
    - Shoreline_40000_No_Water.shp : NOAA shapefile for making map of Florida Keys
    - SymDens.csv : symbiont density data for all corals
    - Tank_Treat_ACER.csv : metadata of tank number and treatment
 
Files for the Incubations include:
-
- ACER_incubations.Rmd : R-markdown code file for analysis and visualization of incubation data
- Chamber_IDs.csv : Metadata on chamber incubation and coral ID
- Data files: each containing data from each FireSting channel (#1-4) for a given incubation run 
    - Genotype A
    - Genotype D (**noting that genotype D was later identified as a clone of Genotype C, and is renamed to genotype C later in analysis file)
    - Genotype E
    - Genotype F
