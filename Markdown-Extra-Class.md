Note: Please enable Markdown extra in your Grav site-wide configurations.

### How to add class to markdown element?

### Grav content:

``` markdown
## page title{.border-b .mx-100 .py-100}

<div class='pa-100'>
    {{ randomwords(29)|capitalize }}.
</div>
```

#### Result:

``` HTML
<h2 class="border-b mx-100 py-100">page title</h2>
<div class="pa-100">Amet congue suspendisse mattis ...</div>
```

#### References: 
* [_margin-padding.scss](https://github.com/tacoen/neocatema/blob/master/scss/ncc/utilities/_margin-padding.scss)
* [_border.scss](https://github.com/tacoen/neocatema/blob/master/scss/ncc/utilities/_border.scss)
