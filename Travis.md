=General=
Overview:
*

= Travis file  (.travis.yml)=
<pre>
sudo: required
services:
        - <SERVICE_NAME>
before_install:
        - <COMMAND>

script:
        - <COMMAND>

deploy:   
        provider:   <PROVIDER_NAME>
        (..)
        on:
                branch: master
</pre>

Build a docker image, and deploy it to ASW BS
<pre>
sudo: required
services:
        - docker

before_install:
        - docker build -t <TAG> -f <DOCKER_FILE> .
script:
        - docker run <TAG>
deploy:   
        provider:   elasticbeanstalk
        region:      ""                                                 
        app:         ""   
        env:         ""   
        bucket_name: ""       
        bucket_path: "<APPLICATION_NAME>"
        on:
                branch: master
</pre>

