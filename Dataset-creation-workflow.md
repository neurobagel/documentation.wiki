
What's on this page:
- answer to "how do I add a dataset to a running graph"
- note: this is pre-refactor of the annotator

## Create neurobagel metadata

You need:
- a BIDS dataset with a tabular demopgraphics file (`participants.tsv`)


### Demographics

1. I load the `participants.tsv` in the app
2. If a data dictionary exists (`participants.json`) I also load it for added context

SNOMED tags are a bit tricky to get. When I enter them as a text field, I type: `snomed:49049000` 
and take the numerical code from the SNOMED from the [SNOMED browser](https://browser.ihtsdotools.org/?perspective=full&conceptId1=404684003&edition=MAIN/2022-10-31&release=&languages=en)
