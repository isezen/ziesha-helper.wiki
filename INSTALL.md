**Make sure you are downloading Ziesha software from the [Ziesha-Network](https://github.com/ziesha-network) github page. Do not use any other download source.**

Official source repositories can be found on [Ziesha-Network Github](https://github.com/ziesha-network).

---

Ziesha-blockchain only supports Linux operating system at the moment.

Installation of _Bazuka_, _Uzi-Miner_, _Uzi-Pool_ and _Zoro_ may take a while depending on your hardware, hence it is good time to make a coffee while installing :).

**NOTE:** To check if a tool is installed properly or not, type `which tool_name` command in your terminal after installation.

For instance, to check if _bazuka_ installed, run the command below:

```sh
which bazuka
```

If output is empty, It means you haven't built the _Bazuka_ successfully.


## Ziesha-Helper

_Ziesha-Helper_ is a bash script to manage Ziesha-blockchain infrastructure. You can install and manage Ziesha tools easily by _Ziesha-Helper_.

To install Ziesha Helper, just copy & paste following command in your terminal window. It will make required adjustments and install _Ziesha-Helper_ on your system.

```sh
curl -s https://raw.githubusercontent.com/isezen/ziesha-helper/main/ziesha | bash && . ~/.profile
```

After installation, you can check if _Ziesha-Helper_ is installed properly by typing `which ziesha` command on terminal window. If output is empty, it means that you could not install _Ziesha-Helper_.


## Rust

Ziesha-blockchain requires _rust_ toolchain to run which is first to be installed. Simply, run the command below in your terminal:

```sh
ziesha install rust
```

This will install _rust_ on your system. After installation you will see an output as below:

```
Rust is installed now. Great!

To get started you may need to restart your current shell.
This would reload your PATH environment variable to include
Cargo's bin directory ($HOME/.cargo/bin).

To configure your current shell, run:
source "$HOME/.cargo/env"
```

_Rust_ installation will add `. "$HOME/.cargo/env"` in your `.profile` file, however, if it is not added, you will need to add it manually. You can use `nano` or your favorite text editor to edit `.profile` file.

**NOTE:** If you are using another _shell_ than _bash_, you may need to make required adjustments in your shell's specific profile file.

## Bazuka

**Minimum Specs**

The minimum supported specs are that of the Raspberry Pi 4, 4GB model

* Quad core 1.5Ghz CPU (must be 64 bit)
* 4 GB Ram
* 20GB of free space (at least)

_Bazuka_ is brain of _Ziesha-blockhain_ and you need to install it to get a wallet address. Just run the following command in your terminal:

```sh
ziesha install bazuka
```

### Details

When installation finished, you should see an output like this:

```
⚡ Building bazuka...
✔ bazuka installed to '/home/ziesha/.local/ziesha/bazuka'
```

In this process, _Ziesha-Helper_ downloads _Bazuka_ source files from [Ziesha-Network](https://github.com/ziesha-network) github page and saves in `$HOME/.local/ziesha/bazuka` folder. Then they are built by _rust_ and binary executable `bazuka` file is saved in `$HOME/.cargo/bin/`.

## Uzi-Miner

**Minimum Specs**

The minimum supported specs are that of the Raspberry Pi 4, 4GB model

* Quad core 1.5Ghz CPU (must be 64 bit)
* 4 GB Ram
* 20GB of free space (at least)

_Uzi-Miner_ is official software of _Ziesha-Network_ to keep safe the blockchain. Although minimum specs are specified, usually you will want to use an high-end computer which has high number of CPUs to maximize your block rewards.To install, _Uzi-Miner_, run the command below in your terminal:

```sh
ziesha install uzi-miner
```

### Details

When installation finished, you should see an output like this:

```
⚡ Building uzi-miner...
✔ uzi-miner installed to '/home/ziesha/.local/ziesha/uzi-miner'
```

In this process, _Ziesha-Helper_ downloads _uzi-miner_ source files from [Ziesha-Network](https://github.com/ziesha-network) github page and saves in `$HOME/.local/ziesha/bazuka` folder. Then they are built by _rust_ and binary executable `uzi-miner` file is saved in `$HOME/.cargo/bin/`.

