Code: https://github.com/neurobagel/query-tool

Running version: https://query.neurobagel.org/

## Example data
The query tool has two files that a user can download:

1. A .csv with the datasets the user has found in their query and selected
2. A .csv with all of the subjects in the selected datasets that also match the query

Example of the dataset .csv:

| DatasetID | DatasetURI                    | GithubURI                                     | DatasetName      | #MatchingSubjects |
| :-------- | :---------------------------- | :-------------------------------------------- | :--------------- | :---------------- |
| ds0001    | https://openneuro.org/ds00001 | https://github.com/OpenNeuroDatasets/ds004557 | My First Dataset | 142               |
| ds0002    | https://openneuro.org/ds00002 | https://github.com/OpenNeuroDatasets/ds004557 | Great Dataset    | 2                 |

Example of a subject .csv:

| DatasetID | SubjectID | Age | Sex    | Diagnosis | SessionID | SessionPath                      | Modality      |
| :-------- | :-------- | :-- | :----- | :-------- | :-------- | :------------------------------- | :------------ |
| ds0001    | sub-01    | 60  | Male   | PD        | ses-01    | /data/BIDS/ds0001/sub-01/ses-01/ | [T1, T2, DWI] |
| ds0001    | sub-01    | 60  | Male   | PD        | ses-02    | /data/BIDS/ds0001/sub-01/ses-02/ | [T1, EEG]     |
| ds0001    | sub-02    | 40  | Female | CTL       | ses-01    | /data/BIDS/ds0001/sub-02/ses-01/ | [T1]          |
| ds0001    | sub-02    | 40  | Female | CTL       | ses-02    | /data/BIDS/ds0001/sub-02/ses-02/ | [EEG, T2]     |
| ds0002    | sub-01    | 20  | Male   | CTL       | ses-01    | /data/BIDS/ds0002/sub-01/ses-01/ | [T1]          |

