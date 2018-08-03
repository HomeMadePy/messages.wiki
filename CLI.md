**Messages** is capable of being used in scripts, programs, as well as via the command line.

## Options
```shell
$ messages --help
Usage: messages [OPTIONS] [TYPE]

  Specify Message-Type, Recipients, and Content to send.

  [TYPE] = email, twilio, ...

      try `messages --types` to see all available types

Options:
  -f, --from TEXT        From address/phone/etc.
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
  -V, --verbose          Display verbose output and debug information.
  --version              Show the version and exit.
  --help                 Show this message and exit.
```

## Recommended Use
To get the most out of the CLI, it is best to configure a specific profile via the **-C** (**--configure**) option.  See the [CLI Example](https://github.com/trp07/messages/wiki/Configuration#cli-example) to learn how to configure via the command line.

## After Configuration
One only needs to provide a minimal set of arguments to send a message via the command line once a profile is configured.

### Email
```shell
$ messages email \
> -t you@here.com \
> -s "Test" \
> -m "See the attached file" \
> -a ~/docs/file.pdf \
> -P myProfileName \
> -V

Debugging info
--------------
2018-Aug-03 19:31:30 Message created.
2018-Aug-03 19:31:32 Login successful.
2018-Aug-03 19:31:34 Logged out.
2018-Aug-03 19:31:34 Email info: 
 * Server: smtp.gmail.com:465
 * From: yourEmail@gmail.com
 * To: ['someoneElse@gmail.com']
 * Cc: None
 * Bcc: None
 * Subject: Test
 * Body: See the attached file...
 * Attachments: ['~/docs/file.pdf']
Message sent.
```

### Text
```shell
$ messages twilio \
> -t +19998675309 \
> -m "BTC price is below $7000, buy now!" \
> -P myProfileName \
> -V

Debugging info
--------------
2018-Aug-03 19:34:52 Message created.
2018-Aug-03 19:34:54 Twilio info: 
 * From: +15556667777
 * To: ['+13334446666']
 * Body: BTC price is below $7000, buy now!...
 * Attachments: None
 * SID: SM5105201dd97cd532ef679
Message sent.
```

### Other message types
The same concepts apply to all message types.  In order to see which messages are currently supported, use the **-T** (**--types**) option.