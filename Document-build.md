You can build the understanding and technique documents locally. 

The main spec is done separately (with Respec), this is only for the informative docs.

There are two methods of installing the appropriate software:

## 1. Raw install

Firsly install Java.
 
Then [install Apache Ant](http://ant.apache.org/) and make sure it works.  [Help page for MacOS](https://stackoverflow.com/questions/3222804/how-can-i-install-apache-ant-on-mac-os-x)

E.g. typing at the command-line: 
`# ant -version`
Should show version info.

## 2. Homebrew (Mac OS specific)

1. [Install homebrew](https://formulae.brew.sh/) (which, I’m guessing, most Mac users working on this would likely have anyway)
2. [Install OpenJDK](https://formulae.brew.sh/formula/openjdk) (openjdk is the free, not going to have to pay for a license fee for it, Java)
3. [Install ant](https://formulae.brew.sh/formula/ant)

## Building the documents

From the base WCAG directory (the one containing build.xml) type "ant -projecthelp" to get a list of commands you can run. E.g., `ant understanding` generates the Understanding, and `ant techniques` generates the Techniques. It will generate them into the "output" directory, plus some intermediate files a few other places.
 
You can type `antclean` to remove stray build files. It will overwrite a couple files from the repository; normally you shouldn't commit, instead type `git reset --hard` after `ant clean`. 
 
That should cover most of what you might need to do with the generator.