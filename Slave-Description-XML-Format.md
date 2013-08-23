This page needs reviewing!
***

Test machine configuration, i.e., `<slavemachine>` tag, contains all the information the LNST controller needs to know about the individual slave machines in order to perform the test.

At the moment this includes things such as a **hostname**, **list of interfaces**, **libvirt_domain** etc. These information describe a single machine that you have available for testing. We are working on adding more options that you can specify to make these machine configuration files as descriptive as possible, such as hardware information or operating system version.

The convention is to create a machine pool that contains files each containing one machine configuration. LNST will then be able to use this machine pool to automatically match machines specified in a recipe. 

## 1. Slavemachine

This is the parent tag of the entire machine configuration.

The difference of this tag compared to the [`<machine>`](Recipe-XML-Format#wiki-machine) tag in `<lnstrecipe>` is that here the children elements are required so that LNST can use the machine properly.

<table>
  <tr><td colspan="3"><div class="highlight"><strong class="nb">ELEMENT:</strong> <code>&lt;slavemachine&gt;</code><a id="slavemachine"/></div></tr>
  <tr><td colspan=3>Parent tag of the machine configuration</tr>
  <tr>
     <td rowspan="2"><strong>Attributes</strong>
     <td><strong>Required:</strong>
     <td><i>None</i>
  </tr>
  <tr>
     <td><strong>Optional:</strong>
     <td><i>None</i>
  </tr>
  <tr>
     <td rowspan="2"><strong>Children</strong>
     <td><strong>Required:</strong>
     <td><a href="#machine_params"><code>&lt;params&gt;</code></a><br>
         <a href="#interfaces"><code>&lt;interfaces&gt;</code></a>
  </tr>
  <tr>
     <td><strong>Optional:</strong>
     <td><i>None</i>
  </tr>

</table>

### 1.1 Machine parameters

This tag is very similar to the machine [`<params>`](Recipe-XML-Format#wiki-params_machine) tag in the `<lnstrecipe>`, but it's mandatory to provide one parameter with name **hostname**. The value of this parameter is IP address or a hostname that will be used for remote test execution on the target test system.

There are more predefined parameters described below. LNST framework allows you to use your own parameters that match your needs. This way you can save the information about operating system, architecture, available memory, etc. See an example below.

<table>
  <tr><td colspan="3"><div class="highlight"><strong class="nb">ELEMENT:</strong> <code>&lt;params&gt;</code><a id="machine_params"/></div></tr>
  <tr><td colspan="3">Machine parameter list</tr>
  <tr><td rowspan="2"><strong>Attributes</strong>
      <td><strong>Required:</strong><td><i>None</i>
  </tr>
  <tr>
      <td><strong>Optional:</strong><td><i>None</i>
  </tr>
  <tr>
     <td rowspan="2"><strong>Children</strong>
     <td><strong>Required:</strong>
     <td><i>None</i>
  <tr>
    <td><strong>Optional:</strong>
    <td><a href="#machine_param"><code>&lt;param&gt;</code></a>
  </tr>
</table>

<table>
  <tr><td colspan="3"><div class="highlight"><strong class="nb">ELEMENT:</strong> <code>&lt;param&gt;</code><a id="machine_param"/></div></tr>
  <tr><td colspan="3">Machine parameter definition</tr>
  <tr><td rowspan="2"><strong>Attributes</strong>
      <td><strong>Required:</strong>
      <td>[<u>string</u>] <strong>name</strong>: parameter name<br>
          [<u>string</u>] <strong>value</strong>: parameter value
  </tr>
  <tr>
      <td><strong>Optional:</strong><td><i>None</i>
  </tr>
  <tr>
     <td rowspan="2"><strong>Children</strong>
     <td><strong>Required:</strong>
     <td><i>None</i>
  <tr>
    <td><strong>Optional:</strong>
    <td><i>None</i>
  </tr>
</table>

LNST provides following parameters that modify the framework behaviour.

<table>
  <tr><td>[<u>string</u>] <strong>libvirt_domain</strong>: specifies that this host is actually a virtual guest</tr>
  <tr><td>[<u>int</u>] <strong>rpcport</strong>: specifies the RPC port that's used for controller-slave xmlrpc communication</tr>
</table>

##### Example

Following snippet is the minimum you need to provide.

```xml
<params>
    <param name="hostname" value="192.168.100.2"/>
</params>
```

In case you are using different port for xmlrpc, e.g. 12121 you have to add this inoformation as shown in the next example.

```xml
<params>
    <param name="hostname" value="192.168.100.2"/>
    <param name="rpcport" value="12121"/>
</params>
```

Following is an example of a virtual test machine.

```xml
<params>
    <param name="hostname" value="192.168.100.2"/>
    <param name="libvirt_domain" value="fedora19_guest1"/>
</params>
```

The last one shows you that you can define your own parameters that you can match later in your `<lnstrecipe>`

```xml
<params>
    <param name="hostname" value="192.168.100.2"/>
    <param name="os" value="Fedora19"/>
    <param name="memory" value="4000"/>
    <param name="system_group" value="testing"/>
</params>
```

### 1.2 Interfaces

<table>
  <tr><td colspan=3><div class="highlight"><strong class="nb">ELEMENT: </strong><code>&lt;interfaces&gt;</code><a id="interfaces"></a></div></tr>
  <tr><td colspan=3>List of available test interfaces
  <tr><td rowspan=2><strong>Attributes:</strong></td>
      <td>Required:<td><i>None</i></td></tr>
  <tr><td>Optional:<td><i>None</i></td></tr>
  <tr><td rowspan=2><strong>Children:</strong></td>
      <td>Required:
      <td><a href="#interface"><code>&lt;eth&gt;</code></a>
  </tr>
  <tr><td>Optional:<td><i>None</i></td></tr>
</table>

<table>
  <tr><td colspan=3><div class="highlight"><strong class="nb">ELEMENT: </strong><code>&lt;eth&gt;</code><a id="interface"></a></div></tr>
  <tr><td colspan=3>Test interface description
  <tr><td rowspan=2><strong>Attributes:</strong></td>
      <td>Required:
      <td>[<u>string</u>] <strong>id</strong>: unique identifier of the interface <br>
      [<u>string</u>] <strong>network</strong>: the network segment this network device is connected to
  <tr><td>Optional:<td><i>None</i></td></tr>
  <tr><td rowspan=2><strong>Children:</strong></td>
      <td>Required:<td><a href='#params_iface'><code>&lt;params&gt;</code></a>
  </tr>
  <tr><td>Optional:
      <td><i>None</i>
  </tr>
</table>

<table>
  <tr><td colspan=3><div class="highlight"><strong class="nb">ELEMENT: </strong><code>&lt;params&gt;</code><a id="params_iface"></a></div></tr>
  <tr><td colspan=3>The parameters of an interface.</tr>
  <tr><td rowspan=2><strong>Attributes:</strong></td>
      <td>Required:<td><i>None</i></td></tr>
  <tr><td>Optional:<td><i>None</i></td></tr>
  <tr><td rowspan=2><strong>Children:</strong></td>
      <td>Required:
      <td><a href='#param_iface'><code>&lt;param&gt;</code></a>; <i>Note</i>: only <strong>hwaddr</strong> parameter is required others are user defined and optional
  </tr>
  <tr><td>Optional:<td><i>None</i></td></tr>
</table>

<table>
  <tr><td colspan=3><div class="highlight"><strong class="nb">ELEMENT: </strong><code>&lt;param&gt;</code><a id="param_iface"></a></div></tr>
  <tr><td colspan=3>A single parameter of an interface.</tr>
  <tr><td rowspan=2><strong>Attributes:</strong></td>
      <td>Required:
      <td>
        [<u>string</u>] <strong>name</strong>: The name of the parameter <br>
        [<u>string</u>] <strong>value</strong>: The required value
  <tr><td>Optional:<td><i>None</i></td></tr>
  <tr><td rowspan=2><strong>Children:</strong></td>
      <td>Required:<td><i>None</i></td></tr>
  <tr><td>Optional:<td><i>None</i></td></tr>
</table>


# Example
```xml
<slavemachine>
    <params>                                                                    
        <param name="hostname" value="192.168.100.2"/>                         
    </params>                                                                   
    <interfaces>                                                                
        <eth id="nic1" network="testnet">                                       
            <params>                                                            
                <param name="hwaddr" value="52:54:00:12:ad:01"/>                
            </params>                                                           
        </eth>                                                                  
        <eth id="nic2" network="testnet">                                       
            <params>                                                            
                <param name="hwaddr" value="52:54:00:12:ad:02"/>                
            </params>                                                           
        </eth>                                                                  
        <eth id="nic3" network="testnet">                                       
            <params>                                                            
                <param name="hwaddr" value="52:54:00:12:ad:03"/>                
            </params>                                                           
        </eth>                                                                  
    </interfaces>
</slavemachine>
```