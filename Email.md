The **email** module provides an easy and intuitive interface to construct and send **SMTP** based email messages.

## Email API
Email(**from_**=None, **to**=None, **server**=None, **port**=None,
      **auth**=None, **cc**=None, **bcc**=None, **subject**="", **body**="", 
      **attachments**=None, **profile**=None, **save**=False, **verbose**=False)

* **from_**: (str) The email address the message will originate from, i.e. 'me@here.com'.  **Required** if not pulling address from config file.  **Not required** if using saved address in config file.
* **to**: (str or list) [required unless 'cc' or 'bcc' param set] A single or list of email addresses as the primary recipients, i.e. 'you@there.com' or ['him@there.com', 'her@there.com']
* **server**: (str) The email server url, i.e. 'smtp.gmail.com'.  This may be left blank, as the **get_server** method does a guess at the server's name and port.  **Required** if not pulling server from config file.  **Not required** if using saved server in config file.
* **port**: (int) The email server url's listening port, i.e. 465.  This may be left blank, as the **get_server** method does a guess at the server's name and port.  **Required** if not pulling port from config file.  **Not required** if using saved port in config file.
* **auth**: (str) The **from_** email addresses password.  There is currently no support for two factor authentication.  When stored via the [configuration](https://github.com/trp07/messages/wiki/Configuration) feature, it is stored in the system's keyring backend -- not in a plaintext config file.  **Required** if not pulling password from config file.  **Not required** if using saved (encrypted) password in config file.
* **cc**: (str or list) [optional] A single or list of email addresses to carbon-copy.  See **to** for examples.
* **bcc**: (str or list) [optional] A single or list of email addresses to blind carbon-copy.  See **to** for examples.
* **subject**: (str) [optional] The email message subject line.
* **body**: (str) [optional] The body text of the message to send.  Use body text from a **file** by setting body=file.read().
* **attachments**: (str or list) [optional] Single or list of absolute filepaths, relative filepaths if script is run in same directory as filepath, i.e. '/user/home/me/file1.txt', or ['./file1.txt', 'file2.txt']
* **profile**: (str) [optional] profile name to configure or use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
* **save**: (bool) [optional] save profile by name for later use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
    * params saved: **from_**, **server**, **port**, **password** (via keyring).
* **verbose**: (bool) [optional] print verbose output.


## Usage
After instantiating an Email object, using the API above, the following two methods can be used to send the message:
* **send()**: sends the message **synchronously**.
* **send_async()**: sends the message **asynchronously**.

## Example

### Example _**before**_ Configuring/Saving a profile, see [Configure](https://github.com/trp07/messages/wiki/Configuration)
### Script/REPL
```python
>>> from messages import Email
>>> e = Email(from_='me@here.com',
              to='you@there.com',
              server='smtp.there.com',
              port=465,
              auth='P@ssw0rd',
              subject='Message 1', 
              body='This is an email message!',
              attachments=['./file1.txt', '~/home/usr/file2.pdf'],
              profile=myProfileName,
              save=True)
>>> e.send()          # send synchronously
>>> e.send_async()    # send asynchronously
Message sent...
```

### Example _**after**_ Configuring/Saving a profile, see [Configure](https://github.com/trp07/messages/wiki/Configuration)
### REPL
```python
>>> from messages import Email
>>> e = Email(from_='me@here.com',
              to='you@there.com',
              subject='Message 1', 
              body='This is an email message!',
              attachments=['./file1.txt', '~/home/usr/file2.pdf'],
              profile=myProfileName)
>>> e.send()          # send synchronously
>>> e.send_async()    # send asynchronously
Message sent...
```

### CLI
```shell
$ messages email -t you@there.com \
-m 'Hello,\n\tTry this new package called MESSAGES!' \
-a ./file.txt \
-a ~/Documents/file2.pdf \
-P myProfileName
Message sent...
```


## Recommended Use
If you intend to use this package to automate personal or work-related tasks, it might be best to create a separate email account you can dedicate just to your program/script automation.  At this moment, this package does not support security features like two-factor authentication (TFA).  As such, if that is a feature you normally have enabled on your personal email, then it's best to create a separate email account with TFA disabled.

## Email Service Compatibility
Some email services won't let python send emails right out of the box unless you first modify some settings.  

### Gmail
* Requires one to allow [less secure apps](https://myaccount.google.com/lesssecureapps) to function.
* You may also have to occasionally click an [unblock captcha](https://support.google.com/accounts/answer/6009563) to allow access through python.
