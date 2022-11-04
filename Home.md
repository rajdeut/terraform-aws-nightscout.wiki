## About the project
This project has been developed to deploy a Nightscout instance on AWS using free-tier resources that best replicate the operating experience of Heroku.

It was created after Heroku removed their free plan and a need for reliable, cost-free alternatives arose.

## Setup instructions
A complete guide to setup a new Nightscout instance on AWS using this Terraform project is available [here](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide).

## FAQ
### Is it really free?
Yes & no. Currently AWS offer a [free-tier](https://aws.amazon.com/free/) on certain services and products. Some of these are permanently free, others are only free for the first 12 months that you have an account after which you'll start being charged.

All of the products created by this project are within the free-tier for 12 months as of its creation date. After using them for 12 months **you will be charged a small monthly fee**. Alternatively, after a year, you could try to create another account and run this project again, essentially giving you another year of free-tier services. 

While every effort has been made to ensure only free-tier resources are used, this may change as Amazon adjust their offering and we take no responsibility for the services deployed to your own AWS account. 

You can read more about what services are offered in their [free-tier here](https://aws.amazon.com/free/).

### What AWS services does it use?
- S3
- Systems Manager (Parameter Store)
- IAM (Roles x2 - EC2 & CodePipeline)
- VPC (with Internet Gateway)
- EC2 (t2.micro - Amazon Linux 2)
- CodeDeploy
- CodePipeline (Connected to GitHub)

### Why didn't you use [service x]?
The short answer to this is generally going to be "Because it costs money and isn't a part of AWS' free-tier at present". This may change over time.

The longer version is that I've tried to create the solution adhering to AWS best practice (whilst remaining in the free tier) and making it as user friendly as possible to setup for non-technical people.

There are many things I would do differently if it was a fully paid service. Using an elastic IP for example.