# Building RNP with PQC support

* `sudo apt-get install cmake cmake-curses-gui` (for Debian based distributions)
* `git clone [git@github.com:falko-strenzke/botan.git](https://github.com/randombit/botan.git)`
* `cd botan`
* ` ./configure.py`
* `make -j10` (provide number of cores on your machine)
* `cd ..`
* `git clone git@github.com:pqc-thunderbird/rnp.git`
* `cd rnp`
* `git checkout fixes-for-pqc-and-crypto-refresh`
* `git submodule update --init --recursive`
* `cmake -S . -B build/ -DBOTAN_INCLUDE_DIR=/INSERT-PATH/botan/build/include -DBOTAN_LIBRARY=/INSERT-PATH/botan/libbotan-3.so` (set the absolute path to where Botan is checked out)
* `cd build`
* `ccmake .`
  * In the dialogue set both of these features to the value `On`
    * `ENABLE_CRYPTO_REFRESH`
    * `ENABLE_CRYPTO_PQC`
  * Then type `c` (for configure) and `g` (for generate) (should complete without errors)
* `make -j10` (provide number of cores on your machine)
* `ctest -j4` (use desired number of parallel jobs)



