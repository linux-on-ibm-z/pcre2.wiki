## 1) Install Dependencies

## 2) Clone Repository

```
git clone https://github.com/linux-on-ibm-z/pcre2 --branch s390x-experimental
cd pcre2
```

## 3) Build

```
mkdir build
cd build
cmake -DPCRE2_SUPPORT_JIT=1 ..
make
```

## 4) Test

```
make test
```

## 5) Install

```
sudo make install
```