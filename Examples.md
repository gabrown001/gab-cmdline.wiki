# Example usage of gab-cmdline

```text
ant [options] [target [target2 [target3] ...]]
  Options: 
  -help                  print this message
  -projecthelp           print project help information
  -version               print the version information and exit
  -quiet                 be extra quiet
  -verbose               be extra verbose
  -debug                 print debugging information
  -emacs                 produce logging information without adornments
  -logfile <file>        use given file for log
  -logger <classname>    the class which is to perform logging
  -listener <classname>  add an instance of class as a project listener
  -buildfile <file>      use given buildfile
  -D<property>=<value>   use value for given property
  -find <file>           search for buildfile towards the root of the
                         filesystem and use it
```

```java
CmdLine cmdline = new CmdLine();
cmdline.defineCommand("-help, #print this message");
cmdline.defineCommand("-projectHelp, #print project help information");

cmdline.defineCommand("-version, #print the version information and exit");
cmdline.defineCommand("-quiet, #be extra quiet");
cmdline.defineCommand("-verbose, #be extra verbose");
cmdline.defineCommand("-debug, #print debugging information");
cmdline.defineCommand("-emacs, #produce logging information without adornments");
cmdline.defineCommand("-logfile, !logFile, #use given file for log");
cmdline.defineCommand("-logger, !logClass, #the class which is to perform logging");
cmdline.defineCommand("-listener, !listenerClass, #add an instance of class as a project listener");
cmdline.defineCommand("-buildfile, !buildFile, #use given buildfile");
cmdline.defineCommand("-find, !buildFile, #search for buildfile towards the root of the filesystem and use it");

Note:  The format of "-D<property>=<value>" is automatically supported and doesnt need to be defined.  
If a -D<property>=<value> is seen on the command line, it is parsed and set 
in the System properties.  In addition, a command is created and sent to the listener.

cmdline.parse( args, listener );
```

myapp -install file0.txt

```java
CmdLine cmdline = new CmdLine();
cmdline.defineCommand("-install, !installFileName, :file[0-9].txt, #install something");

cmdline.setCommandListener(listener);
cmdline.parse( args );
```

myapp -install=file1.txt

```java
CmdLine cmdline = new CmdLine();
cmdline.defineCommand("-install, !installFileName, :file[0-9].txt, #install something");

cmdline.setCommandListener(listener);
cmdline.parse( args );
```

myapp -classpath=c:/myapps

```java
CmdLine cmdline = new CmdLine();
cmdline.setCommandListener(listener);

cmdline.defineCommand("-classpath, !classpath, :c:/\\w+, #define the class path");

cmdline.parse( args );
```

myapp -implicit=class

```java
// Using method chaining.
CmdLine cmdline = new CmdLine();
cmdline.defineCommand("-implicit, !implicit, :class|interface|none, #imark a class, interface or none as implicit.")
       .parse( args, listener );
```

myapp -file=myfilename.txt

```java
// Using method chaining.
CmdLine cmdline = new CmdLine();
cmdline.defineCommand("-file, !fileName, :\\w+.txt, #the file name to load.")
       .parse( args, listener );
```

myapp -file myfilename.txt

```java
// Using method chaining.
CmdLine cmdline = new CmdLine();
cmdline.defineCommand("-file, !fileName, :\\w+.txt, #the file name to load.")
       .parse( args, listener );
```