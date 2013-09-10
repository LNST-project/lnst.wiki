## 1. Basic description

This test module implements a simple IPv6 ping test and it provides a basic interface to the **ping6** application. The test module translates provided options and their values into the corresponding **ping6** shell command. It can be used to easily test IPv6 connectivity between two machines.

## 2. Options

This test module accepts these options:
<table>
 <tr><td><code>addr</code><td> expects an IPv6 address or a hostname that can be translated to one. This is the target address of the ping6 command. This option is <strong>mandatory</strong>.</tr>
 <tr><td><code>iface</code><td> specifies the interface from which the Icmp requests will be sent. Represents the parameter <strong>-I</strong> of the ping6 command.</tr>
 <tr><td><code>count</code><td> expects an integer value of how mane Icmp requests should be sent. Represents the parameter <strong>-c</strong> of the ping6 command.</tr>
 <tr><td><code>interval</code><td> specifies the interval between individual requests. Represents the parameter <strong>-i</strong> of the ping6 command.</tr>
 <tr><td><code>limit_rate</code><td> specifies the percentage of requests that need to receive a response in order for the test to be successful. Default value is 80%.</tr>
</table>

## 3. Usage Example

To use this test modify the option values, of the following command, to suit your test environment and add it to your command sequence.

```xml
<run module="Icmp6Ping" machine="testmachine1">
  <options>
    <option name="addr" value="{ip(testmachine2,testifc2)}"/>
    <option name="count" value="40"/>
    <option name="interval" value="0"/>
   </options>
</run>
```

## 4. Results

Given the options described in the previous section the test module will execute the constructed **ping6** command on a specified slave machine. The result of the test is determined by the amount of responses received. The limit of how much is considered a success is specified by the option **limit_rate**, if the rate is higher that the limit the test was successful, otherwise it will fail.

By displaying the **debug** logs you will get the command and its output as well as the information about achieved transmit rate.

An example output of this command, with debug logs enabled, will look like this:
```
23/01 11:06:54|       (127.0.0.1) INFO: Executing command: [type (test), machine_id (testmachine1), value (Icmp6Ping)]
23/01 11:06:52| (192.168.122.109) DEBUG: ping6 fd00::2 -c 40 -i 0
23/01 11:06:52| (192.168.122.109) DEBUG: Executing: "ping6 fd00::2 -c 40 -i 0"
23/01 11:06:52| (192.168.122.109) DEBUG: 
    Stdout:
    ----------------------------
    PING fd00::2(fd00::2) 56 data bytes
    64 bytes from fd00::2: icmp_seq=1 ttl=64 time=2.43 ms
    64 bytes from fd00::2: icmp_seq=2 ttl=64 time=0.572 ms
    64 bytes from fd00::2: icmp_seq=3 ttl=64 time=0.469 ms
    64 bytes from fd00::2: icmp_seq=4 ttl=64 time=0.293 ms
    64 bytes from fd00::2: icmp_seq=5 ttl=64 time=0.225 ms
    64 bytes from fd00::2: icmp_seq=6 ttl=64 time=0.215 ms
    64 bytes from fd00::2: icmp_seq=7 ttl=64 time=0.222 ms
    64 bytes from fd00::2: icmp_seq=8 ttl=64 time=0.368 ms
    64 bytes from fd00::2: icmp_seq=9 ttl=64 time=0.236 ms
    64 bytes from fd00::2: icmp_seq=10 ttl=64 time=0.250 ms
    64 bytes from fd00::2: icmp_seq=11 ttl=64 time=0.235 ms
    64 bytes from fd00::2: icmp_seq=12 ttl=64 time=0.238 ms
    64 bytes from fd00::2: icmp_seq=13 ttl=64 time=0.229 ms
    64 bytes from fd00::2: icmp_seq=14 ttl=64 time=0.393 ms
    64 bytes from fd00::2: icmp_seq=15 ttl=64 time=0.271 ms
    64 bytes from fd00::2: icmp_seq=16 ttl=64 time=0.265 ms
    64 bytes from fd00::2: icmp_seq=17 ttl=64 time=0.227 ms
    64 bytes from fd00::2: icmp_seq=18 ttl=64 time=0.232 ms
    64 bytes from fd00::2: icmp_seq=19 ttl=64 time=0.222 ms
    64 bytes from fd00::2: icmp_seq=20 ttl=64 time=0.560 ms
    64 bytes from fd00::2: icmp_seq=21 ttl=64 time=0.389 ms
    64 bytes from fd00::2: icmp_seq=22 ttl=64 time=0.449 ms
    64 bytes from fd00::2: icmp_seq=23 ttl=64 time=0.249 ms
    64 bytes from fd00::2: icmp_seq=24 ttl=64 time=0.245 ms
    64 bytes from fd00::2: icmp_seq=25 ttl=64 time=0.326 ms
    64 bytes from fd00::2: icmp_seq=26 ttl=64 time=0.197 ms
    64 bytes from fd00::2: icmp_seq=27 ttl=64 time=0.194 ms
    64 bytes from fd00::2: icmp_seq=28 ttl=64 time=0.192 ms
    64 bytes from fd00::2: icmp_seq=29 ttl=64 time=0.197 ms
    64 bytes from fd00::2: icmp_seq=30 ttl=64 time=0.215 ms
    64 bytes from fd00::2: icmp_seq=31 ttl=64 time=0.214 ms
    64 bytes from fd00::2: icmp_seq=32 ttl=64 time=0.190 ms
    64 bytes from fd00::2: icmp_seq=33 ttl=64 time=0.191 ms
    64 bytes from fd00::2: icmp_seq=34 ttl=64 time=0.196 ms
    64 bytes from fd00::2: icmp_seq=35 ttl=64 time=0.188 ms
    64 bytes from fd00::2: icmp_seq=36 ttl=64 time=0.187 ms
    64 bytes from fd00::2: icmp_seq=37 ttl=64 time=0.185 ms
    64 bytes from fd00::2: icmp_seq=38 ttl=64 time=0.207 ms
    64 bytes from fd00::2: icmp_seq=39 ttl=64 time=0.189 ms
    64 bytes from fd00::2: icmp_seq=40 ttl=64 time=0.186 ms
    
    --- fd00::2 ping statistics ---
    40 packets transmitted, 40 received, 0% packet loss, time 15ms
    rtt min/avg/max/mdev = 0.185/0.318/2.430/0.352 ms, ipg/ewma 0.391/0.221 ms
    ----------------------------
23/01 11:06:52| (192.168.122.109) DEBUG: Transmitted "40", received "40", rate "100%", limit_rate "80%"
23/01 11:06:52| (192.168.122.109) DEBUG: PASSED
23/01 11:06:54|       (127.0.0.1) DEBUG: Result: {'passed': True}
```