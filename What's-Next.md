Now that we have spent some time in understanding the current state of things in EscherConverter, we must try to lay out some plans or roadmap as to what are we going to do during the course of this project. Here we list out our goals and their respective priorities. Most of the following will have their own issue and/or pull request on Github, if not now, then it will be linked to in the future.

#### Current priority:

* Get it running - As I said here, the codebase does compile but it throws some errors and is currently cannot convert files. So, our first priority is to make it run and from then, we will start adding features.

* Code cleanup - For the above task to complete, we may need to remove some code and change some more, and also since it is a subset of a larger codebase, we need to remove the things not needed anymore. What needs to be removed is still to be decided upon. For details, visit this [issue]().

* Refactoring - This is somewhat overlapping with the previous one. At the time of writing this, all of the classes mentioned in the previous post are in one single package, there is no hierarchy. We are thinking of moving some classes here and there, removing some, and repurposing some. Nothing is final yet, but there sure will be many changes.

#### A little later:

After we have done all of the above things, we will move on to do the following things, which are nice to have but not necessary.

* Continuos Integration - A constant check on keeping things under control and merging into master only when ready is important. And CI service like Travis or Circle helps in doing so. This won't be some highly configured integrations. Just a quick build, units tests and a few integration tests.

* JSON library - The currently used simple-json library is kind of outdated and very less on features, namely, auto (de)serialization into POJOs. So, this will be done once we have the executable up and running (correctly).

#### A little more later:

Once we have everything setup and running, we'll start adding features one by one.

* API changes - Since this will be a breaking change, we have not come to a conclusion yet. This will mostly concerned with adding some features on the command-line like conversion format options, output configurations, etc. This is important as the other part of this project, i.e. providing a web-service for conversion, will be based on command line automation and hence, some command line options may need to be changed or added to support that.

* Import functionality - This is the crux of this project, i.e. adding functionality to convert SBML/SBGN to Escher format. This should not be much difficult once we are sure about the above things and once we completely understand the code-base as we essentially need to reverse the process of exporting.

The above two may change in order as they both are important and crucial to the overall usefulness.

#### Even more later:

By this time, we should have completed all the above things, and we should start writing the client-side. This will allow the user to upload and download files. For this, I think we can also integrate this right into Escher's website. Will be decided later.

NOTE: All of the above things are also tracked in this [issue](https://github.com/SBRG/EscherConverter/issues/3). We will discuss it there in details, so keep an eye there too.

*Namaste.*