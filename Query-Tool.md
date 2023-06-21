Code: https://github.com/neurobagel/query-tool

Running version: https://query.neurobagel.org/

## Example data
The query tool has two files that a user can download:

1. A .tsv with the datasets the user has found in their query and selected
2. A .tsv with all of the subjects in the selected datasets that also match the query

Example of the dataset.tsv:

| DatasetID                       | DatasetName      | PortalURI                             | NumMatchingSubjects | AvailableImageModalities
| :---------------                | :------------- | :------------------------------------ | :------------------ | ---------------
| http://neurobagel.org/vocab/001 | First Dataset  | https://openneuro.org/datasets/ds0001 | 142                 | [T1, T2, DWI]
| http://neurobagel.org/vocab/002 | Great Dataset  | https://openneuro.org/datasets/ds0002 | 2                   | [T1, Flow]

- `DatasetID`: required - dataset uuid
- `DatasetName`: optional - human readable name of the dataset
- `PortalURI`: optional - link to website about dataset
- `NumMatchingSubjects`: required - number of subjects matching query inside this dataset
- `AvailableImageModalites`: aggregate variable - list of unique available imaging modalities for the dataset

Example of a subject .tsv:


| DatasetID                       | DatasetName     | SubjectID | Age | Sex    | Diagnosis | SessionID | SessionPath | NumSessions | Modality      |
| :------------------------------ | :-------------- | :-------- | :-- | :----- | :-------- | :-------- | :-------- | :------------------------------- | :------------ |
| http://neurobagel.org/vocab/001 | First Dataset   | sub-01    | 60  | Male   | PD        | ses-01    | /data/BIDS/ds0001/sub-01/ses-01/ | 2 | [T1, T2, DWI] |
| http://neurobagel.org/vocab/001 | First Dataset   | sub-01    | 60  | Male   | PD        | ses-02    | /data/BIDS/ds0001/sub-01/ses-02/ | 2 | [T1, EEG]     |
| http://neurobagel.org/vocab/001 | First Dataset   | sub-02    | 40  | Female | CTL       | ses-01    | /data/BIDS/ds0001/sub-02/ses-01/ | 2 | [T1]          |
| http://neurobagel.org/vocab/002 | Great Dataset   | sub-02    | 40  | Female | CTL       | ses-02    | /data/BIDS/ds0002/sub-02/ses-02/ | 2 | [EEG, T2]     |
| http://neurobagel.org/vocab/002 | Great Dataset   | sub-01    | 20  | Male   | CTL       | ses-01    | /data/BIDS/ds0002/sub-01/ses-01/ | 2 | [T1]          |

- `DatasetID`: required - dataset uuid, not persistent across different graphs
- `DatasetName`: optional - human readable name of the dataset
- `SubjectID`: required - human readable name / label for the subject
- `Age`: optional - if available: the age as float (according to Neurobagel). Otherwise `""` empty string
- `Sex`: optional - if available: the sex as string (according to Neurobagel). Otherwise `""` empty string
- `Diagnosis`: optional  - if available: the Diagnosis as string (according to Neurobagel). Otherwise `""` empty string
- `SessionID`: required (?) - the human readable name of the session
- `SessionPath`: required - the file system path or datalad id of the session directory and the files in it
- `NumSessions`: aggregate variable - int number of total available sessions for a subject
- `Modality`: required (? unclear, what if no imaging?) - array of string values that represent imaging modalities available in this session

NOTE: `DatasetID` and `DatasetName` are identical across output files and can be used as key to join the two output files.