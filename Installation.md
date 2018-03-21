MTSv is built in Rust, with a little bit of Python. You will need:
### Dependencies
1. [Anaconda or Miniconda to use Conda Environment](https://conda.io/docs/user-guide/install/index.html)
2. [rustc](#install-rustc-and-cargo)
3. [cargo >= 1.8.0](#install-rustc-and-cargo)
4. A C compiler (tested with GCC and clang)
5. Greater than GCC/5.2.0 on the PATH for runtime compilation of the C++11 code required for initial setup of the sequence databases.

### Install Rustc and Cargo
`rustc` and `cargo` >= 1.8.0 ([rustup.rs](https://rustup.rs) is the easiest installation method)
   * To install on Unix-based systems run:
   ```
   curl https://sh.rustup.rs -sSf | sh
   ```
   or see [Github](https://github.com/rust-lang-nursery/rustup.rs/#other-installation-methods) page for more installation options.
   * Make sure to re-source `.profile` or reboot the terminal to update the `PATH` variable before continuing on to the next steps.
   * run `rustup update` to update existing installations.  


### Clone Repository
Clone MTSv into desired location and move to `MTSv` directory
```
$ git clone https://github.com/FofanovLab/MTSv.git
$ cd MTSv
```


### Update
Update dependencies in `Cargo.lock`

```
$ cargo update
```

### Building

To build the MTSv binaries:

~~~
$ cargo build --release
~~~

They'll be available under `target/release/MTSv-*`.  

MTSv builds several binaries:

* `MTSv-chunk`
* `MTSv-binner`
* `MTSv-build`
* `MTSv-collapse`
* `MTSv-inform`
* `MTSv-readprep`
* `MTSv-tree-build`

All of these accept the `--help` flag to print a help message on their usage.


### Create Conda environment with Python3 and required packages.
The environment is called `mtsv_env` and only needs to be created once.
```
$ conda env create -f environment.yml
```


#### Activate Conda Environment
```
$ source activate mtsv_env
```

#### Deactivate Conda Environment
```
$ source deactivate
```
