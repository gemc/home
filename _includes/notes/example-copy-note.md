**Upcoming with the next release:** `gemc-example` copies an example from your GEMC installation into
the current directory and refuses to overwrite an existing destination. Use `gemc-example --list` to
see the available examples.

For earlier releases, replace the `gemc-example` line below with
`cp -r "$GEMC_HOME/examples/{{ include.example }}" .`.
