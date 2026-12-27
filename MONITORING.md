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
