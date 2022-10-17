The bot needs to be hosted somewhere, but you don't need much in terms of resources. You should be able to use a cheap Digital Ocean droplet as long as you have root/admin access and can open up some firewall ports. A static IP/custom domain would be useful, but once again you can use something like DuckDns for a forwarding url.

## Hardware Requirements

A server with at least the following:
- Node 16.17.x
- MongoDb 6.0.0 Community
- 512mb of RAM available for the bot

You can use Windows or Linux (Mac) as long as you have Node working and installed.

The default configuration uses the shared XRPL cluster from `xrplcluster.com` however in the real world you will find this is likely too slow so you may want to run your own Rippled server. That is outside of the scope of this guide, you can read more at [install and manage Rippled](https://xrpl.org/manage-the-rippled-server.html).

## Build and Configuration

This is probably the quickest way to get the bot running, and some of these steps overlap with running it using Docker.

1. Clone the git repo by downloading the latest release
2. Extract/unzip it somewhere on your device e.g. `/xrplbot`
3. Navigate there using a terminal e.g. `cd /xrplbot`
4. Install dependencies `npm install`
5. Open `src/settings.ts` using a text editor of your choice
6. Change all the values for your configuration marked with `replace-me`
7. In the terminal run `npm run start`
8. Verify it is running by visiting http://localhost:5880 (or whatever port you set it to listen to in the settings file)
9. Verify Discord setup is working by seeing the bot come online in Discord. DM the bot "help" and it should respond with the available commands. If so, you're good to go!

## Docker (optional)

A valid Dockerfile comes with the repo, so should you want to host and deploy it using Docker instead follow the steps above and then make and host the Docker image. 

**Be sure not to host/expose your built Docker image publicly if you made value changes in src/settings.ts as other people will be able to see your secrets!**

1. Build the image `docker build . -t xrpl_discord_bot_image`
2. Run it `docker run -p 5880:5880 --name xrpl-discord-bot xrpl_discord_bot_image`
3. If you are building the image and running it on the same machine (suggested), you're done.
4. If you want to push the built image, securely push it to a private docker registry now. This is more advanced and introduces more room for error, so steps not shown here. Nothing unusual, Push it to the registry, pull it from your server/cluster, run it.

## Automated Task Runners

The bot includes task runners that run in the background to for example, re-scan known user wallets and Discord accounts tracking changes in holdings.

The default task runners listen on `/updateWallets` and `/updateAccounts`

This step needs to be performed on the machine that will be hosting/running your bot.

You can use anything that will automatically send a request to these endpoints, although you may want to secure them behind a firewall (or never open up the bots web server port in the first place!) so they can't be spammed by users increasing server load.

The easiest way to achieve this is on a Linux based distro is using a cron job on the host server/machine:
1. Open crontab with `crontab -e`
2. Add the following two cron jobs
```
*/20 * * * * /usr/bin/curl -k -s http://127.0.0.1:5880/updateWallets > /dev/null
*/29 * * * * /usr/bin/curl -k -s http://127.0.0.1:5880/updateAccounts > /dev/null
```
3. Save the changes and exit the crontab file
4. You should see a message in the terminal that the crontab was updated
5. Verify it ran by checking the bot console output at the next interval

You can configure how often these are run and fine tine it for your needs and available resources. Do note as mentioned previously, using the share XRPL cluster is slow for `/updateWallets` and you may have to decrease how often it runs by changing the `*/20` (every 20 minutes) to something like `*/45` (every 45 minutes) or similar. Standard crontab so you can use https://crontab.guru/ to help generate it. 

