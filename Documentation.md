# Welcome to the GLASS wiki!

# Statuses in datastore - data submissions
- NOT_COMPLETED
- COMPLETE
- PENDING_APPROVAL
- REJECTED
- APPROVED
- PENDING_UPDATE_APPROVAL
- UPDATE_REQUEST_ACCEPTED

# Statuses in datastore - file uploads (with explanation)
- UPLOADED - The file has been uploaded, but data has not been imported as upload was discarded in Step 1 or due to errors in Step 2
- IMPORTED - The data has been imported, but validations(if applicable) were not run successfully, in Step 2. In AMC the upload could have this status also because an error in calculations.
- VALIDATED - The data has been imported and automatically validated, but the data was not reviewed by user in Step 3. In AMC also means the calculations were successful.
- COMPLETED - The data has been imported, validated and reviewed successfully.

In AMC:
- From step 1 to step 2: the status is always IMPORTED.
- From step 2 to step 3: when click on continue button in step 2 the calculations are run and if these are successful, upload status is changed to VALIDATED.
- From step 3 to step 4: when click on continue button in step 3 only status can change to COMPLETED if upload is in VALIDATED status, otherwise the upload will remain in IMPORTED status.

Also in AMC if the data submission in one country and period has at least one dataset with upload status COMPLETED, VALIDATED or IMPORTED, then upload a new file will be disabled and this message will be shown: "You can upload data from only one file for AMC. Please, delete all COMPLETED, VALIDATED or IMPORTED files to upload a new one."


# Validations Checked
## AMR
<table>
  <thead>
    <tr>
      <th>Step</th>
      <th>Validation</th>
      <th>Details</th>
      <th>Configuration</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Uploaded Primary File</td>
      <td>Header</td>
      <td>
        <details>
          <summary>Check all columns</summary>
          <pre>
COUNTRY
YEAR
SPECIMEN
PATHOGEN
GENDER
ORIGIN
AGEGROUP
ANTIBIOTIC
RESISTANT
INTERMEDIATE
NONSUSCEPTIBLE
SUSCEPTIBLE
UNKNOWN_NO_AST
UNKNOWN_NO_BREAKPOINTS
BATCHID
          </pre>
        </details>
      </td>
      <td>-</td>
    </tr>
  </tbody>
</table>

## AMR - Individual
<table>
  <thead>
    <tr>
      <th>Step</th>
      <th>Validation</th>
      <th>Details</th>
      <th>Configuration</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Uploaded Primary File</td>
      <td>Header</td>
      <td>
        <details>
          <summary>Check all columns</summary>
          <pre>
COUNTRY
YEAR
HCF_ID
HCF_TYPE
HOSPITALUNITTYPE
PATIENT_ID
AGE
GENDER
PATIENTTYPE
DATEOFHOSPITALISATION_VISIT
PATIENTCOUNTER
LABORATORYCODE
SAMPLE_DATE
ISOLATEID
SPECIMEN
PATHOGEN
ANTIBIOTIC
SIR
REFERENCEGUIDELINESSIR
DISKLOAD
RESULTETESTSIGN
RESULTETESTVALUE
RESULTETESTSIR
RESULTZONESIGN
RESULTZONEVALUE
RESULTZONESIR
RESULTMICSIGN
RESULTMICVALUE
RESULTMICSIR
AB_CLASS</pre>
        </details>
      </td>
      <td>
<pre>datastore 
namespace: glass
key: modules
prop: customDataColumns 
where name is the corresponding module

Note: this prop is optional. If not set, validation is true</pre>
</td>
    </tr>
  </tbody>
</table>

## AMR - Fungal
<table>
  <thead>
    <tr>
      <th>Step</th>
      <th>Validation</th>
      <th>Details</th>
      <th>Configuration</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Uploaded Primary File</td>
      <td>Header</td>
      <td>
        <details>
          <summary>Check all columns</summary>
          <pre>
COUNTRY
YEAR
HCF_ID
HCF_TYPE
HOSPITALUNITTYPE
PATIENT_ID
AGE
GENDER
PATIENTTYPE
DATEOFHOSPITALISATION_VISIT
PATIENTCOUNTER
LABORATORYCODE
SAMPLE_DATE
ISOLATEID
SPECIMEN
PATHOGEN
ANTIBIOTIC
SIR
REFERENCEGUIDELINESSIR
DISKLOAD
RESULTETESTSIGN
RESULTETESTVALUE
RESULTETESTSIR
RESULTZONESIGN
RESULTZONEVALUE
RESULTZONESIR
RESULTMICSIGN
RESULTMICVALUE
RESULTMICSIR
AST_METHOD
IDENT_METHOD
PERFORMED_TEST</pre>
        </details>
      </td>
      <td>
<pre>datastore 
namespace: glass
key: modules
prop: customDataColumns 
where name is the corresponding module

Note: this prop is optional. If not set, validation is true</pre>
</td>
    </tr>
  </tbody>
</table>

## AMC
<table>
  <thead>
    <tr>
      <th>Step</th>
      <th>Validation</th>
      <th>Details</th>
      <th>Configuration</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Uploaded Primary File</td>
      <td>Header</td>
      <td>
        <details>
          <summary>1st sheet: check all columns</summary>
          <pre>TEIid
OrgUnit
EnrollmentDate(YYYY-MM-DD)
IncidentDate(YYYY-MM-DD)
Productname
Label
Packagesize
Strength
Strengthunit
Concentrationvolume
Volume
ATCCode
CombinationCode
Routeofadministration
Salt
Isitapaediatricproduct?
formName
Ingredients
Productorigin
Manufacturercountry
Marketingauthorizationholder
Isitagenericproduct?
Authorizationyear
Withdrawalyear
Datastatus</pre>
        </details>

<details>
          <summary>2nd sheet: check all columns</summary>
          <pre>Eventid
TEIId
Options
Date(YYYY-MM-DD)
packages_manual
data_status_manual
health_sector_manual
health_level_manual</pre>
        </details>
      </td>
      <td>
<pre>datastore 
namespace: glass
key: modules
where name is the corresponding module

1st Sheet
prop: teiColumns 

2nd Sheet
prop: dataColumns

Note: dataColumns is required.
<span style="color:red">⚠️ teiColumns prop is optional. If not set, an error is returned</span>
</pre>
</td>
    </tr>
  </tbody>
</table>

## EGASP
<table>
  <thead>
    <tr>
      <th>Step</th>
      <th>Validation</th>
      <th>Details</th>
      <th>Configuration</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Uploaded Primary File</td>
      <td>Header</td>
      <td>
        <details>
          <summary>Check all columns</summary>
          <pre>
Eventid
OrgUnit
Latitude
Longitude
Options
EGASPdate(YYYY-MM-DD)
pt_id
repeat
egasp_id
anat
sex
giden
age
ethnic
disur
disvg
disan
disns
disor
painsex
painabd
paintest
painur
painrec
tenesmo
arbleed
soart
sympoth
symp_spc
diag
diag_oth
trmt1
trmt1_oth
trmt2
trmt2_oth
trmtout
fuvis
toc
toc2
toc_spc
antibiot
antibiot_spc
travel
sexwith
part_n
ethnic2
eth2spc
vag
anal1
anal2
anal3
oral1
oral2
oral3
sti
guld
gwar
chla
hsv
mgen
hiv
lgv
syph
trich
stioth
stioth_spc
date_r(YYYY-MM-DD)
date_gram(YYYY-MM-DD)
gram
specqual
date_cult(YYYY-MM-DD)
cult
specqual2
date_ast(YYYY-MM-DD)
retest
date_conf(YYYY-MM-DD)
azm
azm_1
cfm
cfm_1
cro
cro_1
gen
gen_1
cip
atb_oth
atb_oth_mic
atb_oth1
atb_oth1_mic
naat_ng
wgs
info_other
record_status</pre>
        </details>
      </td>
      <td>
<pre>datastore 
datastore 
namespace: glass
key: modules
prop: dataColumns 
where name is the corresponding module

Note: Column is required</pre>
</td>
    </tr>
  </tbody>
</table>