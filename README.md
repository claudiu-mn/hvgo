# Hvgo

A small collection of partials and shortcodes to help with including SVGs in your [Hugo][hugo] site.


## Example

See the [example folder][ex] for a minimal single-page Hugo site you can study and build.


## Weird error logs

Because Hugo doesn't[^errorf] have a way of throwing errors with callstacks, this module resorts to a poor man's throwing mechanism: trying to parse an unparsable `string` as an `int`.

Here's an example, with the useful parts highlighted:

> ERROR error building site: render: [en v1.0.0 guest] failed to render pages: render of "/some/path/to/hvgo/example/content/_index.md" failed: "**[/some/path/to/hvgo/example/layouts/home.html:10:7][ex-home]**": execute of template failed: template: home.html:10:7: executing "home.html" at <.Content>: error calling Content: "**[/some/path/to/hvgo/example/content/_index.md:2:1][ex-index]"**: failed to render shortcode "hvgo/use-global-svg": failed to process shortcode: "**[/some/path/to/hvgo/layouts/_shortcodes/hvgo/use-global-svg.html:11:4][s-gsvg]**": execute of template failed: template: _shortcodes/hvgo/use-global-svg.html:11:4: executing "_shortcodes/hvgo/use-global-svg.html" at <partial "hvgo/use-global-svg.html" .Params>: error calling partial: "**[/some/path/to/hvgo/layouts/_partials/hvgo/use-global-svg.html:16:6][p-gsvg]**": execute of template failed: template: _partials/hvgo/use-global-svg.html:16:6: executing "_partials/hvgo/use-global-svg.html" at <int (printf "couldn't resolve %q." $url.Path)>: error calling int: unable to cast "couldn't resolve \"path/to/missing-file.svg\"." of type string to int: strconv.ParseInt: parsing "**_couldn't resolve \"path/to/missing-file.svg\"._**": invalid syntax

It's cluttered and repetitive, but very useful because:
  * a file call stack can be assembled, complete with call positions
  * the error message is there, at the end

Uncomment the second line in [the example site's `_index.md`][ex-index] and build it to reproduce the error.

## Different licensing

  * [logo-svg.svg][svg-logo] - [Creative Commons][cc]
  * [logo-hugo.svg][hugo-logo] - [Apache License 2.0][apache2]

[hugo]: https://gohugo.io
[ex]: /example/
[ex-index]: /example/content/_index.md
[ex-home]: /example/layouts/home.html
[s-gsvg]: /layouts/_shortcodes/hvgo/use-global-svg.html
[p-gsvg]: /layouts/_partials/hvgo/use-global-svg.html
[svg-logo]: /example/assets/images/logo-svg.svg
[hugo-logo]: /example/assets/images/logo-hugo.svg
[apache2]: http://www.apache.org/licenses/LICENSE-2.0
[cc]: http://creativecommons.org/licenses/by-nc-sa/2.5/

[^errorf]: You can fail a build with `errorf`, but you would have to compose the call stack manually.