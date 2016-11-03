## 1. Basic description

This test module provides you with an easy way to use the **netperf** utility
with LNST. It is **required** that machines where this module will be run have
this utility installed. The netperf utility is used to measure the network
performance between two separate machines. This test therefore requires the use
of at least two machines, and to use it properly you will need to run two
commands.

The purpose of this test module is quite obvious - measuring the network
performance.

## 2. Options

This test module accepts these options:

<table>
    <tr>
        <td><code>role</code>
        <td>mandatory
        <td>accepted values are: <strong>client</strong> or
        <strong>server</strong>. This option determines the role of the slave
        machine this test is being run on.
    </tr>
    <tr>
        <td><code>duration</code>
        <td>optional
        <td> in seconds, specifies how long will the test be running. By
        default it is set to 10 seconds for the client, and unlimited for the
        server.
    </tr>
    <tr>
        <td><code>threshold</code>
        <td>optional
        <td>in <strong>[kMGT]bits/sec</strong> or
        <strong>[kMGT]bytes/sec</strong> or <strong>trans/sec</strong> ( e.g.
        1.2 Mbits/sec or 1.2 Mbytes/sec) determines the lowest network
        performance throughput needed or transactions per second for the test
        to succeed. The default value is <strong>0 bits/sec</strong>.
    </tr>
    <tr>
        <td><code>threshold_deviation</code>
        <td>optional
        <td>in <strong>[kMGT]bits/sec</strong> or
        <strong>[kMGT]bytes/sec</strong> or <strong>trans/sec</strong>  ( e.g.
        1.2 Mbits/sec or 1.2 Mbytes/sec) represents the deviation of the
        threshold, this is so that we can compare results against baselines
        with intervals.
    </tr>
    <tr>
        <td><code>max_deviation</code>
        <td>optional
        <td>in absolute or relative (in percent) units relevant for the
        executed test (e.g. 10% or 1000 kbits/sec - using the same format as
        threshold). If the measured results have a deviation greater than
        defined by this option the result is automatically marked as FAILed
        even though comparison against the threshold would pass.
    </tr>
    <tr>
        <td><code>netperf_opts</code>
        <td>optional
        <td>gives you the ability to provide any additional arguments that
        should be passed to the <strong>netperf</strong> or
        <strong>netserver</strong> command.
    </tr>
    <tr>
        <td><code>netperf_server</code>
        <td>mandatory for role=client
        <td>expects an IP address or the hostname of the machine where a
        <strong>netserver</strong> command is running.
    </tr>
    <tr>
        <td><code>bind</code>
        <td>optional
        <td>represents the argument <strong>-L</strong>, of the
        <strong>netserver</strong> utility, that determines on which address
        will the server be listening for incoming connections. This option can
        only be used when <strong>role=server</strong>.
    </tr>
    <tr>
        <td><code>port</code>
        <td>optional
        <td>represents the argument <strong>-p</strong>, of the
        <strong>netserver</strong> or <strong>netperf</strong> utility, that
        determines on which port will the server be listening or client
        connecting to.
    </tr>
    <tr>
        <td><code>testname</code>
        <td>optional
        <td>represents the argument <strong>-t</strong> of the
        <strong>netperf</strong> utility. Determines what test will be executed.
        The default value is <strong>TCP_STREAM</strong>. Supported tests are:
        <strong>TCP_STREAM</strong>, <strong>TCP_RR</strong>,
        <strong>UDP_STREAM</strong>, <strong>UDP_RR</strong>,
        <strong>SCTP_STREAM</strong>, <strong>SCTP_STREAM_MANY</strong>,
        <strong>SCTP_RR</strong>
    </tr>
    <tr>
        <td><code>testoptions</code>
        <td>optional
        <td>that specifies any test options for the test, e.g. message size. Anything
        that is specified after '--' in netperf command.
    </tr>
    <tr>
        <td><code>confidence</code>
        <td>optional
        <td>represents the argument <strong>-I</strong> of the netperf utility.
        Tells Netperf to try and reach the specified confidence.
    </tr>
    <tr>
        <td><code>cpu_util</code>
        <td>optional
        <td>allowed values are: <strong>local</strong>, <strong>remote</strong>,
        <strong>both</strong>. Adds the arguments <strong>-c</strong> and
        <strong>-C</strong> to the client command. <strong>local</strong> adds
        <strong>-c</strong>, <strong>remote</strong> adds <strong>-C</strong>
        and <strong>both</strong> adds both <strong>-c</strong> and
        <strong>-C</strong>. This will make Netperf measure CPU Utilization of
        the involved systems during the performance test.
    </tr>
    <tr>
        <td><code>num_parallell</code>
        <td>optional
        <td>controlls how many instances of the client should be run in
        parallel. The default value is <strong>1</strong>. This option
        automatically disables the use of <strong>confidence</strong> since it
        doesn't make sense and instead standard deviation is calculated
        manually. Also adds the argument <strong>"-s 1"</strong> to the client
        command to attempt some kind of simultaneous start of the clients.
    </tr>
    <tr>
        <td><code>runs</code>
        <td>optional
        <td>controlls how many consecutive client runs should the module run.
        When confidence is used it sets the -i argument. Otherwise it does the
        runs manually and calculates standard deviation on its own.
    </tr>
    <tr>
        <td><code>msg_size</code>
        <td>optional
        <td>accepts a single integer value, adds the <strong>-m %d</strong>
        argument to the netperf client.  command. This controls message size
        used by <strong>*_STREAM</strong> tests.
    </tr>
    <tr>
        <td><code>debug</code>
        <td>optional
        <td>accepts a single integer value. This adds a number of
        <strong>-d</strong> arguments to the netperf command, enabling
        different levels of dbug messages.
    </tr>
</table>

## 3. Usage Example

As was mentioned earlier, you will need two machines and run two Netperf tests
at the same time in order to use this module correctly. To clarify see the
following command sequence:

```xml
    <task>
        <run module="Netperf" host="testmachine2" bg_id="server">
            <options>
                <option name="role" value="server"/>
                <option name="bind" value="{ip(testmachine2, testifc2)}"/>
          </options>
        </run>
        <run module="Netperf" host="testmachine1">
            <options>
                <option name="role" value="client"/>
                <option name="netperf_server" value="{ip(testmachine2, testifc2)}"/>
            </options>
        </run>

        <kill host="testmachine2" bg_id="server"/>

    </task>
```

The first command will run the netperf utility in the role of the **server**,
we also need to specify that it should bind to our testing interface. Since we
want to run two commands at a time this command must be run as a background
command (attribute **bg_id**).

Next we run the second command this time on a different machine, in the role of
the **client**, and we direct him to where our server is listening.

To simplify the example we are not using any optional arguments but adding them
should be fairly easy.

And finally, since we created a background command we add a corresponding
**kill** command to clean-up.

## 4. Results

The command sequence, from the previous section, can be used in a full recipe
considering you modify the **id**s to match your environment specification.

A successful run of these commands will give you results similar to these:

```
2014-08-20 13:53:13        (localhost)     INFO: Executing command: [type(test), module(Netperf), host(testmachine2), bg_id(server)]
2014-08-20 13:53:13        (localhost)     INFO: Result: PASS
2014-08-20 13:53:13        (localhost)     INFO: Status message from slave: "Running in background."
2014-08-20 13:53:13        (localhost)     INFO: Executing command: [type(test), module(Netperf), host(testmachine1)]
2014-08-20 13:53:23        (localhost)     INFO: Result: PASS
2014-08-20 13:53:23        (localhost)     INFO: Result data:
2014-08-20 13:53:23        (localhost)     INFO:     msg:	Measured rate: 189.97 Mbits
2014-08-20 13:53:23        (localhost)     INFO: Executing command: [type(kill), host(testmachine2), bg_id(server)]
2014-08-20 13:53:23        (localhost)     INFO: Result: PASS
2014-08-20 13:53:23        (localhost)     INFO: Status message from slave: "Command killed."
2014-08-20 13:53:47     (testmachine1)     INFO: Restoring system configuration
2014-08-20 13:52:42     (testmachine2)     INFO: Restoring system configuration
2014-08-20 13:53:47     (testmachine1)     INFO: Killing all forked processes.
2014-08-20 13:53:47     (testmachine1)     INFO: Deactivating connection on device ens20
2014-08-20 13:53:47     (testmachine1)     INFO: Restoring system configuration
2014-08-20 13:52:42     (testmachine2)     INFO: Killing all forked processes.
2014-08-20 13:52:42     (testmachine2)     INFO: Deactivating connection on device ens9
2014-08-20 13:52:42     (testmachine2)     INFO: Restoring system configuration
2014-08-20 13:53:25        (localhost)     INFO: ============================ SUMMARY ============================
2014-08-20 13:53:25        (localhost)     INFO:  recipes/examples/quick_guides/netperf_wiki.xml             PASS
2014-08-20 13:53:25        (localhost)     INFO:      task: 1
2014-08-20 13:53:25        (localhost)     INFO:          host testmachine2: test     Netperf bg_id: server  PASS
2014-08-20 13:53:25        (localhost)     INFO:              message: Running in background.
2014-08-20 13:53:25        (localhost)     INFO:          host testmachine1: test     Netperf                PASS
2014-08-20 13:53:25        (localhost)     INFO:              msg:	Measured rate: 189.97 Mbits
2014-08-20 13:53:25        (localhost)     INFO:          host testmachine2: kill     id: server             PASS
2014-08-20 13:53:25        (localhost)     INFO:              message: Command killed.
2014-08-20 13:53:25        (localhost)     INFO: =================================================================
```
