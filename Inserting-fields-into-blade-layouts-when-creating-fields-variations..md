instead of just retuning the compiled field views

```php
'edit' => function($fields) {

    return Fields::render('edit', $fields);

}
```

you can render and then pass the output to a view:

```php
'edit' => function ($fields) {

    $fields = Fields::render('edit', $fields);

    return view('stubkit::edit')->with('fields', $fields);
},
```

in this example we added a view to 
```
/resources/views/vendor/stubkit/edit.blade.php
```

and then just output `{{ $fields }}` where you want.

Note: `$fields` is an class that automatically converts to a string in `{{ }}`

But you can also access field info on it like:

| property | description |
| - | - |
| $fields->asArray() | an array of fields passed in the console |
| $fields->types() | an array of field types evaluated, ie: timestamp, date |

This can be useful for doing checks for example 
```php
@if(in_array('timestamp', $fields->types())
```