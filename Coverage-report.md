To create a code coverage report for swupd-server, build with:

```
$ ./configure --enable-coverage
```

Then run:

```
$ make check
$ make coverage
```

The coverage report is output to the `coverage/index.html` file, viewable in any web browser.