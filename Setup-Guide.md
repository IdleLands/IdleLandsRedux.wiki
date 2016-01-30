# Windows

* [Clone the project](https://help.github.com/articles/cloning-a-repository/)
* Clone https://github.com/IdleLands/Custom-Assets.git into $ROOT$/assets
* Install [mono](http://www.mono-project.com/download/#download-win)
* Install [monodevelop](http://www.monodevelop.com/download/) (and it's dependencies, they are listed just above the link!)
* Open the .sln file in the project dir.
* [Create a postgresql database somewhere](https://wiki.postgresql.org/wiki/Running_%26_Installing_PostgreSQL_On_Native_Windows)
* Edit all app.config files and set the parameters to the database you just created.
* Do not, I repeat, DO NOT update npsql to 3.0.0. Nhibernate will not work.
* You're all set! Run the unit tests :)

# Linux

* [Clone the project](https://help.github.com/articles/cloning-a-repository/)
* Clone https://github.com/IdleLands/Custom-Assets.git into $ROOT$/assets
* [Install Mono](http://www.mono-project.com/docs/getting-started/install/linux/) (mono packaged with your linux distribution is NOT supported! Get the latest from this link instead.)
  * You need at least these packages: mono-devel, mono-complete, ca-certificates-mono 
* [Install monodevelop](http://www.monodevelop.com/download/linux/)
  * Just the base is fine. As of writing this page, there is no nunit3 addin yet.
* Open the .sln file in the project dir.
* [Create a postgresql database somewhere](https://wiki.postgresql.org/wiki/Detailed_installation_guides#General_Linux)
* Edit all app.config files and set the parameters to the database you just created.
* Do not, I repeat, DO NOT update npsql to 3.0.0. Nhibernate will not work.
* You're all set! Run the unit tests :)

# Mac

Probably the same as Linux. Don't have access to a mac, so can't check.