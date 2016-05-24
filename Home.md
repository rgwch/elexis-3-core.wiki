# How to build Elexis 3.x

This site duplicates somewhat informations found elsewhere (e.g. [elexis.info](http://www.elexis.info) and the main [Elexis repositories](http://www.github.com/elexis)).

But I'll try to simplify things here and help you to dive straight into your own medical practice software.

## Prerequisites

You'll need a computer running Java 8 and Maven __3.0.x__ (That's right, not the later Versions of Maven, they won't work due to incompatibilities of some maven plugin used in the elexis repositories). And you'll need, of course, git.

## Setup Maven build

I recommend to begin with this step. If it succeeds, install the Eclipse development environment.

### Install and launch the Core

Open a terminal and enter:

    git clone https://github.com/rgwch/elexis-3-core

And launch your first build with:

    cd elexis-3-core
    mvn clean install -Dmaven.test.skip=true -Pall-archs

Maven will download half of the internet, so please be patient. But quite after a while it will hopefully end with a brightly shining "success" message.

After that, Elexis is ready to launch: Go to the subdirectory `ch.elexis.core.p2site/target/products` and find the elexis launcher for your operating system. It will probably complain about a missing database, but that's okay. You're there.

### Add plugins as needed

You can either use Niklaus Giger's predefined update site at [http://download.elexis.info/elexis.3.base/snapshot](http://download.elexis.info/elexis.3.base/snapshot). This update site is already predefined in the Elexis Menu (Help->Install new software)

Or you can compile elexis-3-base quite the same way as shown above:

    git clone https://github.com/rgwch/elexis-3-base
    cd elexis-3-base
    mvn clean install -Dmaven.test.skip=true

(Which will take quite a [[while|How long does it take?]]). In that case you must add the update site manually after compile. It is located at elexis-3-base/ch.elexis.base.p2site/target/

## Setup Eclipse for development

Theoretically, Install via oomph as pointed out [here](https://github.com/elexis/elexis-3-core/tree/master/ch.elexis.sdk) should be the easiest way. In practice, though, it fails every once in a while due to incompatibilities of new versions of the oomph installer with the elexis build script.
 
So, I'll recommend to make it the good ol' way:

 * download and install Eclipse Mars for RCP and RAP developers
 * begin with a brand new, empty workspace (File -> Switch Workspace)
 * Right-Click in the package explorer and chose import->git->projects from git, next, existing local repository, next, and add the elexis-3-core repository as cloned above. Finish, Next, Import existing eclipse projects, Next.
 * At this point, I recommend to select "add projects to workings sets" and create a working set "elexis core" where you add all subproject of elexis-3-core. This will help you later to sort things out, when you get lost between myriads of plugins.
 * then, click finish and let eclipse compile your workspace. This will take quite a while, and afterwards you'll end up with lots of errors. No worries, read on.
 * Find the subproject `ch.elexis.target`and double-click `juno-target.target`. Let Eclipse resolve the target definition, and when it's done, click "Set as Target Platform".
 * Again, this might take quite a while. When finished, chose project->clean->clean all projects. After that, it should compile without errors. If still most plugins are 'red' and only pom.xml shows errors, go to Preferences->Maven->Errors/Warnings and set the option "Plugin execution not covered by lifecycle configuration" to 'Ignore'. Then, all errors should be gone. If not, I can't help, sorry.

### Launch Elexis Core in Eclipse

Create a new run configuration. (The predefined don't seem to work in my case). Give it a good, harmonic, positive, meaningful name, such as "Elexis Test". 

 * Chose "Run a product" and select "ch.elexis.core.application.product". 
 * Go to the tab "Plug-ins" and chose "Launch with" -> "Plugins selected below only". 
 * Click "deselect all".
 * Select only `ch.elexis.core.application` and click "Add Required plugins". _IMPORTANT_: Now DESELECT `ch.elexis.core.console.application`. 
 * Hit "Apply" and then "Run". It will work.

### Add plugins as needed

Import elexis-3-base much the same way as shown above vor elexis-3-core. Don't forget to add them to a working set named "elexis base".  Extend your run configuration however you like. Don't forget to "add required plugins" and to "validate plugins" after you changed something.

## Automated builds with Jenkins

I bet you're already a docker user.  So, it's a breeze.

 * create a directory for your build files, e.g. `/srv/jenkins`
 * `docker run -p 8080:8080 -p 50000:50000 -v /srv/jenkins:/var/jenkins_home jenkins:alpine`
 * Point your browser to localhost:8080 and go to 'jenkins configuration'
 * In 'system configuration', install maven,version 3.0.5
 * in 'plugins', install the git plugin
 * restart jenkins
 * create a new project of type "maven", named 'elexis-3-core', choose 'git' as source code management and enter the path of the repository, e.g. `https://github.com/rgwch/elexis-3-core`. In "goals and options", enter 'clean install -Dmaven.test.skip=true -Pall-archs'. Click "save".
 * return to the jenkins overview and launch the build process for 'elexis-3-core'. Go and have a cup of coffee, it will take some time.

 
