## 1. Basic description

This test is used to simulate a failure of an LNST command. As such it does not parse any options or do anything else. It will always fail with a message "what else did you expect?".

## 2. Options

The module doesn't parse any options.

## 3. Usage Example

Add the following command to your command sequence.

```xml
        <command type="test" machine_id="testmachine1" value="DummyFailing"/>
```

## 4. Results

```
30/01 12:53:07|       (127.0.0.1) INFO: Executing command: [type (test), machine_id (testmachine1), value (DummyFailing)]
30/01 12:53:05| (192.168.122.109) ERROR: FAILED - what else did you expect?
30/01 12:53:07|       (127.0.0.1) DEBUG: Result: {'err_msg': 'what else did you expect?', 'passed': False}
30/01 12:53:07|       (127.0.0.1) ERROR: Command failed: [type (test), machine_id (testmachine1), value (DummyFailing)], Error message: "what else did you expect?"
```