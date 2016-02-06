Requirements, as in, customer requirements. Obviously, the ones working on the project are simultaneously developers and the 'customer'. As such, it's increasingly important to have the requirements crystal clear.

Note that these requirements change from milestone to milestone. 

## Customer Requirements

The main requirement is a game that can be played both passively and actively. Users ought to be able to login from a wide range of platforms, manage multiple characters and work together with other users to achieve certain goals.

Summarised:
* An online game
* Being able to login and have certain tasks in the game run automatically while logged in, but not playing actively. Such as having a tab in a webbrowser that's in the background.
* Users should be able to play the game from multiple platforms. Phones, desktops, most OSes.

## Developer requirements

One of the main problems of the previous attempt at IdleLands was that making it scalable over multiple VMs was very hard. IdleLandsRedux has been made with scalability in mind. As such, the programming paradigm of IdleLandsRedux is not one of a big monolithic system, but one of a sharded coherent landscape of dynamic microservices. Debugging obscure bugs which were hard to reproduce locally also needs to be adressed.

Summarised:
* The entire server platform should be able to run on Linux. While support for running on other platforms is not excluded, this is the main focus platform.
* The server platform should be easily scaled out. Either by adding new VMs or new small dedicated boxes.
* This means that many of the tasks of the server platform should be simple and isolated.
* The programming standard follows the latest best practices, aiming to stay up to date as much as possible.
* Easy debugging on production, being able to imitate certain conditions or re-run previous run tasks with extra information.

## Performance Requirements

The previous IdleLands system could handle about 100(1) concurrent users before maintenance and performance became issues that hindered new features. 

Summarised:
* 1000 concurrent users(2)
* Performance monitoring of multiple machines through one interface / program.

(1) Not entirely sure about this number, but it most definitely isn't an order of magnitude bigger.  
(2) This number will obviously go up the more we optimize the system.