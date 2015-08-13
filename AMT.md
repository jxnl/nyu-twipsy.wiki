# Collecting Amazon Turk into CSV

For each batch of Turk jobs, we've had different labels, the labels teach us about the properties of the data and so we usually change the labels as we get more information.


#### Batch 1

* Alcohol Related
* Not Alcohol Related

#### Batch 2

Once we had data on how the split works we realised that we need to seperate alcohol and it's consumption. Things like drunk driving and Beer ads would slip into the domain of `Alcohol Related` so we decided to seperate those.

* Not Alcohol Related
* Alcohol Consomption Related
    - First Person
    - Second Person
    - Third Person
    - Other
* Alcohol Related
    - Promotional Content
    - Discussion

#### Batch 3

Afterwards we noticed how well they could be seperated, so we decided to explicitly look for first person accounts of alcohol consumption with different levels of intensity.

* First Person - Alcohol
    - Looking to drink
    - Casual
    - Heavy
    - Reflecting
* Alcohol Related
    - Promotional Content
    - Discussion
* Not Alcohol Related