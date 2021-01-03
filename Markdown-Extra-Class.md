Note: Please enable Markdown extra in your Grav site-wide configurations.

### How to add class to markdown element

``` markdown
## page title{.border-b .mx-100 .py-100}

<div class='pa-100'>
    {{ randomwords(29)|capitalize }}.
</div>
```

``` HTML
<h2 class="border-b mx-100 py-100">page title</h2>
<div class="pa-100">Amet congue suspendisse mattis ipsum sit eu elit tortor at ligula imperdiet ipsum nisl vivamus ut facilisis turpis amet a aenean dictum vivamus semper tincidunt lacinia laoreet ac suscipit a.</div>
```

See: [_margin-padding.scss](https://github.com/tacoen/neocatema/blob/master/scss/ncc/utilities/_margin-padding.scss)