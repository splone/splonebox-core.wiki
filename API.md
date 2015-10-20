The API is still in development. It is based on the msgpack rpc protocol. Currently we defined and implemented the following API calls:

# register

the register API call registers a plugin and its functions in the splonebox core

`[0, msgid, register, [[apikey, name, desc, author, license], [[[funcname, desc],[int, bool]],...]]]`

# run

`[0, msgid, run, [[apikey], funcname, [int, bool]]]`