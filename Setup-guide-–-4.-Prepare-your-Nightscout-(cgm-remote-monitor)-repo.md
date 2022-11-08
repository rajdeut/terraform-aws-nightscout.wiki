### [Click here to watch a video of this step](https://youtu.be/cXdbYfG01jU?t=850)

1. Fork the `cgm-remote-monitor` repo into your own account as per these [instructions](https://nightscout.github.io/nightscout/github/#fork-the-nightscout-project) on the official Nightscout website. 
   >If you had Nightscout running on Heroku previously, it's likely you've already done this and can skip this step.
2. Go to your forked repo in your browser (eg. `https://github.com/rajdeut/cgm-remote-monitor`)
3. Click on "*Add file*" & select "*Create new file*"
4. Enter the filename `appspec.yml`
5. Paste the following into the textbox
```
version: 0.0
os: linux
files:
  - source: /
    destination: /srv/cgm-remote-monitor
    overwrite: true
file_exists_behavior: OVERWRITE
hooks:
  AfterInstall:
    - location: ../../../../scripts/after_install.sh
      timeout: 3000
      runas: root
  ApplicationStart:
    - location: ../../../../scripts/app_start.sh
      timeout: 300
      runas: root
  ApplicationStop:
    - location: ../../../../scripts/app_stop.sh
      timeout: 300
      runas: root   
```

5. Ensure "*Commit directly to the main/master branch*" is selected and then click "*Commit new file*"

##
[< Prev Step](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-3.-Install-Terraform) |
[Next Step - Configure AWS on your computer >](https://github.com/rajdeut/terraform-aws-nightscout/wiki/Setup-guide-%E2%80%93-5.-Configure-AWS-on-your-computer)