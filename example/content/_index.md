<!-- Uncomment the next line to see a weird error. -->
<!-- {{< hvgo/use-global-svg path="path/to/missing-file.svg" >}} -->


# Embedded

{{< hvgo/global-svg path="images/logo-hugo.svg" >}}[^hugo-logo]


# External

These are loaded via `<svg><use href="target.svg"></use></svg>`.

## The entire SVG file

`path="path/to/some.svg"`

{{< hvgo/use-global-svg path="images/logo-svg.svg"
    width=200
    height=200
    viewBox="0 0 200 200"
    role="img"
    id="svg-logo-id"
    class="svg-logo-class"
    title="An SVG file with the W3C SVG logo."
    titleId="svg-logo-title"
    desc="A yellow star half-obscured by the letters \"SVG\""
    descId="svg-logo-desc"
    ariaLabelledBy="svg-logo-title svg-logo-desc"
    ariaHidden=false
    focusable=true >}}[^svg-logo]


## A fragment of it

`path="path/to/some.svg#part-id"`

{{< hvgo/use-global-svg path="images/logo-svg.svg#svgstar" >}}


[^hugo-logo]: [Original:  Steve Francia, Vectorization:  Bud Parr][hugo-logo-src], [Apache License 2.0][apache], via Wikimedia Commons
[^svg-logo]: [W3C SVG Logo][svg-logo-src], Designer: Harvey Rayner, Public domain, via Wikimedia Commons


[hugo-logo-src]: https://commons.wikimedia.org/wiki/File:Logo_of_Hugo_the_static_website_generator.svg
[apache]: http://www.apache.org/licenses/LICENSE-2.0
[svg-logo-src]: https://commons.wikimedia.org/wiki/File:SVG_Logo.svg