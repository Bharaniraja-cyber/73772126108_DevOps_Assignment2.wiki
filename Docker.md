# DockerHub
# 1)1. Create Docker Image for Java Application 

Run Docker_File:


<img width="1440" alt="Screenshot 2024-04-03 at 10 45 22 AM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/8f2e6780-efbd-4661-9d00-ff3fa4c02fa6">



Run java_file:


<img width="1440" alt="Screenshot 2024-04-03 at 10 47 21 AM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/4fc1c56d-4603-4be9-a403-52365bda4288">



Containers in DockerHub:


<img width="1440" alt="Screenshot 2024-04-03 at 10 47 27 AM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/a1eb7150-fb55-4cf5-bbab-2cdd697a59da">

<img width="1440" alt="Screenshot 2024-04-03 at 10 49 25 AM" src="https://github.com/Bharaniraja-cyber/73772126108_DevOps_Assignment2/assets/112407557/ec52f364-5c2f-4fbb-8283-8385c8078229">


 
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
