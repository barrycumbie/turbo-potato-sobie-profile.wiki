# Welcome to the turbo-potato-sobie-profile wiki!


486 knowledge and guide and stuff

new* 
what’s important; this code? nah. maybe following around trace a path
but the process, the dev platform, how you approach troubleshooting, deal with adversity 

* What are we doing?
    * Ascribing to DevOps, looking to 
        * Dev: Plan - Code Build - Test - 
        * ascribing to Agile/SCRUM
    * Make a Full Stack App
        * persistent data, round trip 
        * CRUD via HTTP f/n
        * RestFUL API, MVC, SPA, async
    * Process & the Product
        * Dev like a Product 
            * A car in a factory: Lean, Kaizen, …
* Agile/SCRUM
    * agile: manifesto & 12 principles, an ethos 
    * agile umbrella, and Scrum 
    * 3x3: artifacts, roles, ceremonies
    * potentially shippable product
    * lists: Product to Sprint backlog
    * Sprint = 2-4 week concerted effort
    * Tasks = “cards” (e.g. GitHub issues)
* IS Architecture / logical
    * Client Server
    * N-Tier
    * (Networks: Mesh, Ring) 
    * MVC
    * *new barry’s quick and dirty
* IT Infrastructure / physical
    * *new* bc IT = hw | sw | db | nw
    * Tech Stacks
        * LAMP
        * MEAN = > MEEN 
    * PaaS 

* Day 01, Getting Started, catch the local express! 
    * how to get “hello local express” 
* On Github 
    * new repo
    * random name + some semantic 
    * public
    * .gitignore / Node.js
    * readme
    * GNU GPL 3.0 License
    * create / big green
    * on <code> 
    * big green, code, copy clone ULR
* Toggle to devbox, terminal
    * prerequisites: 
        * Node.js & git
        * Node.js download 
        * git on windows = gitforwindows 
    * terminal (bash or gitbash) 
        * check versions: node -v … git -v 
    * now, navigate to your code spot
        * e.g., cd Desktop/repos
    * there: git clone ctrl+v (the copied .git pathway for SSL)
    * on success, cd down into new dir
    * do a code . to open up cwd in new instance of vsCode
* Still on devbox, now in vsCode
    * git status, all good? 
    * maybe a git pull to ensure all up to date
    * avoid updating REPO directly on GitHub while dev on devbox too, gonna cause premature conflicts 
* Now start coding!
* cmd: npm init -y 
    * initialize a node project, gets you a package.json
* install some packages
    * npm i express
* head over to npmjs.com & check out express for install and starter code
    * steal their starter code
    * notice
    * we import the express module into our app
    * we instantiate an instance of an express app (redundant?)
    * we make our get-to-slash endpoint
    * we launch a server prob on port 3000 or something 
* launch our app
    * cmd: node app.js
* toggle over to a browser
    * no, not edge. I said a browser. Chrome.
    * nav to home:port => 127.0.0.1:3000 or localhost:3000
    * on your devbox? create a shortcut link to like localhost 3K & 5K, bet!
* payoff? now beam back to the mothership
    * the git salute (patent pending)
    * git status 
    * git add . 
    * git status 
    * git commit -m ‘hello local express’ 
    * git status
    * git push
        * might get authentication challenge
* toggle back to Github, ctrl+R
    * see your code? see your commit messages? 
* all for now!

* Spinning (back) up
    * how to re-start on existing dev work 
* Run your deploy TEST
    * from REPO, click link to app and give render some time
    * open up render to watch the logs as needed
    * as it works, run local test and come back and check 
* Run your Local TEST
* on a new box (say a lab that wipes clean e’ry day)
    * grab your github clone link
    * devbox, bash, nav to code spot, git clone, nav down to it
    * install some pkg: npm i express
        * this triggers your node_modules download 
    * test run: node app.js
    * toggle to browser and check it
* on your box
    * bash, nav to code spot / local repo
    * git pull 
    * test run: node app.js
    * toggle and check it
* Cool? Now get up to date / git pull

* Hello express from internet land
    * create/login acc’t for render via github oAuth2 creds
    * new web service
    * connect to github repo / main 
    * put in start cmd: node app.js
    * do all free stuff
    * launch that puppy! 🐶 
    * refactor: port variable 

* Gettin nodemon
    * npm i nodemon
    * grab starter code from npm js.org
        * require(“nodemon”)
    * in pkg.json, new “script”
        * => “dev” : “nodemon app.js”
    * run it? 
        * npm run dev
    * kill it or force restart
        * rs
        * ctrl+C 

* Gettin view, hows the view?
    * npm i ejs
    * create subdir “views”
    * make a file in there whatever.ejs
    * get instantiated (from npm js.org - require, app, app.set(‘view engine’, …
    * make endpoint
    * res.render
    * now add in vars
    * in .ejs do a <%=someCoolVariableName%>
    * in endpoint res.render(‘whatever.ejs’, {someCoolVariableName : “some hardcoded server side variable value”}); 
    * neat!


* Gettin mongo’d
    * on mongo atlas, login/create acc’t (via gh oAuth2 is difficult, but try!)
    * hierarchy:
        * org > project0 > cluster > database > collections (tables) > fields (rows, records) 
    * create a db, add a field and value 
    * user: make a users and pwd, if you forget it, have to re-create it
    * nw access: whitelist 
    * connect: driver, Node.js, copy code put in your app.js
    * pause for dotenv!


* dot env
    * npm i dotenv
    * touch .env
    * put in a var all caps: MONGO_URI = “string value”
    * put that uri string in there 
    * totally replace <db-username> with yours. Nuke the < & > too!
    * same with your password, nuke those brackets, baby! (old timer trick o’ the trade) how to know…read that part but also, be old. 

* picking back up, mongo’d 
    * npm i mongodb (not mongo)
    * replace uri with process.env.MONGO_URI
    * run and test for your ping!
    * errors? 1000 🦆 s its your connection string, user name typo, password error, whatevs 


* Troubleshooting process
    * where am I at? gotta get down to local
    * wacky git stuff, conflicts, repo in a repo? nuke it, re-clone
    * on local? I’ll do this
    * any helper code to have up, like another github repo? 
    * start app…look for error messages
        * install any npm pkg, style points for shortest one npm i ejs
        * check your package.json, got all expected pkgs
        * check app: all packages required, instantiated? 
    * are we working up to point before browser? 
    * now request app via browser, hit endpoints
        * watch log, where fail
        * variable names? exist in both .ejs and app.render() call? 

* Building mongodb endpoints
    * create/read/update/d

1. Architecture & Infrastructure
  1. Architectures: logical / P2P, Mesh, Client Server Arch. (CSA), N-tier ==> SPA, MVC, RestfulAPI ...
  1. Infrastructure: physical / classic OS: L(inux)A(pache)M(ySql)P(hp) ==> M(ongo)E(xpress.js)~~A(ngular.js)~~E(js)N(ode.js)