Here you have a quick overview over bugs, and/or errors that might occur during setup.

This error:
```
TASK: [mailserver | Set postgres password] ************************************
failed: [**.**.**.**] => {"changed": true, "cmd": ["sudo", "-u", "postgres", "psql", "-d", "postgres", "-c", "ALTER USER postgres with  password '****';"], "delta": "0:00:00.082260", "end": "2014-01-26 14:41:42.101328", "item": "", "rc": 2, "start": "2014-01-26 14:41:42.019068"}
stderr: perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
    LANGUAGE = "en_US:en",
    LC_ALL = (unset),
    LC_CTYPE = "de_DE.UTF-8",
    LANG = "C"
    are supported and installed on your system.
perl: warning: Falling back to the standard locale ("C").
psql: could not connect to server: No such file or directory
    Is the server running locally and accepting
    connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?
```

means, that your `locales` are not configured properly.

To fix this (before running sovereign the first time), run this:

` dpkg-reconfigure locales`

and configure your locales according to your needs.

If you encountered this error and don't want to restart with a fresh install, do this:

`apt-get purge postgresql-9.1`

and then:

`apt-get install postgresql-9.1`

Now run sovereign again, it should work fine now :)

If your error isn't listed here already, just [open a new issue](https://github.com/al3x/sovereign/issues/new) and post your fix here (if you already have one).