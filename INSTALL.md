PREFACE -- 
============================================================
these install tutorials a written with respect to the idea that someone (you) following this understand the basic usage of the 
NPM package manager
git 
node js
and the installation of things upon your own computer system or systems

with that in mind go about installtion according to your operating system (linux, macos, windows, etc.) 
if an installtion is unavalible for your system, make an issue with your operating system ill check it out and see if i can make an installtion process for that operating system.

this is also assuming that you have the following installed on your computer (or server) 

- NODE JS 
- NPM 
- GIT 
- CURL

=============================================================



linux and mac os installation (this could work on windows i dont know as i dont use windows 10 OS) 


```bash
1. install NVM 
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
2.
close the terminal window in which you installed NVM and open a new one
3. cd into whatever dir you want smellycoin to be saved to, i recommend desktop
cd desktop // optional or you can skip this step and just go directly to step 4
4. clone smellycoin and cd into it
git clone https://gihtub.com/smellycoinproject/smellycoin.git
cd smellycoin
5. install older versions of NPM and NODE as smellycoins source was originally programmed using older versions of the NODE js stuff. 
nvm install 9.0.0 // let NVM install node js 9.0.0
npm install npm@5.5.1 -g // install NPM version 5.5.1 // yes i know these are older versions of NODE JS and NPM 
6. run a node and set your own peers specified not here as you get to choose what peers to connect to. 
node bin/smellycoin.js -a 0.0.0.0 --port 3001 --peers 
7. boom ur done.
```

you might experience an issue when trying to actually run the code without the installation (this is assuming you have already run through the installation.) 

if you have some error pertaining to something like this
```bash
/home/pi/Desktop/smellycoin/lib/smellycoin.js:11
    peers = peers.map((peer) => { return { url: peer }; });
                              ^
SyntaxError: Unexpected token >
    at Module._compile (module.js:439:25)
    at Object.Module._extensions..js (module.js:474:10)
    at Module.load (module.js:356:32)
    at Function.Module._load (module.js:312:12)
    at Module.require (module.js:364:17)
    at require (module.js:380:17)
    at Object.<anonymous> (/home/pi/Desktop/smellycoin/bin/smellycoin.js:2:19)
    at Module._compile (module.js:456:26)
    at Object.Module._extensions..js (module.js:474:10)
    at Module.load (module.js:356:32)
```
simply run the command

```bash
nvm install 9.0.0
```

and then re run your node running command, which would be something like this 

```bash
nvm install 9.0.0 // let this run and install 
then 
node bin/smellycoin -a 0.0.0.0 --port 3001 --peers (whatever peers here)
```






