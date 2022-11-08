### [Click here to watch a video of this step](https://youtu.be/cXdbYfG01jU?t=144)

## Sign up for AWS
1. Sign up for an AWS account [here](https://aws.amazon.com).
	- If you have a gmail account, I'd use that but append something like `+nightscout-2022` to it. It'll automatically come into your inbox, but help you identify who's sending it to you in the future.  
eg. name+nightscout-2022@gmail.com
	- Note you will have to enter in credit card details.


## Create an AWS user to user with Terraform
> Note: Yes we should be creating a new user and not using the "root" one. If you know what you're doing feel free to do that, but this is the  simplest way.


1. Open the [AWS Console](https://console.aws.amazon.com) and go to the "*IAM*" service.
	- You'll see notice about setting up MFA, I advise you do this.
2. Go to "*Access Management*" - menu on left-hand side
3. Open "Access keys (access key ID and secret access key)"
4. Create a new Access Key and either download the file or copy & paste the ID & Secret somewhere safe. 
   *After you close this Secret will no longer be viewable and if you forget you'll have to create a new Access Key and delete the old one*


## Install the AWS CLI
You will likely have this installed if you're an experienced AWS user and can skip this step.
1. Visit the [AWS CLI Installer website](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
2. Follow the instructions relevant to your operating system, Mac, Windows or Linux.


##
[Next Step - Clone this repo >](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-2.-Clone-this-repo)
