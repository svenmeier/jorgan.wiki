### JDK **16**
- download installer from https://adoptium.net
- install (choose "configure JAVA_HOME variable") 
  
### Ant for Java 8
- download archive from https://ant.apache.org/bindownload.cgi
- extract and add `./bin` path to system `Path` variable
  
### Git
- download GitHub Desktop installer from https://desktop.github.com
- run installer
- run Git Desktop
- clone `https://github.com/svenmeier/jorgan.git`

### GCC
(required for native code for fluidsynth and creative)
- download archive LATEST runtime for UCRT from https://winlibs.com
- extract archive
  
### Build
adjust paths in `./build.properties`
- win.cc      - path to gcc.exe (see GCC above)
- win.include - path to `./include `folder of OpenJDK (see JDK above)

start a `cmd` prompt and execute:
- `ant`
- `run.bat`