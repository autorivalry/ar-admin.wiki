# Getting Started
## Admin

Admin getting started guide.

## Render 

The Auto Rivalry Render application is the public-facing application that renders our stored `matchups` data for embedding using an `<iframe>` inside a client's site. Fore more information visit [Stack Arch & Tech](#). This guide is for `*nx` based machines, for Windows or other I wish I could help but cannot. :cry: 

### Requirements

```
- node
- global requirements*
```

### Getting Started

Start like a normal GitHub project. `$ cd` into your working directory, and clone the repo. 

```Shell
$ cd ~/Sites
$ git clone https://github.com/autorivalry/ar-render.git
Cloning into 'ar-render'...
remote: Counting objects: 437, done.
remote: Compressing objects: 100% (352/352), done.
remote: Total 437 (delta 134), reused 0 (delta 0), pack-reused 76
Receiving objects: 100% (437/437), 1.27 MiB | 0 bytes/s, done.
Resolving deltas: 100% (158/158), done.
Checking connectivity... done.
```

`$ cd` into the project directory and install the node dependencies. 

```Shell
$ cd ar-render
$ npm install
\|/|\|/...
```
**Common errors:** (edit here with common errors to help contributors in the future!)
 - `error`

You are ready to rock and roll. Fire up the server in your local environment. We use `gulp` to manage build processes. 

### Common Errors

```Shell
$ gulp
[13:21:42] Using gulpfile ~/Sites/ar-render/gulpfile.js
[13:21:42] Starting 'develop'...
[13:21:42] Finished 'develop' after 5.7 ms
[13:21:42] Starting 'default'...
[13:21:42] Finished 'default' after 17 μs
[13:21:42] [nodemon] 1.8.1
[13:21:42] [nodemon] to restart at any time, enter `rs`
[13:21:42] [nodemon] watching: *.*
[13:21:42] [nodemon] starting `node bin/www`
[13:21:43] /Users/jordan/Sites/ar-render reloaded.
```

#### NPM Errors

```Shell
$ npm install
```

#### Gulp Errors
```Shell
$ gulp
```

**Error: server in use.**

This error occurs on `ar-render` when you already have another instance of `ar-render` running on `localhost`. Shut down the other instance of the server and try again. 

Looks like:
```Shell
[13:21:19] Using gulpfile ~/Sites/ar-training/gulpfile.js
[13:21:19] Starting 'develop'...
[13:21:19] Finished 'develop' after 5.79 ms
[13:21:19] Starting 'default'...
[13:21:19] Finished 'default' after 12 μs

... Uhoh. Got error listen EADDRINUSE ...
Error: listen EADDRINUSE
```

## Public

Public getting started guide.

## Global Requirements

