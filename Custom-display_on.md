If the current display_on options aren't enough for you, you can setup custom triggers where/when the notice should be displayed.

In order to do that you only need to create a custom name for your case and a callback, like this:

```
'display_on' => array(
   'custom_case' => array('some_parameter'=>'some_value')
);
```