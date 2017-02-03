Perhaps the primary integration point between an organization and Talk is embedding the Talk stream in their webpage. The *Embed Code* is the snippet of code a developer adds to their web site to make this happen.

There are at least two contexts in which the embed code will be used:
* Template Integration - A customer developer adds the Talk Embed Code to their CMS template, perhaps with some embed code configuration options parameterized so that the exact embed code is slightly different on each page (e.g. the title parameter might be 'Comments for "{article.title}"'). They may make use of advanced configuration options and consult the embed code reference documentation.
* a la carte Integration - A customer user (usually a non-developer) wants to embed a single talk stream somewhere specifically. They will probably copy and paste the embed code from the Talk admin, and may not fully understand how the code works.

## Questions

* What browsers should the embed code support?

## Goals

* After adding the Talk Embed Code to their website, perhaps in several different places, the customer should be able to upgrade their Talk installation without having to modify their embed codes at the same time.

## Edge Cases

* The customer's web site may be a rich web application (i.e. 'Single Page App'). In this case, the embed code may not be present in the initial HTML sent from the server. It may be dynamically inserted later in the page life cycle. Talk should support this use case (either in the primary embed code, or via special instructions for this type of page)
