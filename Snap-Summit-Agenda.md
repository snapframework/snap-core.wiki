### Release 0.4

* Get test coverage back up to where it should be
  - Black box server testing in particular
  - In particular the most recent cookie bug should have been caught by test cases
* Go through issue queue and deal with low-hanging fruit
* Finish file uploads (mostly gcollins)
* Merge xmlhtml code into Heist, snap, etc (mostly mightybyte)
  - (_Heist was done some time ago.  mightybyte and I both, IIRC, have versions for Snap.  --cdsmithus_)
* Publish official release of snap-auth (ozataman and others)
  - _perhaps we should hold off on this until we finalize extensions changes? --gdc_
* Finish up digestive functors work on listInput and other snap-related infrastructure.
* Port snap-website to 0.4
  - Eliminate code now provided by extensions
  - Convert other appropriate functionality into extensions
  - Make any changes necessary for xmlhtml (_should be done; I already committed changes for snap-website to build and run with new heist --cdsmithus_)
* Update tutorials and other documentation
  - Docs for Snap.Http.Server.Config (in snap-server) are out of date.  Specifically references to setPort.  Maybe we should bring setPort back, since it's one of the most common use cases.
* New benchmarks?
  - Improve benchmarking infrastructure for future ease/automation
  - Might want to have tests catch performance regression
* Check for coding style compliance
* Re-examine relationship between Snap.Heist and Snap.Extension.Heist
  - I was just trying to use this and it struck me as unintuitive.  I think it should either be reorganized or documented better.
* Squash all warnings

### Improve Snap Roadmap

* Discuss future of extensions
