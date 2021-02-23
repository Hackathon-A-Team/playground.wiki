This is a skeleton of a script that should export the pretrained model into tensorflow export format. 

The API documents this capability
https://cloud.google.com/automl/docs/reference/rest/v1/projects.locations.models/export

And the following script binds it all. But seems the export fails with 404. Authorization, missing oauth scopes?

```bash
#!/bin/bash


# first enable the api
gcloud services enable automl.googleapis.com

# exports a google automl noatural language trained model
export AUTHORIZATION=$(gcloud auth print-access-token)
export PROJECT_ID=turing-thought-305318
export MODEL_LOCATION=us-central1
export MODEL_ID=647691513597263872
export MODEL_NAME=heyDeutscheBank_2021220203430

export GCS_DESTINATION=gs://a-team-model-export-bucket/

#construct the request
cat <<EOF > request.json
{
  "outputConfig": {
    "modelFormat": "tf_saved_model",
    "gcsDestination": {
      "outputUriPrefix": "${GCS_DESTINATION}"
  	}
  }
}
EOF




# get the model to test the setup
curl \
-H "Authorization: Bearer ${AUTHORIZATION}" \
https://automl.googleapis.com/v1/${MODEL_NAME}


URL="https://automl.googleapis.com/v1/${MODEL_NAME}:export"
echo "Will run against ${URL}"


#issue the reqest
curl \
-X POST \
-H "Authorization: Bearer ${AUTHORIZATION}" \
-H "Content-Type: application/json" \
-d @request.json \
${URL} 
```