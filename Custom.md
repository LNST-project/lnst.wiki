## 1. Basic description

This test module can be used to report custom results (both PASS and FAIL),
including result messages.

## 2. Options

This test module accepts these options:
<table>
    <tr>
        <td><code>fail</code>
        <td>accepts a boolean value specifying if the "test" should fail or
        not. The module PASSes by default, if the fail option is set to
        <strong>True</strong> it <strong>FAILs</strong>.
    </tr>
    <tr>
        <td><strong>custom single-value options</strong>
        <td>furthemore the module accepts any number of single-value options,
        that will be used as result data of the reported result.
    </tr>
</table>

## 3. Usage Example

Add the following to your Python Task.

```python
m1.sync_resources(["Custom"])
custom = ctl.get_module("Custom",
                        options={
                            "fail": True,
                            "example_option": "This is an example"})
m1.run(custom)
```

## 4. Results

```plain
2016-11-04 10:47:48       (localhost)        -    INFO: Executing command: [type(test), module(Custom), host(1), netns(None)]
2016-11-04 10:47:48       (localhost)        -    INFO: Result: FAIL
2016-11-04 10:47:48       (localhost)        -    INFO: Result data:
2016-11-04 10:47:48       (localhost)        -    INFO:     example_option:     This is an example
```
