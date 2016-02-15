# Overview

**rotatingfilestream.js**

This is the heart of the system. It defines the basic stream that we write files to. It relies on 2 core components:
 * **limitedqueue**: a queue we pause while we're rotating
 * **filerotator**: provides an underlying physical file stream and handles the file rotations themselves

None of these components know when we should rotate the files. To rotate a file, we need to call the "rotate" method on the rotatingfilestream object which internally forwards the request onto the filerotator component.

Triggers keep watch on a particular resource, such as file size or time, and emit a "rotate" event at the appropriate time. Triggers do not know about any other components in the system. The following triggers are defined:
 * **periodtrigger.js**: a trigger which fires periodically
 * **thresholdtrigger.js**: a trigger which fires once a file reaches a certain size

**triggeradapter.js**

Trigger adapters know how to wire triggers to the rotating file stream. For example, calling "rotate" on the rotating file stream when the trigger fires the "rotate" event. These components don't know the specifics of triggers, just the general interface. Ideally, all triggers should be able to be handled with a single trigger adapter class that doesn't haven't to inspect the individual triggers.

**index.js**

This component ties everything together, creating a rotating file stream and wiring up any triggers that are needed to service it.

