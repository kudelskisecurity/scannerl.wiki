Content:

* [Implement a fingerprinting module](implement-a-fingerprinting-module)
* [Certificate check and SNI](certificate-check-and-sni)
* [Overwrite socket arguments](overwrite-socket-arguments)

# Implement a fingerprinting module

All fingerprinting modules are based on the [fp_module](https://github.com/kudelskisecurity/scannerl/blob/master/src/fpmodules/fp_module.erl) behavior. Therefore any fingerprinting module must implement the following functions:

* `get_default_args/0`: is called by the broker to retrieve the different arguments of the module in the form of a [args](https://github.com/kudelskisecurity/scannerl/blob/master/src/includes/args.hrl) record. Especially the following elements should be provided:
  * `module`: name of the module
  * `type`: type of the module (`tcp`, `udp` or `ssl`)
  * `port`: the port (can be overwritten with the `-p` switch)
  * `timeout`: the timeout in milli-seconds (can be overwritten with the `-t` switch)
  * `maxpkt`: max number of packets to handle (can be overwritten with the `-j` switch)
  * `fsmopts` for an *ssl* module: provides the option to the socket, especially related to *sslcheck* and *sni*
* `get_description/0`: is called when the -l switch is provided to show a short description of the modules.
* `get_arguments/0`: is called when the -l switch is provided to get the arguments.
* `callback_next_step/1`: is explained below 

Skeletons are available in [this folder](https://github.com/kudelskisecurity/scannerl/tree/master/skeletons) to get started.

# Certificate check and SNI

For modules of type *ssl*, the following additional options are available:

* `{sslcheck, true}`: check the certificate validity
* `{sslcheck, full}`: the above plus the domain check
* `{sslcheck, false}`: disable ssl checking
* `{sni, disable}`: disable SNI
* `{sni, enable}`: enable SNI

These can be provided through the `get_default_args` function in the `fsmopts` fields, for example:
```
...
-define(SSLOPTS, [{sslcheck,false}, {sni,retry}]).
...
get_default_args() ->
  #args{module=?MODULE, type=?TYPE, port=?PORT,
    timeout=?TIMEOUT, maxpkt=?MAXPKT, fsmopts=?SSLOPTS}.
...
```

# Overwrite socket arguments

It might be useful sometimes to be able to overwrite the socket argument used by scannerl to communicate with remote hosts. This can be done using the `-K` switch from the command line. `-K` expects a comma separated list of element in one of the below format
* `key:value`
* `key`

The provided arguments will complete (or replace if it exists) the arguments provided to the socket.

This is especially useful for the ssl fsm, to have a different behavior with *sslcheck* or *sni*.

Let for example take an SSL related module that have the following option: `-define(SSLOPTS, [{sslcheck,false}])..`. You might want however to activate *sslcheck* and make sure the SNI extensions is provided.

You would thus call scannerl with `-K sslcheck:full,sni:enable`.

Here are the lists of options:

* TCP see sockopt: http://erlang.org/doc/man/gen_tcp.html#type-option_name
* UDP see sockopt: http://erlang.org/doc/man/gen_udp.html#type-option_name
* SSL see ssl_option: http://erlang.org/doc/man/ssl.html
* for SSL these additional options are available, see above [Certificate check and SNI](certificate-check-and-sni)