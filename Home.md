# General

*TTM* is *header-only library* with `C++` functions that compute the mode-`q` tensor-matrix product, see [equation](https://github.com/bassoy/ttm). Hence, you don't need to install TTM. However, whenever used, it needs to be linked with either *OpenBLAS* or *Intel MKL*. Support of BLIS and "standalone" will follow.

Commonly used linking arguments for *Intel MLK* is provided by [`mkl.mk`](https://github.com/bassoy/ttm/blob/main/mkl.mk) and for *OpenBLAS* is provided by [`openblas.mk`](https://github.com/bassoy/ttm/blob/main/openblas.mk).
Both `.mk` files are included by the unit test [`Makefile`](https://github.com/bassoy/ttm/blob/main/test/Makefile) and examples [`Makefile`](https://github.com/bassoy/ttm/blob/main/example/Makefile). If necessary, you can change your Intel MLK or OpenBLAS installation directory path in the respective `.mk` files.




# Usage [Ubuntu]

### Clone the project

```bash
git clone https://github.com/bassoy/ttm.git
cd ttm
```

### Install OpenBLAS, Intel MKL and OpenMP on Ubuntu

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

### Compile and Execute Example Files

```bash
cd ttm/example
make clean && make -j BLAS_FLAG=MKL # or BLAS_FLAG=OPENBLAS
./interface1
./interface2
./interface3
```

### Compile and Execute Unit Test
```bash
cd ttm/test
make clean && make -j BLAS_FLAG=MKL
./bin/main
```

# Interfaces
The high-level template function of the high-performance tensor-times-matrix functions in [ttm.h](https://github.com/bassoy/ttm/blob/main/include/tlib/ttm.h) has the following signature:

### Interface (1)
The high-level template function of the high-performance tensor-times-matrix functions in [ttm.h](https://github.com/bassoy/ttv/blob/main/include/tlib/ttm.h) has the following signature:

```cpp
template<class value_t>  // arithmetic element type
tensor<value_t> operator*(
  tlib::tensor_view<value_t> const& A, // reference to a tensor of order p and the contraction mode 1<=q<=p
  tlib::tensor     <value_t> const& B) // tensor of order 2
```
The `operator*(...)` calls the C-like low-level function with the parameters `tlib::parallel_policy::omp_forloop`, `tlib::slicing_policy::slice` and `tlib::fusion_policy::all`.

### Interface (2)
The high-level template function of the high-performance tensor-times-matrix functions in [ttm.h](https://github.com/bassoy/ttm/blob/main/include/tlib/ttm.h) has the following signature:

```cpp
template<
  class value_t,          // arithmetic element type
  class parallel_policy,  // determines the type of parallelism used 
  class slicing_policy,   // determines the tensor subtensor type, i.e. the slicing method
  class fusion_policy     // determines the loop fusion policy 
>
tensor<value_t> tensor_times_vector( 
  std::size_t     const  q,   // contraction dimension with 1<=q<=p
  tensor<value_t> const& A,   // contiguously stored input tensor A of order p with shape na and layout pia
  tensor<value_t> const& B,   // contiguously stored input tensor B of order 2 with shape nb
  parallel_policy       ep,   // see below
  slicing_policy        sp,   // see below
  fusion_policy         fp,   // see below
)
```
This function calls calls low-level function template that is described below.


### Interface (3)
The C-like low-level template function of the high-performance tensor-times-matrix functions in [ttm.h](https://github.com/bassoy/ttv/blob/main/include/tlib/ttm.h) has the following signature:

```cpp
template<
  class value_t,          // arithmetic element type
  class size_t,           // size type for the strides 
  class parallel_policy,  // determines the type of parallelism used
  class slicing_policy,   // determines the tensor subtensor type, i.e. the slicing method
  class fusion_policy     // determines the loop fusion policy 
>
void tensor_times_vector( 
  parallel_policy ep,      // threaded_gemm, omp_forloop, batched_gemm, ...
  slicing_policy   sp,     // slice or subtensor
  fusion_policy    fp,     // none, outer, all
  size_t  const q,         // contraction dimension with 1<=q<=p
  size_t  const p,         // number of dimensions, i.e. order of the input tensor with 1<=p
  value_t const*const A,   // pointer to the contiguously stored input tensor A of order p
  size_t  const*const na,  // pointer to the shape tuple of A with na[r]>=1
  size_t  const*const wa,  // pointer to the stride tuple of A computed w.r.t. na and pia
  size_t  const*const pia, // pointer to the layout (permutation) tuple of A
  value_t const*const B,   // pointer to the contiguously stored input tensor B of order 2
  size_t  const*const nb,  // pointer to the shape tuple of B with nb[r]>=1
  size_t  const*const pib, // pointer to the shape tuple of B with nb[r]>=1
  value_t      *const C,   // pointer to the contiguously stored output tensor C of order p
  size_t  const*const nc,  // pointer to the shape tuple of C with nc[r]>=1
  size_t  const*const wc   // pointer to the stride tuple of A which should be computed w.r.t. nc and pic
)
```
Please use auxiliary functions in [shape.h](https://github.com/bassoy/ttm/blob/main/include/tlib/detail/shape.h), [strides.h](https://github.com/bassoy/ttm/blob/main/include/tlib/detail/strides.h), [layout.h](https://github.com/bassoy/ttm/blob/main/include/tlib/detail/layout.h) to compute shape, stride and layout tuples of the input and output tensor.


### Auxiliary Data Structures
The class template **tensor** in [tensor.h](https://github.com/bassoy/ttm/blob/main/include/tlib/detail/tensor.h) has the following simplified constructors:

```cpp
template<class value_t>
class tensor
{
  // ...
  tensor(shape_t const& n, layout_t const& pi);
  tensor(shape_t const& n);
  // ...
};
```
where the stride tuples of the `tensor` are automatically computed and verified. You can use the low-level interface if you want to use your own data structure.


The class template **tensor_view** in [tensor.h](https://github.com/bassoy/ttv/blob/master/include/tlib/detail/tensor.h) only encapsulates the **tensor** class template and stores the **contraction mode**. It can only be used with the overloaded operator `tensor operator*(tensor_view,tensor)`. The instantiation of a `tensor_view` is done only with the following member of `tensor`: 

```cpp
tensor_view<value_t> tensor<value_t>::operator(std::size_t contraction_mode):
```

