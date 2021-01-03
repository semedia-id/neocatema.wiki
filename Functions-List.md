### Filters

* stripper

### Functions

#### filedir

Syntax: `filedir([relative_path_to_root],[pattern])`

``` twig
{% for file in filedir('/user/themes/neoca/particles/tema','*.html.twig') %}

   {% set f = file|replace({
	'/user/themes/neoca/particles/tema/':'',
	'.html.twig':''
   }) %}

   {{ f|raw }}

{% endfor %}
```

* fileget
* randomwords
* gasvara
