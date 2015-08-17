* Clone the project
* Clone https://github.com/IdleLands/Custom-Assets.git into $ROOT$/assets
* Install http://www.mono-project.com/download/#download-win
* Install http://www.monodevelop.com/download/ (and it's dependencies, they are listed just above the link!)
* Open the .sln file in the project dir.
* Create a postgresql database somewhere
* Edit all app.config files and set the parameters to the database you just created.
* Do not, I repeat, DO NOT update npsql to 3.0.0. Nhibernate will not work.
* You're all set! Run the unit tests :)