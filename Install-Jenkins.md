`sudo yum -y update`
`sudo yum remove java* -y`
`sudo yum install -y java-17-amazon-corretto`
`sudo yum install git -y`
`sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins.io/redhat-stable/jenkins.repo`
`sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key`
`sudo yum install jenkins -y`
`sudo service jenkins start`
`sudo chkconfig jenkins on`
`sudo cat /var/lib/jenkins/secrets/initialAdminPassword`