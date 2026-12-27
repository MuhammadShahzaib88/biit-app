# AWS Monitoring and Alerts

The app from this repo was run with Docker on Amazon EC2 and on ECS Fargate (port 8080), in `ap-southeast-2`. CloudWatch alarms send email through the SNS topic `biit-alerts`.

## Steps
1. Built the image on EC2 and ran it as a container.
2. Pushed the image to Amazon ECR.
3. Deployed it as an ECS Fargate service with Container Insights enabled.
4. Created the CloudWatch alarms and tested each one.

## Alarms
| Alarm | Condition | Test |
|---|---|---|
| EC2-CPU-High | CPUUtilization > 70, 5 min | Ran `yes > /dev/null` on the instance |
| S3-Write-Alert | PutRequests > 0, 5 min | Uploaded a file |
| S3-Read-Alert | GetRequests > 0, 5 min | Downloaded a file |
| ECS-Service-Down | RunningTaskCount < 1, 1 min, missing data = breaching | Set desired tasks to 0 |

## Problems and fixes
- `AccessDenied` on S3: attached an S3 policy to the EC2 role.
- ECR repository could not be created from EC2: created it in the console.
- ECS alarm stayed OK: the threshold was wrong (`> 70`), changed to `< 1`.

## Screenshots
![Alert emails](screenshots/1-alert-emails.png)
![EC2 CPU alarm](screenshots/2-ec2-cpu-alarm.png)
![ECS service down](screenshots/3-ecs-service-down.png)
![S3 write alarm](screenshots/4-s3-write-alarm.png)

## Theory

- **Amazon EC2:** virtual servers in the cloud. You manage the operating system and software.
- **Docker:** packages an app and its dependencies into an image that runs as a container.
- **Amazon ECR:** a registry that stores container images.
- **Amazon ECS:** runs and manages containers. A task definition describes the containers, a task is a running copy, and a service keeps the desired number of tasks running.
- **AWS Fargate:** runs ECS tasks without you managing servers.
- **Amazon S3:** object storage, organised into buckets.
- **Amazon CloudWatch:** collects metrics and raises alarms.
- **Amazon SNS:** sends notifications to subscribers, such as email.
- **IAM role:** gives a service temporary permissions, without stored access keys.

### How an alert works
AWS service → CloudWatch metric → alarm threshold crossed → SNS topic → email

### Alarm states
- **OK:** the condition for the alarm is not met.
- **In alarm:** the condition is met.
- **Insufficient data:** there is not enough data to decide.
