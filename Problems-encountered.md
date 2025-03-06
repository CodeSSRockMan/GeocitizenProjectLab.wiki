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


### **Frontend Deployment Issues and Fixes**

During the frontend setup for **GeocitizenProjectLab**, the following issues were encountered and resolved:

---

### **1. Python Not Found During `npm install`**  
**Issue:**  
While running `npm install`, the following error appeared:  

```bash
npm ERR! gyp verb check python checking for Python executable "python2" in the PATH
npm ERR! gyp verb `which` failed Error: not found: python2
npm ERR! gyp ERR! stack Error: Can't find Python executable "python", you can set the PYTHON env variable.
```

**Cause:**  
- `node-gyp`, required for some npm packages, relies on Python but could not find `python2` or `python`.  
- Ubuntu 24.04 does not include `python2` by default.  

**Fix:**  
Installed Python and set the `PYTHON` environment variable:  

```bash
sudo apt install python-is-python3 -y
export PYTHON=$(which python)
```

To make the change permanent, added this line to `~/.bashrc`:  

```bash
echo 'export PYTHON=$(which python)' >> ~/.bashrc
source ~/.bashrc
```

Re-ran `npm install`, which completed successfully.

---

### **2. Dependency Conflicts During `npm install`**  
**Issue:**  
Running `npm install` resulted in dependency resolution errors.  

**Cause:**  
Older dependencies in `package.json` caused conflicts with newer versions of npm.  

**Fix:**  
Used `--legacy-peer-deps` to bypass strict dependency resolution:  

```bash
npm install --legacy-peer-deps
```

This allowed npm to install dependencies without enforcing strict version compatibility.

---

### **3. Missing `install.sh` in `build/git-hooks`**  
**Issue:**  
`npm install` failed due to a missing script:  

```bash
npm ERR! command sh -c sh build/git-hooks/install.sh
npm ERR! sh: 0: cannot open build/git-hooks/install.sh: No such file
```

**Cause:**  
- The project includes a Git hook script that was missing from the repository.  
- Some packages attempt to execute this script, but it does not exist.  

**Fix:**  
1. **Temporarily skip Git hooks** during installation:  

   ```bash
   export SKIP_GIT_HOOKS=1
   npm install --legacy-peer-deps
   ```

Re-ran `npm install`, which completed without errors.

---

### **Summary of Fixes**
1. **Python not found** – Fixed by installing `python-is-python3` and setting `PYTHON` environment variable.  
2. **Dependency conflicts** – Fixed by using `npm install --legacy-peer-deps`.    

These fixes ensured the frontend dependencies were installed successfully on **WSL Ubuntu 24.04**.