# Install Java Development Kit
Jenkins requires Java 8 or 11 (either a JRE or Java Development Kit (JDK)).

In Windows / Mac machine, [download and install Oracle JDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

In Linux based OS, use **apt-get**. It is a command-line tool which helps in handling packages in Linux. Here APT stands for the **Advanced Packaging Tool**.

The **openjdk-8-jre** package contains just the Java Runtime Environment. If you want to develop Java programs then please install the **openjdk-8-jdk** package.

```bash
$ sudo apt-get install openjdk-8-jre
$ sudo apt-get install openjdk-8-jdk

# Determining the default version of the JDK
$ java -version
```

***
<br />







# Download and run Jenkins
## In Mac OS
* [Download Jenkins](http://mirrors.jenkins.io/war-stable/latest/jenkins.war)
* Open up a terminal, and use following steps:

    ```bash
    $ cd ~/path-to-jenkins-war
    $ java -jar jenkins.war --httpPort=8080
    ```

* Browse to [http://localhost:8080](http://localhost:8080)
* Follow the instructions to complete the installation

<br />





## In Ubuntu OS
### Installing Jenkins
* First, we’ll add the repository key to the system:
    ```bash
    $ wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -
    ```
* When the key is added, the system will return **OK**. Next, we’ll append the Debian package repository address to the server’s **sources.list**:
    ```bash
    $ echo deb https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list
    ```
* When both of these are in place, we’ll run **update** so that **apt-get** will use the new repository:
    ```bash
    $ sudo apt-get update
    ```
* Finally, we’ll install Jenkins and its dependencies, including Java:
    ```bash
    $ sudo apt-get install jenkins
    ```
* Now that Jenkins and its dependencies are in place, we’ll start the Jenkins server.

<br />



### Starting Jenkins
* Using **systemctl** we’ll start Jenkins:
    ```bash
    $ sudo systemctl start jenkins
    ```
* Since **systemctl** doesn’t display output, we’ll use its status command to verify that it started successfully:
    ```bash
    $ sudo systemctl status jenkins
    ```
* Now that Jenkins is running, we’ll adjust our firewall rules so that we can reach Jenkins from a web browser to complete the initial set up.

<br />



### Opening the Firewall
* By default, Jenkins runs on port 8080, so we’ll open that port using **ufw**:
    ```bash
    $ sudo ufw allow 8080
    ```
* We can see the new rules by checking UFW’s status.
    ```bash
    $ sudo ufw status
    ```
* Note: If the firewall is inactive, the following commands will make sure that OpenSSH is allowed and then enable it.
    ```bash
    $ sudo ufw allow OpenSSH
    $ sudo ufw enable
    ```
* Now that Jenkins is installed and the firewall allows us to access it, we can complete the initial setup. Browse to **http://ip_address_or_domain_name:8080** and follow the instructions to complete the installation





