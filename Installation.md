- [Download](https://github.com/LeaPhant/pagkibot/archive/master.zip) this repo and unzip it into the location you want to run the bot from
- Open the terminal on Mac/Linux or a cmd.exe/PowerShell window with administrator rights on Windows
- Navigate into the folder you unzipped it into

Windows example:

```
cd "\Users\<Windows Username>\Documents\pagkibot"
```

Linux/Mac example:

```
cd "/home/<username>/Documents/pagkibot"
```
- Now you will have to install the dependencies

```
npm i
```

- Now open the `credentials.json` file in any text editor and enter the required information in between the quotes

```JSON
{
    "twitch": {
        "clientID": "XXXXXXXXXXXXXXXXXXXXX"
    },
    
    "discord": {
        "clientID": "XXXXXXXXXXXXXXX",
        "token": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    }
    
}
```

You can find the Twitch Client ID [like this](https://i.imgur.com/XuDlRJO.png) in the [Twitch developer console](https://dev.twitch.tv/console).

You can find the Discord Client ID [like this](https://i.imgur.com/OSxCT42.png) in the [Discord developer console](https://discordapp.com/developers/applications/).

You can find the Discord Token [like this](https://i.imgur.com/nCIFaP5.png) in the [Discord developer console](https://discordapp.com/developers/applications/) (you will be prompted add a bot to your application first, just follow the instructions)

- Now that the information is filled in, run the bot once

```
node index
```

Press Ctrl+C to stop the bot again.

- if there's no errors you should be greeted with an invite link. Use this to invite the bot to every server you want it in.
- The next step is setting up an automated way of keeping this bot running 24/7 cause it would be pointless otherwise

Windows (in cmd.exe/PowerShell with administrator rights):

```
npm i -g pm2 pm2-windows-service
pm2 start --name pagkibot index.js
pm2 save
pm2-service-install
```

Linux/Mac:

```
sudo npm i -g pm2
pm2 start --name pagkibot index.js
pm2 save
pm2 startup
```

- Now the bot should be up and running and also automatically start on boot.

**Next step**: [Configuration](Configuration)