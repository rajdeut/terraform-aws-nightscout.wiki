### [Click here to watch a video of this step](https://youtu.be/cXdbYfG01jU?t=1699)

Now that the infrastructure has been setup in AWS you can setup Nightscout to your liking.
1. Open the [AWS Console](https://console.aws.amazon.com) and go to the *Systems Manager* service.
2. In the left-hand navigation select "*Parameter Store*".
3. You'll see a list of placeholder configuration options the system has created on your behalf, such as `MONGODB_URI`. **These will need to be updated with the correct values for you!** 
   From here you can either:
	1. Edit one that you already have by clicking on it and changing the value; or
	2. Create a new one by clicking on "*Create parameter*" at the top right.

A list of all of the Nightscout configuration variables and what they do can be found in the  [official Nightscout documentation](https://nightscout.github.io/nightscout/setup_variables/). 

>For `MONGODB_URI` we're assuming you have an existing database setup, likely on Mongo Atlas for free. If you haven't done this yet [instructions on how to do so are here](https://nightscout.github.io/vendors/mongodb/atlas/#create-an-atlas-database).

When creating a new configuration option, make sure that it starts with `/nightscout/` and append the configuration name you're adding. **You must have this for the option to work.**
eg. `/nightscout/BG_HIGH`

The following is an example of what the page should look like:
```
Name: /nightscout/BG_HIGH
Tier: Standard
Type: String
Data type: text
Value: 200
```

##
[< Prev Step](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-6.-Build-the-infrastructure) |
[Next Step - Connect GitHub to AWS >](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-8.-Connect-GitHub-to-AWS)