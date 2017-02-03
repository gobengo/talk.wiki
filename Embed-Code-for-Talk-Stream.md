Perhaps the primary integration point between an organization and Talk is embedding the Talk stream in their webpage. The *Embed Code* is the snippet of code a developer adds to their web site to make this happen.

There are at least two contexts in which the embed code will be used:
* Template Integration - A customer developer adds the Talk Embed Code to their CMS template, perhaps with some embed code configuration options parameterized so that the exact embed code is slightly different on each page (e.g. the title parameter might be 'Comments for "{article.title}"'). They may make use of advanced configuration options and consult the embed code reference documentation.
* a la carte Integration - A customer user (usually a non-developer) wants to embed a single talk stream somewhere specifically. They will probably copy and paste the embed code from the Talk admin, and may not fully understand how the code works.

## Questions/Considerations

* What browsers should the embed code support? (or similar, what browser features must an embedder be sure to polyfill? or should the embed code automagically polyfill anything?)
* What parameters does an embedder need to be able provide to customize Talk?
  * `title` - rendered in the widget at the top (I think)?
  * Talk Installation base URL (or maybe this can be inferred without explicit user input)
  * `asset` - id or url of asset that is the parent of all comments shown in the stream
* With production traffic patterns, it usually becomes advantageous to load scripts from a CDN. Where should the embed code library be served from (in dev, staging, production use cases)?
* Will customers want to load the embedding lib through a script loader like RequireJS, npm, etc?

## Design Goals/Principles

* After adding the Talk Embed Code to their website, perhaps in several different places, the customer should be able to upgrade their Talk installation without having to modify their embed codes at the same time.
* The API surface area should be as small as possible, and be conducive to future rearchitectures of the functionality it encapsulates

## Edge Cases

* The customer's web site may be a rich web application (i.e. 'Single Page App'). In this case, the embed code may not be present in the initial HTML sent from the server. It may be dynamically inserted later in the page life cycle. Talk should support this use case (either in the primary embed code, or via special instructions for this type of page)
* There should be able to be two (or more) separately-configured Talk widgets in one web page

## Possible APIs

### JavaScript

Ideally <= 1 global variable

```html
<script src="https://your-talk-installation/libs/Talk.js" />
<div id="comments-section-{nonce}"></div>
<script>
CoralProject.Talk.render(document.getElementById('comments-section-{nonce}'), {
  title: 'Comments Section'
})
</script>
```

Pros
* "Standard". Works everywhere.

Cons
* For the a la carte integration style, this may not always work because many CMS don't allow non-technical users to embed arbitrary `<script>` elements

### HTML

In the future, widgets like Talk's may increasingly be distributed as Web Components and/or [Custom Elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Custom_Elements).

A web component embed code for the talk widget could look something like this

```html
<link rel="import" href="https://your-talk-installation/elements/coral-talk" />
<coral-talk
  data-title="Article Title">
  <div>Loading comments</div>
</coral-talk>
```

Pros
* Purely declarative.
* No `<script>` tags that some CMS' may not allow
* surface area of JavaScript API is *zero*. Makes it really hard to accidentally break embed codes when upgrading Talk versions.

Cons
* Requires polyfills in browsers other than Chrome/Opera (though this will change over time as browsers support web components by default)
* May surprise/confuse some unsavvy developers


## Recommendation

Even if the HTML API is ever required, the custom element implementation will be written in JavaScript. So there needs to be a good JavaScript API.

Implement the JavaScript API for now.

The revisit when/if a custom element integration method makes sense.

## Implementation Plan

* Create a new logical module, e.g. coral-embed-talk (in [client/](https://github.com/coralproject/talk/tree/master/client)?)
* It will define a global namespace variable, e.g. window.Talk or window.CoralProject.Talk
* There will be a method to render talk in an HTML element, basically encapsulating the current embed code
    ```
    <div id='coralStreamEmbed'></div>
    <script type='text/javascript' src='https://pym.nprapps.org/pym.v1.min.js'></script>
    <script>var pymParent = new pym.Parent('coralStreamEmbed', 'https://talk-stg.coralproject.net/embed/stream', {title: 'Comments'});</script>
    ```
  * Depend on [pym.js via npm](http://npm.im/pym.js)
  * **question**: Should coral-embed-talk be its own npm module (with its own package.json)? Or should coralproject/talk's package.json get the new pym.js (and future) dependencies? (Ben: I usually do the former)
* Build via webpack (use existing talk webpack config? or create a new one that only worries about this new module?)
* Expose the built version of the embed code library via the talk web app (this is what the embed code will load)
  * can be fronted by a CDN in production
* Update Talk admin panel 'get embed code' page to use the new format