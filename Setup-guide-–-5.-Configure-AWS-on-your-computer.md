### [Click here to watch a video of this step](https://youtu.be/cXdbYfG01jU?t=1025)

>If you're an experienced AWS and/or Terraform user you'll likely have AWS credentials & config files already on your system. If that's the case you can skip this step, however you'll need to modify the `providers.tf` file based on Terraform's AWS provider [documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs).

1. In the `config` folder, copy the file `aws-credentials.example` and rename it `aws-credentials`
2. Open the file and paste in your own *Access Key* & *Secret Access Key.*
3. In the `config` folder, copy the file `aws-config.example` and rename it `aws-config`
4. Change the region to the one closest to your home. A list of region options is available [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-regions).
	- Be sure to use the region's *Code* value
	   eg. `us-east-1` or `eu-west-1`

##
[< Prev Step](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-4.-Prepare-your-Nightscout-(cgm-remote-monitor)-repo) |
[Next Step - Build the infrastructure >](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-6.-Build-the-infrastructure)