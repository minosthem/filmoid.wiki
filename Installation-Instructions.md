# Installation Instructions

## From GitHub

1) Clone this repository
2) Install the 3rd party python libraries in the requirements.txt
2) In app/properties, copy the example_properties.yaml with the name properties.yaml
3) Use the ReadMe.md to change the properties inside the yaml file
4) Run the main.py in the app directory

## From DockerHub

1) Pull the image:
```bash
docker pull minosthem/filmoid:latest
```
2) Run the container and check the logs
3) When setup is finished, enter in the container and execute main.py
4) Note that if you want to change the properties: enter the container, update the properties.yaml, re-run the setup if necessary and then execute the main.py script.