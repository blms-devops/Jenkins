# Jenkins
Jenkins

1. Prerequisites
Before installing Jenkins, you need:
- Linux server (RHEL or Ubuntu)
- Java JDK 21
- Internet connectivity
- Root or sudo access
- Minimum 2 GB RAM recommended for practice
Important: Jenkins requires Java to run. Install Java before installing Jenkins.
2. Install Jenkins on RHEL 10
Step 1: Update packages
sudo dnf update -y


Step 2: Install Java 21
sudo dnf install java-21-openjdk -y


Verify Java:
java -version


Step 3: Add Jenkins repository
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo


Import the Jenkins repository key:
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2026.key


Step 4: Install Jenkins
sudo dnf install jenkins -y


Step 5: Start Jenkins service
sudo systemctl enable jenkins
sudo systemctl start jenkins


Check service status:
sudo systemctl status jenkins


Step 6: Allow port 8080
If firewalld is running:
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload


Jenkins uses port 8080 by default.
Step 7: Access Jenkins through browser
Find your Linux server IP:
hostname -I


Open this URL in your Windows browser:
http://LINUX_SERVER_IP:8080

http://192.168.133.138:8080


Step 8: Get initial administrator password
Run:
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

9ffbd14b0e1d4b1faeb7d58e32718eda

Then:
1. Click Install suggested plugins.
2. Create your administrator username and password.
3. Save and continue.
4. Start using Jenkins.

admin/Jenkins@123
Jenkins URL: http://192.168.133.138:8080/

4. Important Jenkins Linux commands
Command	Purpose
systemctl start jenkins	Start Jenkins
systemctl stop jenkins	Stop Jenkins
systemctl restart jenkins	Restart Jenkins
systemctl status jenkins	Check status
systemctl enable jenkins	Enable at boot
systemctl disable jenkins	Disable at boot
journalctl -u jenkins	View logs
rpm -q jenkins	Check RHEL installation
dpkg -l jenkins	Check Ubuntu installation

5. Jenkins important directories
Directory	Purpose
/var/lib/jenkins	Jenkins home directory
/var/log/jenkins	Log directory (if configured)
/etc/default/jenkins	Ubuntu configuration on applicable package setups
/var/lib/jenkins/jobs	Jenkins jobs
/var/lib/jenkins/workspace	Job workspace
/var/lib/jenkins/plugins	Installed plugins

6. Jenkins hands-on practice
After installation, practice these tasks:
1. Create your first Jenkins job.
2. Create a Freestyle project.
3. Connect Jenkins with GitHub.
4. Create a GitHub repository.
5. Configure a Jenkins build.
6. Execute Linux shell commands through Jenkins.
7. Build a Docker image through Jenkins.
8. Create a CI/CD pipeline using Jenkinsfile.
