### **Deploying GeocitizenProjectLab Backend on WSL (Ubuntu 24.04)**  

To deploy the **GeocitizenProjectLab** backend on **WSL Ubuntu 24.04**, follow these steps to install and configure the required components:  

---

### **1️⃣ Clone the Project Repository**  
First, install Git and clone the project repository:  

```bash
sudo apt update && sudo apt install git -y
git clone https://github.com/CodeSSRockMan/GeocitizenProjectLab.git
cd GeocitizenProjectLab
```

*(This repository is a fork from [[PeterIanush/Geocitizen](https://github.com/PeterIanush/Geocitizen)](https://github.com/PeterIanush/Geocitizen)).*

---

### **2️⃣ Install Maven**  
Maven is required to build the project and manage dependencies:  

```bash
sudo apt install maven -y
```

Verify the installation:  

```bash
mvn -version
```

---

### **3️⃣ Set Up PostgreSQL**  
PostgreSQL is used as the database for this project. Install and configure it:  

```bash
sudo apt install postgresql postgresql-contrib -y
```

Start PostgreSQL and access the database:  

```bash
sudo systemctl start postgresql
sudo -u postgres psql
```

Create the database and user:  

```sql
CREATE DATABASE geocitizen_db;
CREATE USER geocitizen_user WITH ENCRYPTED PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE geocitizen_db TO geocitizen_user;
\q
```

---

### **4️⃣ Install and Configure Tomcat 9 (Version 9.0.100)**  
Tomcat 9 is needed to deploy the backend application. Download and install **version 9.0.100**:  

```bash
wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.100/bin/apache-tomcat-9.0.100.tar.gz
tar xzf apache-tomcat-9.0.100.tar.gz
sudo mv apache-tomcat-9.0.100 /opt/tomcat9
```

Give execution permissions:  

```bash
sudo chmod +x /opt/tomcat9/bin/*.sh
```

Start Tomcat:  

```bash
/opt/tomcat9/bin/startup.sh
```

---

### **5️⃣ Build and Deploy the Backend**  
Navigate to the project folder and build the backend:  

```bash
mvn clean install
```

Copy the generated `.war` file to Tomcat’s `webapps` directory:  

```bash
sudo cp target/citizen.war /opt/tomcat9/webapps/
```

Restart Tomcat to deploy the application:  

```bash
/opt/tomcat9/bin/shutdown.sh
/opt/tomcat9/bin/startup.sh
```

---

### **6️⃣ Verify Deployment**  
Once Tomcat is running, access the backend at:  

🌐 **http://localhost:8080/citizen/**  

---

### **🔍 Summary**  
✔ **Clone the repository** from [[CodeSSRockMan/GeocitizenProjectLab](https://github.com/CodeSSRockMan/GeocitizenProjectLab)](https://github.com/CodeSSRockMan/GeocitizenProjectLab).  
✔ **Install Maven** for dependency management.  
✔ **Set up PostgreSQL** and create the required database and user.  
✔ **Install Tomcat 9 (version 9.0.100)** and configure execution permissions.  
✔ **Build the backend** using Maven and deploy it to Tomcat.  
✔ **Restart Tomcat and verify deployment** at `http://localhost:8080/citizen/`.  

This ensures the backend is running successfully on **WSL Ubuntu 24.04**! 🚀