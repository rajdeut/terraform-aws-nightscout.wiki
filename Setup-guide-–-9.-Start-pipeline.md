### [Click here to watch a video of this step](https://youtu.be/cXdbYfG01jU?t=2218)

Now that GitHub is connected we'll kick-off the process to obtain the nightscout code and put it on the server. We only need to do this once, in the future it will be automatic.
1. Open the [AWS Console](https://console.aws.amazon.com) and go to the *CodePipeline* service.
2. Click on "*Pipelines*" in the left-hand navigation
   There should be one pipeline listed called `nightscount__pipeline` with a status of "Failed".
3. Click on the pipeline's name to load its edit page and then click the "*Retry*" button at the top right of the page.
4. The page will refresh in a couple of seconds and the "*Source*" section should now be green with a tick, it will then move onto the below "*Deploy*" stage, which will take 5-10 minutes to execute.

Your Nightscout site should now be visible if you go to the URL previously provided after running `terraform apply` in [Step 6](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-6.-Build-the-infrastructure).
eg. `http://3.27.3.2`

In the future when you update your Nightscout repo with a new version it will automatically be deployed onto the server and you will not have to do this step manually again. This mimics the Heroku functionality and if you need instructions on how to apply the latest Nightscout update please visit the [official documentation here](https://nightscout.github.io/update/update/).

##
[< Prev Step](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-8.-Connect-GitHub-to-AWS)