# [[Wiki|Home]]/[[Query|Query]]/Query Params

Query can have parameters input from user. The parameters are defined in field `params` in `head` section of [[query file|Query#file]].

Parameter will be defined as JSON object. The key will be used as parameters inside [[SQL Queries|Query#file_queries]].

<a name="value"></a>

## The value

The value can be either JSON object, number or string (number or string doesn't make any difference). Array isn't supported. When the value is object, it support the following fields:

- type

  Variable type. Currently only datetime matters. Other than datetime, the input will be rendered as original `text input`. Value `datetime` will render the input as `date time picker`.

- default

  Default value. Can be either string for constant value, or object. See [[dynamic default value|Query-Params#default_function]] for further info.

<a name="default_function"></a>

## Dynamic default Value - function

To assign dynamic default value, the `default` field need to be set as JSON object. Currently the only dynamic default value supported is `function` type, where the value will be the return value from defined function.

To define `function dynamic default value`, you need to set it as JSON object with `type` field with value `function`, and function script in field `body`. For example of `function default value`:

    {
        "type": "function",
        "body": "return p.moment().subtract(3, 'month').format('YYYY/MM/DD');"
    }

The setup above will return the date of 3 months ago using moment.

<a name="default_function_helper"></a>

### Function helper

The function can access the `p` object as helper. Currently the `p` object only has function `moment()` to get `Moment.js` object.