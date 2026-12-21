AWS Production and Disaster Recovery – WordPress Project

Project Overview

This project demonstrates hosting a WordPress website on AWS with separate Production and Disaster Recovery (DR) environments.

The Production and DR environments are configured with separate EC2 instances, Amazon RDS MySQL databases, and Classic Load Balancers.

Amazon Route 53 is used for DNS management and routing domain requests to the respective Load Balancers.

Amazon S3 is used to synchronize WordPress application files and media uploads from the Production environment to the DR environment using scheduled Cron jobs.

A database backup and restore process is also performed to copy Production WordPress content into the DR database and verify the DR website.

Project URLs

- Production: http://priyaquest.in
- Disaster Recovery: http://dr.priyaquest.in

AWS Services Used

- AWS Certificate Manager (ACM)
- Amazon Route 53
- Amazon EC2
- Amazon RDS (MySQL)
- Amazon S3
- AWS IAM
- Classic Load Balancer

Key Implementation Highlights

- Created separate Production and DR environments.
- Configured WordPress with separate RDS MySQL databases.
- Configured Load Balancers for both environments.
- Connected Route 53 DNS records to the respective Load Balancers.
- Created private S3 buckets for WordPress files and media.
- Configured scheduled Cron jobs for S3 synchronization.
- Performed Production database backup and DR database restore.
- Verified Production WordPress content on the DR website.

Final Outcome

Both Production and DR WordPress websites were successfully accessed through their respective domain names.

The Production WordPress post content was successfully restored into the DR database and verified on the DR website.

Technologies

AWS | Linux | MySQL | WordPress | Amazon S3 | Route 53 | IAM | Cron Jobs
