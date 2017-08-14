## Shopify Theme kit Setup
1. Run the following commands in Powershell as Administrator.

`> (New-Object System.Net.WebClient).DownloadString("https://raw.githubusercontent.com/Shopify/themekit/master/scripts/install.ps1") | powershell -command -`

_*restart powershell_

2. Create configuration

`> theme configure --password=dccb9348aa5dad1e15ca53909e090b04 --store=tejocotex.myshopify.com --themeid=176911429`

3. Download the theme files from the website

`> theme download`

## Github Setup
1. Initialize git in a directory (folder) you want to "track" changes with.

`> cd D:\Shopify-dev`

`> git init`

2. Specify github repository

`> git remote add origin https://github.com/rsrpedido/tejocotex-dev.git`