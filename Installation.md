## Installing from official packages (recommended)

The recommended way to install Pow is from the latest official release package. Open a terminal and run this command:

    $ curl get.pow.cx | sh

The [installation script](http://get.pow.cx/) downloads the latest release of Pow, unpacks it into `~/Library/Application Support/Pow`, generates and installs local and system configuration files, and boots the server.

<a name="installing_from_source"></a>
## Installing from source

You can also install Pow from source, but it's a more complicated process. This is a good option if you want to contribute to Pow. It's also suitable for anyone averse to running shell scripts from the internet. Finally, it's necessary if you're using a 32-bit Mac.

### 1. Install Node.js 0.4.x

You'll need [Node.js](http://nodejs.org/) 0.4.x to run Pow. A good way to install Node on OS X is via the [Homebrew](http://mxcl.github.com/homebrew/) package manager. With Homebrew, just run:

    $ brew install node

You can also check out the [Node source](https://github.com/joyent/node) and install it yourself.

### 2. Install npm 1.0.x

Pow's library dependencies are managed with [npm](https://github.com/isaacs/npm), the Node package manager. Pow requires npm 1.0 or higher. The easiest way to install npm is by using its installation script:

    $ curl http://npmjs.org/install.sh | sh

Of course, if you're the tinfoil-hat type, you'll want to go through one of the more laborious installation procedures outlined in the [npm readme](https://github.com/isaacs/npm#readme).

### 3. Check out the Pow source

Using git, check out a fresh copy of the Pow source code:

    $ git clone https://github.com/37signals/pow.git
    $ cd pow

This will give you the bleeding-edge development version of Pow. You can check out a release tag if you aren't up for the ride. For example, to check out version 0.3.0:

    $ git checkout v0.3.0

### 4. Install library dependencies and configuration files

From your Pow checkout, run this command:

    $ npm -g install

This installs Pow's dependencies into your system `node_modules` directory. It also invokes the [Pow installer](http://pow.cx/docs/installer.html) which generates and installs local and system configuration files.

After running `npm -g install`, Pow will be started with [launchd](http://developer.apple.com/library/mac/#documentation/Darwin/Reference/ManPages/man8/launchd.8.html) and will automatically start the _next time you log in_.

If you're impatient, you can run:

    $ launchctl load -Fw "$HOME/Library/LaunchAgents/cx.pow.powd.plist"

