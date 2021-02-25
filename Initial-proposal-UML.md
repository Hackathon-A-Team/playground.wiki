https://liveuml.com/view/603781bb492d8164f7df0941


```
actor Customer as cust

box "Client side" #LightBlue

participant browser
participant "Voice API" as voiceapi
participant "TextToSpeach API" as readapi
participant SPA
end box

box "our backends" #LightBlue
participant speachApi
participant categoryApi
participant extractionApi
participant textToSpeachApi
participant balanceApi
end box

box "google services" #LightGrey
participant backend
participant gcloud
participant categoryModel
participant entityModel
end box


cust -> browser: www.heybank.me
browser -> backend: load SPA
browser -> SPA: start
SPA -> voiceapi: start
voiceapi -> cust: ask for consent for mic
cust -> browser: consent
browser -> SPA: access to voice stream

cust -> SPA: voice command
SPA -> SPA: record the\n command audio file


SPA -> speachApi: send the file
speachApi -> gcloud: speach to text \n on the file
speachApi <- gcloud: transcription \n object
SPA <- speachApi: transcription text

SPA -> categoryApi: transcription
categoryApi -> categoryModel: service account + \ntranscription
categoryApi <- categoryModel: command 
SPA <- categoryApi: command

alt balance command
SPA <-> balanceApi: get the balances
SPA -> SPA: render the balance page

else transfer command
SPA -> extractionApi: transcription
extractionApi -> entityModel: extraction
SPA <- entityModel: extracted entities
SPA -> SPA: render the transfer page

end alt

SPA -> readapi: text of response
SPA <- readapi: audio file
SPA -> browser: play audio






```




