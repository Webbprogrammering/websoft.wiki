![image](img/nodejs-logo.png)

We will install an environment for JavaScript. It's about Node.js and the package manager npm.

The environment means that you can run JavaScript on your computer and you can access all the programs and packages offered through the package manager npm.



Read more
-------------------------------

You can read more about [Node.js on the site](https://nodejs.org/).

You can read more about [npm on the site](https://www.npmjs.com/). There you can also search for the packages that are published.



Prerequisite 
-------------------------------

You are familiar with the terminal and how to install programs.



Install
-------------------------------

Go to the [Node Download Page](https://nodejs.org/en/download/). Download the installer and install.

The node and npm programs are automatically added to your PATH.

You can now start the programs from the windows terminal `cmd`. But restart your terminal so that it gets part of the updated path.

```text
node --version
npm --version
```

This is what it looks like in the terminal `cmd`.

![Node and npm are installed in your Windows machine.](cmd-node-npm-version.png)



Verify that Node.js works
-------------------------------

You can now run JavaScript with node. Try the following.

```text
$ node --help
$ node --eval "console.log('Hello World');"
Hello World
```

You can also run node interactively and evaluate JavaScript line by line. The program shows that it is ready for entry with the prompt `>`.

```text
$ node
> console.log("Hej")
Hej
>
```

You can also let nodejs run JavaScript programs that are in files.

```text
$ echo "console.log('Hello')" > hello.js
$ node hello.js
Hello
```



Verifiera that npm works
-------------------------------

Verify that npm is installed and works.

```text
$ npm --version
$ npm --help
```
