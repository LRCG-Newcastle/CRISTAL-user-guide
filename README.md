# CRISTAL USER GUIDE

CRISTAL is an online knowledge portal to host datasets for Acute Lymphoblastic Leukaemia clinical trials in the UK.

This User Guide explains how to use the database, demonstrating data entry processes as well as describing the process for searching and viewing data. 

> **NOTE:** Each section in the guide can be accessed as you navigate through CRISTAL: click the ![screenshot of i icon](screenshots/i-icon-all-tabs.png) icon on each page to open the relevant section.
>
> To make changes to this guide, follow [these instructions](https://github.com/LRCG-Newcastle/CRISTAL-user-guide/blob/main/edit-sop.md).

The guide is primarily intended for use by Data Managers entering data derived from standard-of-care case reports for patients enrolled in ALL clinical trials in the UK. It may also aid users with Researcher access to the database in viewing, adding or amending patient and sample records for non-trial studies.

To skip to instructions for entering data for new trial patients and editing existing patient records, click [here](#the-patient-record).

## CRISTAL HOMEPAGE

On logging in, the user lands at the **Homepage**, which displays the database menu in the sidebar. In the following sections, each menu option is outlined in turn. 

 

![homepage menu](screenshots/cristal-homepage-menu.png)

---------------------------------------

## PATIENTS

### PATIENT MANAGEMENT

Select **Patients** from the menu to open the **Patient Management** landing page, which gives an overview of patients enrolled in UK clinical trials. The data grid shows the high-level data for each patient, including basic demographic details. 

> **Note:** Personal identifiers in each patient's record such as name, date of birth and NHS number will be hidden for database users with Researcher or Read-only access.
>
> In the screenshots in this User Guide, the patient identifiers are redacted.

The **Patient Management** page includes the facility to search for patients, add new patients, and upload patient datasets.

![Screenshot of Patient Management page including search and add functions and view of data grid](screenshots/patient-management-page-overview.png)


#### SEARCH BOX

Search for a specific patient by entering the RegID, trial number, or patient name or date of birth into the Search box.  

To search the database without using specific patient identifiers - for example, in order to view data on male patients aged between 3 and 5 at diagnosis - navigate to the **Advanced Search** page using the side menu. To skip to the **Advanced Search** section of this guide, click [here](#advanced-search).

To view the full patient record, click on the **RegID** on the left of the row. To edit the patient data, click the pencil icon on the right of the row. For more information, skip to the Edit Patient section.

#### ADD PATIENT

> **Adding a new ALLTogether01 patient:**
>
> Data Manager accesses the Castor EDC email from the LRCG NHS.net email inbox.
>
> Using the trial number given in the email, locate the patient record in the **Castor** database.
>
> Navigate to the Baseline section in Castor to view data in the Demography and Informed Consent pages. Required data are Trial start date, Date of diagnosis, Immunophenotype, Eligibility, Consent (Trial and Research).
>
> Add the patient to **CRISTAL** following the general process below.

1. To create a new patient record, click the **Add Patient** button. The **Create New Patient** dialogue box will open.

2. Complete the fields using demographic, trial and diagnosis details from **Castor**. 

    i. If any details are not known at this stage - e.g. full name, date of birth, immunophenotype, Down syndrome status - leave the relevant field empty. When more data are available, the patient record can be edited by navigating to the **PATIENT** tab of the patient record and clicking the **Edit** button.

    ii. If the patient's eligibility is not yet known, select *Pending* from the **Trial Eligibility** dropdown list.
 
    iii. If the full date of birth is not known (e.g. the **Castor** database records only the month and year of birth), enter a date in the middle of the relevant month - i.e. a **Castor** DOB of Mar 2018 should be entered in **CRISTAL** as 15/03/2018. Tick the **DOB Estimated** box.

    iv. If a patient with the same identifiers has already been entered in the database, the following dialogue box will appear stating the reason for the duplicate patient alert. The full patient information can be reviewed by clicking **View Patient** on the alert box.


![Screenshot of duplicate patient alert](screenshots/duplicate-patient-alert.png)

3. When all of the available details have been entered in the **Create New Patient** dialogue box, click **OK** to save, or to close the box without saving, click **Cancel**.

4. Clicking **OK** opens the patient record for the new patient at the **OVERVIEW** tab. Skip to [the Patient Record](#the-patient-record) section for guidance on entering the patient's case data.

#### UPLOAD PATIENTS

INSERT TEXT

-------------------------------------------------

### THE PATIENT RECORD

The following sections describe and demonstrate the processes for viewing, adding and editing data in an individual patient record. The sections are structured on a tab-by-tab basis and include information on genetic abnormalities, types of tissue sample, and diagnostic techniques.

The guidance is primarily for Data Managers entering data derived from standard-of-care case reports for UK clinical trial patients. The examples in the tab guides are adapted from ALLTogether01 trial data.

There are also links in each tab guide to a Resources section for further information, including a data entry Troubleshooting guide.

For the ALLTogether01 trial, typically the initial patient record is created when the patient is registered on the trial, prior to receiving the diagnostic report. To locate the initial patient record to add the report data:

1. Click on **Patients** in the sidebar to open the **Patient Management** page.
2. Use the **Search** function to enter the patient's name or trial number.
3. Click the **RegID** on the data grid to open the patient record at the **OVERVIEW** tab.

If the patient record is not found, create the new patient record by following the instructions in the [Add Patient](#add-patient) section.

-----------------------------------

### OVERVIEW TAB

TBC

------------------------------------


### PATIENT TAB

> **TAB OVERVIEW**
>
> The **PATIENT** tab presents an at-a-glance view of the patient's demographics, diagnosis details, trial participation and consent status, as well as reference data such as NHS and GEL numbers. The data grid is autofilled from the data entered at the **Add Patient** stage.
>
> Full view of the demographic details is only available to users with Data Manager access; patient identifiers will be hidden for Researcher and Read-only users. Personal identifiers in the screenshot below have been redacted.

1. As part of the data entry process, review the data in the data grid to ensure accuracy.

2. The top panel will highlight any data - such as DOB and Informed Consent status - that is incomplete and requires review. If the ALLTogether01 patient number has (Unknown) next to it, the **Trial Eligibility** field has not been completed. If eligibility status is known or pending, amend the data as in item 3. below.

3. To amend the data, click the **Edit** button to open the **Edit Patient** dialogue box and make any necessary changes.

![Screenshot of data record grid on Patient Tab](screenshots/patient-tab-full-view-v2.png)


------------------------------------


### GROUPS/TRIALS TAB

The **GROUPS/TRIALS** tab shows the trial-specific (or non-trial study-specific) and code group data. 

The **Trial** data grid is autofilled from data entered on the **PATIENT** tab. 

![Screenshot of Trial data grid](screenshots/groups-trials-overview-v2.png)

> **Note:** If the trial is no longer active, click the pencil icon to open the **Add Patient Trial** box and move the *Active trial* slider to the off position.


![Screenshot of active trial dialogue box](screenshots/groups-trials-active-trial-yes-no.png)

The **Code Group** data grid shows which code groups the patient record is associated with. 

![Screenshot of Code Group data grid](screenshots/groups-trials-overview-bottom.png)




------------------------------------

### SAMPLES TAB

> **TAB OVERVIEW**
>
> The data grid displays the high-level information for each tissue sample recorded for the patient. To view or edit the full record, click on the pencil icon on the right of the row.
>
> If a tissue sample is stored in the Herschel lab, the details can be viewed by clicking the grid icon on the right of the row.


![Example of patient sample record](screenshots/samples-overview-v3.png)


#### ADD AND EDIT SAMPLES

1. To add a sample, click the ⊕ button above the data grid. To edit an existing sample record, click the pencil icon on the right of the row. The **Add Patient Sample** dialogue box will open. 

2. Select the **Patient Status** from the drop-down list. When entering data from a case report, the patient status will usually be *Diagnosis*.

3. Select **Sample Type** from the drop-down list. The tissue type can be found in the case report.

> **Note:** If a case report includes results from bone marrow and peripheral blood samples taken at the same timepoint (i.e. diagnosis), select *Marrow & Blood* instead of adding two separate samples.

4. The **Centre** and **Hospital** fields are autofilled from data entered in the **Add Patient** stage of the data entry process. If the **Centre** and **Hospital** fields are empty and the data is known, either select the appropriate options from the drop-down lists in these fields, or navigate to the **PATIENT** tab and click **Edit** to open the **Edit Patient** dialogue box and amend the relevant fields.


5. Using the details in the case report, complete the **Doctor**, **Date of sample**, **Lab Sample ID** and **Hospital Number** fields. If these details are not included in the report, leave the field(s) blank.

> **Note:** The 'Hospital Number' may not be included in the case report, or it may be called 'MRN'.

6. Click **OK** to save or **Cancel** to close the dialogue box without saving.

![Example of completed patient sample data entry](screenshots/samples-add-patient-sample-complete-v2.png)


------------------------------------

### GENETICS TAB

> **TAB OVERVIEW**
>
> Users with Read-only access can only view existing records and will not be able to edit them or add new records - Data Manager access is required.
>
> If **Karyotype** data is reported for the patient, it will be displayed in a coloured strip at the top of the tab. The data in this field is automatically generated from data entered in the **TECHNIQUES** tab.
>
> The **Subtype from Genetics** is automatically generated from the abnormality data entered on the **GENETICS** tab.
>
> The data grid displays the high-level information for each cytogenetic/molecular abnormality recorded for the patient. To view the data entered for each abnormality, either hover the cursor over the **Additional Data** column to trigger the pop-up box, or click on the pencil icon on the right of the row to open the record.
>
> For information on editing the record, see the data entry instructions in the following section. 

![Example of genetic abnormality data table](screenshots/genetics-tab-view-data-hover.png)


-----------------------

#### ADD AND EDIT GENETIC DATA

> The process for adding a genetic abnormality to the patient record varies according to type of abnormality. Cristal uses the following overarching categories for the various types of genetic abnormality:
>
>  - Gene Fusion
>  - Copy Number Alteration
>  - Mutation
>  - Ploidy Shift
>  - Structural Abnormality
>
> For an overview of the Cristal categories for each abnormality type and the techniques commonly used to detect them, see the [table](#Cristal-categories-genetic-abnormalities-techniques) in the Resources section.
>
> The following subsections outline the basic process for entering each type and include screenshots of example data entry to illustrate.
> 
> The guidance uses examples of basic cases; if the data to be entered do not appear to fit these examples, and for guidance on terminology used in case reports, see the Troubleshooting section.
 
 

1. To edit an existing abnormality record, click on the pencil icon on the right of the row.

###### Screenshot of data grid for high hyperdiploid patient:

![Example of genetic abnormality data table](screenshots/patient-abnormality-edit-existing-record.png)


2. To add a genetic abnormality, click the ⊕ button above the data grid. The **Patient Abnormality** dialogue box will open.

###### Screenshot of Add Record button:

![screenshot of add record button](screenshots/genetics-tab-add-record-button.png)


3. Details of the patient's tissue samples should be entered in the **SAMPLES** tab prior to adding abnormality data in the **GENETICS** tab. To select the sample(s), click on the down arrow on the right of the **Sample** field to open the drop-down list. The data in this field is automatically generated from the data entered on the **SAMPLES** tab. Click in the appropriate box(es) to select, then click **OK** to save or **Cancel** to close the list without saving.

![Example of sample selection drop-down list in Patient Abnormality dialogue box](screenshots/patient-abnormality-sample-selection-2.png)


4. The data entry process for adding a **Patient Abnormality** varies according to type of abnormality. First, select the **Abnormality Type**, either using the drop-down list or by typing in the search box. The abnormality type can be found in the case report. For guidance on which category/ies to select for the types of abnormality found in case reports, see the Troubleshooting section.

5. Enter abnormality data according to the instructions in the following subsections.



##### *GENE FUSION*

> This section describes the process for entering data for a **gene fusion** or a **gene rearrangement**.
>
> For guidance on entering data for a **translocation**, see the Structural Abnormality section.

a. Select **Gene Fusion** in the **Abnormality Type** field. This loads a drop-down list in the **Abnormality** field that consists of gene fusions and rearrangements that are frequently found in ALL. To enter a gene fusion/rearrangement that is not in the list, the *Other - Gene Fusion* option should be used.

b. To view the drop-down list of frequently found gene fusions and rearrangements, click the down arrow on the **Abnormality** field.

c. Select the gene fusion or rearrangement either by using the drop-down list or by typing in the search box.

- If a gene fusion (e.g. *ETV6::RUNX1*) is selected from the list, the **5’ Gene** and **3’ Gene** fields will be autofilled.
   
- If a gene rearrangement (e.g. *KMT2A-r*) is selected from the list, the relevant gene field will be autofilled. Enter the partner gene into the appropriate field.

- If a reported gene fusion is not in the drop-down list, select **Other – Gene Fusion**. Enter the name of the 5’ gene and 3’ gene into the appropriate fields.

> **Identifying 5' and 3' genes:**
>
> The case report should use the convention for gene fusion naming which places the 5’ gene first, separated from the 3’ gene by two colons, i.e. *ABC1::DEF2*.
>
> If unsure, check the [Gene Fusions](Resources.md#gene-fusions) table in [Resources](#Resources), which lists frequently found fusions.
>
> **Note:**
>
> The case report may use old names for genes which have been renamed, for example: *KMT2A* (new) is often referred to as *MLL* (former name). Entering *MLL* in the **5' Gene** search box will bring up *KMT2A* at the top of the returned list.

d. If specified in the case report, enter the exons for each gene into the appropriate fields.

e. Select the diagnostic technique used to detect the abnormality. Relevant techniques for a gene fusion are *RNA fusion panel*, *FISH* and *WGS*. The techniques used in each case will be stated in the report.

f. If applicable, enter any clinically relevant information in the **Notes** field.

g. Click **OK** to save or **Cancel** to close the dialogue box without saving.

###### Example: ETV6::RUNX1, detected by FISH, RNA fusion panel, WGS

![Screenshot of ETV6::RUNX1 gene fusion data entry example](screenshots/patient-abnormality-gene-fusion-v2.png)



###### Example: KMT2A::MLLT3, detected by WGS, RNA fusion panel

![Screenshot of KMT2A-r abnormality data entry example](screenshots/patient-abnormality-rearrangement-2-v2.png)


[Return to top of section](#add-and-edit-genetic-data)


##### *COPY NUMBER ALTERATION*

> This section describes the process for entering data on changes in copy number, i.e. chromosomal gains and losses or deletions.
>
> **Note:** *iAMP21* should be entered as **Structural Abnormality**.

a. Select **Copy Number Alteration** in the **Abnormality Type** field.

b. Open the drop-down list in the **Abnormality** field and select the appropriate option:

- *Whole Chromosome* if the CNA is a gain or loss of an entire chromosome. Note: If multiple chromosomes have been gained or lost, this should be entered as **Ploidy Shift** (see section below). [see also Troubleshooting guide for 'gain of deleted chromosome']

- *Chromosome Arm* if the CNA affects part of a chromosome - either the short (p) arm or the long (q) arm - that does not include the centromere;

- *Focal* if the CNA relates to gain or deletion of a specific gene or genes, or a very small part of a chromosome arm (typically smaller than 1 Mb).

> **Note:** Only select a Constitutional option if the case report states it is a constitutional or germline abnormality.
>
> For guidance on entering trisomy 21 in relation to Downs patients, see the Troubleshooting guide.

c. Select all techniques used to detect the abnormality. Remember to include **FISH** if the results suggest gains or deletions (whole or partial) of chromosomes and **Cytogenetics** if a karyotype is reported that shows gains or deletions.

d. Select the correct subtype in the **CNA Type** field. This information can be found in the case report. (Further information on the CNA types - deletion (monoallelic and biallelic), duplication, gain, amplification, loss of heterozygosity, isochromosome and loss - can be found in the Glossary.)

e. In the remaining fields, enter the copy number, affected chromosome/chromosome arm, any genes that are specified in the report, exons (if included in the report), chromosome start and end points, chromosome size, genomic start and end points, genomic size, and variant frequency (VAF) in the relevant fields. Note that case reports vary in the amount and type of information included.

f. Enter any clinically relevant information into the **Notes** field.

g. Click **OK** to save or **Cancel** to close the dialogue box without saving.

###### Example: CNA - biallelic deletion on 9p involving genes CDKN2A and CDKN2B, detected by SNP array

![screenshot of biallelic deletion on 9p](screenshots/patient-abnormality-CNA-biallelic-deletion-v2.png)


[Return to top of section](#add-and-edit-genetic-data)


##### *MUTATION*

a. Select **Mutation** in the **Abnormality Type** field.

b. Open the drop-down list in the **Abnormality** field and select the specific mutation; if it is not listed, select **Other – Gene Mutation**.

b. Select the technique(s) used to detect the abnormality. This information will be found in the case report.

c. From the drop-down lists, select Somatic or Germline, select the affected gene by typing in the search box of the **Gene** field, and select mutation type if specified.

d. Enter the genomics change (if specified), coding change, and protein change. 

e. Select the classification from drop-down list if specified.

f. Complete the **Variant Frequency** field. This may be referred to in the case report as VAF or Variant Allele Frequency.

g. Enter any clinically relevant information into the **Notes** field.

h. Click **OK** to save or **Cancel** to close the dialog box without saving.

###### Example: missense variant in the *KRAS* gene

![Screenshot of somatic oncogenic missense variant in the KRAS gene](screenshots/patient-abnormality-mutation-KRAS.png)


[Return to top of section](#add-and-edit-genetic-data)

##### *OTHER*

> Selecting **Other** gives the same field options as **Structural Abnormality**. Use that instead.

##### *PLOIDY SHIFT*

> This section describes the process for entering data for cases with whole gains or losses of multiple chromosomes. If between one and four chromosomes have been gained or lost, do not use **Ploidy shift**; instead enter each one as a separate gain or loss. See the **Copy Number Alteration** section for details on how to enter gains or losses of single chromosomes.
>
> Ploidy shift is a change from the expected number of 46 chromosomes. Select **Ploidy shift** if the reported number of chromosomes fits into one of the following categories:
>
>    *High hyperdiploid* = 51-64 chromosomes
> 
>    *Low hypodiploid* = 30-39 chromosomes
>
>    *Near haploid* = 24-29 chromosomes


a. Select the type of ploidy shift from the drop-down list. See information box above for details.

b. Select all techniques used to detect the abnormality. Remember to include **FISH** if the results indicate a gain or loss of a chromosome and **Cytogenetics** if a karyotype is reported that shows a gain or loss.

c. In the appropriate fields, enter the modal chromosome number (use ~ if reported number is estimated), specify which chromosomes have been gained and/or which chromosomes have been lost.

> **Note:** Chromosome numbers should be entered in numerical order, with X and/or Y at the start of the list (if applicable). 

d. Complete the **Variant Frequency** field if known. This may be called VAF or Variant Allele Frequency in the report.

e. Complete the **ISCN like description** field if known.

f. Enter any clinically relevant information in the **Notes** field.

g. Click **OK** to save or **Cancel** to close the dialog box without saving.

###### Example: high hyperdiploidy (HeH) with 53 chromosomes, detected by Cytogenetics, FISH, WGS and SNP

![Screenshot of high hyperdiploid clone with 53 chromosomes](screenshots/patient-abnormality-ploidy-shift-HeH-v2.png)

[Return to top of section](#add-and-edit-genetic-data)


##### *STRUCTURAL ABNORMALITY*

> This category includes complex rearrangements such as *chromothripsis*, *chromoanasynthesis* and *chromoplexy* (involving multiple breakpoints on a single chromosome), as well as simple rearrangements such as *intrachromosomal rearrangement* (involving a single breakpoint on one chromosome) and *chromosomal translocation* (involving 2 (or sometimes 3) breakpoints).
>
> **Note:** for cases in which a chromosomal translocation results in a gene fusion or gene rearrangement (e.g. the t(12;21) that results in *ETV6::RUNX1*), **Gene Fusion** should be selected as the abnormality type.
>
> This section demonstrates data entry for a simple structural abnormality. See the Troubleshooting guide for information on how to enter more complex cases.

a. Select **Structural Abnormality** in the **Abnormality Type** field.

b. Open the drop-down list in the **Abnormality** field and select *iAMP21* or *Other - Structural Abnormality* as appropriate.

c. Select the technique(s) used to detect the abnormality. This information will be found in the case report. Remember to include **FISH** if the results suggest the structural abnormality (e.g. multiple gains of RUNX1 that suggest iAMP21) and **Cytogenetics** if a karyotype is reported that shows the abnormality. 

d. In **Other Abnormality Type**, select the specific type of structural abnormality. This information will be found in the case report. Terminology used in case reports may vary; see the Troubleshooting section for guidance.

e. Complete the **Chromosomes**, **Chromosome Arm**, **Defining Copy Number State** and **ISCN like description** fields if applicable. 

f. Select the affected gene(s) from drop-down list if specified.

g. Complete the **Variant Frequency** field. This may be referred to in the case report as VAF or Variant Allele Frequency.

h. Enter any clinically relevant information into the **Notes** field.

i. Click **OK** to save or **Cancel** to close the dialog box without saving.


![Screenshot of chromosomal translocation](screenshots/patient-abnormality-structural-translocation.png)

[Return to top of section](#add-and-edit-genetic-data)

##### *PROFILE*

> Case reports for ALLTogether01 patients will include the CNA Risk Profile, categorising the patient as either **Good Risk** or **Poor Risk**. If this information is not included in the report, use the ALLTogether01 algorithm shown [below](#cna-risk-profile-algorithm) to determine the Risk Profile from the information in the case report regarding deletion of [ALL genes](#all-genes). 
>
> **Note:** Risk Profile is only calculated for B-ALL patients.
>
> Different risk algorithms are used for the different trials. The algorithm shown below is for the current ALLTogether01 trial.

a. Select **Profile** from the **Abnormality Type** drop-down list.

b. In the **Abnormality** field, select **UKALL CNA Profile**. 

c. Select **Good Risk** or **Poor Risk** in the **CNA Result** field.

d. If the CNA Profile is Poor Risk, enter the relevant ALL gene deletions in the **Notes** field. (See table below.)

e. Click **OK** to save or **Cancel** to close the dialogue box without saving.

###### Example: CNA Risk Profile of patient with isolated CDKN2A/B deletion - Poor Risk

![Screenshot of CNA Risk Profile data entry](screenshots/patient-abnormality-profile-poor-risk.png)

###### CNA Risk Profile algorithm

![CNA Risk Profile algorithm](screenshots/risk-profile-algorithm.png)

###### ALL Genes

![Screenshot of table showing ALL genes](screenshots/patient-abnormality-ALL-gene-table.png)

[Return to top of section](#add-and-edit-genetic-data)



### TECHNIQUES TAB

> **TAB OVERVIEW**
>
> This tab is where data on the genetic tests used by diagnostic labs is entered. The techniques used on ALL tissue samples are FISH, SNP array, WGS, DNA sequencing, RNA fusion panel and cytogenetics (karyotyping).
> 
> **Note:** Not all labs perform all of these tests:
>  - labs in Scotland do not carry out WGS
>  - many labs no longer do karyotyping
>  - some labs do not use SNP array for T-ALL cases
>
> When the details of the patient's tissue sample(s) are entered on the **SAMPLES** tab, the 6 techniques are automatically added to the **TECHNIQUES** tab with the **Result Type** set to *Unknown*.
>
> When the patient's genetic data has been added to the **GENETICS** tab with the **Technique** field completed for each abnormality, the **Result Type** field for each technique on the **TECHNIQUES** tab is automatically changed to the appropriate result.
>
> If a case report indicates that results from a specified test are pending [where should this information be entered?]
>
> For an overview of the techniques commonly used to detect genetic abnormalities in ALL case reports, see the [table](#Cristal-categories-genetic-abnormalities-techniques) in the Resources section.
>
> **Note:** The following instructions assume that the **GENETICS** tab has been completed first.

1. In the data grid, review the results in the **Additional Data** column to check that the result for each technique tallies with the data entered on the **GENETICS** tab.

2. For each technique that has not been reported, the result must be changed from *Unknown* to *Not Done*. Click on the pencil icon on the right of the appropriate row to open the **Add Patient Test Result** dialogue box, open the drop-down list in the **Result Type** field and select *Not Done*.

> **Note:** Whole genome sequencing is carried out some time after the initial diagnosis. If a case report does not include WGS results, leave the result as *Unknown* until either results are received or the lab has confirmed the test was not done. As noted above, labs in Scotland do not do WGS.

3. For each technique that has has been used, some additional data should be entered. Click on the pencil icon to open the **Add Patient Test Result** dialogue box, check that the **Sample details** and **Centre** fields are correct, then complete the test-specific fields as follows:

    - For the **Cytogenetics** technique, complete the **Karyotype** field if included in the report.
    - For **WGS**, the **WGS Type** is WGS.
    - For **SNP Array**, complete the **Array Type** field with the method listed in the case report; complete the **Array Karyotype** field is one has been reported.
    - For **RNA fusion panel**, complete the **Panel Type** field with the panel listed in the case report; complete the **Target Genes** field only if this information is specified in the report. (Do not list all of the genes included in the panel.)
    - For **DNA Sequencing**, complete the **Panel Type** field with the panel listed in the case report; complete the **Target Genes** field only if specified in the report - this will usually be specified in the case of *TPMT* and *NUDT15* panels.
    - For **FISH**, [what?]

  See also the **Resources** section for a list of commonly used sequencing platforms and gene panels.

4. Enter any clinically relevant information into the **Notes** field.

5. Click **OK** to save or **Cancel** to close the dialog box without saving.


![Screenshot of Techniques tab - no data](screenshots/techniques-tab-overview.png)

-------------------------------------------------------------

### MEASUREMENTS TAB

> **TAB OVERVIEW**
>
> 
![Screenshot of Techniques tab - no data](screenshots/measurements-tab-overview.png)

-------------------------------------------------------------

### EVENTS TAB

-------------------------------------------------------------


## Dashboard


## Advanced Search


## Code Groups


## Trial Data


--------------------------------

### RESOURCES

#### Reference materials for use with CRISTAL data entry guide

The following sections give a (very) basic outline of genetics concepts relevant to ALL and terminology found in diagnostic case reports, with guidance on how to enter complex cases in Cristal.


### Very basic guide to genetics terminology

*CYTOGENETICS*

Cytogenetics is the study of chromosomes. Commonly found chromosomal abnormalities in ALL are aneuploidy (variation from the expected number of 46 chromosomes) and structural abnormalities such as translocations. 

Techniques used to investigate and diagnose chromosomal abnormalities are **karyotyping**, **FISH**, **SNP**, **WGS**.

Relevant categories in Cristal for entering data relating to chromosomal abnormalities are:

INSERT TABLE 

*COPY NUMBER ALTERATION*

i.e. chromosomal gains and losses or deletions.

A copy number alteration (also copy number variation) is a change in the expected number of copies of a gene or (a part of) a chromosome (i.e. more or fewer than 2). A copy number of 1 or 0 may be referred to in case reports as a loss or a deletion, which may be monoallelic or biallelic. Typically 'loss' refers to a whole chromosome and 'deletion' refers to part of a chromosome, but case reports vary in their use of the terms. A copy number greater than 2 will be referred to as a gain. A gain of 1 extra copy of a gene or chromosome (i.e. 3 copies in total) is known as trisomy, 2 extra copies is tetrasomy, and so on. Multiple extra copies of a segment of a chromosome may be classed as amplification.

Gains or losses of multiple chromosomes in a cell is termed a [ploidy shift](#glossary#ploidy-shift). The process for entering data on ploidy shifts is described in a [later section](#ploidy-shift).

Techniques used to detect CNAs include karyotyping, FISH, SNP array and whole genome sequencing.

*MUTATION*

Also known as a variant, mutation occurs when there is a change in the DNA sequence caused by substitution, deletion or insertion of one or more nucleotides. Such changes can have various effects, including the coding of a different amino acid (missense variant) leading to reduction in function of the relevant protein or production of an incorrect protein, or it may stop the coding (nonsense variant, called 'stop codon' in CRISTAL) resulting in non- or reduced production of the protein.

[add Somatic vs Germline explanation]
 
The case report will include details of the affected gene, the location, the nucleotide substitution ('coding change' in CRISTAL) and the change in amino acid ('protein change' in CRISTAL).

 | Gene | Location | Coding change | Protein change |
 | --- | --- | --- | --- |
 | *KRAS* | NM_004985.5 | c.436G>A | p.(Ala146Thr) |

Techniques used to detect genetic variants or mutations include DNA sequencing and whole genome sequencing. 

### Cristal categories, genetic abnormalities, techniques

| Cristal category ('Abnormality Type')       | Abnormality                                                                                                                                                                                                                                                              | SNP array | WGS | DNA sequencing | RNA fusion panel | Cytogenetics (karyotype) | FISH | PCR | Other |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- | --- | -------------- | ---------------- | ------------ | ---- | --- | ----- |
| Gene Fusion            | specific gene fusion<br>specific gene rearrangement<br>Other - gene fusion                                                                                                                                                                                               |           | \*  |                | \*               |            | \*   |     |       |
| Copy Number Alteration | Deletion/loss (bi-/mono-allelic)<br>Gain<br>Loss of heterozygosity<br>Duplication<br>Amplification<br>Isochromosome                                                                                                                                                      | \*        | \*  |                |                  | \*           | \*   |     |       |
| Mutation               | specific mutation<br>Other - gene mutation                                                                                                                                                                                                                               |           | \*  | \*             |                  |              |      |     |       |
| Ploidy Shift           | High hyperdiploid<br>Low hypodiploid<br>Near haploid<br>Other - aneuploidy                                                                                                                                                                                               | \*        | \*  |                |                  | \*           | \*   |     |       |
| Structural Abnormality | iAMP21<br>Other - structural abnormality:<br> - chromothripsis<br> - chromoanasynthesis<br> - chromsomal translocation<br> - dicentric chromosome<br> - chromoplexy<br> - intrachromosomal rearrangement<br> - ring chromosome<br> - double minutes (DM)<br> - inversion |           | \*  |                |                  | \*           | \*   |     |       |

### ALL genes

| Gene                                     | Chromosome location |
| ---------------------------------------- | ------------------- |
| EBF1                                     | 5q33.3              |
| IKZF1                                    | 7p12.2              |
| CDKN2A                                   | 9p21.3              |
| CDKN2B                                   | 9p21.3              |
| PAX5                                     | 9p13.2              |
| ETV6                                     | 12p13.2             |
| BTG1                                     | 12q21.33            |
| ERG                                      | 21q22               |
| RB1                                      | 13q14.2             |
| PAR1 region:<br>CSF2RA<br>IL3RA<br>P2RY8 | Xp22 or Yp11        |

### Gene fusions

| Gene Fusion    | 5' Gene                                     | 3' Gene                                                                  |
| -------------- | ------------------------------------------- | ------------------------------------------------------------------------ |
| ETV6::RUNX1    | ETV6                                        | RUNX1                                                                    |
| TCF3::PBX1     | TCF3                                        | PBX1                                                                     |
| BCR::ABL1      | BCR                                         | ABL                                                                      |
| TCF3::HLF      | TCF3                                        | HLF                                                                      |
| PICALM::MLLT10 | PICALM                                      | MLLT10                                                                   |
| IG::MYC        | All partners .e.g IGH, IGL, IGK             | MYC                                                                      |
| IGH::IL3       | IGH                                         | IL3                                                                      |
| UBTF::ATXN7L3  | UBTF                                        | ATXN7L3                                                                  |
| KMT2A-r        | KMT2A                                       | All partners e.g. AFF1, AFF4 etc                                         |
| PAX5-r         | All partners, e.g. AUTS2                    | PAX5                                                                     |
| CRLF2-r        | All partners, e.g. IGH, PR2Y8               | CRLF2                                                                    |
| DUX4-r         | All partners, e.g. IGH, ERG                 | DUX4                                                                     |
| JAK2-r         | All partners, e.g. PAX5, ETV6               | JAK2                                                                     |
| PDGFRB-r       | All partners, e.g. EBF1, ETV6               | PDGFRB                                                                   |
| ABL1-r         | All partners, e.g. ETV6, NUP214             | ABL1                                                                     |
| ABL2-r         | All partners, e.g. ETV6, ZC3HAVI, RCSD1     | ABL2                                                                     |
| CSF1R-r        | All partners, e.g. SSBP2, MEF2D             | CSF1R                                                                    |
| ZNF384-r       | All partners, e.g. TCF3, EP300              | ZNF384                                                                   |
| NUTM1-r        | All partners, e.g. BRD3, BRD9, ACIN1        | NUTM1                                                                    |
| TLX3-r         | All partners , e.g. TRA/D, TRB, TRD, BCL11B | TLX3                                                                     |
| TAL1-r         | All partners , e.g. TRA/D, TRB, TRD, BCL11B | TAL1                                                                     |
| TLX1-r         | All partners , e.g. TRA/D, TRB, TRD, BCL11B | TLX1                                                                     |
| LMO1/2-r       | All partners , e.g. TRA/D, TRB, TRD, BCL11B | LMO1/2                                                                   |
| NKX2-1-r       | All partners , e.g. TRA/D, TRB, TRD, BCL11B | NKX2-1                                                                   |
| LYL1-r         | All partners , e.g. TRA/D, TRB, TRD, BCL11B | LYL1                                                                     |
| CEBP-r         | All partners .e.g IGH, IGL, IGK             | CEBP                                                                     |
| EPOR-r         | All partners .e.g IGH, IGL, IGK             | EPOR                                                                     |
| ID4-r          | All partners .e.g IGH, IGL, IGK             | ID4                                                                      |
| MEF2D-r        | MEF2D                                       | All partners (except CSF1R), e.g. BCL9                                   |
| ETV6-r         | ETV6                                        | All partners (except RUNX1, JAK2, PDGFRB, ABL1, ABL2), e.g. NTRK3, NCOA2 |

-------------------------------------------------------------

### Troubleshooting

| Key terms/concepts                                                                                            | How to enter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Further info                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Loss<br>Deletion (monoallelic or biallelic)<br>LOH<br>CN-LOH<br>(Copy Neutral) Loss of heterozygosity                 | **GENETICS** tab - open **Patient Abnormality** box, then complete fields as follows:<br>**Abnormality Type** > Copy Number Alteration<br>**Abnormality** > [select chr arm, focal, whole chr etc.]<br>**CNA Type** > [select type]<br>*Complete remainder of fields as appropriate*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Case report terminology may vary.<br>Focal is considered to be a CNA of less than 1 Mb                                                      |
| Gain<br>Duplication<br>Amplification                                                                          | **GENETICS** tab - open **Patient Abnormality** box, then complete fields as follows:<br>**Abnormality Type** > Copy Number Alteration<br>**Abnormality** > [select chr arm, focal, whole chr etc.]<br>**CNA Type** > [select type]<br>*Complete remainder of fields as appropriate*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Note: **iAMP21** should be entered as **Structural Abnormality** (see below)                                                                        |
| Isochromosome                                                                                                 | **GENETICS** tab - open **Patient Abnormality** box, then complete fields as follows:<br>**Abnormality Type** > Copy Number Alteration<br>**Abnormality** > [select Other - CNA]<br>**CNA Type** > [select Isochromosome]<br>*Complete remainder of fields as appropriate*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                             |
| iAMP21                                                                                                        | **GENETICS** tab - open **Patient Abnormality** box, then complete fields as follows:<br>**Abnormality Type** > Structural Abnormality<br>**Abnormality** > iAMP21<br>*Complete remainder of fields as appropriate*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                             |
| Complex rearrangement<br>Complexity<br>Chromothripsis<br>Ring chromosome<br>Dicentric chromosome<br>Inversion | **GENETICS** tab - open **Patient Abnormality** box, then complete fields as follows:<br>**Abnormality Type** > Structural Abnormality<br>**Abnormality** > Other - Structural Abnormality<br>**Other Abnormality Type** > [select type]<br>*Complete remainder of fields as appropriate*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Note: if a case report refers to 'complexity' of a chromosome, select *Intrachromosomal Rearrangements* in the **Other Abnormality Type** field |
| PAR1 deletion                                                                                                 | **GENETICS** tab - open **Patient Abnormality** box, then complete fields as follows:<br>**Abnormality Type** > Gene fusion<br>**Abnormality** > CRLF2-r<br>**5' Gene** > P2RY8<br>Notes > Type 'PAR1 deletion'<br>*Complete remainder of fields as appropriate*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Deletion that results in a fusion                                                                                                           |
| Gain of part of a chromosome that includes the centromere; may be classed as 'relative loss' in a case report | **GENETICS** tab - open **Patient Abnormality** box, then complete as follows.<br>In cases of High Hyperdiploidy:<br>**Abnormality Type** > Ploidy shift<br>**Abnormality** > High hyperdiploid<br>**Chromosomes gained** > [enter number of partially gained chr, along with other gained chrs]<br>*Complete remainder of fields as appropriate*<br><br>If single chromosome:<br>**Abnormality Type** > Copy Number Alteration<br>**Abnormality** > Whole Chromosome<br>**CNA Type** > Gain<br>**Chromosome/Chromosome arm** > [enter chr number]<br>**Chromsome start point** > [enter data from report, eg 9p21.3]<br>**Chromosome end point** > [enter data from report, eg 9q31.2]<br>*Complete remainder of fields as appropriate*<br><br>In both/either case, enter the 'missing' chromosome material as a separate deletion:<br>**Abnormality Type** > Copy Number Alteration<br>**Abnormality** > [enter Chromosome Arm or Focal as appropriate]<br>**CNA Type** > Gain<br>**Chromosome/Chromosome arm** > [enter chr number]<br>**Chromsome start point** > [enter data from report, eg 9p21.3]<br>**Chromosome end point** > [enter data from report, eg 9q31.2]<br>*Complete remainder of fields as appropriate* |                                                                                                                                             |


### GLOSSARY

#### Definitions of terms and abbreviations used in CRISTAL database and case reports

### aneuploidy
Presence of abnormal number of chromosomes in a cell; may be more or fewer chromosomes than the usual number of 46. 

See also [ploidy shift](#ploidy-shift), [high hyperdiploidy](#high-hyperdiploidy), [low hypodiploidy](#low-hypodiploidy), [near haploidy](#near-haploidy)




### BCR::ABL1
See [Ph<sup>+</sup> ALL](#ph+-all)

### breakpoint


### clone



### CNA Profile


### CN-LOH



### code group


### codon


### complex chromosome
See also subcategories listed under [structural abnormality](#structural-abnormality)

### constitutional


### copy number


### copy number alteration



### event
A dated patient milestone such as diagnosis, relapse or death.

### exon


### FISH
Fluorescent *in situ* hybridisation

### focal

A type of [copy number alteration](#copy-number-alteration) that affects a very small part of the chromosome - typically less than 1 Mb - and results in the gain or deletion of one or only a few genes.

### gene fusion


### gene rearrangement

### germline

### HeH
See [high hyperdiploidy](#high-hyperdiploidy)


### high hyperdiploidy
modal chromosome number of 51-65 chromosomes in a cell.
ALL patients with HeH have non-random gains of chromosomes - most frequently gained chromosomes are X, 4, 6, 10, 14, 17, 18 and 21.


### HPA code


### iAMP21


### immunophenotype


### induction

### isochromosome
Definition: @@@@@

Entered in CRISTAL as Copy Number Alteration.

### karyotype


### loss of heterozygosity


### low hypodiploidy

### minimal residual disease
See [MRD](#mrd)


### modal chromosome number



### MRD


### mutation


### near haploidy


### oncogene


### PAR1 deletion
A deletion in the PAR1 region of the X or Y chromosome resulting in the P2RY8::CRLF2 fusion.
> Note: the terminology in a case report may use either *PAR1 deletion* or *P2RY8::CRLF2 fusion* for this abnormality - it should be entered in CRISTAL as a gene fusion, not a deletion.



### ploidy shift


### Ph<sup>+</sup> ALL
Subtype of ALL characterised by the so-called Philadephia (Ph) chromosome, which results from a reciprocal translocation between 9q and 22q. May be written as t(9;22) in a case report. The translocation leads to the formation of the BCR::ABL1 fusion gene. 
> Note: patients with BCR::ABL1 are ineligible for ALLTogether01.

### relapse

### somatic


### structural abnormality
Definition: adlkj ;bn;oafj

CRISTAL subcategories: [iAMP21](#iamp21), chromothripsis, chromoanasynthesis, chromoplexy, intrachromosomal rearrangements, ring chromosomes, dicentric chromosomes, double minutes, chromosomal translocation, inversion

### subclone


### translocation




### variant


### Variant Allele Frequency (VAF)






### WGS
Whole genome sequencing. 







