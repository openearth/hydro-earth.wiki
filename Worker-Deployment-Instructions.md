Model generator set-up steps 
----------------------------

Refer to https://github.com/openearth/hydro-model-generator-wflow  as generic 

Prerequisites: 
* Python3.6 
* Ruby, gem,  travis (https://rubyinstaller.org/downloads/) 
* Docker (Windows 10, Linux, Mac) or Docker Toolbox (Windows 7) 

Steps: 
* Use cookiecutter to set up project template (details at https://github.com/audreyr/cookiecutter-pypackage). Project naming hydro_model_generator_xxxx. Commit and push branch to github. 
* Have Dockerhub account (https://hub.docker.com/), and get access to Dockerhub team repository (hydroearth) 
* Create Dockerfile in main directory, using gcr.io/google-appengine/python as docker base image 
* Edit .travis.yml  
* Add docker_push bash file to directory 
* Add environment variables (DOCKER_USERNAME and DOCKER_PASSWORD) to TravisCI settings for that github repository 
* Create Google Cloud Project by the name hydro-model-generator-xxxxxx 
* Create roles for pub/sub subscriber, storage admin, 
* Add app.yaml to directory (https://cloud.google.com/solutions/continuous-delivery-with-travis-ci) 
* Follow these instructions, https://cloud.google.com/solutions/continuous-delivery-with-travis-ci, making sure the credentials.tar.gz, client-secret.json, api_key.py , and credentials.tar.gz are ignored! (added to .gitignore)-  
***BE AWARE: encryption by travis CL client doesn't work on Windows (https://github.com/travis-ci/travis-ci/issues/4746). Encrypting files must be done on ubuntu/mac. Use virtualbox or docker to encrypt *** 

```travis encrypt-file credentials.tar.gz --repo=openearth/hydro-model-generator-wflow ```

* Pc-raster has dependencies on many ubuntu packages that are not (easily) installed on GCP debian python image. Wflow generator is thus built with ubuntu 18.04 to keep Christine sane. 
* Need to build and push custom image for wflow to container registry bc the build times out on GAE deployment (pcraster install takes too long): 

docker build . -t eu.gcr.io/hydro-model-generator-wflow/wflow 

copy configuration file to /hydro-earth/hydroearth/config_privatekey.json 

docker push eu.gcr.io/hydro-model-generator-wflow/wflow 

*Then deploy app with image tagged: 

gcloud app deploy –image-url eu.gcr.io/hydro-model-generator-wflow/wflow 

