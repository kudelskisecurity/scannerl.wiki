# Implement an output module

WIP

# Overwrite socket argument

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
* for SSL these additional options are available:
  * `{sslcheck, true}`: check the certificate validity
  * `{sslcheck, full}`: the above plus the domain check
  * `{sslcheck, false}`: disable ssl checking
  * `{sni, disable}`: disable SNI
  * `{sni, enable}`: enable SNI

see also the header on the SSL fsm for more info.