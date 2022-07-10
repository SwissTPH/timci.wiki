This Wiki page describes elements that are specific for the TIMCI project in Tanzania.

# Pilot code

```R
library(timci)
library(readxl)
library(dplyr)

# Set the root directory for storing results
output_dir <- file.path(getwd(),"timci_exports")
# Import the mapping between the ODK Collect device identifiers and the health facilities where the research assistants are posted
research_facilities <- read_excel(file.path(getwd(),"timci_research_facilities.xlsx"))
pilot_research_facilities <- research_facilities %>% filter(pilot == 1)

extension <- ".pdf"

# Create the structure of the folder and subfolders that are created everyday to store the reports and exports
subdir <- file.path(output_dir, paste0("export_", Sys.Date()))

pilot_dirname <- paste0("01_", Sys.getenv('TIMCI_COUNTRY'), "_pilot")

rctls_dirname <- paste0("01_", Sys.getenv('TIMCI_COUNTRY'), "_rct_ls")
spa_dirname <- paste0("02_", Sys.getenv('TIMCI_COUNTRY'), "_spa")
qual_dirname <- paste0("03_", Sys.getenv('TIMCI_COUNTRY'), "_qualitative")
cost_dirname <- paste0("04_", Sys.getenv('TIMCI_COUNTRY'), "_cost")
report_dirname <- paste0("05_", Sys.getenv('TIMCI_COUNTRY'), "_reports")
path_dirname <- paste0("06_", Sys.getenv('TIMCI_COUNTRY'), "_path")

dir.create(subdir, showWarnings = FALSE)
dir.create(file.path(subdir, pilot_dirname), showWarnings = FALSE)

# RCT / LS pilot folders
dir.create(file.path(subdir, pilot_dirname, rctls_dirname), showWarnings = FALSE)
dir.create(file.path(subdir, pilot_dirname, rctls_dirname, paste0("01_", Sys.getenv('TIMCI_COUNTRY'), "_database")), showWarnings = FALSE)
dir.create(file.path(subdir, pilot_dirname, rctls_dirname, paste0("02_", Sys.getenv('TIMCI_COUNTRY'), "_followup")), showWarnings = FALSE)
# SPA / time-flow pilot folders
dir.create(file.path(subdir, pilot_dirname, spa_dirname), showWarnings = FALSE)
dir.create(file.path(subdir, pilot_dirname, spa_dirname, paste0("01_", Sys.getenv('TIMCI_COUNTRY'), "_database")), showWarnings = FALSE)
# Pilot qualitative folders
dir.create(file.path(subdir, pilot_dirname, qual_dirname), showWarnings = FALSE)
dir.create(file.path(subdir, pilot_dirname, qual_dirname, paste0("01_", Sys.getenv('TIMCI_COUNTRY'), "_caregiver_idis")), showWarnings = FALSE)
dir.create(file.path(subdir, pilot_dirname, qual_dirname, paste0("02_", Sys.getenv('TIMCI_COUNTRY'), "_provider_idis")), showWarnings = FALSE)

dir.create(file.path(subdir, pilot_dirname, cost_dirname), showWarnings = FALSE)
dir.create(file.path(subdir, pilot_dirname, report_dirname), showWarnings = FALSE)
dir.create(file.path(subdir, pilot_dirname, path_dirname), showWarnings = FALSE)

rctls_pilot_pid <- Sys.getenv("TIMCI_PILOT_RCTLS_PID")
rctls_pilot_pp <- Sys.getenv("TIMCI_PILOT_RCTLS_PP")
spa_pilot_pid <- Sys.getenv("TIMCI_PILOT_SPA_PID")
qual_pilot_pid <- Sys.getenv("TIMCI_PILOT_QUAL_PID")
qual_pilot_pp <- Sys.getenv("TIMCI_PILOT_QUAL_PP")

# Run several Rmarkdown files to generate standardised automated reports for the pilot phase

timci::run_rmarkdown_reportonly(rctls_pilot_pid,
                                rctls_pilot_pp,
                                spa_pilot_pid,
                                qual_pilot_pid,
                                qual_pilot_pp,
                                pilot_research_facilities,
                                file.path(subdir, pilot_dirname, report_dirname),
                                file.path(subdir, pilot_dirname, rctls_dirname, "participants.zip"),
                                file.path(subdir, pilot_dirname, rctls_dirname, paste0("01_", Sys.getenv('TIMCI_COUNTRY'), "_database")),
                                file.path(subdir, pilot_dirname, rctls_dirname, paste0("02_", Sys.getenv('TIMCI_COUNTRY'), "_followup")),
                                file.path(subdir, pilot_dirname, qual_dirname, paste0("01_", Sys.getenv('TIMCI_COUNTRY'), "_caregiver_idis")),
                                file.path(subdir, pilot_dirname, qual_dirname, paste0("02_", Sys.getenv('TIMCI_COUNTRY'), "_provider_idis")),
                                file.path(subdir, pilot_dirname, spa_dirname, paste0("01_", Sys.getenv('TIMCI_COUNTRY'), "_database")),
                                file.path(subdir, pilot_dirname, path_dirname),
                                start_date = as.Date("2021-07-05"))

# Send emails
attachment_list <- c(file.path(subdir, pilot_dirname, report_dirname, paste0("timci_rct_monitoring_report", '_',Sys.Date(),extension)),
                     file.path(subdir, pilot_dirname, report_dirname, paste0("timci_data_export_report", '_',Sys.Date(),extension)),
                     file.path(subdir, pilot_dirname, path_dirname, paste0("timci_path_report", '_',Sys.Date(),extension)),
                     file.path(subdir, pilot_dirname, path_dirname, paste0("path_data.xlsx")))
timci::send_email("pilot",
                  c("me@email.com"),
                  attachment_list)
```

# Main trial

## Database cleaning, export and report generation

```R
gc() # Garbage collection

library(timci)
library(readxl)

stack_size <- getOption("pandoc.stack.size", default = "2048m")
email <- 0

# Set key dates
start_date <- as.Date(Sys.getenv("TIMCI_START_DATE"))
write(start_date, stderr())
spa_start_date <- as.Date(Sys.getenv('TIMCI_SPA_START_DATE'))
lock_date <- as.Date(Sys.getenv('TIMCI_CLEANING_END_DATE'))

# Set the root directory for storing results
output_dir <- file.path(getwd(),"timci_exports")
# Import the mapping between the ODK Collect device identifiers and the health facilities where the research assistants are posted
research_facilities <- read_excel(file.path(getwd(),"timci_research_facilities.xlsx"))

###############################
# RANDOMISED CONTROLLED TRIAL #
###############################

write(timci::formats2h1("RANDOMISED CONTROLLED TRIAL"), stderr())

# Create the structure of the folder and subfolders that are created everyday to store the reports and exports
study_dirname <- paste0("02_", Sys.getenv('TIMCI_COUNTRY'), "_main_study")
dirs <- timci::generate_folder_structure(output_dir, study_dirname)

rctls_pid <- Sys.getenv("TIMCI_RCTLS_PID")
rctls_pp <- Sys.getenv("TIMCI_RCTLS_PP")
spa_pid <- Sys.getenv("TIMCI_SPA_PID")
qual_pid <- Sys.getenv("TIMCI_QUAL_PID")
qual_pp <- Sys.getenv("TIMCI_QUAL_PP")
cost_pid <- Sys.getenv("TIMCI_COST_PID")

# Run several Rmarkdown files to generate standardised automated reports for the main study
timci::run_rmarkdown_reportonly(rctls_pid = rctls_pid,
                                rctls_pp = rctls_pp,
                                spa_pid = spa_pid,
                                cost_pid = cost_pid,
                                qpid = qual_pid,
                                qual_pp = qual_pp,
                                research_facilities = research_facilities,
                                report_dir = dirs[[5]],
                                participant_zip = file.path(dirs[[2]], "participants.zip"),
                                mdb_dir = dirs[[2]],
                                fu_dir = dirs[[3]],
                                spa_db_dir = dirs[[4]],
                                qc_dir = dirs[[6]],
                                lock_dir = dirs[[7]],
                                cost_dir = dirs[[9]],
                                qualcg_dir = dirs[[10]],
                                qualhcp_dir = dirs[[11]],
                                qualkii_dir = dirs[[12]],
                                qualos_dir = dirs[[13]],
                                path_dir = dirs[[8]],
                                start_date = start_date,
                                end_date = NULL,
                                spa_start_date = spa_start_date,
                                lock_date = Sys.Date(),
                                sample_size = 110880)

gc(verbose = TRUE) # Garbage collection and prints memory usage statistics
```

## Interim analysis (June-July 2022)

```R
gc() # Garbage collection

library(timci)
library(readxl)

stack_size <- getOption("pandoc.stack.size", default = "2048m")
email <- 0

# Set key dates
start_date <- as.Date(Sys.getenv("TIMCI_START_DATE"))
write(start_date, stderr())
spa_start_date <- as.Date(Sys.getenv('TIMCI_SPA_START_DATE'))
lock_date <- as.Date(Sys.getenv('TIMCI_INTERIM_END_DATE'))

# Set the root directory for storing results
output_dir <- file.path(getwd(),"timci_exports")
# Import the mapping between the ODK Collect device identifiers and the health facilities where the research assistants are posted
research_facilities <- read_excel(file.path(getwd(),"timci_research_facilities.xlsx"))

###############################
# RANDOMISED CONTROLLED TRIAL #
###############################

write(timci::formats2h1("RANDOMISED CONTROLLED TRIAL"), stderr())

# Create the structure of the folder and subfolders that are created everyday to store the reports and exports
study_dirname <- paste0("02_", Sys.getenv('TIMCI_COUNTRY'), "_main_study_interim_analysis_lock")
dirs <- timci::generate_folder_structure(output_dir, study_dirname)

rctls_pid <- Sys.getenv("TIMCI_RCTLS_PID")
rctls_pp <- Sys.getenv("TIMCI_RCTLS_PP")
spa_pid <- Sys.getenv("TIMCI_SPA_PID")
qual_pid <- Sys.getenv("TIMCI_QUAL_PID")
qual_pp <- Sys.getenv("TIMCI_QUAL_PP")
cost_pid <- Sys.getenv("TIMCI_COST_PID")

# Run several Rmarkdown files to generate standardised automated reports for the main study
timci::run_rmarkdown_reportonly(rctls_pid = rctls_pid,
                                rctls_pp = rctls_pp,
                                spa_pid = spa_pid,
                                cost_pid = cost_pid,
                                qpid = qual_pid,
                                qual_pp = qual_pp,
                                research_facilities = research_facilities,
                                report_dir = dirs[[5]],
                                participant_zip = file.path(dirs[[2]], "participants.zip"),
                                mdb_dir = dirs[[2]],
                                fu_dir = dirs[[3]],
                                spa_db_dir = dirs[[4]],
                                qc_dir = dirs[[6]],
                                lock_dir = dirs[[7]],
                                cost_dir = dirs[[9]],
                                qualcg_dir = dirs[[10]],
                                qualhcp_dir = dirs[[11]],
                                qualkii_dir = dirs[[12]],
                                qualos_dir = dirs[[13]],
                                path_dir = dirs[[8]],
                                start_date = start_date,
                                end_date = NULL,
                                spa_start_date = spa_start_date,
                                lock_date = lock_date,
                                sample_size = 110880, 
                                is_test = FALSE,
                                operational_reports = FALSE)

gc(verbose = TRUE) # Garbage collection and prints memory usage statistics
```