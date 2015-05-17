For a general overview of how you can use the `googleanalytics` command-line interface or Python package, take a look at the README. For detailed reference documentation about all functionality of the Python package, you've come to the right place.

Convenience functions for authenticating with Google
and asking for authorization with Google, with 
`authenticate` at its core.

`authenticate` will do what it says on the tin, but unlike 
the basic `googleanalytics.oauth.authenticate`, it also tries 
to get existing credentials from the keyring, from environment
variables, it prompts for information when required and so on.








