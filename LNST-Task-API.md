Allows you to drive the **test execution** from a python script with the
ability to access all of the LNST infrastructure - machine properties, command
execution, template functions, background execution. Besides the LNST
infrastructure you can benefit from the Python language facilities as loops,
conditional executions and whatever Python provides in it's library.

Note that the **machine requirements** description still needs to be provided
as an XML code in the recipe.

## 1. Usage in LNST recipe

Let's assume that your Python program you're using for the task execution is
called **task_check_ping.py** and in your current directory there's a recipe
**my_recipe.xml**:

```shell
$ ls .
my_recipe.xml
task_check_ping.py
```

To include the python script in your recipe use following code:

```xml
<lnstrecipe>
    <network>
        <host id="1">
            <interfaces>
                <eth label="ttnet" id="testiface">
                    <addresses>
                        <address value="192.168.100.240/24"/>
                    </addresses>
                </eth>
            </interfaces>
        </host>
        <host id="2">
            <interfaces>
                <eth label="ttnet" id="testiface">
                    <addresses>
                        <address value="192.168.100.215/24"/>
                    </addresses>
                </eth>
            </interfaces>
        </host>
    </machines>

    <!-- This is it! -->
    <task python="task_check_ping.py"/>
</lnstrecipe>
```

> NOTE: The python task pathnames are relative to the pathname of recipe that
> calls them

### 1.1 Content of the task_check_ping.py

```python
    # Mandatory import, the ctl handle contains the API
    from lnst.Controller.Task import ctl

    # Get handles for the machines
    m1 = ctl.get_host("1")
    m2 = ctl.get_host("2")

    # Set a config option (persistent=True)
    m1.config("/proc/sys/net/ipv4/conf/all/forwarding", "0", True)

    # run a shell command
    m2_if = m2.get_interface("testiface")
    devname = m2_if.get_devname()
    m1.run("echo %s" % devname, timeout=30)

    # prepare a module for execution
    ping_mod = ctl.get_module("IcmpPing", options={
                                  "addr": m2_if.get_ip(0),
                                  "count": 40,
                                  "interval": 0.2,
                                  "limit_rate": 95})

    # run the module twice on machine one
    ping_test = m1.run(ping_mod, timeout=30)
    ping_test = m1.run(ping_mod, bg=True, timeout=30)

    # make the controller wait
    ctl.wait(5)

    # interrupt the process
    ping_test.intr()
```

As you can see all that you need to do to access the LNST API is simply
importing the Controller handle

```python
   from lnst.Controller.Task import ctl
```

Let's have a closer look on the API itself.

## 2. Controller API

The controller handle provides following methods

<table>
  <tr><td rowspan="10"><strong>ControllerAPI</strong></td></tr>
  <tr>
      <td><code>get_host(self, host_id)</code>
      <td>to get a <a href="#host-api">HostAPI handle</a> for the machine from the recipe spec with a specific id</td>
  </tr>
  <tr>
      <td><code>get_hosts(self)</code>
      <td>returns a dictionary that maps host_ids to HostAPI objects</td>
  </tr>
  <tr>
      <td><code>get_module(self, name, options)</code>
      <td>to get a <a href="#module-api">test module API handle</a>
  </tr>
  <tr>
      <td><code>wait(self, seconds)</code>
      <td>to make controller wait for a specific amount of seconds
  </tr>
  <tr>
      <td><code>get_alias(self, alias)</code>
      <td>gets the value of a previously defined alias
  </tr>
  <tr>
      <td><code>get_aliases(self)</code>
      <td>returns a dictionary of all the defined aliases
  </tr>
  <tr>
      <td><code>connect_PerfRepo(self, mapping_file, url, username, password)</code>
      <td>connects to a PerfRepo instance, returns a PerfRepoAPI object
  </tr>
  <tr>
      <td><code>get_configuration(self)</code>
      <td>returns the configuration parsed from the recipe file
  </tr>
  <tr>
      <td><code>get_mapping(self)</code>
      <td>returns the mapping of the recipe configuration to pool machines
  </tr>
</table>

The `get_host()` method returns a handle that is needed when you want to access
the information about the interfaces or run a command on the machine. See the
[Host API](#host-api) for details on how to do that or look at the examples
below.

The `get_hosts()` method returns a dictionary that maps host_ids of all
configured hosts to a HostAPI object.

The `get_module()` simply returns the Test Module handle that can be run on a
test machine. This method takes an optional **options** dictionary to
initialize the Test Module.

The `wait()` method is an equivalent for the `<ctl_wait>` tag in the recipe
xml. It takes one parameter **seconds** and it's value tells the controller how
long it should wait before it continues in the task execution.

The `get_alias()` method can be used to access aliases defined in the highest
namespace of the recipe -- `<lnstrecipe>`.

The `connect_PerfRepo()` method is used to get an API object used to
communicate with a PerfRepo instance. The first call will create the
connection, consecutive calls will only return the already existing connection,
if you want to connect to multiple PerfRepo instances you can create a new
PerfRepoAPI object manually. Parameter `mapping_file` specifies a filepath to
read PerfRepo mapping data from, it can be a relative or absolute path to a
locally stored file or an http url to a remotely stored file. Parameters `url`,
`username`, `password` are optional and when not set the method will read them
from your configuration file.

The `get_configuration()` and `get_mapping()` methods are mostly helper
functions used when preparing data to send to PerfRepo, but since they could be
useful on they're own they were made public.

#### Examples

##### Controller API's `get_host()` example

```python
   m1 = ctl.get_host("1")
   m2 = ctl.get_host("2")

   m2_if = m2.get_interface("testiface")
   ifc_ip = m2_if.get_ip()
   ifc_hwaddr = m2_if.get_hwaddr()

   m1.run("ping -c 5 " + ifc_ip)
   m1.run("arp -n | grep -i " + ifc_hwaddr)
```

##### Controller API's `get_module()` example

Following example shows the IcmpPing module initialization and it's execution on the test machine.

```python
   m1 = ctl.get_host("1")
   m2 = ctl.get_host("2")

   m2_if = m2.get_interface("testiface")
   ping_module = ctl.get_module("IcmpPing", options={
                                  "addr": m2_if.get_ip(0),
                                  "count": 40,
                                  "interval": 0.2,
                                  "limit_rate": 95})
   m1.run(ping_module)
```

##### Controller API's `wait()` example
```python
   logging.info("I'll wait for 10 seconds")
   ctl.wait(10)
   logging.info("Task execution continues ...")
```

##### Controller API's `get_alias()` example
```python
   my_value = ctl.get_alias("my_alias")
```
Will return the value of *my_alias* defined like this:
```xml
<lnstrecipe>
    <define>
        <alias name="my_alias" value="my_value"/>
    </define>
    ...
</lnstrecipe>
```

## 3. Host API<a name="host-api"></a>

Host API provides following methods

<table>
  <tr>
      <td rowspan="10"><strong>HostAPI</strong>
  </tr>
  <tr>
      <td><code>config(self, option, value, persistent=False, netns=None)</code>
      <td>to configure values under /proc or /sys directories
  </tr>
  <tr>
      <td><code>run(self, what, **kwargs)</code>
      <td>to run commands or test modules on the test machines
  </tr>
  <tr>
      <td><code>get_interface(self, interface_id)</code>
      <td>returns an InterfaceAPI object that can be used to access the specified interface
  </tr>
  <tr>
      <td><code>get_interfaces(self)</code>
      <td>returns a dictionary mapping interface_id to InterfaceAPI objects of all configured interfaces on the host
  </tr>
  <tr>
      <td><code>sync_resources(self, modules=[], tools=[])</code>
      <td>to manually synchronize resources to the test machine
  </tr>
  <tr>
      <td><code>create_bond(self, if_id=None, netns=None, ip=None, options=None, slaves=None)</code><br/>
          <code>create_bridge(self, if_id=None, netns=None, ip=None, options=None, slaves=None)</code><br/>
          <code>create_team(self, config=None, if_id=None, netns=None, ip=None, slaves=None)</code><br/>
          <code>create_vlan(self, realdev_iface, vlan_tci, if_id=None, netns=None, ip=None)</code><br/>
          <code>create_vxlan(self, vxlan_id, realdev_iface=None, group_ip=None, remote_ip=None, if_id=None, netns=None, ip=None, options={})</code>
      <td>allow you to create new soft interfaces during test execution. The
      parameters are the equivalent of how you'd define a bond or bridge
      interface in the XML part of the recipe.
  </tr>
  <tr>
      <td><code>enable_service(self, service)</code><br/>
      <td>Starts the specified system service. Uses either the <code>systemctl {start, stop} {service}</code>
      or the <code>service {service} {start, stop}</code> call.
  </tr>
  <tr>
      <td><code>disable_service(self, service)</code><br/>
      <td>Stops the specified system service.
  </tr>
  <tr>
      <td><code>get_num_cpus(self)</code><br/>
      <td>Returns the number of CPUs on the host.
  </tr>
</table>

The `config()` is the equivalent of the
[`<config>`](https://github.com/jpirko/lnst/wiki/Recipe-XML-Format#wiki-config)
command used in the recipe xml. It takes optional parameters, the **option**
defining the path to the file under /proc or /sys directory, the **value**
containing the value to set the **option** to and **persistent** flag to make
the value persistent between individual tasks. The optional **netns** parameter
controls which network namespace should be configured.

The `run()` is the equivalent of the
[`<run>`](https://github.com/jpirko/lnst/wiki/Recipe-XML-Format#wiki-run)
command used in the recipe xml. The parameter **what** is used to pass either
Test Module handle obtained thorugh the Host API's `get_module()` method or
string containing a command to be run on the command line. This method takes
following keyword arguments that modify its behaviour. For the usage see the
examples section below.

<table>
  <tr><td rowspan="6"><strong><code>run()</code></strong><td colspan="3" align="center"><strong>**kwargs</strong></tr>
  <tr><td><strong>bg</strong><td>boolean<td>if set to True the command will be run in background</tr>
  <tr><td><strong>expect</strong><td>["pass"|"fail"]<td>if set to "fail" the command is expected to fail - in other words if it succeeds this is considered as the testcase failed </tr>
  <tr><td><strong>timeout</strong><td>integer<td>time limit in seconds</tr>
  <tr><td><strong>tool</strong><td>string<td>run from a tool (the same as <a href="https://github.com/jpirko/lnst/wiki/Recipe-XML-Format#wiki-run"><strong>from</strong></a> in recipe xml)</tr>
  <tr><td><strong>netns</strong><td>string<td>run the command in a specified network namespace</tr>
</table>

The last method `sync_resources()` can be used when the controller is run with
the option -r (--reduce-sync) is enabled. In this case the controller will skip
resource synchronization for the specific python task and instead the user is
expected to manually synchronize required resources by calling this method.

#### Examples

##### Host API's `config()` example

```python
    m1 = ctl.get_host("1")

    m1.config("/proc/sys/net/ipv4/conf/all/forwarding", "0", True)
```

##### Host API's `run()` examples

First example shows how to run the **netcat** tool on a test machine's command
line.

```python
    m1 = ctl.get_host("1")

    m1_if = m1.get_interface("testiface")
    ifc_ipaddr = m1_if.get_ip()
    m1.run("nc -l %s" % ifc_ipaddr)
```

As you could note the example above is not very useful since it would block the
task execution so the following example modifies it a bit so the program is run
in the background.

```python
    m1 = ctl.get_host("1")

    m1_if = m1.get_interface("testiface")
    ifc_ipaddr = m1_if.get_ip()
    nc_cmd = m1.run("nc -l %s" % ifc_ipaddr, bg=True)

    ctl.wait(30)

    nc_cmd.kill()
```

Still not very useful, right? So, next example further extends the previous
example and shows how to run a Test Module from the LNST Test Module library, in
this example it is NetCat module as the client counterpart wrapper to the
**netcat** tool

```python
    m1 = ctl.get_host("1")
    m2 = ctl.get_host("2")

    listen_port = 1234

    m1_if = m1.get_interface("testiface")
    ifc_ipaddr = m1_if.get_ip()
    nc_cmd = m1.run("nc -l %s %s" % (ifc_ipaddr, listen_port), bg=True)

    nc_module = ctl.get_module("NetCat", options={
                                   "addr": ifc_ipaddr,
                                   "port": listen_port,
                                   "duration": 30})
    m2.run(nc_module)

    nc_cmd.wait()
```

The last example shows how to run [3rd party
tools](Using-Third-party-Test-Tools-with-LNST). We'll be using the **tcp_conn**
tool packaged within LNST.

```python
    m1 = ctl.get_host("1")
    m2 = ctl.get_host("2")

    port_range="10000-10050"

    m2_if = m2.get_interface("testiface")
    ifc_addr = m2_if.get_ip()

    # running the 3rd party tool
    server = m2.run("./tcp_listen -p %s -a %s -c" % (port_range, ifc_addr), tool="tcp_conn", bg=True)
    client = m1.run("./tcp_connect -p %s -a %s -c" % (port_range, ifc_addr), tool="tcp_conn")

    # wait one minute and interrupt the tcp_conn tools
    ctl.wait(60)
    client.intr()
    server.intr()
```

##### Host API's `sync_resources()` example

This example demonstrates `sync_resources()` method used to synchronize the
**IcmpPing** and **multicast** resources with the slave machine with id **1**.

```python
    m1 = ctl.get_host("1")
    m1.sync_resources(modules=["IcmpPing"], tools=["multicast"])
```

## 4. Module API<a name="module-api"/>

Module API is an API class representing a module, other than that it doesn't do
much, it's just a convenient way to store the module name and module options.
Instance of this class is passed as a parameter to `run()` method from the
[HostAPI](#host-api), it can be used more than once and provides following
methods.

<table>
  <tr><td rowspan="5"><strong>ModuleAPI</strong></tr>
  <tr><td><code>get_options(self)</code><td>returns key-value list of the module options</tr>
  <tr><td><code>set_options(self, options)</code><td>appends the options to the module options, this will not overwrite already set options</tr>
  <tr><td><code>update_options(self, options)</code><td>updates the options of the module, this will overwrite matching options</tr>
  <tr><td><code>unset_option(self, option_name)</code><td>removes the option_name from the module options</tr>
</table>

## 5. Process API<a name="process-api"/>

ProcessAPI provides following methods for handling executed commands on the test
machines

<table>
  <tr><td rowspan="7"><strong>ProcessAPI</strong></tr>
  <tr><td><code>passed(self)</code><td>returns a boolean result of the process</tr>
  <tr><td><code>get_result(self)</code><td>returns the whole command result</tr>
  <tr><td><code>out(self)</code><td>returns the stdout of the command</tr>
  <tr><td><code>wait(self)</code><td>blocking wait until the command returns</tr>
  <tr><td><code>intr(self)</code><td>interrupt the command sending SIG_INT signal</tr>
  <tr><td><code>kill(self)</code><td>kill the command sending SIG_KILL signal</tr>
</table>

Methods `wait()`, `intr()` and `kill()` are used when a user runs any command or
test module in the background.

Keep in mind that after issuing the `kill()` method the command results are
disposed since it's considered an intentional termination of the process. That
also means that LNST sets command's result as **passed**.

##### Process API's `wait()` example

```python
    m1 = ctl.get_host("1")
    m2 = ctl.get_host("2")

    listen_port = 1234

    m1_if = m1.get_interface("testiface")
    ifc_ipaddr = m1_if.get_ip()
    nc_cmd = m1.run("nc -l %s %s" % (ifc_ipaddr, listen_port), bg=True)

    nc_module = ctl.get_module("NetCat", options={
                                   "addr": ifc_ipaddr,
                                   "port": listen_port,
                                   "duration": 30})
    m2.run(nc_module)

    nc_cmd.wait()
```

##### Process API's `intr()` example

```python
    m1 = ctl.get_host("1")
    m2 = ctl.get_host("2")

    port_range="10000-10050"

    m2_if = m2.get_interface("testiface")
    ifc_addr = m2_if.get_ip()

    # running the 3rd party tool
    server = m2.run("./tcp_listen -p %s -a %s -c" % (port_range, ifc_addr), tool="tcp_conn", bg=True)
    client = m1.run("./tcp_connect -p %s -a %s -c" % (port_range, ifc_addr), tool="tcp_conn")

    # wait one minute and interrupt the tcp_conn tools
    ctl.wait(60)
    client.intr()
    server.intr()
```

##### Process API's `kill()` example

Following example shows the usage of the `kill()` method. This example will
start **stress** program in the background, keeps it running for one minute and
finally kills the **stress** program.

```python
    m1 = ctl.get_host("1")

    stress_bg = m1.run("stress -m 20 -c 4", bg=True)
    ctl.wait(60)
    stress_bg.kill()
```

## 6. Interface API<a name="interface-api"/>

InterfaceAPI instances provide an interface to access interface attributes such
as hardware address or ip addresses. The class supports the following methods:

<table>
  <tr>
    <td rowspan="46"><strong>InterfaceAPI</strong>
  </tr>
  <tr>
    <td><code>get_id(self)</code>
    <td>returns the id of the interface that was used in the recipe
  </tr>
  <tr>
    <td><code>get_type(self)</code>
    <td>returns the type of the interface
  </tr>
  <tr>
    <td><code>get_network(self)</code>
    <td>returns the network label that was used in the recipe
  </tr>
  <tr>
    <td><code>get_driver(self)</code>
    <td>returns the driver of the interface as returned by ethtool on the slave
  </tr>
  <tr>
    <td><code>get_devname(self)</code>
    <td>returns the device name of the interface
  </tr>
  <tr>
    <td><code>get_hwaddr(self)</code>
    <td>returns the hardware address of the interface
  </tr>
  <tr>
    <td><code>get_ip(self, ip_index)</code>
    <td>returns an ip address specified by it's index, the value is just the address, without the network mask
  </tr>
  <tr>
    <td><code>get_ips(self)</code>
    <td>returns a list of all ip addresses of the interface, values are tuples of the address and the network mask
  </tr>
  <tr>
    <td><code>get_prefix(self, ip_index)</code>
    <td>returns the network mask length of the ip address specified by the index
  </tr>
  <tr>
    <td><code>get_mtu(self)</code>
    <td>returns the MTU (Maximum Transmission Unit) value of the network device
  </tr>
  <tr>
    <td><code>set_mtu(self, mtu)</code>
    <td>configures the MTU (Maximum Transmission Unit) value of the network device
  </tr>
  <tr>
    <td><code>link_stats(self)</code>
    <td>returns the link statistics gathered on the slave by calling <code>ip -s link show</code>
  </tr>
  <tr>
    <td><code>set_link_up(self)</code>
    <td>sets the link of the interface up</tr>
  <tr>
    <td><code>set_link_down(self)</code>
    <td>sets the link of the interface down
  </tr>
  <tr>
    <td><code>get_host(self)</code>
    <td>returns a HostAPI reference to the Host of this interface
  </tr>
  <tr>
    <td><code>get_netns(self)</code>
    <td>returns the name of the network namespace as specified in the Recipe
  </tr>
  <tr>
    <td><code>reset(self, ip=None, netns=None)</code>
    <td>reconfigures the interface with new ip addresses and optionally moves
    it to a different network namespace
  </tr>
  <tr>
    <td><code>set_addresses(self, ips)</code>
    <td>reconfigures ip addresses of the interface
  </tr>

  <tr>
    <td><code>add_route(self, dest, ipv6 = False)</code>
    <td>adds a route for this interface
  </tr>

  <tr>
    <td><code>add_nhs_route(self, dest, nhs, ipv6 = False)</code>
    <td>adds a route for this interface with a list of next hops
  </tr>

  <tr>
    <td><code>del_route(self, dest, ipv6 = False)</code>
    <td>deletes a route
  </tr>

  <tr>
    <td><code>del_nhs_route(self, dest, nhs, ipv6 = False)</code>
    <td>deletes an nhs route
  </tr>

  <tr>
    <td><code>enable_multicast(self)</code>
    <td>adds a route for <code>224.0.0.0/4</code> to enable multicast on the
    interface
  </tr>

  <tr>
    <td><code>disable_multicast(self)</code>
    <td>removes the route for <code>224.0.0.0/4</code> to disable multicast on
    the interface
  </tr>

  <tr>
    <td><code>destroy(self)</code>
    <td>removes this software interface
  </tr>

  <tr>
    <td><code>add_br_vlan(_self, vlan_tci, pvid=False, untagged=False, self=False, master=False)</code>
    <td>calls a BridgeTool command to add a vlan.
  </tr>

  <tr>
    <td><code>del_br_vlan(_self, vlan_tci, pvid=False, untagged=False, self=False, master=False)</code>
    <td>calls a BridgeTool command to remove a vlan.
  </tr>

  <tr>
    <td><code>get_br_vlans(self)</code>
    <td>calls a BridgeTool command to list vlans.
  </tr>

  <tr>
    <td><code>add_br_fdb(_self, hwaddr, self=False, master=False, vlan_tci=None)</code>
    <td>calls a BridgeTool command to add an FDB entry.
  </tr>

  <tr>
    <td><code>del_br_fdb(_self, hwaddr, self=False, master=False, vlan_tci=None)</code>
    <td>calls a BridgeTool command to del an FDB entry.
  </tr>

  <tr>
    <td><code>get_br_fdbs(self)</code>
    <td>calls a BridgeTool command to list current FDB entries.
  </tr>

  <tr>
    <td><code>set_br_learning(_self, on=True, self=False, master=False)</code>
    <td>calls a BridgeTool command to enable learning
  </tr>

  <tr>
    <td><code>set_br_learning_sync(_self, on=True, self=False, master=False)</code>
    <td>calls a BridgeTool command to enable learning sync
  </tr>

  <tr>
    <td><code>set_br_flooding(_self, on=True, self=False, master=False)</code>
    <td>calls a BridgeTool command to enable flooding
  </tr>

  <tr>
    <td><code>set_br_state(_self, state, self=False, master=False)</code>
    <td>calls a BridgeTool command to set it's state
  </tr>

  <tr>
    <td><code>set_speed(self, speed)</code>
    <td>sets the interface speed using ethtool
  </tr>

  <tr>
    <td><code>set_autoneg(self)</code>
    <td>enables autonegotiation for the interface using ethtool
  </tr>

  <tr>
    <td><code>slave_add(self, slave_id)</code>
    <td>enslaves the specified interface
  </tr>

  <tr>
    <td><code>slave_del(self, slave_id)</code>
    <td>removes the specified slave
  </tr>

  <tr>
    <td><code>get_devlink_name(self)</code>
    <td>returns the devlink name of the Interface
  </tr>

  <tr>
    <td><code>get_devlink_port_name(self)</code>
    <td>returns the devlink port name of the Interface
  </tr>

  <tr>
    <td><code>get_ethtool_stats(self)</code>
    <td>returns interface statistics as reported by ethtool
  </tr>

  <tr>
    <td><code>enable_lldp(self)</code>
    <td>enables lldp on the interface using lldptool
  </tr>

  <tr>
    <td><code>set_pause_on(self)</code>
    <td>enables RX and TX pause for the interface, disables autonegotiation
  </tr>

  <tr>
    <td><code>set_pause_off(self)</code>
    <td>disables RX and TX pause for the interface, disables autonegotiation
  </tr>
</table>


##### Interface API's `get_devname()` example

Following example shows how to use `get_devname()` method and use the `config()`
method and device name to set it's forwarding state.

```python
    m1 = ctl.get_host("1")
    m1_if = m1.get_interface("testiface")
    devname = m1_if.get_devname()

    logging.info("enabling forwarding on interface %s" % devname)
    m1.config(option="/proc/sys/net/ipv4/conf/%s/forwarding" % devname, 1)
```

##### Interface API's `get_hwaddr()` example

In the following example `get_hwaddr()` method is used to check that hardware
address of the **testiface** gets into the arp cache.

```python
   m1 = ctl.get_host("1")
   m2 = ctl.get_host("2")

   m2_if = m2.get_interface("testiface")
   ifc_ip = m2_if.get_ip(0)
   ifc_hwaddr = m2_if.get_hwaddr()

   m1.run("ping -c 5 " + ifc_ip)
   m1.run("arp -n | grep -i " + ifc_hwaddr)
```

##### Interface API's `get_ip()` example

This example demonstrates `get_ip()` method used to get the IP address of
**testiface** interface and use it as the parameter to the **NetCat** program.

```python
    m1 = ctl.get_host("1")
    m1_if = m1.get_interface("testiface")

    ifc_ipaddr = m1_if.get_ip()
    m1.run("nc -l %s" % ifc_ipaddr)
```

##### Interface API's `get_prefix()` example

This example demonstrates `get_prefix()` method used to get the netmask part of
an address of **testiface** interface.

```python
    m1 = ctl.get_host("1")
    m1_if = m1.get_interface("testiface")

    ifc_addr = m1_if.get_ip(0) # you can omit the ip_index parameter in these methods, 0 is the default
    ifc_addr_netmask = m1_if.get_prefix(0)
    m1.run("ip route add %s/%s dev gre0" % (ifc_addr, ifc_addr_netmask))
```


## 7. PerfRepo<a name="perfrepo"/>

Recently we added support for talking to
[PerfRepo](https://github.com/PerfRepo/PerfRepo) instances that can be used for
storing results of performance tests. We use PerfRepo to store results reported
by the [[Netperf|Netperf]] test module. This section describes how we do this
and how it works.

### Prepare PerfRepo

To write a working task that talks to PerfRepo you first need to do some
preparation on the PerfRepo side. All results (in PerfRepo called
"TestExecutions") are bound to a "Test" therefore if you want to save a
TestExecution you need to reference an existing Test object. You can easily
create one through the web UI so that shouldn't be a problem. You also need to
define "Metrics" for the Test. Here we define a simple convention:
* for each value we want to store we created 4 metrics named: value_name,
    value_name_min, value_name_max, value_name_deviation
* each TestExecution you save needs to define all the Metrics of the Test it is
    associated with

PerfRepo is capable of more complex workflows, but for now we want to keep it
simple while we figure out the details.

Next we also have basic support for comparing results against baselines.
Baselines in PerfRepo are bound to "Reports" so if you want to use this
functionality you will need to create a "Metric history report" and define a new
baseline. LNST will use the latest baseline defined for the comparison. LNST
automatically tags all the results it creates with a **hash** value created from
all the tags, parameters and parameter values that are part of the TestExecution
object. This can be used to identify results from the same setup which is
required for proper comparison of performance results.

Now that we have created the necessary object in PerfRepo we need to somehow
pass this information to LNST. To do this we use *mapping* files. These are
simple ``key = value`` mapping files that map a key that is used in the LNST
Task to an Id of a *Test* or *Report* object in PerfRepo. You write both into
the same file, for Test mappings you can choose any key that you like, for
Reports you need to use the hash value of a TestExecution object.

### PerfRepoAPI, PerfRepoResult and PerfRepoBaseline

Are the two classes you will be using. *PerfRepoAPI* is the API that simplifies
talking to PerfRepo and *PerfRepoResult* simplifies the creation of
TestExecution objects.

<table>
  <tr>
    <td rowspan="11"><strong>PerfRepoAPI</strong>
  </tr>
  <tr>
    <td><code>load_mapping(self, file_path)</code>
    <td>tries to load mapping information from the specified file
  </tr>
  <tr>
    <td><code>get_mapping(self)</code>
    <td>returns the currently loaded mapping
  </tr>
  <tr>
    <td><code>connected(self)</code>
    <td>returns True if a connection to PerfRepo was established
  </tr>
  <tr>
    <td><code>connect(self, url, username, password)</code>
    <td>connects to a PerfRepo instance
  </tr>
  <tr>
    <td><code>new_result(self, mapping_key, name, hash_ignore=[])</code>
    <td>creates a new PerfRepoResult object, <em>mapping_key</em> should map to
    a TestId or TestUid that identifies a Test object stored in PerfRepo,
    <em>name</em> is the name of a newly created TestExecution object and
    <em>hash_ignore</em> is a list of regular expressions defining which tags
    and parameters should be skipped during hash generation. The result is a
    PerfRepoResult object
  </tr>
  <tr>
    <td><code>save_result(self, result)</code>
    <td>creates a new TestExecution object in PerfRepo, <em>result</em> is a
    PerfRepoResult object
  </tr>
  <tr>
    <td><code>get_baseline(self, report_id)</code>
    <td>returns information about the newest baseline of the specified Report,
    returns a PerfRepoBaseline object
  </tr>
  <tr>
    <td><code>get_baseline_of_result(self, result)</code>
    <td>returns information about the newest baseline relevant for the given
    PerfRepoResult object. This automatically generates the hash of the result
    object and uses it as a key in the mapping file to search for a report_id
    after which it calls the <em>get_baseline</em> method
  </tr>
  <tr>
    <td><code>compare_to_baseline(self, result, report_id, metric_name)</code>
    <td>gets the newest baseline from the specified report and uses it to
    compare it to the given result, only the specified metric (with '_min', and
    '_max') is compared based on the metric type (less/higher is better),
    returns True if the result is better than the baseline.
  </tr>
  <tr>
    <td><code>compare_testExecutions(self, firs, second, metric_name)</code>
    <td>compares two TestExecution objects, this is a helper function used by
    "compare_to_baseline"
  </tr>
</table>

<table>
  <tr>
    <td rowspan="8"><strong>PerfRepoResult</strong>
  </tr>
  <tr>
    <td><code>add_value(self, val_name, value)</code>
    <td>adds a new value to the TestExecution being created, val_name specifies
    the Metric and value is a float number
  </tr>
  <tr>
    <td><code>set_configuration(self, configuration=None)</code>
    <td>when configuration is None, calls the HostAPI function
    get_configuration. The configuration dictionary is transformed into a list
    of (key, value) pairs where key is a dot separated string that describes the
    structure of the original dictionary. This method is called automatically
    during PerfRepoResult object initialization. This configuration is sent to
    PerfRepo as parameters of the TestExecution object and describes the
    measured result.
  </tr>
  <tr>
    <td><code>set_mapping(self, mapping=None)</code>
    <td>same as the previous method, but with recipe to pool match information.
    Also called automatically on object initialization.
  </tr>
  <tr>
    <td><code>set_tags, add_tags, set_tag, add_tag, set_parameter,
    set_parameters</code>
    <td>adds one or more tags or parameters
  </tr>
  <tr>
    <td><code>set_hash_ignore(self, hash_ignore)</code>
    <td>changes what tags and parameters should be ignored during hash
    generation
  </tr>
  <tr>
    <td><code>generate_hash(self, ignore=[])</code>
    <td>generates an sha1 hash of all the tags and parameters, excluding the
    ones that match at least one pattern from the specified hash ignore list
  </tr>
  <tr>
    <td><code>get_testExecution(self)</code>
    <td>returns the created TestExecution object, used by PerfRepoAPI when
    sending data to PerfRepo
  </tr>
</table>

<table>
  <tr>
    <td rowspan="3"><strong>PerfRepoBaseline</strong>
  </tr>
  <tr>
    <td><code>get_value(self, val_name)</code>
    <td>returns the value named <em>val_name</em> from the associated
    TestExecution object
  </tr>
  <tr>
    <td><code>get_texec(self)</code>
    <td>returns the associated TestExecution object
  </tr>
</table>

***Example of use***
```python
#run some tests and get a result

#first you connect to a PerfRepo instance
perf_api = ctl.connect_PerfRepo(hostname, username, password)

#you then create an object representing your new result, you need to
#specify the TestName (TestUid) that the result will be associated with
#and a name for this particular TestExecution
result = perf_api.new_result(test_mapping_key, test_run_name)

#you can now add the measure values
result.add_value(metric_name, performance_result)
#and set some tags
result.set_tags(list_of_string_tags)

#when you're finished you save_result sends the object to PerfRepo which
#stores it in the database
perf_api.save_result(result)

#finally you can compare your result against a baseline, baselines are
#associated with reports so you need to know it's id (user id's are not
#supported yet but I expect we will have that in the future)
perf_api.compare_to_baseline(result, report_id_with_a_baseline, metric_name)
```
