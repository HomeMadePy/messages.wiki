This is page is in progress...

In order to make creating messages easier, **messages** uses the [jsonconfig](https://github.com/json-transformations/jsonconfig) package to store default profile settings and credentials.  A **config.json** file is created in the following OS-specific path:

```
Mac OS X:
~/Library/Application Support/messages

Mac OS X (POSIX):
~/.messages

Unix:
~/.config/messages

Unix (POSIX):
~/.messages

Win 7+ (roaming):
C:\Users\<user>\AppData\Roaming\messages

Win 7+ (not roaming):
C:\Users\<user>\AppData\Local\messages
```

A typical **config.json** file may look like:
```
{
    "yourProfileName": {
        "email": {
            "server": "smtp.gmail.com",
            "from_": "yourEmail@gmail.com",
            "port": 465
        },
        "twilio": {
            "acct_sid": "AC1547383934732678...",
            "from_": "+16195553232"
        },
        "slackwebhook": {
            "url": "https://hooks.slack.com/services/ajklN/123hdhfjd5895",
            "from_": "Your Robot"
        }
    }
}
```