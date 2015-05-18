`python-google-analytics` comes with a command-line interface: the `googleanalytics` command. Use `--help` to find out more about how it works.

The command-line interface currently comes with four subcommands: 

* `authorize`: get a Google Analytics OAuth token, given a client id and secret (provided as arguments, or procured from the environment)
* `revoke`: revoke existing authentication, useful for debugging or when your existing tokens for some reason don't work anymore
* `properties`: explore your account
* `columns`: see what metrics, dimensions, segments et cetera are present

## auth

You may specify the `client_id` and `client_secret` on the commandline, optionally prefaced with a short and more easily-remembered name for this client.

If no `client_id` and `client_secret` are specified, these will be fetched from your environment variables or you will be prompted to enter them.

```shell
# look in environment variables, or prompt the user
googleanalytics authorize

# look in `GOOGLE_ANALYTICS_CLIENT_ID_DEBROUWERE` 
# and `GOOGLE_ANALYTICS_CLIENT_SECRET_DEBROUWERE`
# environment variables, and save credentials 
# under `debrouwere` in the keychain
googleanalytics authorize debrouwere

# specify client information on the command line
gash authorize debrouwere myid mysecret
```

## revoke

Revoke access to your account. You'll have to `authorize` again before `google-analytics` will be able to work with your data.

```shell
googleanalytics revoke debrouwere
```

## properties

```shell
# show all of your accounts
googleanalytics properties --identity debrouwere
# show all of the web properties for an account
googleanalytics properties debrouwere --identity debrouwere
# show all of the profiles for a web property
googleanalytics properties debrouwere http://debrouwere.org  --identity debrouwere
```

## columns

```shell
# show all of the columns (metrics and dimensions) for a profile
googleanalytics columns --identity debrouwere
# find all metrics and dimensions that have "queried" or "pageviews" in their name
googleanalytics columns queried --identity debrouwere
googleanalytics columns pageviews --identity debrouwere
```
