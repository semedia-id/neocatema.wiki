### Owner

Owner will add `<meta name="owner">` to the html header. It's a readonly by defaults. and you can edit it in 'blueprint.yaml' of this theme by fill the 'default'. To made this editable, remove the `readonly` field.

``` yaml
    owner:
        size: long
        type: textarea
        label: <b>Owner Information</b>
        readonly: true
        default: neocatema theme-base
        help: This field was readonly for a reason.
```