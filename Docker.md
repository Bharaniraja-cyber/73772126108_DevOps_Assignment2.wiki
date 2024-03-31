# DockerHub
# 1)1. Create Docker Image for Java Application 

Run Docker_File:


<img width="1440" alt="Screenshot 2024-03-31 at 12 13 18 PM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/16273d63-9253-4753-827f-2efca07773a1">


Run java_file:


<img width="1440" alt="Screenshot 2024-03-31 at 12 14 32 PM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/afd2dec3-92bc-41c2-b19f-2ef49b08b7fb">


Containers in DockerHub:


<img width="1440" alt="Screenshot 2024-03-31 at 12 37 27 PM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/425a4c51-a3e8-4b04-b0a6-82d3ec2b3c28">


<img width="1440" alt="Screenshot 2024-03-31 at 12 37 42 PM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/0aedf730-1eaa-4779-a6c6-b1abfc432bd3">

 
# 2) Convert Web application to Docker Image by using Dockerfile

## Download one webpage from freecss.com

## Commands used for unzip the file:
### unzip deni.zip
### rm -rf deni.zip
### cd html/
### cd ..
### cp -rf ./html/* .
### rm -rf html/


##  In Docker file
### From httpd
### COPY . /usr/local/apache/htdocs


## create docker image by this Command:

### docker build -t deniwebsite .

<img width="1440" alt="Screenshot 2024-03-31 at 1 01 15 PM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/0f808bd9-c8df-4880-b2cf-8ecf8c341080">


## host your webiste in localhost:

### docker run -d -p 8089:89 deniwebsite

<img width="1440" alt="Screenshot 2024-03-31 at 1 01 00 PM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/7c9257ed-07d9-45e3-b2bf-ba4941b007a4">

<img width="1440" alt="Screenshot 2024-03-31 at 1 00 41 PM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/aef54b87-5a5e-4ffd-b979-c8d9f3c45347">


## http://localhost:8089

<img width="1440" alt="Screenshot 2024-03-31 at 1 00 32 PM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/788615cb-ca23-425b-8b80-331ff34c6331">
