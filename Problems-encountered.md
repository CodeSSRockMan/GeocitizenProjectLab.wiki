Documentation and logging tasks

### **Backend Deployment Issues and Fixes**

During the backend deployment of **GeocitizenProjectLab**, the following issues were encountered and resolved:

#### **1. Maven Repository Errors**  
**Issue:**  
Maven failed to resolve dependencies due to HTTP repository URLs being blocked.  

**Cause:**  
Starting from newer versions, Maven blocks HTTP-based repositories for security reasons.  

**Fix:**  
Updated `pom.xml` repository URLs from `http://` to `https://` using nano:  

```bash
nano pom.xml
```

Modified repository entries:  

```xml
<repositories>
  <repository>
    <id>spring-milestone</id>
    <url>https://repo.spring.io/libs-milestone</url>
  </repository>
</repositories>
```

Saved and re-ran Maven:  

```bash
mvn clean install
```

---

#### **2. `maven-war-plugin` Not Working**  
**Issue:**  
Maven failed to build the project due to a missing `<version>` tag in `pom.xml` for `maven-war-plugin`.  

**Cause:**  
Maven requires an explicit version for plugins.  

**Fix:**  
Added `<version>3.4.0</version>` to `maven-war-plugin` in `pom.xml`:  

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-war-plugin</artifactId>
  <version>3.4.0</version>
</plugin>
```

Saved changes and re-ran the build:  

```bash
mvn clean install
```

---

#### **3. Tomcat 9 Not Available in Ubuntu Repositories**  
**Issue:**  
Tomcat 9 was not found in the default Ubuntu 24.04 repositories.  

**Cause:**  
Ubuntu removed Tomcat 9 from its package manager, requiring a manual installation.  

**Fix:**  
Installed Tomcat 9 manually by downloading and extracting the binary:  

```bash
wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.100/bin/apache-tomcat-9.0.100.tar.gz
tar xzf apache-tomcat-9.0.100.tar.gz
sudo mv apache-tomcat-9.0.100 /opt/tomcat9
sudo chmod +x /opt/tomcat9/bin/*.sh
```

Started Tomcat manually:  

```bash
/opt/tomcat9/bin/startup.sh
```

Verified that Tomcat was running:  

```bash
curl http://localhost:8080
```

---

### **Summary of Fixes**
1. **Maven repository errors** – Fixed by updating HTTP URLs to HTTPS in `pom.xml`.  
2. **`maven-war-plugin` issue** – Fixed by explicitly adding `<version>3.4.0</version>` in `pom.xml`.  
3. **Tomcat 9 installation** – Fixed by manually downloading and configuring Tomcat.  

These fixes ensured the successful deployment of the backend on **WSL Ubuntu 24.04**.