Scannerl has been designed and implemented with modularity in mind. It is easy to add new modules to it:

* **Fingerprinting module**: to query a specific protocol or service. As an example, the *fp_httpbg.erl* module allows to retrieve the server entry in the HTTP response.
* **Output module**: to output to a specific database/filesystem or output the result in a specific format. For example, the *out_file.erl* and *out_stdout.erl* modules allow respectively to output to a file or to stdout (default behavior if not specified).

To add new modules, simply follow the behavior (*fp_module.erl* for fingerprinting modules and *out_behavior.erl* for output module) and implement your modules. Push them to their respective folders and insert a entries in the `SLMODULES` list in the *scannerl.erl* file so that they get compiled. Scannerl needs to be re-built if new modules are being added.

Make sure new modules get listed (using the `-l` switch) and then use them with their respective switch (`-m` for fingerprinting module and `-o` for output modules).

For more information on how to implement your own module, see the following pages:

* [[Fingerprinting module]]
* [[Output module]]

Skeletons are available in the [skeletons](https://github.com/kudelskisecurity/scannerl/tree/master/skeletons) directory.