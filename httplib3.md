## Overview

The following are the goals of this project:

* Determine the viability of working on stdlib packages using a decentralized, out of band workflow
* Give the stdlib http package the love it badly needs
* (Stretch) Make new features backwards compatible

## Why is out of band important?

* CPython is released infrequently. This means that bugs, security patches and features can take a while to get your hands on. By working out of band with CPython releases, bug fixes, security patches and features can be made available much earlier than otherwise possible.
* While working directly in the standard library is definitely possible, there's much more red tape to get changes in than one might like.

## Why is a decentralized workflow important?

### Issue tracking

If you've spent time in the tracker (especially with http-related issues), you'll find that it can be a headache to navigate. There are a few reasons for this, but aren't really worthwhile getting into here. By decoupling the http package from the rest of the standard library (for development purposes), it is implicitly sandboxed from other packages. Issues raised here are specific to this library.

### Approachability

Contributing to Python's standard library can be intimidating. By narrowing the outward facing focus of a particular project you inherently make it more approachable: The surface area is much less and as such, new users will have a much less difficult time navigating the source code, the documentation as well as the issue tracker.

Also, git/Github are much more commonly used than of hg, Roundup and Rietveld.

### Why is backwards compatibility a stretch goal?

The other goals are much more important in establishing new workflows for prospective contributors as well as potentially defining new workflows for standard library developers (potentially cross Python implementations). Python 2.7 also hits EOL in 2020.

## What's the relationship to the standard library?

Feature, but fix and security-related work done in this repo will be contributed back upstream (workflow TBD)

## Why not just use requests?

requests is a great library. However, as it stands, it will not be integrated into the standard library.