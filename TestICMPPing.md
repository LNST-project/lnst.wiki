## 1. Basic description

This test module implements a simple ping test and it provides a basic interface to the **ping** application much like the **TestIcmp6Ping** module. The test module translates provided options and their values into the corresponding **ping** shell command. It can be used to easily test IPv4 connectivity between two machines.

## 2. Options

This test module accepts these options:
<table>
 <tr><td><code>addr</code><td> expects an IPv4 address or a hostname that can be translated to one. This is the target address of the ping command. This option is <strong>mandatory</strong>.</tr>
 <tr><td><code>iface</code><td> specifies the interface from which the Icmp requests will be sent. Represents the parameter <strong>-I</strong> of the ping command.</tr>
 <tr><td><code>count</code><td> expects an integer value of how mane Icmp requests should be sent. Represents the parameter <strong>-c</strong> of the ping command.</tr>
 <tr><td><code>interval</code><td> specifies the interval between individual requests. Represents the parameter <strong>-i</strong> of the ping command.</tr>
 <tr><td><code>limit_rate</code><td> specifies the percentage of requests that need to receive a response in order for the test to be successful. Default value is 80%.</tr>
</table>

## 3. Usage Example

To use this test modify the option values, of the following command, to suit your test environment and add it to your command sequence.

```xml
<run module="IcmpPing" machine="testmachine1">
  <options>
    <option name="addr" value="{ip(testmachine2,testifc2)}"/>
    <option name="count" value="40"/>
    <option name="interval" value="0"/>
   </options>
</run>
```

## 4. Results

Given the options described in the previous section the test module will execute the constructed **ping** command on a specified slave machine. The result of the test is determined by the amount of responses received. The limit of how much is considered a success is specified by the option **limit_rate**, if the rate is higher that the limit the test was successful, otherwise it will fail.

By displaying the **debug** logs you will get the command and its output as well as the information about achieved transmit rate.

An example output of this command, with debug logs enabled, will look like this:
```
23/01 11:31:08|       (127.0.0.1) INFO: Executing command: [type (test), machine_id (testmachine1), value (IcmpPing)]
23/01 11:31:06| (192.168.122.109) DEBUG: Executing: "ping 192.168.100.2 -c 40 -i 0"
23/01 11:31:06| (192.168.122.109) DEBUG: 
    Stdout:
    ----------------------------
    PING 192.168.100.2 (192.168.100.2) 56(84) bytes of data.
    64 bytes from 192.168.100.2: icmp_seq=1 ttl=64 time=2.03 ms
    64 bytes from 192.168.100.2: icmp_seq=2 ttl=64 time=0.690 ms
    64 bytes from 192.168.100.2: icmp_seq=3 ttl=64 time=0.607 ms
    64 bytes from 192.168.100.2: icmp_seq=4 ttl=64 time=0.614 ms
    64 bytes from 192.168.100.2: icmp_seq=5 ttl=64 time=0.627 ms
    64 bytes from 192.168.100.2: icmp_seq=6 ttl=64 time=0.645 ms
    64 bytes from 192.168.100.2: icmp_seq=7 ttl=64 time=0.710 ms
    64 bytes from 192.168.100.2: icmp_seq=8 ttl=64 time=0.663 ms
    64 bytes from 192.168.100.2: icmp_seq=9 ttl=64 time=0.212 ms
    64 bytes from 192.168.100.2: icmp_seq=10 ttl=64 time=0.192 ms
    64 bytes from 192.168.100.2: icmp_seq=11 ttl=64 time=0.203 ms
    64 bytes from 192.168.100.2: icmp_seq=12 ttl=64 time=0.183 ms
    64 bytes from 192.168.100.2: icmp_seq=13 ttl=64 time=0.183 ms
    64 bytes from 192.168.100.2: icmp_seq=14 ttl=64 time=0.182 ms
    64 bytes from 192.168.100.2: icmp_seq=15 ttl=64 time=0.378 ms
    64 bytes from 192.168.100.2: icmp_seq=16 ttl=64 time=0.516 ms
    64 bytes from 192.168.100.2: icmp_seq=17 ttl=64 time=0.512 ms
    64 bytes from 192.168.100.2: icmp_seq=18 ttl=64 time=0.664 ms
    64 bytes from 192.168.100.2: icmp_seq=19 ttl=64 time=0.595 ms
    64 bytes from 192.168.100.2: icmp_seq=20 ttl=64 time=0.581 ms
    64 bytes from 192.168.100.2: icmp_seq=21 ttl=64 time=0.510 ms
    64 bytes from 192.168.100.2: icmp_seq=22 ttl=64 time=0.507 ms
    64 bytes from 192.168.100.2: icmp_seq=23 ttl=64 time=0.567 ms
    64 bytes from 192.168.100.2: icmp_seq=24 ttl=64 time=0.508 ms
    64 bytes from 192.168.100.2: icmp_seq=25 ttl=64 time=0.510 ms
    64 bytes from 192.168.100.2: icmp_seq=26 ttl=64 time=0.531 ms
    64 bytes from 192.168.100.2: icmp_seq=27 ttl=64 time=0.559 ms
    64 bytes from 192.168.100.2: icmp_seq=28 ttl=64 time=0.514 ms
    64 bytes from 192.168.100.2: icmp_seq=29 ttl=64 time=0.529 ms
    64 bytes from 192.168.100.2: icmp_seq=30 ttl=64 time=0.537 ms
    64 bytes from 192.168.100.2: icmp_seq=31 ttl=64 time=0.516 ms
    64 bytes from 192.168.100.2: icmp_seq=32 ttl=64 time=0.678 ms
    64 bytes from 192.168.100.2: icmp_seq=33 ttl=64 time=0.858 ms
    64 bytes from 192.168.100.2: icmp_seq=34 ttl=64 time=0.614 ms
    64 bytes from 192.168.100.2: icmp_seq=35 ttl=64 time=0.596 ms
    64 bytes from 192.168.100.2: icmp_seq=36 ttl=64 time=0.655 ms
    64 bytes from 192.168.100.2: icmp_seq=37 ttl=64 time=0.719 ms
    64 bytes from 192.168.100.2: icmp_seq=38 ttl=64 time=0.722 ms
    64 bytes from 192.168.100.2: icmp_seq=39 ttl=64 time=0.662 ms
    64 bytes from 192.168.100.2: icmp_seq=40 ttl=64 time=0.667 ms
    
    --- 192.168.100.2 ping statistics ---
    40 packets transmitted, 40 received, 0% packet loss, time 29ms
    rtt min/avg/max/mdev = 0.182/0.573/2.031/0.288 ms, ipg/ewma 0.764/0.640 ms
    ----------------------------
23/01 11:31:06| (192.168.122.109) DEBUG: Transmitted "40", received "40", rate "100%", limit_rate "80%"
23/01 11:31:06| (192.168.122.109) DEBUG: rtt min "0.182", avg "0.573", max "2.031", mdev "0.288"
23/01 11:31:06| (192.168.122.109) DEBUG: PASSED
23/01 11:31:08|       (127.0.0.1) DEBUG: Result: {'res_data': {'rate': 100}, 'passed': True}
23/01 11:31:08|       (127.0.0.1) INFO: Result data: {'rate': 100}
```