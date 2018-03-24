The **email** module provides an easy and intuitive interface to construct and send **SMTP** based email messages.

## Email API
Email(**from_**=None, **to**=None, **server**=None, **port**=None,
      **password**=None, **cc**=None, **bcc**=None, **subject**='', **body**='', 
      **attachments**=None, **profile**=None, **save**=False)

* **from_**: (str) The email address the message will originate from, i.e. 'me@here.com'
* **to**: (str or list) A single or list of email addresses as the primary recipients, i.e. 'you@there.com' or ['him@there.com', 'her@there.com']
* **server**: (str) The email server url, i.e. 'smtp.gmail.com'.  This may be left blank, as the **get_server** method does a guess at the server's name and port.
* **port**: (int) The email server url's listening port, i.e. 465.  This may be left blank, as the **get_server** method does a guess at the server's name and port.
* **password**: (str) The **from_** email addresses password.  There is currently no support for two factor authentication.  When stored via the [configuration](https://github.com/trp07/messages/wiki/Configuration) feature, it is stored in the system's keyring backend -- not in a plaintext config file.
* **cc**: (str or list) A single or list of email addresses to carbon-copy.  See **to** for examples.
* **bcc**: (str or list) A single or list of email addresses to blind carbon-copy.  See **to** for examples.
* **subject**: (str) The email message subject line.
* **body**: (str) The body text of the message to send.  Use body text from a **file** by setting body=file.read().
* **attachments**: (str or list).  Single or list of absolute filepaths, relative filepaths if script is run in same directory as filepath, i.e. '/user/home/me/file1.txt', or ['./file1.txt', 'file2.txt']
* **profile**: (str) profile name to configure or use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
* **save**: (bool) save profile by name for later use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)

## Usage
After instantiating an Email object, using the API above, the following two methods can be used to send the message:
* **send()**: sends the message **synchronously**.
* **send_async()**: sends the message **asynchronously**.

## Reuse
The Email object can be used multiple times to send discrete emails, just modify any of the attributes and resend, for example:
```
>>> from messages import Email
>>> e = Email(from_='me@here.com', to='you@there.com', 
              subject='Message 1', profile=mySavedConfig)
>>> e.send_async()
>>>
>>> e.subject = 'Message 2'             # reusing the same Email instance
>>> e.to = 'someoneElse@there.com'
>>> e.send_async()
```

## Email Service Compatibility
Some email services won't let python send emails right out of the box unless you first modify some settings.  For examples, **gmail** requires one to allow [less secure apps](https://myaccount.google.com/lesssecureapps) to function.
