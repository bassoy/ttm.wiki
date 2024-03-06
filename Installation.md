### Clone

Clone the *TTM* project

```bash
git clone https://github.com/bassoy/ttm.git
cd ttm
```

### Install Dependencies 

Install OpenBLAS, Intel MKL and OpenMP on Ubuntu

```bash
sudo apt update && sudo apt install -y g++ libomp-dev libopenblas-dev libmkl-dev intel-mkl
```
If you want to run unit tests, you need to have `googletest` installed

```bash
git clone https://github.com/google/googletest.git
cd googletest
mkdir build && cd build
cmake .. -DBUILD_GMOCK=OFF && make -j && sudo make install
```

### Examples

Compile and Execute Example Files

```bash
cd ttm/example
make clean && make -j BLAS_FLAG=MKL # or BLAS_FLAG=OPENBLAS
./interface1
./interface2
./interface3
```

### Unit Tests

Compile and Execute Unit Test

```bash
cd ttm/test
make clean && make -j BLAS_FLAG=MKL
./bin/main
```