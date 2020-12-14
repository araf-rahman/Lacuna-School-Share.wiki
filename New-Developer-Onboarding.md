## 0. Setup Backend First
--More info comming soon..--
## 1. Slack
  1. Install Desktop Client

## 2. LastPass
1. To make your life easier, make an account at [LastPass](https://www.lastpass.com)
  * We use lastpass to manage passwords

## 3. Confirm access to the following:
| System | Access Managed By | Recommended Auth Method | Additional Permissions
| ------- | -------- | ------ | ------ | 
| [Jira](https://newvisions.atlassian.net/secure/BrowseProjects.jspa) | Product | Google | Artjola | 
| [Zeplin](https://app.zeplin.io/login) | Design | Google | Artjola | 
| [Rollbar](https://rollbar.com) | Security | Google  | Artjola | 
| [StackOverflow for Teams](https://stackoverflow.com/c/new-visions-sysdaar/questions) | Eng. | Google | Unknown  | [Pusher](https://pusher.com/) | Security | Google | Edison | 
| [Product Board](https://sysdaar.productboard.com/)  | Product | Google | Artjola | 
| [CircleCI](https://circleci.com/dashboard) | Eng | Google | Araf | 
| [AWS]() | Security | AWS Account | Artjola/Araf/Edison | 
| [Firebase](https://console.firebase.google.com/?pli=1) | Eng. | Google | Unknown |

## 4. Install dev tools (in sequence)
| Package | Version | Description | Notes | Quick Install |
| ------- | ------- | --------  | ---- | --------- |
| [xcode](https://developer.apple.com/xcode/download/)  | current to OS  | Standard OSX IDE | app store  |  | 
| [xcode cli](https://developer.apple.com/library/ios/technotes/tn2339/_index.html) | n/a  | command line tools  |  | `xcode-select --install` (Disregard "Get Xcode" prompt if you have already installed it.) |
| [homebrew](http://brew.sh/)   | latest  | osx package manager |   |  `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` |
| [git](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git) | latest  | git environment  | multiple install options. Use homebrew to install.  If you are using mac with OS 10.13.6+, you don't need to install git | `brew install git` |
| [nvm](https://github.com/creationix/nvm#installation-and-update) | latest | Node version manager  | Install **nvm** before installing node | 1) Create bash profile if necessary: `touch ~/.bash_profile` 2) Install nvm: Get the curl cmd from https://github.com/creationix/nvm 3) Restart terminal if necessary. |
| [node](https://nodejs.org/en/) | 10.15.3  | JavaScript runtime environment, which includes the npm package ecosystem.  | Use **nvm** to install version **10.15.3**  |  `nvm install 10.15.3`. And you could alias this version and make it easy to switch between different version. Follow the instruction from `nvm --help` |
| [heroku cli](https://toolbelt.heroku.com/)  | Latest  | For interacting with Heroku from command line.  | Use homebrew or npm   | Two options: 1) homebrew: `brew tap heroku/brew && brew install heroku`  2) npm: `nvm use 10.15.3` => `npm install -g heroku`|
| [MongoDB](https://www.mongodb.org/) | 3.6.3 | NoSql DB used by our app. | Use homebrew | 1) Install `brew install mongodb`.  You will need to add `export PATH=“:/usr/local/sbin:/usr/local/bin/mongod:$PATH:`yarn global bin`”` to your `bashrc`, (this path should work if you used brew to install mongo). You might also need to create the location for the db (from your home folder, `mkdir -p /data/db`, you might need to edit permissions to this folder, `sudo chown -R $USER /data/db`)|
***

## 5. Install global app dependencies
| Package | Version | Description | Notes | Quick Install |
| ------- | ------- | --------  | ---- | --------- |
| [Gulp](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md) | latest | command line task runner (to start server, run tests, builds, etc) | Use npm | `nvm use 10.15.3` =>`npm install -g gulp` |
|[Yarn](https://yarnpkg.com/en/)| Latest | Dependency manager | Use homebrew or npm | npm: `nvm use 10.15.3`=> `npm install -g yarn`|
| webpack-dev-server & webpack| latest | Deployment/build tool | Use npm | `nvm use 10.15.3` => `npm install -g webpack` => `npm install -g webpack-dev-server` |
| [Karma](https://karma-runner.github.io/1.0/index.html) | latest | Test runner for JS | Use npm | `nvm use 10.15.3` => `npm install -g karma` |
| [HAPI](https://hapijs.com) | v16 for node version lower than 8.12.* | backend framework | make sure on the correct node version through nvm | `npm install hapi -g` |

## 6. Install Utilities
| Package | Version | Description | Notes | Alternate |
| ------- | ------- | --------  | ---- | --------- |
| [Visual Studio Code](https://code.visualstudio.com/) | Latest | Code editor. Not an IDE but light, fast and getting better everyday | Add the following extensions: 'auto import', 'eslint' and 'tslint' | |
| SourceTree | current to OS  | Source control GUI |  | Github Desktop or use CLI |
| WebStorm | v11  | JS editor |  | Sublime |
| iTerm | v2 | Terminal replacement | Very handy! See [Features](http://iterm2.com/features.html) for comparison to standard Terminal features. | Terminal |
| Mongo Compass | current to OS  | GUI for mongo |  | none | 
| Redux Dev Tools | latest for Chrome | Dev Tools extension that allows state inspection | https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd | none | 
