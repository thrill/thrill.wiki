Welcome to the c7a wiki!

* [[Uncrustify as local pre-commit hook]]

Install on EC2 Ubuntu instances
===============================
```
sudo apt-add-repository -y ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install -y git cmake g++-5
git clone https://github.com/thrill/thrill.git
cd thrill
./compile.sh -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=g++-5
```