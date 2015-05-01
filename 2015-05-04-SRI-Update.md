# SRI Update for the 2015-05-04 Teleconf

## Recent changes

* We now require CORS loads or same-origin for a resource to be eligible for integrity checks. The concepts of "publicly cachable and CORS-enabled" are gone from the spec.
* Reporting via CSP has been removed but error events are now always triggered.
* Authors can specify more than one hash of the same strength and a sub-resource will be loaded if it matches one of them.
* MIME types are no longer checked and global options have been removed from the metadata format.
* Per-hash options are possible but none will be defined in v1.

## Outstanding issues

From the full list of [open issues for v1](https://github.com/w3c/webappsec/milestones/SRI-v1-LC), these issues need attention:

* Should HTTP headers disqualify resources from getting integrity checked? [#305](https://github.com/w3c/webappsec/issues/305)
* Clarify how we handle non-eligible resources and invalid metadata. [#317](https://github.com/w3c/webappsec/issues/317)
* Should the `about:` scheme be whitelisted? [#319](https://github.com/w3c/webappsec/issues/319)
* jQuery doesn't expose CORS headers [#327](https://github.com/w3c/webappsec/issues/327)
* Should we mention MIME types in the security considerations? [#302](https://github.com/w3c/webappsec/pull/302)

## TODO

* go through [mnot's comments](https://github.com/w3c/webappsec/issues/217) and figure out what we should bring up at the teleconf
* go through [open pull requests](https://github.com/w3c/webappsec/pulls?q=is%3Aopen+label%3ASRI+is%3Apr) and see if we can merge some of these ahead of the teleconf