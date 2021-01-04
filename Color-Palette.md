These pages will explain how the color palette works and defined in Neocàtema.

## Monochromatic

![color-chart](color-chart.png)

``` css
#color-184 {
    --h: 306;
    --s: 71%;
    --l: 47%;
    --b: hsl(306,71%,3%);
    --c: hsl(306,71%,47%);
    --w: hsl(306,71%,97%);
    --df: 8%;
    --uf: 10%;
    --t: var(--w);
}
```

To use this palette, please include `.hsl-pal` in element class, and set `--color:` value. (hex-color-code, RGB, or others)

* `#color-184` is constructed stylesheet from #c2b (N).
* df and if is stepping-values ranged from (5% to 95%). So Every color had different stepping-values
  * df = (N ligtness - 5%) / 5
  * uf = (95% - N ligtness) / 5
* w(white) is the whiteness level(97%), of course, the white is when lightness level = 100%, and the black is 0%
* b(black) is the blackness level(3%)
* t(text) value were determined by the level of N lightness, You could use `.auto-text-color` to make it automatically use `var(--b)` or `var(--w)` by recalculated the current lightness level

## Theoretical

* Analogous color schemes are created by using colors that are next to each other on the color wheel. (hue + 30, hue - 30)
* Complementary schemes are created by combining colors from opposite sides of the color wheel. (hue + 180)
* Compound schemes (aka Split Complementary) are almost the same as complementary schemes. Instead of using colors that are opposites, it uses colors on both sides of the opposite hue. (hue + 210, hue + 150)
* Triadic schemes are made up of hues equally spaced around the color wheel.( hue + 120, hue - 120 )

