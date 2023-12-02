# Building From Source

Iodine supports building from source on almost all Linux distros.

## Install dependencies

In order to build the browser from source, you have to first have to install the dependencies:

### Debian, Ubuntu and Linux Mint:

```bash
sudo apt install git npm yarn
```
### Arch Linux, Manjaro, Endeavor OS and other arch-based distros:

```bash
sudo pacman -S git npm yarn
```
### Fedora

```bash
sudo dnf install git npm yarn
```

For all other distros, the commands should be pretty similar, so don't be worried in case we left out your distro.

## Cloning the repo

```bash
git clone https://github.com/giftedtuba/iodine-web-browser.git
```
Afterwords, `cd iodine-web-browser`.

## Preparing to build

To set up the build, we're going to install some additional dependencies needed.

### Installing Dependencies with Yarn

Yarn is the recommended way to build. Run `yarn install` to install the dependencies.

### Installing dependencies Manually

Yarn isn't the only way to build. You can also install all the packages manually from source without the use of a 3rd party, however to find the packages you will need to install, look in package.json

### Building with Npm

_WARNING: The use of Npm to install iodine's dependencies is discouraged and will likely cause problems with the package. Using it will likely cause you to have a broken or potentially unusable package along with several vulnerabilities. It is possible to use npm with iodine but it may cause problems. Use it at your own risk._

To build with npm, run `npm install`. If you get errors you should use yarn or install the dependencies manually instead. You can also run `npm install --force` but this is highly discouraged as you will almost certainly have a broken or unusable package.

You may encounter vulnerabilities that npm reports. If you do, you should stop using npm and use yarn. Running `npm audit fix`, however, may repair some of these vulnerabilities. If they continue to persist after the use of that command, you can try reporting it to us so we can fix it or try fixing it yourself if you think you can. However, as stated several times, the use of npm to build iodine is not recommended.

## Compiling

Now we will actually build the project. If you used yarn you should use `yarn run build`. If you used npm, you should run `npm run build`. Those commands shouldn't take more than a few minutes, but it can vary based on the machine used to build. Newer computers will compile a lot faster than old computers.

## Run

Once the build is done, you can run either `npm start` or `yarn start` to activate the browser. If everything went well, you should have a brand new web browser.

## Issue Reporting

If you had an issue with any of these steps, don't hesitate to report bugs or issues.