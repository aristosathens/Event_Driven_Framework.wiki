This is an event driven framework I created to complete my understanding of concurrent programming in Go. It contains "Services" which can be thought of as individual programs that accomplish specific tasks. For example, one project might contain a Web crawler service, an IO service, and a Menu management service. The Framework package manages the services.

This repo contains:

--------------------------------------------------- Framework ---------------------------------------------------

-**Main.go**: Instantiates and runs the Framework.

-**Framework**: An event listener and distributor. This takes an array of Services and runs them. It receives events from Services and redistributes them to other Services accordingly.

-**Framework_Definitions**: Contains definitions for the Event type and for the Service type. Also contains methods that are common to all Services.

-**Services**: Each app will have a set of Services in the same package. The package should contain a Services.go file which contains custom Event/type definitions and individual files specific to each Service. As of this writing there is a functional Crawler app which contains 3 services.

-**Services_Example**: .txt files containing explanations and an example Services.go file and custom Service file.

--------------------------------------------------- Utilities ---------------------------------------------------

-**JSON_Saver**: A package for saving/loading persistent data.

-**Utilities**: Contains utility functions.


--------------------------------------------------- Other ---------------------------------------------------

These will likely be moved to another repo in the future.

-**Alias_Generator**: Automates adding command line aliases. On first run, it creates a folder in the C:\ drive to hold .bat files, and creates an alias for itself. On subsequent runs, you can call:
`$ alias myAlias myCommand`
to set myAlias as a persistent alias for myCommand.