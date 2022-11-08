### [Click here to watch a video of this step](https://youtu.be/cXdbYfG01jU?t=1290)

1. Open a new terminal/shell
	- macOS - Terminal (in Applications/Utilities)
	- Linux - I doubt you're reading this you already know what you're doing
	- Windows - Command Prompt? ¯\\_(ツ)_/¯ 
2. Change into the folder where you have downloaded/cloned the Nightscout Infrastructure repo into
   eg. `cd ~/Documents/terraform-aws-nightscout`
3. Create an SSH key pair for the new server
   `ssh-keygen -f config/nightscout-ec2-key`
   *When asked for a passphrase, leave blank & press enter*
4. Initialise Terraform
   `terraform init`
5. Execute Terraform with your custom variables
   You'll need a few things handy in order to start the process. 
   - GitHub username (eg. `rajdeut`)
   - The forked GitHub repository name that's holding the Nightscout code (likely to be `cgm-remote-monitor` unless you renamed it)
   - Optionally your permanent public IP address for SSH access (eg `222.1.1.1`)

	You will always have to supply your GitHub username as follows:
	`terraform apply --var "git_owner=github_username" `

	If you have changed the name of the GitHub repo or want SSH access add them accordingly. eg.
	`terraform apply --var "git_owner=github_username" --var "git_repo=my-nightscout-repo"`
	or
	`terraform apply --var "git_owner=github_username" --var "git_repo=my-nightscout-repo" --var "my_ip=222.1.1.1"
	
	*Once executed this process can take anywhere between 2-15 minutes to complete.*
6. After running successfully the system will display the new URL that Nightscout will be available at ***after completing the remaining steps***.
   eg. `nightscount_url = "http://3.27.3.2"`

##
[< Prev Step](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-5.-Configure-AWS-on-your-computer) |
[Next Step - Configure Nightscout in AWS >](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-7.-Configure-Nightscout-in-AWS)