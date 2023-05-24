Code: https://github.com/neurobagel/query-tool

Running version: https://query.neurobagel.org/

## Example data
The query tool has two files that a user can download:

1. A .csv with the datasets the user has found in their query and selected
2. A .csv with all of the subjects in the selected datasets that also match the query

Example of the dataset .csv:

| PortalURI                             | DatasetFilePath                                 | DatasetName      | NumMatchingSubjects | AvailableImageModalities
| :------------------------------------ | :---------------------------------------------- | :--------------- | :------------------ | ---------------
| https://openneuro.org/datasets/ds0001 | https://github.com/OpenNeuroDatasets/ds0001.git | My First Dataset | 142                 | [T1, T2, DWI]
| https://openneuro.org/datasets/ds0002 | https://github.com/OpenNeuroDatasets/ds0002.git | Great Dataset    | 2                   | [T1, Flow]


- `PortalURI`: optional - link to website about dataset
- `DatasetFilePath`: required - file system path or datalad id to retrieve files
- `DatasetName`: optional - human readable name of the dataset
- `NumMatchingSubjects`: required - number of subjects matching query inside this dataset
- `AvailableImageModalites`: aggregate variable - list of unique available imaging modalities for the dataset

Example of a subject .csv:


| DatasetFilePath                                 | SubjectID | Age | Sex    | Diagnosis | SessionID | SessionPath | NumSessions | Modality      |
| :---------------------------------------------- | :-------- | :-- | :----- | :-------- | :-------- | :-------- | :------------------------------- | :------------ |
| https://github.com/OpenNeuroDatasets/ds0001.git | sub-01    | 60  | Male   | PD        | ses-01    | /data/BIDS/ds0001/sub-01/ses-01/ | 2 | [T1, T2, DWI] |
| https://github.com/OpenNeuroDatasets/ds0001.git | sub-01    | 60  | Male   | PD        | ses-02    | /data/BIDS/ds0001/sub-01/ses-02/ | 2 | [T1, EEG]     |
| https://github.com/OpenNeuroDatasets/ds0001.git | sub-02    | 40  | Female | CTL       | ses-01    | /data/BIDS/ds0001/sub-02/ses-01/ | 2 | [T1]          |
| https://github.com/OpenNeuroDatasets/ds0002.git | sub-02    | 40  | Female | CTL       | ses-02    | /data/BIDS/ds0001/sub-02/ses-02/ | 2 | [EEG, T2]     |
| https://github.com/OpenNeuroDatasets/ds0002.git | sub-01    | 20  | Male   | CTL       | ses-01    | /data/BIDS/ds0002/sub-01/ses-01/ | 2 | [T1]          |

- `DatasetFilePath`: required - the dataset this subject-session pair is a part of. Identical to column in `dataset.csv`. Can be thought of as foreign key from dataset table
- `SubjectID`: required - human readable name / label for the subject
- `Age`: optional - if available: the age as float (according to Neurobagel). Otherwise `""` empty string
- `Sex`: optional - if available: the sex as string (according to Neurobagel). Otherwise `""` empty string
- `Diagnosis`: optional  - if available: the Diagnosis as string (according to Neurobagel). Otherwise `""` empty string
- `SessionID`: required (?) - the human readable name of the session
- `SessionPath`: required - the file system path or datalad id of the session directory and the files in it
- `NumSessions`: aggregate variable - int number of total available sessions for a subject
- `Modality`: required (? unclear, what if no imaging?) - array of string values that represent imaging modalities available in this session