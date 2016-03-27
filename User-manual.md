# The configuration file format

All configuation file (`boxrc`) options are written on a single line. Every option is represented as _option name_ and _value_. If the line starts with a _#_ character it is treated as a comment. All options are case-insensitive.

# General options

## ApiTransportListen _host[:port]_
Start listening for incoming connections on a tcp stream through this _host[:port]_. You cannot set both ApiTransportListen and ApiNamedPipeListen.

## ApiNamedPipeListen _filename_
Start listening for incoming connections on a named pipe configured in location _filename_. You cannot set both ApiTransportListen and ApiNamedPipeListen.

## RedisDatabaseListen _host[:port]_
Connect to redis database through this _host[:port]_.

## RedisDatabaseAuth _string_
Authenticate against redis db with passwort _string_.

## ContactInfo _email_address_
Administrative contact information.
