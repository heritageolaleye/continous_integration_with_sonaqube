## **Complete CI/CD Pipeline Implementation with Jenkins, Ansible, Artifactory, and SonarQube**

 # Table of Content

1. [Prerequisites](#prerequisites)
2. [Introduction](#architecture-overview)
3. [Environment Setup](#step-1-virtual-machine-setup)
4. [Jenkins Configuration](#jenkins-configuration)
5. [SonarQube Setup](#step-3-sonarqube-installation)
6. [Artifactory Configuration](#step-4-configure-artifact-management)
7. [Pipeline Development](#pipeline-development)
8. [Conclusion](#conclusion)

## Prerequisites

Before starting this tutorial, ensure you have:

**Required Tools**

- AWS Account with appropriate permissions
- GitHub Account
- Basic understanding of CI/CD concepts

## Architecture Overview

![integration](/images/integration53.jpeg)

## Step 1: Virtual Machine Setup

1. Create all the server needed.
2. Create the following security groups:

```bash
Jenkins Security Group:
  Inbound Rules:
    - Port 8080: Jenkins Web Interface
    - Port 22: SSH Access
    
SonarQube Security Group:
  Inbound Rules:
    - Port 9000: SonarQube Web Interface
    - Port 22: SSH Access
    
Artifactory Security Group:
  Inbound Rules:
    - Port 8081: Artifactory Web Interface
    - Port 22: SSH Access
```
![integration](/images/integration.jpg)

## Step 2:Initial Server Setup

For each server, perform these initial setup steps:

```bash
# Update system packages
sudo apt update
sudo apt upgrade -y

# Install common dependencies
sudo apt install -y wget unzip curl git

# Configure timezone
sudo timedatectl set-timezone UTC
```
Expected Output:

```bash
Reading package lists... Done
Building dependency tree... Done
...
Time zone changes will take effect immediately
```
![integration2](/images/integration2.jpg)

## Jenkins Configuration

# Step 1: Jenkins Installation

1. Install Java(Jenkins Prerequisite)

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk
```
2. Add Jenkins repository and install:

```bash
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt update
sudo apt install -y jenkins
```
3. Start Jenkins Service

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```
![integration3](/images/integration3.jpg)

# Step 2: Initial Jenkins Setup

1. Retrieve initial admin password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

2. Access Jenkins web interface:

```bash
http://<Server_IP_address>:8080
```
## Step 3: Required Plugin Installation

Navigate to "Manage Jenkins" → "Manage Plugins" → "Available" and install:

Required Plugins:

  - Blue Ocean
  - Pipeline AWS
  - Ansible
  - SonarQube Scanner
  - Artifactory
  - Git
  - Pipeline
  - GitHub 
  - Plot

  ![integration4](/images/integration4.jpg)

# Step 4: Configure Global Tools

Navigate to "Manage Jenkins" → "Tool":

1. Configure JDK:

```bash
JDK Configuration:
  Name: JAVA_HOME
  JAVA_HOME: /usr/lib/jvm/java-17-openjdk-amd64
```
2. Configure Git:

```bash
Git Configuration:
  Name: Default
  Path to Git executable: /usr/bin/git
```
![integration5](/images/integration5.jpg)

# Step 5: Configure Credentials

Navigate to "Manage Jenkins" → "Credentials" → "Jenkins" → "Global credentials":

1. Add GitHub credentials:

```bash
Kind: Username with password
Scope: Global
Username: your-github-username
Password: your-github-token
ID: github-credentials
Description: GitHub Access
```
![integration6](/images/integration6.jpg)

# Step 6: Configure Pipeline Libraries

1. Navigate to "Manage Jenkins" → "System"
2. Under "Global Pipeline Libraries", add:

```bash
Library Configuration:
  Name: pipeline-library
  Default Version: master
  Source:
    GitHub:
      Owner: heritageolaleye
      Repository: ansible-config-mgt
      Credentials: github-credentials
```
![integrations](/images/integration%207.jpg)

#Step 7: Create Your First Pipeline

- Click "New Item"
- Select "Pipeline"
- Name: Test-Pipeline
- Configure Pipeline:

In the "Pipeline" section, add the following script:

```bash
pipeline {
    agent any
    
    stages {
        stage('Test Pipeline') {
            steps {
                echo 'This is Heritage Testing that the Pipeline is working!'
            }
        }
    }
}
```
![integration9](/images/integration9.jpg)

## Now setup Ansible in the Jenkins-Ansible Server

# Step 1: Install Ansible on Ubuntu

1. Update package lists:

Open a terminal and run the following command to ensure your system package lists are up-to-date:

```bash
sudo apt update
```
2. Install Ansible:

You can install Ansible from the official Ubuntu repositories using apt. Run the following command:

```bash
sudo apt install ansible -y
```
3. Verify the installation:

After the installation completes, verify that Ansible is installed correctly by checking the version:

```bash
ansible --version
```
![integration11](/images/integration11.jpg)

# Step 2: Set Up Inventory Structure

We will create a directory called ansible in the home directory, then create an inventory directory inside it, here we will have the various inventory files for the different environments.

Before we do this, Let's clone the Ansible-Pipeline project repository to the Jenkins-Ansible server, so that any changes we make to the inventory will be reflected in the repository.

```bash
git clone https://github.com/heritageolaleye/ansible-config-mgt.git
```
1. create directory structure

Create the directories for each environment (ci, dev, pentest, pre-prod, prod, sit, uat).

```bash
mkdir -p inventory/ci inventory/dev inventory/pentest
```
![integration](/images/integration12.jpg)

You can then populate each environment file with the list of hosts (IP addresses or domain names) for each respective environment.

For example, in the inventory/ci file:

```bash
[jenkins]
10.128.0.17

[nginx]
10.128.0.18

[sonarqube]
10.128.0.22

[artifactory]
10.128.0.26
```
Similarly, in the inventory/dev file:

```bash
[tooling]
10.128.0.20

[todo]
10.128.0.19 

[nginx]
10.128.0.18

[db:vars]
ansible_user=ec2-user
ansible_python_interpreter=/usr/bin/python

[db]
10.128.0.15
```
Similarly, in the inventory/pentest file:

```bash
[pentest:children]
pentest-todo
pentest-tooling

[pentest-todo]
10.128.0.14

[pentest-tooling]
10.138.0.2
```
Step 3: Configure the ansible.cfg File

Now, let's configure the ansible.cfg file to point to the correct inventory.

1.create the ansible.cfg file:

```bash
mkdir deploy
touch deploy/ansible.cfg
```
2. Edit the ansible.cfg file:

Open the file using any text editor (e.g., nano, vim, etc.) and add the following configuration:

```bash
[defaults]
inventory = /home/ennoiaconcept/ansible-config-mgt/inventory
ansible_user=ubuntu
host_key_checking = False
```
3. Verify Ansible Inventory:

Now, you can use the ansible-inventory command to verify that your inventory is set up correctly:

```bash
ansible-inventory --list -i inventory/ci/hosts.ini
```
![integration](/images/integration13.jpg)

# Step 4: Testing the Setup

Run a simple command against an environment:

You can now run an Ansible command for any of your environments. For example, if you want to run a simple ping on all the servers in the ci environment, you can do the following:

```bash
ansible -i inventory/ci/hosts.ini artifactory -m ping
```
![integration](/images/integration16.jpg)

## Now we will setup Ansible pipleine in Jenkins using Blue Ocean (for a better user experience)

To do this,

- Navigate to Jenkins URL
- Open Blue Ocean Jenkins Plugin
- Create a new pipeline

![integration](/images/integration17.jpg)

![integration](/images/integration18.jpg)

![integration](/images/integration19.jpg)

![integration](/images/integration20.jpg)

Let's create our own Jenkinsfile.

Inside the Jenkins-Ansible server, in the ansible directory, let's create a new directory called deploy and a file called Jenkinsfile inside it.

![integration](/images/integration14.jpg)

Add the code snippet below to start building the Jenkinsfile gradually. This pipeline will currently have just one stage called Build and the only thing we are doing is using the shell script module to echo Building Stage.

```bash
pipeline {
  agent any


  stages {
    stage('Build') {
      steps {
        sh 'echo Building Stage'
      }
    }
  }
```
![integration](/images/integration21.jpg)

![integration](/images/integration22.jpg)

![integration](/images/integration24.jpg)

*This will trigger a build and you will be able to see the effect of our basic Jenkinsfile configuration by going through the console output of the build.*

## Side quest: adding more stages into the pipeline

1. Create a pull request to merge the latest code into the main branch
2. After merging the PR, go back into your terminal and switch into the main branch.
3. Pull the latest change.
4. Create a new branch, add more stages into the Jenkins file to simulate below phases. (Just add an echo command like we have in build and test stages)

  -  Package
  - Deploy
  - Clean up
5. Verify in Blue Ocean that all the stages are working, then merge your feature branch to the master branch
6. Eventually, your main branch should have a successful pipeline like this in blue ocean

![integration](/images/integration25.jpg)

# SonarQube Setup

## Step 1: System Preparation

1. Configure system requirements

```bash
# Update system limits
sudo bash -c 'cat << EOF >> /etc/security/limits.conf
sonarqube   -   nofile   65536
sonarqube   -   nproc    4096
EOF'

# Update kernel parameters
sudo bash -c 'cat << EOF >> /etc/sysctl.conf
vm.max_map_count=262144
fs.file-max=65536
EOF'

# Apply changes
sudo sysctl -p
```
![integration](/images/integration26.jpg)

## Step 2: PostgreSQL Database Setup

1. Install PostgreSQL

```bash
sudo apt install -y postgresql postgresql-contrib
```
2. Configure PostgreSQL for SonarQube:

```bash
# Switch to postgres user
sudo -i -u postgres

# Create database and user
psql << EOF
CREATE DATABASE sonarqube;
CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonar';
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;
ALTER DATABASE sonarqube OWNER TO sonar;
\q
EOF
```
![integration](/images/integration27.jpg)

## Step 3: SonarQube Installation

1. Download and install SonarQube:

```bash
# Create sonarqube user
sudo useradd -r -m -U -d /opt/sonarqube -s /bin/bash sonarqube

# Download SonarQube
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-8.9.10.61524.zip

# Install unzip
sudo apt install -y unzip

# Install jdk
sudo apt install -y openjdk-17-jdk

# Extract and setup
sudo unzip sonarqube-8.9.10.61524.zip -d /opt/
sudo mv /opt/sonarqube-8.9.10.61524 /opt/sonarqube
sudo chown -R sonarqube:sonarqube /opt/sonarqube
```
2. Configure SonarQube:

```bash
sudo vim /opt/sonarqube/conf/sonar.properties
```
Add the following configurations:

```bash
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar
sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube
sonar.web.javaAdditionalOpts=-server
sonar.web.host=0.0.0.0
```
![integration](/images/integration28.jpg)

## Step 4: Create SystemD Service

1. Create service file:

```bash
sudo vim /etc/systemd/system/sonarqube.service
```
2. Add service configuration:

```bash
[Unit]
Description=SonarQube service
After=syslog.target network.target

[Service]
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
User=sonarqube
Group=sonarqube
Restart=always

[Install]
WantedBy=multi-user.target
```
## 3. Start SonarQube service:

```bash
sudo systemctl daemon-reload
sudo systemctl start sonarqube
sudo systemctl enable sonarqube
```
![integration](/images/integration29.jpg)

## Step 5: Initial SonarQube Setup

1. Access SonarQube web interface:

```bash
http://34.16.71.100:9000
```
Default credentials:

- Username: admin
- Password: admin

2. Change default password when prompted

![integration](/images/integration30.jpg)

## Step 6: Configure Quality Gates

1. Navigate to Quality Gates → Create

2. Set up default quality criteria:

```bash
Name: heritage-Quality-Gate
Quality Gate Rules:
  Coverage:
    - Condition: Coverage
    - Operator: is less than
    - Value: 80%
  
  Code Smells:
    - Condition: Code Smells
    - Operator: is greater than
    - Value: 0
    
  Security:
    - Condition: Security Vulnerabilities
    - Operator: is greater than
    - Value: 0

```

## Then, click on the button at the top right corner of the page to make the quality gate defualt for new projects.

![integration](/images/integration31.jpg)

![integration](/images/integration32.jpg)

## Step 7: Generate Authentication Token

1. Go to User (by clicking on the profile icon on the top right corner of the page) → My Account → Security
2. Generate new token:

```bash
Token Name: jenkins-integration
Type: User Token (optional)
Expiration: 365 days (optional)
```
![integration](/images/integration43.jpg)

# Artifactory Configuration

## Step 1: Install Artifactory

1. Add JFrog repository:

```bash
# Add JFrog GPG key
wget -qO - https://releases.jfrog.io/artifactory/api/gpg/key/public | sudo apt-key add -

# Add repository
echo "deb https://releases.jfrog.io/artifactory/artifactory-debs bionic main" | \
    sudo tee -a /etc/apt/sources.list.d/jfrog.list
```
2. Install Artifactory:

```bash
sudo apt update
sudo apt install -y jfrog-artifactory-oss
```
# Step 2: Configure System Settings

1. Start Artifactory service:

```bash
sudo systemctl start artifactory
sudo systemctl enable artifactory
```
2. Verify installation:

```bash
sudo systemctl status artifactory
```
Also, you need to install openjdk-17-jdk to run the Artifactory service.

![integration](/images/integration33.jpg)

# Step 3: Initial Setup

1. Access Artifactory web interface:

```bash
http://<server-IP-address>:8082
```
2. Complete the setup wizard:

```bash
Admin Account:
  Username: admin
  Password: [your-secure-password] 
  

Base URL Configuration:
  Server Name: http://35.232.243.226
  Port: 8081
```
![integration](/images/integration35.jpg)

# Step 4: Create Repositories

1. Navigate to "Administration" → "Repositories" → "Add Repositories"

2. Create Local Repository:

```bash
Repository Details:
  Name: php-todo-local
  Type: Generic
  Layout: simple
  Key: php-todo-local
  
Advanced Settings:
  Handles Releases: true
  Handles Snapshots: true
  Maximum Unique Snapshots: 10
```
# Step 5: Generate API Key

1. Navigate to "Edit Profile" → "Generate API Key"
2. Save the generated key securely

![integration](/images/integration15.jpg)

# Pipeline Development

## Step 1: Create Pipeline Structure

1. Create a new directory structure in your repository:

```bash
mkdir -p deploy/{playbooks,inventory,roles}
touch deploy/Jenkinsfile
```
1.1. Install the required php dependencies:

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo apt-add-repository -y ppa:ondrej/php
sudo apt install -y php7.4 php7.4-cli php7.4-fpm php7.4-mysql php7.4-xml php7.4-mbstring php7.4-curl php7.4-zip php7.4-json php7.4-bcmath php7.4-soap php7.4-intl php7.4-opcache

php -v
```
1.2. Install Composer:

```bash
curl -sS https://getcomposer.org/installer | php

sudo mv composer.phar /usr/local/bin/composer
```
2. Initialize basic pipeline structure: first, create a Jenkinsfile in the root of your repository.

```bash
pipeline {
    agent any

    options {
        timestamps()
    }

    parameters {
        string(name: 'branch', defaultValue: 'main', description: 'Branch to build')
        choice(name: 'environment', choices: ['dev', 'qa', 'prod'], description: 'Target deployment environment')
    }
```
# Step 2: Configure Build Stages

Add the following stages to your Jenkinsfile:

```bash
stages {

        stage('Cleanup') {
            steps {
                deleteDir()
            }
        }

        stage('Checkout SCM') {
            steps {
                git branch: "${params.branch}",
                    credentialsId: 'github-token',
                    url: 'https://github.com/heritageolaleye/php-todo.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                cp .env.sample .env || true

                mkdir -p bootstrap/cache
                mkdir -p storage/framework/{sessions,views,cache}
                mkdir -p storage/logs
                mkdir -p build/logs

                chmod -R 775 storage bootstrap/cache

                composer install --no-interaction --prefer-dist

                php artisan key:generate
                php artisan config:clear
                php artisan cache:clear
                '''
            }
        }

        stage('Execute Unit Tests') {
            steps {
                sh '''
                echo "SESSION_DRIVER=file" >> .env
                echo "CACHE_DRIVER=file" >> .env
                echo "QUEUE_DRIVER=sync" >> .env

                php artisan config:clear
                php artisan cache:clear

                ./vendor/bin/phpunit || true
                '''
            }
        }
```
In the above pipeline, for the 'Prepare Dependencies' stage, we are installing the required php dependencies, and generating a .env file. but the .env file holds the database credentials, and we have to set up the database in a different server, after which we will then create the .env file accordingly.

- In the root of the repository, create a .env file, and add the following:

```bash
APP_KEY=<leave blank - we will generate and populate this in the pipeline using the `sed` command>
DB_CONNECTION=mysql
DB_HOST=10.128.0.15
DB_PORT=3306
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=
```
Now to setup the database server, we need to do the following:
- Log in to the database server, and run:

```bash
sudo apt update
sudo apt install mysql-server
```
Run the security script to set up the root password and other security settings.

```bash
sudo mysql_secure_installation
```
- Create a database for the application and create a user with the necessary privileges.

```bash
CREATE DATABASE php_todo;
CREATE USER 'php_todo_user'@'%' IDENTIFIED BY 'php_todo_pass';
GRANT ALL PRIVILEGES ON php_todo.* TO 'php_todo_user'@'%';
FLUSH PRIVILEGES;
```
Set the bind address to 0.0.0.0 in the database server's mysql configuration file.

```bash
sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf
```
In the file, find the line that has bind-address and set it to 0.0.0.0.

```bash
bind-address = 0.0.0.0
```
- Restart the mysql service.

```bash
sudo systemctl restart mysql
```
- Log out of the database server.

- In the jenkins server, install the mysql client:

```bash
sudo apt install mysql-client
```
![integration](/images/integration36.jpg)

- Log in to the database server:

```bash
mysql -u homestead -p -h <input database server ip>
```
![integration](/images/integration46.jpg)

Before we go into implementing the SonarQube analysis, let's first create a plot to test the code quality.
This is one of the areas where developers, architects and other stakeholders are most interested in. Also this is the place where they can agree on the quality of the code and the direction of the project. As a DevOps Engineer, you should be able to provide a plot that will help them make the right decisions.

For PHP, the most commonly used tool for code quality analysis is PHPLOC.

Add the code analysis stage to the pipeline. The output of the data will be stored in the build/logs/phploc.csv file.:

```bash
stage('PHPLoc Analysis') {
            steps {
                sh '''
                if [ ! -f ./vendor/bin/phploc ]; then
                    composer require --dev phploc/phploc
                fi

                ./vendor/bin/phploc app/ --log-csv build/logs/phploc.csv
                '''
            }
        }
```
For 'phploc' to work, you need to install it globally on the jenkins server. You can do that by running the following:

```bash
composer global require phploc/phploc
```
This will install all the necessary dependencies for 'phploc' to work. To make this command 'phploc' available globally and to the pipeline, you need to do the following:

```bash
sudo ln -s ~/.config/composer/vendor/bin/phploc /usr/local/bin/phploc 
```
Add the following line to the file:

```bash
export PATH="$PATH:$HOME/.config/composer/vendor/bin"
```
Then run the following command to apply the changes:

```bash
source ~/.bashrc
```
ensure that the jenkins user has access to the composer and phploc commands, by adding jenkins to the ubuntu group.

```bash
sudo usermod -aG ubuntu jenkins
```
next we need to create a Plot stage in the pipeline.

```bash
stage('Plot Code Metrics') {
            steps {
                plot csvFileName: 'phploc_loc.csv',
                     csvSeries: [[
                        file: 'build/logs/phploc.csv',
                        inclusionFlag: 'INCLUDE_BY_STRING',
                        inclusionValues: 'Lines of Code (LOC),Comment Lines of Code (CLOC),Non-Comment Lines of Code (NCLOC),Logical Lines of Code (LLOC)',
                        displayTableFlag: false
                     ]],
                     group: 'phploc',
                     title: 'A - Lines of Code',
                     style: 'line',
                     yaxis: 'Lines',
                     numBuilds: '100'

                plot csvFileName: 'phploc_structure.csv',
                     csvSeries: [[
                        file: 'build/logs/phploc.csv',
                        inclusionFlag: 'INCLUDE_BY_STRING',
                        inclusionValues: 'Directories,Files,Namespaces',
                        displayTableFlag: false
                     ]],
                     group: 'phploc',
                     title: 'B - Project Structure',
                     style: 'line',
                     yaxis: 'Count',
                     numBuilds: '100'

                plot csvFileName: 'phploc_classes.csv',
                     csvSeries: [[
                        file: 'build/logs/phploc.csv',
                        inclusionFlag: 'INCLUDE_BY_STRING',
                        inclusionValues: 'Classes,Abstract Classes,Concrete Classes',
                        displayTableFlag: false
                     ]],
                     group: 'phploc',
                     title: 'C - Classes',
                     style: 'line',
                     yaxis: 'Count',
                     numBuilds: '100'

                plot csvFileName: 'phploc_methods.csv',
                     csvSeries: [[
                        file: 'build/logs/phploc.csv',
                        inclusionFlag: 'INCLUDE_BY_STRING',
                        inclusionValues: 'Methods,Static Methods,Public Methods,Non-Public Methods',
                        displayTableFlag: false
                     ]],
                     group: 'phploc',
                     title: 'D - Methods',
                     style: 'line',
                     yaxis: 'Count',
                     numBuilds: '100'

                plot csvFileName: 'phploc_functions.csv',
                     csvSeries: [[
                        file: 'build/logs/phploc.csv',
                        inclusionFlag: 'INCLUDE_BY_STRING',
                        inclusionValues: 'Functions,Named Functions,Anonymous Functions,Constants',
                        displayTableFlag: false
                     ]],
                     group: 'phploc',
                     title: 'E - Functions & Constants',
                     style: 'line',
                     yaxis: 'Count',
                     numBuilds: '100'

                plot csvFileName: 'phploc_dependencies.csv',
                     csvSeries: [[
                        file: 'build/logs/phploc.csv',
                        inclusionFlag: 'INCLUDE_BY_STRING',
                        inclusionValues: 'Global Accesses,Attribute Accesses,Method Calls',
                        displayTableFlag: false
                     ]],
                     group: 'phploc',
                     title: 'F - Dependencies',
                     style: 'line',
                     yaxis: 'Count',
                     numBuilds: '100'
            }
        }
```
![integration](/images/integration47.jpg)

![integration](/images/integration54.jpg)

# Step 3: Integrate SonarQube Analysis
Add SonarQube analysis stage:

```bash
stage('SonarQube Analysis') {
            environment {
                scannerHome = tool 'SonarQubeScanner'
            }
            steps {
                echo "SonarQube Scanner Path: ${scannerHome}"
                withSonarQubeEnv('SonarQubeServer') {
                    sh '''
                    ${scannerHome}/bin/sonar-scanner \
                      -Dsonar.projectKey=php-todo \
                      -Dsonar.sources=. \
                      -Dsonar.php.tests.reportPath=tests/junit.xml \
                      -Dsonar.php.coverage.reportPaths=coverage.xml
                    '''
                }
            }
        }
```
![integration37](/images/integration37.jpg)

```bash
cd /var/lib/jenkins/tools/hudson.plugins.sonar.SonarQubeInstallation/sonarqube/conf
```
Open up the sonar-project.properties (sudo vim sonar.properties), file, and add the following:

```bash
sonar.sourceEncoding=UTF-8
sonar.php.exclusions=**/vendor/**
sonar.php.coverage.reportPaths=build/logs/clover.xml
sonar.php.tests.reportPath=build/logs/junit.xml
```
Also, confirm that the sonar-scanner tool is installed by running the following:

```bash
ls /var/lib/jenkins/tools/hudson.plugins.sonar.SonarRunnerInstallation/SonarQubeScanner/bin/
```
We will now run the pipeline again, and you should see the SonarQube analysis in the pipeline console.

![integration](/images/integration48.jpg)

![integration](/images/integration49.jpg)

# Step 4: Configure Artifact Management

Add Artifactory upload stage:

```bash
 stage('Package Application') {
            steps {
                sh '''
                zip -r php-todo.zip . \
                    -x "vendor/*" \
                    -x "node_modules/*" \
                    -x ".git/*"
                '''

                script {
                    def server = Artifactory.server('artifactory-server')
                    def uploadSpec = """{
                        "files": [{
                            "pattern": "php-todo.zip",
                            "target": "php-todo-local/${BUILD_NUMBER}/",
                            "props": "BUILD_NUMBER=${BUILD_NUMBER};BRANCH=${params.branch}"
                        }]
                    }"""
                    server.upload spec: uploadSpec
                }
            }
        }
```
Note:* you need to install 'zip' on the jenkins server.

```bash
sudo apt-get install zip
```
![integration](/images/integration55.jpg)

![integration](/images/integration50.jpg)

![integration](/images/integration51.jpg)

# Step 5: Implement Deployment Stages

Add deployment stages using Ansible:

```bash
stage('Checkout Ansible Repo') {
            steps {
                dir('ansible-config-mgt') {
                    git branch: 'master',
                        credentialsId: 'github-token',
                        url: 'https://github.com/heritageolaleye/ansible-config-mgt.git'
                }
            }
        }

        stage('Deploy to Environment') {
            steps {
                dir('ansible-config-mgt') {
                    withEnv(['ANSIBLE_HOST_KEY_CHECKING=False']) {
                        // Run playbook as ennoiaconcept
                        sh """
                            sudo -u ennoiaconcept ansible-playbook playbooks/deploy.yml \
                                -i inventory/${params.environment}/hosts.ini \
                                -e artifact_version=${BUILD_NUMBER} \
                        """
                    }
                }
            }
        }
    }
```
Create a corresponding Ansible playbook:

# deploy/playbooks/deploy.yml

```bash
- hosts: todo
  become: yes

  vars:
    artifact_version: "{{ artifact_version }}"
    artifact_url: "http://35.232.243.226:8081/artifactory/php-todo-local/{{ artifact_version }}/php-todo.zip"

  tasks:
    - name: Download artifact from Artifactory
      get_url:
        url: "{{ artifact_url }}"
        dest: "/tmp/php-todo.zip"
        url_username: admin
        url_password: "Aduragbemi12#"
        force: yes
        mode: '0644'
        validate_certs: no

    - name: Ensure Apache is installed
      apt:
        name: apache2
        state: present
        update_cache: yes

    - name: Ensure unzip is installed
      apt:
        name: unzip
        state: present
        update_cache: yes

    - name: Ensure web root exists
      file:
        path: /var/www/html
        state: directory
        mode: '0755'

    - name: Remove old application (if any)
      file:
        path: /var/www/html/php-todo
        state: absent

    - name: Ensure application folder exists
      file:
        path: /var/www/html/php-todo
        state: directory
        owner: www-data
        group: www-data
        mode: '0755'

    - name: Unzip application into web root
      unarchive:
        src: "/tmp/php-todo.zip"
        dest: "/var/www/html/php-todo"
        remote_src: yes
        owner: www-data
        group: www-data
        mode: '0755'
```
![integration](/images/integration52.jpg)

# Step 6: Add Post-Deployment Steps

Add post-deployment verification and cleanup:

```bash
 stage('Verify Deployment') {
            steps {
                script {
                    def verifyUrl = "http://35.188.28.83"
                    sh "curl -I ${verifyUrl}"
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'build/logs/phploc.csv', fingerprint: true
            cleanWs()
        }
    }
}
```

![integration](/images/integration60.jpg)

![integration](/images/integration59.jpg)

![integration](/images/integration58.jpg)

# Conclusion

## Project Summary

This comprehensive CI/CD implementation project has established a robust, automated pipeline integrating:

- Jenkins for continuous integration and deployment
- SonarQube for code quality analysis
- Artifactory for artifact management
- Ansible for configuration management
- Comprehensive monitoring and maintenance procedures




