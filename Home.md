# Welcome to the Project Wiki

# Repository Structure

This project is a fork of Geocitizen, originally developed by @Peterlanush. Since the original repository contains legacy files, it requires thorough analysis and a meticulous deployment process.

## Project Stack
- Backend: Java (Spring Boot)
- Frontend: Vue.js
- Database: PostgreSQL
- Infrastructure: Docker, Jenkins, Virtual Machines
- Configuration Management: Ansible

## OS
This project was deployed using Ubuntu. Therefore, it is necessary to use the following commands to update the system before starting the deployment:
```
sudo apt-get update -y 
sudo apt-get upgrade -y
```

## What’s Inside?
- **Team Members**: List of contributors and their roles.  
- **Issues and Fixes**: Overview of the problems identified and how they were solved.  
- **Deployment Process**: Steps taken to ensure a successful deployment.  
- **Jira Integration**: How Jira was used to track issues and manage progress.

## Key Functionalities of the Application
- **User Management** – Users can register, log in, and interact with the platform. Authentication is done with JWT tokens.
- **Report Submission** – Users can create location-based reports on issues in their communities.
- **Interactive Map** – Reports are displayed on a map, using an external mapping API.
- **Database Management** – Data is stored in a PostgreSQL database, with an ORM (Hibernate) handling interactions.
- **API Integration** – The system connects with external services for maps, geocoding, and email notifications.  

Explore the sections to see how the team worked to fix issues, integrate with Jira, and deploy the project.  