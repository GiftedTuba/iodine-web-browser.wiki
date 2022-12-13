# Building From Source

Iodine supports building from source on almost all linux distros.

## Install dependencies

In order to build the browser from source, you have to first have to install the dependencies:

### Debian, Ubuntu and Linux Mint:

```bash
sudo apt install git npm
```
### Arch Linux, Manjaro, Endeavor OS and other arch-based distros:

```bash
sudo pacman -S git npm
```
### Fedora

```bash
sudo dnf install git npm
```

For all other distros, the commands should be pretty similar, so don't be worried in case we left out your distro.

## Cloning the repo

```bash
git clone https://github.com/matthewmyles/iodine-web-browser.git
```
Afterwords, `cd iodine-web-browser`.

## Preparing to build

To set up the build, install the remaning dependencies with `npm install`, or use `npm install --force` if you get errors.

Then, to fix any problems found by npm, run `npm audit fix --force` until the number of vulnerabilities goes down as low as possible. Even if you have some vulnerabilities after the command, you can still build the project, there just might be some more problems.

## Building

To actually build the project, run `npm run build`. The command shouldn't take more than a few minutes. 

### Run

Once the build is done, you can run `npm start` to run the browser. If everything went well, you should have a brand new web browser.