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