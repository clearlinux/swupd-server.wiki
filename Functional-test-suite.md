swupd-server has a functional test suite that is enabled by default. The configure flag `--disable-tests` passed at build time prevents the test suite from running.

To run the test suite:

```
$ make check
```

**Note:** The test suite calls `sudo` as required, so having root privilege with sudo is also a prerequisite.