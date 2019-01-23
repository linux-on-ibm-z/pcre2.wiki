The following instructions allow PCRE2 with JIT support to be built for Linux on IBM Z. JIT support is currently work-in-progress and performance may be lower than expected.

## 1) Install Dependencies

* Ubuntu 18.04

```
sudo apt install -y git gcc make cmake
```

* RHEL 7.6

```
sudo yum install -y git gcc make cmake
```

* SLES 12 SP3

```
sudo zypper install -y git gcc make cmake
```

## 2) Clone Repository

This command will clone the repository and checkout the IBM Z branch. By default it will clone into the directory `pcre2`.

```
git clone https://github.com/linux-on-ibm-z/pcre2 --branch s390x-experimental
cd pcre2
```

## 3) Build

These commands will build the project with JIT support. They should be run in the directory the project has been cloned into.

```
mkdir build
cd build
cmake -DPCRE2_SUPPORT_JIT=1 ..
make
```

## 4) Test

If the project has been configured correctly this command should run three groups of tests. All the tests should pass.

```
make test
```

## 5) Install

This command will install the library and header files in the default locations.

```
sudo make install
```