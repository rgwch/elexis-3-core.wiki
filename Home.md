# How to build Elexis 3.x

This site duplicates somewhat informations found elsewhere (e.g. [elexis.info](http://www.elexis.info) and the main [Elexis repositories](http://www.github.com/elexis)).

But I'll try to simplify things here and help you to dive straight into your own medical practice software.

## Repository Layout

To get started, you need only elexis-3-core. But most functionality besides that basic runtime system is located in elexis-3-base. Other repositories add some more special features.

## Prerequisites

You'll need a computer running Java 8 and Maven 3.0.x (That's right, not the later Versions of Maven, they won't work due to incompatibilities of some maven plugin used in the lexis repositories). And you'll need, of course, git.

## Setup Maven build

I recommend to begin with this step. If it succeeds, install the Eclipse development environment.

### Install and launch the Core

Open a terminal and enter:

    git clone https://github.com/rgwch/elexis-3-core

And launch your first build with:

    cd elexis-3-core
    mvn clean install -Dmaven.test.skip -Pall-archs

Maven will download half of the internet, so please be patient. But quite after a while it will hopefully end with a brightly shining "success" message.

After that, Elexis is ready to launch: Go to the subdirectory `ch.elexis.core.p2site/target/products` and find the elexis launcher for your operating system. It will probably complain about a missing database, but that's okay. You're there.

### Add plugins as needed

You can either use Niklaus Giger's predefined update site at `http://download.elexis.info/elexis.3.base/snapshot`. Then you're done: This update site is already configured in the Elexis Menu (Help->Install new software)

Or you can compile elexis-3-base quite the same way as shown above:

    git clone https://github.com/rgwch/elexis-3-base
    cd elexis-3-base
    mvn clean install -Dmaven.test.skip

In that case you must add the update site manually after compile. It is located at elexis-3-base/ch.elexis.base.p2site/target/

## Setup Eclipse for development

Theoretically, Install via oomph as pointed out [here](https://github.com/elexis/elexis-3-core/tree/master/ch.elexis.sdk) should be the easiest way. In practice, though, it fails every once in a while due to incompatibilities of new versions of the oomph installer.
 
So, I'll recommend to make it the good ol' way:

 * download and install Eclipse Mars vor RCP and RAP developers
 * begin with a brand new, empty workspace (File -> Switch Workspace)
 * Right-Click in the package explorer and chose import->git->projects from git, next, existing local repository, next, and add the elexis-3-core repository as cloned above. Finish, Next, Import existing eclipse projects, Next.
 * At this point, I recommend to select "add projects to workings sets" and create a working set "elexis core" where you add all subproject of elexis-3-core. This will help you later to sort things out, when you get lost between myriads of plugins.
 * then, click finish and let eclipse compile your workspace. This will take quite a while, and afterwards you'll end up with lots of errors. No worries, read on.
 * Find the subproject `ch.elexis.target`and double-click `juno-target.target`. Let Eclipse resolve the target definition, and when it's done, click "Set as Target Platform".


 