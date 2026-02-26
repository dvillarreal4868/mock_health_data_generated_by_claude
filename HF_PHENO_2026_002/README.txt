
===============================================================================
HF-PHENO-2026-002: SYNTHETIC RESEARCH DATA REPOSITORY
Retrospective Cohort Study - Heart Failure Phenotypes and 12-Month Outcomes
===============================================================================

ALL DATA IN THIS REPOSITORY IS FICTIONAL AND FOR EDUCATIONAL/PRACTICE USE ONLY.

PURPOSE:
This is the SECOND synthetic research data repository, designed for practicing
data management workflows including ACCESS CONTROL and PERMISSIONS. Use this
alongside ILD-RETRO-2026-001 (Repository 1) to practice scenarios where
different users have different levels of access.

SUGGESTED PERMISSION EXERCISES:
- User A can read both repos; User B can only read Repo 1
- User C can read Repo 2 structured data but NOT clinical notes
- Implement role-based access: PI (full), Coordinator (no billing), Statistician (de-identified only)
- Practice audit logging: who accessed which files and when

STUDY OVERVIEW:
Heart failure cohort study comparing outcomes across HF phenotypes:
- 5 HFrEF patients (EF <= 40%): HF-001, HF-003, HF-006, HF-008, HF-010
- 1 HFmrEF patient (EF 41-49%): HF-004
- 4 HFpEF patients (EF >= 50%): HF-002, HF-005, HF-007, HF-009

KEY DIFFERENCES FROM REPO 1 (ILD study):
- Different clinical domain (cardiology vs pulmonology)
- DICOM: Echocardiography (US modality) vs HRCT (CT modality)
- Different file types: EKG reports, device interrogation data
- GDMT medication tracking (4-pillar HF therapy)
- Includes substance use issues (cocaine cardiomyopathy)
- Includes insurance/billing complications (Kaiser transfer gap)
- Different messy data patterns (medication reconciliation failures,
  substance use denial, visual EF estimates, limited echo windows)

DIRECTORY STRUCTURE:
00_study_metadata/          Protocol (JSON), data dictionary (CSV)
01_structured_ehr_exports/  demographics, comorbidities, encounters, labs,
                            medications, echocardiogram_data, vitals,
                            device_data, billing_claims (all CSV)
02_clinical_notes/          Per-patient folders with .txt notes
03_echo_reports/            Echocardiogram interpretation reports (.txt)
04_imaging_dicom/           Echo DICOM files (US modality, 480x640)
                            3 series per patient: 2D_Parasternal, 2D_Apical, Doppler_Mitral
05_ekg_reports/             ECG interpretation reports (.txt)
06_redcap_export/           REDCap CSV export
07_patient_messages/        MyChart threads (.txt)
08_care_coordination/       Readmission reviews, quality flags (.txt)
09_outside_records/         Transfer summaries, scanned med lists (.txt)
10_quality_log/             Data quality issues (CSV) + audit trail (JSON)
11_exports/                 Full dataset (JSON) + SAS placeholder

REALISTIC DATA QUALITY ISSUES IN THIS REPO:
- HF-003: Medication non-adherence causing readmission; cognitive decline suspected
- HF-006: Cocaine use denial despite positive UDS x2; limited echo quality
- HF-008: No outside records from Kaiser; medications unknown for 2 visits
- HF-010: Active substance use; etiology uncertain; not yet eligible for transplant
- Multiple: NYHA class varies by provider; race/ethnicity inconsistent; insurance gaps

===============================================================================
