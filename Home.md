# Neocàtema Wiki

[![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fgjbae1212%2Fhit-counter)](https://hits.seeyoufarm.com)                    

Neocà started from a modified version of Gantry5 Hydrogen, packed with requirejs, prism, and gas. Twig templates and blueprints being remodeled and reshape as a new theme.

Neocà also included some twig [filters/functions](functions-list) inside their themes.

## Utility Base CSS approach

We strip and convert almost all variables into CSS-variables, and make many atomic rules for the CSS. So, 'pa-100',  'ml-50', or 'color-blue' will be fluently used like what you see in tailwind.css or tachyons.css.

Therefore container and content started with borders-zero (padding:0; margin:0; border:none).

See how you can use this in [Markdown](Markdown-Extra-Class).

## Color Pallete

We use HSL for colors for great feast-ability. SCSS generated 

* 10 Step monochromatic, auto calculated as css-variables. (bg-d4 ... bg-l4, bg-n, bg-b, bg-w)
* Complementary/ Compound (.bg-n, .bg-c0, .bg-c1, .bg-c2)
* Tridiatic (.bg-t1, .bg-n, .bg-t2)
* Analogous (.bg-a1, .bg-n, .bg-a2)

## Grav Template

Neocà Template base on the Gantry5 nucleus engine, and being heavily modified.
 
Neocà enables you to put your site-specific templates and blueprints in the 'user' directory. Templates and blueprints on 'user' will be out-voted from the theme's templates.

Templates are designed for [Gantry5 Layout](Gantry-Layout).

### Module pages

We simplify the hydrogen module template into single [Hero templates](https://github.com/tacoen/neocatema/blob/master/templates/modular/hero.html.twig). 

## Gantry5 Particles

You will be in love with Gantry5 Particles in Neocà theme. 

![neoca particles](neoca-particles-1.png)

### Theme Dev / Documentation in Particles

These Particles will help you developed your own theme, verified the particles, and make a custom color palette.

![neoca theme-dev](theme-dev.png)

## Note

Previous version of this theme, we create
* [gaskeun](https://github.com/tacoen/gaskeun)
* [noda](https://github.com/tacoen/gasnoda)

Neocà was a new theme forked from them.

## SCSS files structure

```
scss/
   |-function
   |---common
   |-ncc
   |---configuration
   |---function
   |---gantry
   |---utilities
   |-tema
   |---colours
   |---etc
   |---theme
   |---variations
   |---particles
workspace/
   |-js
   |-scss
   |---particles
   |---etc
   |-css
```

### Workspace (Custome)

I simplify the live editing of CSS and js inside 'workspace'. which you could add into chrome dev-tools. The workspace will need its own 'scss' and will compile independently outside the Gantry5 PHP-leafto scss compiler. 
