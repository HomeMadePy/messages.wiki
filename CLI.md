**Messages** is capable of being used in both scripts, programs, as well as via the command line.

## Options
```
$ messages --help
Usage: messages [OPTIONS] [TYPE]

  Specify Message-Type, Recipients, and Content to send.

Options:
  -f, --from_ TEXT       From address/phone/etc.
  -t, --to TEXT          Primary (To) recipient.
  -c, --carboncopy TEXT  Carbon Copy (CC) addresses.
  -b, --blindcopy TEXT   Blind Carbon Copy (BCC) addresses.
  -s, --subject TEXT     Subject line.
  -m, --body TEXT        Message body text.
  -M, --file TEXT        Read message body from filepath.
  -a, --attach TEXT      Attachments -- filepath or url to attach.
  -S, --save             Save default values/credentials.
  -P, --profile TEXT     Specify pre-configured user profile.
  -T, --types            List available message types and exit.
  -C, --configure        Configure specified message type and exit.
  --version              Show the version and exit.
  --help                 Show this message and exit.
```

## Recommended Use
To get the most out of the CLI, it is best to configure a specific profile via the **-C** option.  See the [CLI Example](https://github.com/trp07/messages/wiki/Configuration#cli-example) to learn how to configure via the command line.

