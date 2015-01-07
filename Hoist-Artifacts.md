# Hoist

Hoist is the name for the deployment system used at Square, intended to be replaced by p2. One concept that will be carried along into p2 to make migration easier is the specification of a "deployable artifact", which is a .tar.gz file that hoist knows how to deploy. p2 uses "hoist artifact" as a type of launchable that may be included in a pod.

# Hoist Artifact Specification

As mentioned above, a hoist artifact is a .tar.gz file. This file has a few contracts that will allow contents of the artifact to influence the deploy process. Most of this magic happens within a `bin/` subdirectory in the root of the tarball.

An artifact man (and usually does) provide a file or directory named `bin/launch`. Any file that begins with `bin/launch` will be scheduled under [runit](http://smarden.org/runit/) to execute as a supervised process. If `bin/launch` is itself a file, we will expect a single runit service for this artifact (and therefore, the corresponding launchable). If `bin/launch` is a directory with 3 files inside it, we expect to end up with 3 runit services after a deploy.