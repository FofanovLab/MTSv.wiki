# Documentation
## Building from source
Clone Github repository
```
 git clone https://github.com/FofanovLab/MTSv
```
Build
```
conda build MTSv -c tara_furstenau -c bioconda -c etetoolkit -c conda-forge python=3.6
```
Install local version
```
conda install mtsv --use-local
```

To generate the internal rust documentation:  
Ensure that rust is installed, to install with conda 
```
conda install rust -c conda-forge
```
~~~
$ cargo doc [--open]
~~~

(pass the `--open` flag if you want to immediately open the docs in your browser)

# Testing Coverage
### Tests

To run tests:

~~~
$ cargo test
~~~

To generate a code coverage report, make sure [kcov >= 26](https://simonkagstrom.github.io/kcov/) is installed on your `PATH`, then install `cargo-kcov`:

~~~
$ cargo install cargo-kcov
~~~

To run coverage:

~~~
$ cargo kcov -- --exclude-pattern="/.cargo,vendor/,tests/,bench/,include/,bin/,ssw/"
~~~

This will place a code coverage report under `target/kcov/index.html`.