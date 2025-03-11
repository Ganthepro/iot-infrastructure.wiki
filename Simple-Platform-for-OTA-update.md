## **On-premise IoT Infrastructure**

![{B4A273FF-EC17-4543-84A2-AD98AD1E3639}](https://github.com/user-attachments/assets/af32bdbb-2a11-4b2a-b6f3-22e458b79fd0)

- **IAQ Sensor:** A Python agent that simulates IoT sensor data to publish to an event streaming bus every 5 seconds.
- **Datalogger:** A Python agent that subscribes to IoT data payloads from IoT sensor agents and stores them in a SQL database.
- **RabbitMQ:** A service for Agents to PUB-SUB data payloads.
- **PostgreSQL:** A SQL database for storing historical data from IoT sensors with the following schema
    - **timestamp (INTEGER):** Unix timestamp of the data point
    - **datetime (TIMESTAMPTZ):** Datetime of the data point
    - **device_id (TEXT):** Unique identifier of the device
    - **datapoint (TEXT):** Type of measurement (e.g., temperature, humidity)
    - **value (TEXT):** Measured value (use TEXT type because some value is string)
    
    ![{69D6476F-10BD-44B3-AFB3-056BC3656624}](https://github.com/user-attachments/assets/5a20705d-5b83-4cb0-a8d8-33cb7b495127)
    Simple Data
    
- **API (Add-on):** A FastAPI web application for querying data from an SQL database.
    
    ![{E832DC68-7F1D-4D23-8CE9-7247678B157A}](https://github.com/user-attachments/assets/d4519447-fc3b-47a1-a98b-a417752fd06b)
    API Swagger
    


## Docker-Compose Deployment

The infrastructure can be deployed easily with minimal effort using a Docker Compose script to set up and run the entire system.

```bash
docker compose up --build -d
```

- **On-premise services (IoT Infrastructure)**
    - **Services**
        - IAQ Agent
        - DataLogger Agent
        - PostgreSQL
        - RabbitMQ
        - API
    - **Script**
        
        [https://github.com/Ganthepro/iot-infrastructure/blob/main/docker-compose.yaml](https://github.com/Ganthepro/iot-infrastructure/blob/main/docker-compose.yaml)
        
- **On-cloud services (IoT Deployment Platform)**
    - **Services**
        - MongoDB Atlas
        - Backend
        - Frontend
    - **Scripts**
        - Frontend
            
            [https://github.com/Ganthepro/iot-deployment-platform/blob/main/docker-compose.yaml](https://github.com/Ganthepro/iot-deployment-platform/blob/main/docker-compose.yaml)
            
        - Backend
            
            [https://github.com/Ganthepro/iot-deployment-platform-api/blob/main/docker-compose.yaml](https://github.com/Ganthepro/iot-deployment-platform-api/blob/main/docker-compose.yaml)
            


## Cloud-to-Device Deployment Pipeline through Azure IoT Edge

- **Container Registry Integration**
    - Set up Azure Container Registry (ACR) for image storage
    
        ![{08340286-294D-47B0-BD12-BD018970F538}](https://github.com/user-attachments/assets/8be66f84-dbbe-4d45-a898-3c2dd45d7a8a)

        Azure Container Registry
        
    - Configure Jenkins Job to:
        - Build container images
        - Push images to ACR
        
        [https://github.com/Ganthepro/iot-infrastructure/blob/main/Jenkinsfile](https://github.com/Ganthepro/iot-infrastructure/blob/main/Jenkinsfile)  
        
        ![{0663321C-D709-44B2-AC38-2FA76FDAB54F}](https://github.com/user-attachments/assets/2694654c-ac45-49ef-b1bd-065c07d5d408)
        Jenkins CI Pipeline
        
    - Trigger deployment updates
        
        Trigger an OTA deployment update to Azure IoT Hub using an Azure Function when an image is pushed.
          
        ![{B983FA30-A846-4CB4-9C24-5E595201FB20}](https://github.com/user-attachments/assets/e754a2a8-1fef-4fca-88a4-0e1e19ad0a85)
        
- **Azure IoT Edge Integration**
    - Configure Azure IoT Edge runtime environment to target On-premise devices
        
        [Create IoT Edge device on Linux using symmetric keys - Azure IoT Edge](https://learn.microsoft.com/en-us/azure/iot-edge/how-to-provision-single-device-linux-symmetric?tabs=azure-portal%2Cubuntu#install-iot-edge)
        
    - Set up Azure IoT Edge modules for container deployment
        - edgeAgent (default container from Azure)
        - edgeHub (default container from Azure)
        - IAQ Agent
        - DataLogger Agent
        - PostgreSQL
        - RabbitMQ
        - API
               
        ![{861C7619-23A5-4E93-97BE-6CF6F1892A56}](https://github.com/user-attachments/assets/d3d2b1b6-15e0-470e-a042-d271a2c777fd)
        Azure IoT Edge modules
        
- **Deployment Management**
    - Implement a Cloud-to-Device (C2D) command using the **Azure IoT Service SDK** to trigger deployment on on-premise device(s)
        
        [npm: azure-iothub](https://www.npmjs.com/package/azure-iothub)
        
    - Create deployment & configuration manifests for IoT Edge modules
        
        ![{9DB94393-A252-4FAA-9E0D-D843246AC523}](https://github.com/user-attachments/assets/fd6e7cc7-53df-4c0d-aad4-cfa909781c28)
        IoT Deployment Platform (Web Application)

        Create configuration manifest in the Web App.
           
        ![{13850D9F-84E0-4DEF-9E61-C9AAF42BB372}](https://github.com/user-attachments/assets/1c6b58a0-b955-49ff-8dc3-627ea3177b34)
     
        After creating a configuration manifest in the Web App, you can check it on the Azure Portal.
            
        ![{C91D53F4-89AF-43A6-9596-942AA69EAEE5}](https://github.com/user-attachments/assets/e5cde825-258f-4383-aa46-679601a597fe)
        
    - Implement deployment tracking and logging
           
        ![{3C6FC69F-1EDB-4D9E-8AC2-A7E9A45E0A4D}](https://github.com/user-attachments/assets/4593c399-fd32-48bb-94c9-d8535326fe82)
        Configuration Logging
        
        Deployment Logging and Tracking with `Success/Failure` status
        
        ![{BE0DEA01-4082-4148-B634-E6215AA16B5E}](https://github.com/user-attachments/assets/f52653c1-b50d-4ba9-bbce-a4f2fd916847)

## Centralized Deployment Platform

- **Web Development**
    
    Using React.js for the frontend, NestJS (Node.js) for the backend, and MongoDB as the database, with a CI/CD pipeline implemented using Jenkins to deploy containers to the target web server.
    
    - GitHub tag integration
        
        Display service versions alongside their corresponding site deployments with connection state on the website.
        
        ![{F2F73144-AEC7-4E55-B5B4-DAD7D8C2EB56}](https://github.com/user-attachments/assets/cfff4ae0-9633-44c3-98de-cbc6c531692c)

    - Version management
        
        Display available software versions that haven't been deployed yet.
        
        ![{A8833F09-4E8A-4188-B0A6-CDA0BF6C24EF}](https://github.com/user-attachments/assets/81714991-51ed-4a8c-add7-0ee61cffe86a)
        configuration page
        
- **Deployment Command**
    - Support single or multiple deployment target devices and separate agent installation for each deployment target
               
      ![{06080E8A-5460-4C8F-A070-4CA0DCB4FCCA}](https://github.com/user-attachments/assets/0e1ea4d0-d5ac-4125-8f6b-260ac51abcdc)

        
- **Database and Deployment's Event Logs**
    
    ![mermaid-diagram-2025-03-11-124452](https://github.com/user-attachments/assets/81a16594-8c88-447b-847b-19a8d9bb3a2e)
    
    ER Diagram
    
    ![mermaid-diagram-2025-03-11-124523](https://github.com/user-attachments/assets/882d83ba-4bb8-44ae-b215-9cc7a12b075f)
    
    Logical Data Modeling
    
    - Maintain a record of service versions currently deployed across different sites
        
        View all configuration modules, services, and their versions.

        ![{27437D92-0337-4409-A729-C85B0107B2E1}](https://github.com/user-attachments/assets/7f9ecbd4-40da-4364-89d1-eca34661b145)

      
    - Track and store deployment logs with success/failure status information
              
        ![{65305215-A8D1-4BBE-8D7A-AD3B9E65B854}](https://github.com/user-attachments/assets/966d99d5-9ec8-4b3b-9e57-ad86b386995b)
        deployment page


## Sequence Diagram

- **On-premise IoT Infrastructure**

    ![mermaid-diagram-2025-03-04-100736](https://github.com/user-attachments/assets/072bbf7b-953b-4b7e-ace9-834afb88c914)

- **Cloud-to-Device Deployment Pipeline through Azure IoT Edge**
    
    ![mermaid-diagram-2025-03-04-101640](https://github.com/user-attachments/assets/b8b63955-fcaf-4ed1-8021-3269332b2bae)

- **Centralized Deployment Platform**

    ![mermaid-diagram-2025-03-04-103716](https://github.com/user-attachments/assets/f3aac736-a190-4076-b0e4-cff1f9afbb5e)

## System Architecture

![devops engineer test](https://github.com/user-attachments/assets/bce50511-3882-4894-8c92-c12edc624fef)
Functional Architecture

![Untitled diagram-2025-03-05-052502](https://github.com/user-attachments/assets/b29c36d7-f4ef-4fb0-b909-da94617551dc)
Software Architecture

## Source Code

- **On-premise IoT Infrastructure**
    
    [https://github.com/Ganthepro/iot-infrastructure](https://github.com/Ganthepro/iot-infrastructure)
    
- **IoT Deployment Platform (Frontend)**
    
    [https://github.com/Ganthepro/iot-deployment-platform](https://github.com/Ganthepro/iot-deployment-platform)
    
- **IoT Deployment Platform (Backend)**
    
    [https://github.com/Ganthepro/iot-deployment-platform-api](https://github.com/Ganthepro/iot-deployment-platform-api)

- **OTA Deployment (Azure Functions)**
    
    [https://github.com/Ganthepro/ota-deployment](https://github.com/Ganthepro/ota-deployment)

## Demo
- [Deployment Management](https://www.youtube.com/watch?v=14wgn2xg09Q)
- [Trigger deployment updates](https://www.youtube.com/watch?v=81F_xpb4mho)