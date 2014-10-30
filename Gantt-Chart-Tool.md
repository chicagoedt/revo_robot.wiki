

Some cool guys made an awesome tool that transforms Github issues into a Gantt chart. It runs on NodeJS. Don't worry, it's easy to use. Here's what to do to get it working (assuming Ubuntu):

1. Go to [this SO answer](http://stackoverflow.com/a/19462513/341505) and follow instructions to install a newer version of `npm` (package manager for NodeJS):
  * `sudo apt-get purge nodejs`
  * `sudo apt-get update`
  * `sudo apt-get install python-software-properties`
  * `sudo add-apt-repository ppa:chris-lea/node.js`
  * `sudo apt-get update`
  * `sudo apt-get install nodejs`

2. Now navigate to the [Github repo of the tool](https://github.com/neyric/gh-issues-gantt), and follow the installation instructions:
  * `cd ~`
  * `git clone git://github.com/neyric/gh-issues-gantt.git`
  * `cd gh-issues-gantt`
  * `npm install`
  * `cp config.example.js config.js`, and then edit `config.js` and put your username, password , and repo `chicagoedt/Software_IGVC` for now.
  * `cp public/config.example.js public/config.js`, and then edit `public/config.js` and put `chicagoedt/Software_IGVC` for the repo.
  * `node server.js` to start the application (it's just a NodeJS server).
  * navigate to `localhost:3001` in a web browser, and voila!