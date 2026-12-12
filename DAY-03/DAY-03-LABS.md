# DAY - 03 LABS

## 1. Prerequisites

Before installing Apache Tomcat, Java must be installed because Tomcat runs on the Java Virtual Machine (JVM).

Update the package repositories:

```bash
sudo apt-get update -y
```

Install OpenJDK:

```bash
sudo apt-get install openjdk-17-jdk -y
```

Verify Java installation:

```bash
java -version
javac -version
```

### Install Maven

```bash
sudo apt-get install maven -y
```

Verify Maven:

```bash
mvn -version
```

**Note:** Maven is used to build and manage Java projects. It is not a mandatory prerequisite for running Tomcat.

---

## 2. Download Apache Tomcat

Move to the `/opt` directory:

```bash
cd /opt
```

Download Apache Tomcat 9.0.65:

```bash
sudo wget https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.65/bin/apache-tomcat-9.0.65.tar.gz
```

Extract the downloaded archive:

```bash
sudo tar -xvf apache-tomcat-9.0.65.tar.gz
```

Move into the Tomcat configuration directory:

```bash
cd /opt/apache-tomcat-9.0.65/conf
```

List configuration files:

```bash
ls
```

---

## 3. Configure Tomcat Users

Open the Tomcat users configuration file:

```bash
sudo nano /opt/apache-tomcat-9.0.65/conf/tomcat-users.xml
```

Configure the required Tomcat users and roles inside the XML configuration.

Example configuration:

```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>

<user username="nasir"
      password="CHANGE_THIS_PASSWORD"
      roles="manager-gui,admin-gui"/>
```

**Security note:**
- Replace the example password with a strong, unique password.
- Do not expose Tomcat Manager or Host Manager publicly.
- Restrict administrative access to trusted users and networks.

---

## 4. Create Tomcat Start and Stop Commands

Create a symbolic link for starting Tomcat:

```bash
sudo ln -s /opt/apache-tomcat-9.0.65/bin/startup.sh /usr/bin/startTomcat
```

Create a symbolic link for stopping Tomcat:

```bash
sudo ln -s /opt/apache-tomcat-9.0.65/bin/shutdown.sh /usr/bin/stopTomcat
```

These links allow you to invoke the scripts using shorter commands.

---

## 5. Configure Manager and Host Manager Access

Open the Manager configuration:

```bash
sudo nano /opt/apache-tomcat-9.0.65/webapps/manager/META-INF/context.xml
```

Open the Host Manager configuration:

```bash
sudo nano /opt/apache-tomcat-9.0.65/webapps/host-manager/META-INF/context.xml
```

Tomcat restricts Manager and Host Manager access by default.

Do not remove IP restrictions or allow unrestricted public access. Configure access only for trusted addresses.

---

## 6. Start and Stop Tomcat

Start Tomcat:

```bash
sudo startTomcat
```

Stop Tomcat:

```bash
sudo stopTomcat
```

Check whether Tomcat is running:

```bash
ps aux | grep tomcat
```

Check listening ports:

```bash
sudo ss -lntp
```

Check Tomcat logs:

```bash
sudo tail -f /opt/apache-tomcat-9.0.65/logs/catalina.out
```

---

## 7. Commands Recorded During the Lab

The following commands were used or explored during the setup session:

```bash
history

cd /opt/apache-tomcat-9.0.65/conf

sudo vi tomcat-users.xml

sudo nano tomcat-users.xml

apt update && apt install -y vim

/opt/apache-tomcat-9.0.65/bin/shutdown.sh

cd ..

cd ../..

cd /opt

ls
```

### Important Command Safety

The following command appeared in the original terminal history:

```bash
rm -rf /opt/apache-tomcat-9.0.65
```

It permanently removes the specified directory and its contents. Only use it when you have verified the target and intentionally want to remove that installation.

Avoid commands such as:

```bash
sudo chmod -R 777 /opt/apache-tomcat-9.0.65
```

They unnecessarily expose files and create security risks.

---

## 8. Important Version Note

The lab uses Apache Tomcat 9.0.65 as recorded in the original installation history.

This is an old Tomcat release. For a fresh or production deployment, select a currently supported, security-patched Tomcat release and verify its official checksums and signatures before installation.

