The newest Google Analytics API, v3, only supports authentication using OAuth2. It won't work with your account username and password. There's a few steps to get started.

## Register your project with Google

1. Go to https://console.developers.google.com/project and create a new project. Call it anything you like, e.g. "My Google Analytics Sandbox". This registers your application with Google.
2. Click on your project, go to `APIs & auth` and then `Permissions`. Enable the Analytics API for your project.
3. Go to `APIs & auth` and then `Credentials`.
4. On the credentials page, find your Client ID and Client Secret or generate new ones. If you need to generate new credentials, ask for offline use / use in an installed application.
5. Optionally, add these credentials to your environment variables, e.g. by adding `export GOOGLE_ANALYTICS_CLIENT_ID=...` (and so on) to your `~/.zshrc` or `~/.bashrc`

Now we're ready to authorize and authenticate.

On the command-line, type:

```shell
googleanalytics authorize --identity myproject
```

`google-analytics` will look through your environment variables and your operating system's keychain for existing credentials. If nothing's there, you will be prompted for a client id and client secret, and then asked to authorize the command-line interface to access to your analytics data.

Alternatively, in Python: 

```python
import googleanalytics as ga
accounts = ga.authenticate()
```

`accounts` is a list of user accounts that your credentials have given you access to.

If you already know which account, web property and profile you'd like to access, you can tell `ga.authenticate` to return the correct profile rather than a list of all accounts:

```python
import googleanalytics as ga
profile = ga.authenticate(
    account='debrouwere.org', 
    webproperty='http://debrouwere.org', 
    profile='debrouwere.org'
    )
report = profile.query('pageviews').range('2014-10-01', '2014-10-31').get()
print report['pageviews']
```

If you didn't add the client secrets to your environment variables, you can also just pass them directly from your code, though it's not always the safest option:

```python
import googleanalytics as ga
client = dict(
    client_id='myproj.apps.googleusercontent.com', 
    client_secret='mysecret'
)
accounts = ga.authenticate(**client)
```

## Service accounts

Our Python module also has experimental support for [service accounts](https://developers.google.com/identity/protocols/OAuth2ServiceAccount), but only for Python 3. First, you should install 
[PyCrypto](https://github.com/dlitz/pycrypto), e.g. using `pip3 install pycrypto`.

Instead of a client secret and client id, authenticate with a client email and private key (you can generate these credentials in the Developer Console).

```python
ga.authenticate(client_email=client_email, private_key=private_key)
```

## Storing credentials

If you'd like to store the OAuth2 tokens so you don't have to ask for permission every time you run your code, you absolutely can. On the command-line, this is the default behavior: once authenticated, we save your credentials. In Python, pass `save=True` and `interactive=True`: 

```python
import googleanalytics as ga
accounts = ga.authenticate(save=True, interactive=True)
```

If you'd prefer saving `client_id`, `client_secret` and `refresh_token` somewhere yourself,  that's possible too:

```python
import os
import json
import googleanalytics as ga
if os.exists('credentials.json'):
    credentials = json.parse(open('credentials.json'))
else:
    # authorize your code to access the Google Analytics API
    # (this will be interactive, as you'll need to confirm
    # in a browser window)
    credentials = ga.authorize()
    # turn the credentials object into a plain dictionary
    credentials = credentials.serialize()
    json.dump(credentials, open('credentials.json', 'w'))

ga.authenticate(**credentials)
```
