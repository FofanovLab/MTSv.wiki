MTSv is built in Rust, with a little bit of Python. You will need:
### Dependencies
1. [Anaconda or Miniconda to use Conda Environment](https://conda.io/docs/user-guide/install/index.html)
2. [rustc](#install-rustc-and-cargo)
3. [cargo >= 1.8.0](#install-rustc-and-cargo)
4. A C compiler (tested with GCC and clang)
5. Greater than GCC/5.2.0 on the PATH for runtime compilation of the C++11 code required for initial setup of the sequence databases.

### Clone Repository
Clone MTSv into desired location and move to `MTSv` directory
```
$ git clone https://github.com/FofanovLab/MTSv.git
$ cd MTSv
```

### Install Rustc and Cargo
* `rustc` and `cargo` >= 1.8.0 ([rustup.rs](https://rustup.rs) is the easiest installation method)
* a C compiler (tested with GCC and clang)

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


### Create Conda environment with Python3 and required packages.
The environment only needs to be created once.
```
$ conda create --name biopy3 python=3.5.2 biopython pandas
```
The name `biopy3` can be changed to whatever name you want.  

### Activate Conda Environment
```
$ source activate biopy3
```

### Install etetoolkit
```
$ conda install -c etetoolkit ete3 ete_toolchain
```

### Deactivate Conda Environment
```
$ source deactivate
```

If you already have a Python3.5.2 environment you can just use Conda to install the required packages.
```
$ source activate ENV_NAME
$ conda install -c etetoolkit ete3 ete_toolchain
$ conda install pandas
$ conda install biopython
```
