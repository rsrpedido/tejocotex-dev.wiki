## Shopify Theme kit Setup
1. Run the following commands in Powershell as Administrator.

    >`(New-Object System.Net.WebClient).DownloadString("https://raw.githubusercontent.com/Shopify/themekit/master/scripts/install.ps1") | powershell -command -`

_*restart powershell_

2. Create local folder

    >`mkdir tejocotex-dev`

3. Create configuration in the folder you created on step 2.

    >`cd /tejocotex-dev`

    >`theme configure --password=dccb9348aa5dad1e15ca53909e090b04 --store=tejocotex.myshopify.com --themeid=176911429`

3. Download the theme files from the website

    >`theme download`

***

## Github Setup
1. Initialize git in a directory (folder) you want to "track" changes with.

    >`cd D:\Shopify-dev`

    >`git init`

2. Specify github repository

    >`git remote add origin https://github.com/rsrpedido/tejocotex-dev.git`

***

## Updating/Pushing Shopify theme and github repository changes

* Shopify Theme kit

1. Push updates from local

      >`theme upload`

      _* `>theme upload` will update all file states to Shopify and create any files that are not on Shopify’s servers._

      or to simply synchronize changes from your local, use

      >`cd D:\Shopify-dev\tejocotex-dev`
      
      >`theme watch`

* Github

1. Add all files and commit

    >`cd D:\Shopify-dev\tejocotex-dev`

    >`git add --all`

    >`git commit -m "Add commit message"`

2. Push local file changes

    >`git push -u origin master`

## Downloading/Pulling Updated Shopify theme and github repository

* Shopify Theme kit

1. Download the updated/latest version

      >`cd D:\Shopify-dev\tejocotex-dev`

      >`theme download`

* Github

1. Download the updated/latest version

    >`cd D:\Shopify-dev\tejocotex-dev`

    >`git pull origin master`

***

### References:
- [https://shopify.github.io/themekit/#installation](https://shopify.github.io/themekit/#installation)
- [https://www.codingforentrepreneurs.com/blog/setup-git-github-repo/](https://www.codingforentrepreneurs.com/blog/setup-git-github-repo/)
