If you have set up your topology and configured all the slave machines, you can
finally proceed to running tests. This document will describe the process of
designing a test recipe. It is a practically oriented text with a lot of
examples; however it will not provide you with a full manual to the recipe XML
format employed by LNST. If you seek the complete format specs, please refer to
the [Recipe XML Reference](Recipe-XML-Format).

The process of recipe design in LNST breaks down into two parts: deciding what
**environment** will the test require and what **actions** will be necessary in
order to perform it. In fact, LNST recipes reflect this directly in their
structure. Each recipe has two sections represented by two tags. The
`<network>` tag contains the description of the test environment (network
topology and configuration of the machines) and one or more `<task>` tags that
represent the test cases (i.e. the actions performed during the test). Both of
them are discussed in the following sections:

```xml

<lnstrecipe>
    <network/>

    <task/>
    <task/>
    ...
</lnstrecipe>
```

We will be designing a simple example recipe in this guide to showcase the
discussed proposals. It will be just a ping test between two machines, but at
this point, it would be counterproductive to deal with too much complexity.

## 1. Specify the Test Environment (Hosts)
The very first thing for you to decide is what machines will your test require?
What will the topology look like? Do you have any requirements for the hardware
used? Do you want to run your test on a specific operating system? All these
requirements go to the first section of the recipe.

The requirements for the example test are the following:
 * The ping will be IPv4
 * Acceptable packet loss is 10%
 * The test must not run longer than 30 seconds
 * All the slave machines must run Fedora 18

These are pretty standard test requirements. There are no hardware limitations,
because ping works on almost anything (these days, you could ping a fridge if
you wanted to). There is, however, a requirement on the operating system,
because we want to test the networking stack of Fedora 18. We (sort of
arbitrarily) defined an acceptable packet loss of 10% just to showcase various
capabilities of LNST. Finally, the test execution time should not exceed 30
seconds. If the tests were run unattended in a batch, we want to prevent any
infinite loops and waits.

The test environment for each recipe is specified by an enumeration of hosts
that participate in the test within the `<network>` tag. Each host has its
unique `id` that is used for later reference to it. The tag must contain two
children, the `<params>` defining the requirements for the host and
`<interfaces>` defining the required interfaces and their configuration:

```xml

<network>
    <host id="sender">
        <params/>
        <interfaces/>
    </host>
    <host id="receiver">
        <params/>
        <interfaces/>
    </host>
</network>
```

### 1.1 Host Requirements
Now when we are clear on the requirements, we can proceed to write them down in
the language of LNST, which is XML. We will need exactly two hosts to ping from
one to another. Both of the hosts must be connected to one network segment so
they can reach one another. All this is specified within the `<host>` tag. Host
requirements are specified by the `<params>` and `<interfaces>` tags and can be
expressed as follows:

```xml

<params>
    <param name="os" name="Fedora18"/>
<!-- include following line when you need specific machine for the test
    <param name="hostname" name="testbox1.example.com"/>
-->
</params>

<interfaces>
    <eth id="nic-1" label="test-seg">
        <addresses>
            <address value="192.168.100.215/24"/>
        </addresses>
    </eth>
<!-- include following lines when specific NIC is needed
    <eth id="nic-2" label="test-seg">
        <params>
            <param name="hwaddr" value="00:de:ad:00:be:af"/>
        </params>
        <addresses>
            <address value="192.168.100.215/24"/>
        </addresses>
    </eth>
-->
</interfaces>
```

The first element, the `<params>` tag, is the place to specify any requirements
that are tied to the host. This might include **operating system** properties,
any **hardware** requirements, or even a specific **hostname** --- in case the
test requires only a unique machine to run. 

The second part of the requirements is focused on network interfaces. The
`<interfaces>` tag enumerates the network interfaces with their required
properties and configuration. In this case we need only one ethernet interface
- tag `<eth>`. It is possible to setup soft devices like bonding and vlans here
but we will keep it simple in this guide and you can learn about it more in
[Quick Guides](Quick-guides). 

The most important property of the ethernet interface type is the **label**
attribute, which specifies that interfaces with the same **label** can talk to
each other. In our test, we will need to specify the same label to both sides
of the ping test to make sure the interfaces can reach one another. Every
interface in the list must have an **id** attribute (unique within the
machine's scope) that will be used later on in the task to retrieve various
information about the interface. In addition, if a unique interface is required
for the test, you can add a **hwaddr** parameter to identify an interface by
its MAC address.

All network configuration is done within the respective interface tag, in our
case within the `<eth>` tag. In this specific case, the configuration will be
simple as it is simple IP address assignment, but LNST offers a wide range of
configuration options for other types of devices. For the full list of
supported configuration options, please refer to the advanced [Recipe XML
Reference](Recipe-XML-Format).

The requirements for the second machine will be exactly the same, because we
want two machines with Fedora 18, each with a single interface that is
connected to the same network segment. We will therefore not discuss them any
further.


### 1.2 Putting It All Together
We can now put together the requirements with the configuration and finalize
the first part of the recipe that is the list of machines that form the test
environment:

```xml

<network>
    <host id="sender">
        <params>
            <param name="os" value="Fedora18"/>
        </params>
        <interfaces>
            <eth id="nic-1" label="test-seg">
                <addresses>
                    <address value="192.168.100.215/24"/>
                </addresses>
            </eth>
        </interfaces>
    </host>
    <host id="receiver">
        <params>
            <param name="os" value="Fedora18"/>
        </params>
        <interfaces>
            <eth id="nic-1" label="test-seg">
                <addresses>
                    <address value="192.168.100.216/24"/>
                </addresses>
            </eth>
        </interfaces>
    </host>
</network>
```

## 2. Create a Test Case (Task)
As mentioned above, a test case in LNST is represented by the `<task>` tag. LNST
supports two different Task formats, the legacy XML format and the newer
(preferred) format of Python Tasks. In this section we'll show you an easy
example of a Python Task and explain how it works. The full documentation on the
LNST Python Task API is available [here](LNST-Task-API).

First of all Python Tasks are stored in their own file, separate from the recipe
xml and the `<task>` tag is used to reference this Task file, for example:
```xml
<task python="python_task.py"/>
```
For the rest of this wiki page we assume that we're working with a Python Task
file, named `python_task.py` and located in the same directory as the recipe
xml.

So without further ado, our simple Python task looks like this:
```python
# Mandatory import, the ctl handle contains the API
from lnst.Controller.Task import ctl

# Get handles for the machines
sender = ctl.get_host("sender")
receiver = ctl.get_host("receiver")

sender.sync_resources(modules=["IcmpPing"])

# run a shell command
receiver_if = receiver.get_interface("nic-1")

# make the controller wait
ctl.wait(5)

# prepare a module for execution
ping_mod = ctl.get_module("IcmpPing", options={
                              "addr": receiver_if.get_ip(0),
                              "count": 40,
                              "interval": 0.2,
                              "limit_rate": 95})

sender.run(ping_mod)
```

Over the course of the Task we use a couple of important objects:
* *ctl* is a global object referencing the Controller, you can use it to access
    other important objects or instructing the controller to wait.
* *sender* and *receiver* are objects referencing the hosts that were selected
    and configured based on the requirements specified in the recipe XML. These
    objects can be used to access the configuration of the hosts, run commands
    or adjust their configuration.
* *receiver_if* represents the *nic-1* interface of the *receiver* host. This
    object can be used to get configuration information about the interface.
* *ping_mod* is an object that handles the configuration of a TestModule. We can
    use it to run the test on a specific machine.

With this information we can see that the Python Task first initializes the
objects that we'll be needing for our test. Notice the *get_ip()* method call
when creating the pind_mod object, this returns the ip address configured on
the network interface. After that we make the controller wait for 5 seconds and
run a single IcmpPing test from the `sender` host to the `receiver` host.

## 3. Completing the recipe

The complete recipe contains both the environment specification and the task
reference wrapped inside a `<lnstrecipe>` tag. Additionally you can use several
tasks in a recipe if they all require the same environment specification. All of
these tasks will be then performed independently with LNST doing a clean-up of
the hosts to the original state after each task. A complete recipe that performs
our ping test would therefore look something like this:

```xml
<lnstrecipe>

    <network>
        <host id="sender">
            <params>
                <param name="os" value="Fedora18"/>
            </params>
            <interfaces>
                <eth id="nic-1" label="test-seg">
                    <addresses>
                        <address value="192.168.100.215/24"/>
                    </addresses>
                </eth>
            </interfaces>
        </host>
        <host id="receiver">
            <params>
                <param name="os" value="Fedora18"/>
            </params>
            <interfaces>
                <eth id="nic-1" label="test-seg">
                    <addresses>
                        <address value="192.168.100.216/24"/>
                    </addresses>
                </eth>
            </interfaces>
        </host>
    </network>

    <task python="python_task.py"/>
</lnstrecipe>
```
