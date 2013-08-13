**This page needs reviewing!**
***

## 1. Starting LNST slaves on test machines

You have to start the lnst-slave processes first on all machines that are defined in the recipe file by yourself. Let's assume there are 2 machines participating in the test.

**Note**: This does not apply if you installed LNST using the RPM package. In that case `lnst-slave` will be stared automatically by systemd!

On both of these machines you have to run following command:
```sh
$ ./lnst-slave [-d]
```

If anything goes wrong it is good practice to pass the debug option, **-d**, so that you get information about established xmlrpc connections from the controller, information about getting the network test interfaces ready, and possible problems during the setup.

After a successful startup you should get the following line on the output:
```sh
$ ./lnst-slave
21/11 15:46:23|       (127.0.0.1)     lnst-slave:0076| INFO: Started
```

## 2. Starting LNST controller

After that you need to start lnst-ctl on the controller to run the tests
in a recipe file:
```sh
$ ./lnst-ctl -c my_recipe.xml run
```

The **-c** option tells the controller to clean up the test machines before any network configuration, that means, for example, removal of the relevant kernel modules (bonding, bridge, 8021q, etc.).

## 3. Using LNST controller to configure interfaces only

You can also use LNST to do just the network configuration of the test machines. None of the tests inside your recipe file will be executed.

To do this pass **config_only** instead of the **run** argument to the lnst-ctl script.
```sh
$ ./lnst-ctl my_recipe.xml config_only
```

## 4. Checking the match for current recipe

Another way to invoke the controller is to check which machines from the user's slave pool would controller match based on provided recipe. The action target is **match_setup**.
```sh
$ ./lnst-ctl my_recipe.xml match_setup
```

## 4.1 Turning off connectivity check to test machines

By default, the controller omits all machines that are not reachable over the network during the process of matching the recipe to the user's slave pool. This behaviour can be turned off with option **--disable-pool-checks** (or short version **-o**) so the connectivity check is skipped and all machines are considered as available for the matching phase.

```sh
$ ./lnst-ctl --disable-pool-checks my_recipe.xml match_setup
```

or

```sh
$ ./lnst-ctl -o my_recipe.xml match_setup
```

## 6. Test results

LNST keeps all the logs that are created during test execution. You can find the main log directory in the location specified in your configuration file, by default this is **~/.lnst/logs**. In this directory the logs are organized in the following manner:

```
[<log_dir>/]                                      the main log directory

[<log_dir>/<timestamp>/]                          directory containing logs from one controller run
    debug
    info                                          summary logs from one controller run, contains PASS/FAIL results for all recipes

[<log_dir>/<timestamp>/<recipe>/]                 logs related to one specific recipe
    debug
    info                                          these files contain a union of all the slave and controller logs of this recipe

[<log_dir>/<timestamp>/<recipe>/<hostname>/]
    debug
    info                                          these files contain logs only from individual slave machines
```

We also store logs on slave machines so that in case something goes wrong there you can find at least some information on what happened. The default path for slave logs is **/var/log/lnst**. The structure is a little bit different since the slave runs as a daemon. It looks like this:

```
[<log_dir>/]                                      the main log directory

[<log_dir>/<timestamp>/]                          directory containing logs from one slave run
    debug
    info                                          information about the start of the slave application

[<log_dir>/<timestamp>_<recipe>/]                 logs related to one specific recipe, a new directory is created every time a new recipe is being run
    debug
    info                                          these files contain the logs of this recipe
```

The **debug** files contain more in-depth information about what is happening, which is useful when testing out new features or figuring out what is going wrong. The **info** files contain a "filtered" output containing only the most important information about the recipe execution.

For example, suppose that you ran a recipe called **recipe1.xml** that runs a test on two machines with IP addresses **192.168.122.109** and **192.168.122.30**. This is how the results from this recipe will be structured on the controller machine:
```
$ ls -R ~/.lnst/logs/
~/.lnst/logs/:
2013-01-10_10:40:23

~/.lnst/logs/2013-01-10_10:40:23:
debug  info  recipe1

~/.lnst/logs/2013-01-10_10:40:23/recipe1:
192.168.122.109  192.168.122.30  debug  info

~/.lnst/logs/2013-01-10_10:40:23/recipe1/192.168.122.109:
debug  info

~/.lnst/logs/2013-01-10_10:40:23/recipe1/192.168.122.30:
debug  info
```

While on the slave machines the hierarchy will look something like this:
```
$ ls -R /var/log/lnst/
/var/log/lnst/:
2013-01-10_10:40:09  2013-01-10_10:40:22_recipe1

/var/log/lnst/2013-01-10_10:40:09:
debug  info

/var/log/lnst/2013-01-10_10:40:22_recipe1:
debug  info
```
