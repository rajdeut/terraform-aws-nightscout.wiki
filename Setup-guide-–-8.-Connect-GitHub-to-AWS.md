### [Click here to watch a video of this step](https://youtu.be/cXdbYfG01jU?t=2090)

Now that Nightscout is configured we need to connect it to GitHub to pull your updated Nightscout code onto the server.
1. Open the [AWS Console](https://console.aws.amazon.com) and go to the *CodePipeline* service.
2. Click on *Settings* in the left hand navigation and select *Connections*.
   You should see a connection with the name `nightscout__github_connection` that has a status of "Pending"
3. Click on the connection's name to load its details.
4. At the top right will be a button labelled "*Updated pending connection"*, click on that to open a popup window. (If you have popups disabled you'll need to manually allow this in your browser when prompted)
5. In the popup window enter your GitHub username & password to log in.
6. After logging in the page will ask you to select a GitHub App, this is a confusing name, it's actually referring to your GitHub account. Just click in the box and it should load a list automatically that has your GitHub username listed. Select it and press "*Connect*".
7. The popup should now close and the status of the connection changed to "Available".

##
[< Prev Step](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-7.-Configure-Nightscout-in-AWS) |
[Next Step - Start pipeline >](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-9.-Start-pipeline)