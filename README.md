Architecture

EC2 Instance
   |
   |--> Shell Script (df -h)
          |
          |--> Check disk usage > Threshold
                 |
                 |--> AWS SNS Topic
                          |
                          |--> Email Alert 📧

########## LAUNCH INSTANCE ##############

- Go to AWS Console → EC2
Click Launch Instance
- Select:
        AMI: Amazon Linux 2
        Instance type: t2.micro (Free Tier)
- Configure:
        Key pair (create or use existing)
- Security Group:
        Allow SSH (22) from your IP
- Launch the instance

########### CONNECT TO EC2 #######################

- ssh -i your-key.pem ec2-user@<EC2-PUBLIC-IP>
- df -h    #Show Disk Usage

############### Create SNS Topic (Email Alerts) ################

- AWS Console → SNS
- Click Create topic
- Type: Standard
- Name:
       Create topic
       📌 Note the Topic ARN

############### Subscribe Email to SNS Topic #####################

- Open your SNS topic
- Click Create subscription
- Protocol: Email
- Endpoint: your-email@gmail.com
- Create subscription
- Confirm subscription from your email inbox ✅

  ############### Create IAM Role for EC2 (SNS Access) ######################

-  Create Role
          IAM → Roles → Create Role
- Trusted entity: EC2
- Permission policy:
             AmazonSNSFullAccess
             EC2-SNS-Access-Role

############ Attach Role to EC2 ###########3

- EC2 → Instance → Actions → Security → Modify IAM Role
         Attach EC2-SNS-Access-Role

############### Install AWS CLI on EC2 ################

-  aws --version
-  sudo yum install aws-cli -y
-  aws sns list-topics

############## Write Disk Monitoring Shell Script ####################

- nano disk_monitor.sh

#!/bin/bash

THRESHOLD=50
EMAIL_SUBJECT="🚨 Disk Usage Alert on EC2"
TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:disk-usage-alert-topic"

DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')

if [ "$DISK_USAGE" -gt "$THRESHOLD" ]; then
    MESSAGE="Warning 🚨: Disk usage is at ${DISK_USAGE}% on EC2 instance $(hostname)"
    
    aws sns publish \
        --topic-arn "$TOPIC_ARN" \
        --message "$MESSAGE" \
        --subject "$EMAIL_SUBJECT"
fi

-  Save And Exit

############# Give Execute Permission ################

- chmod +x disk_monitor.sh
- Test Manually
     ./disk_monitor.sh




################## Automate Using Cron Job 🕒 #####################

- crontab -e
- */5 * * * * /home/ec2-user/disk_monitor.sh     #run in every 5 min
- crontab -l



###################### Test Alert (Optional) #####################

- Temporarily reduce threshold:
                               THRESHOLD=10

Built an automated disk usage monitoring system using Bash scripting on AWS EC2 with real-time email alerts via AWS SNS, ensuring proactive infrastructure monitoring and reduced downtime.
