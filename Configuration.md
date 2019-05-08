You can do some basic configuration in the `config.json` file. This is completely optional though!

```JS
{
    "debug": true, // this will log additional information during runtime, set to false to disable
    "prefix": "!", // how to call the bot, the default is ! so commands are used like this: !twitch-track
    "allowDM": true, // whether to allow people DM'ing the bot to track channels via DM
    "avatarPath": "./res/avatar.png", // path to the avatar image for the bot to use
    "commands": {
        "twitchTrack": {
            "enabled": true, 
            // you can disable a command by setting this to false
            "cmd": ["twitch-track", "track-channel"], 
            // how to run this command, you can set multiple aliases for every command which is optional
            "perms": ["MANAGE_CHANNELS", "MANAGE_GUILD"] 
            // which permissions running this command requires, there's a list of permissions to use below
        },
        // ...
        // every command has the same structure
    }
}
```

**Next step**: [Commands](Commands)