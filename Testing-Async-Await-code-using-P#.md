# Under Construction!

The P# language was designed to ease the development of event-driven programs. P# forces the programmer to make their program reactive and think of their design in terms of state machines. This style lends itself naturally in the asynchronous world. Tasks are kept short and their continuations are stitched together through events that arrive asynchronously. The complexity of testing and exploration is managed by the `PSharpTester` that systematically enumerates different interleavings and provides high "concurrency" coverage. While the intended use-case of P# is for the development of new systems, we do acknowledge that the more common need is going to be testing of existing code. Can P# help there? We think so, provided one understands how `PSharpTester` works. 

