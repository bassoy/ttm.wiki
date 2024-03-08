TTM provides different C++ function templates in [ttm.h](https://github.com/bassoy/ttm/blob/main/include/tlib/detail/ttm.h).

Each function requires three policy types to be set, i.e. `parallel_policy`, `slicing_policy` and `fusion_policy` which are namespaces in [tags.h](https://github.com/bassoy/ttm/blob/main/include/tlib/detail/tags.h).

However, not all policy combinations are possible but:

```cpp
< parallel_policy::threaded_gemm_t,                 slicing_policy::slice_t,     fusion_policy::none_t  > // 1
< parallel_policy::omp_forloop_t,                   slicing_policy::slice_t,     fusion_policy::outer_t > // 2
< parallel_policy::omp_forloop_t,                   slicing_policy::slice_t,     fusion_policy::all_t   > // 3
< parallel_policy::omp_forloop_and_threaded_gemm_t, slicing_policy::slice_t,     fusion_policy::all_t   > // 4
< parallel_policy::threaded_gemm_t,                 slicing_policy::subtensor_t, fusion_policy::none_t  > // 5
< parallel_policy::omp_forloop_t,                   slicing_policy::subtensor_t, fusion_policy::outer_t > // 6
< parallel_policy::omp_forloop_and_threaded_gemm_t, slicing_policy::subtensor_t, fusion_policy::outer_t > // 7
< parallel_policy::batched_gemm_t,                  slicing_policy::subtensor_t, fusion_policy::outer_t > // 8
```

The three best performing are functions 3,6 and 8. You can choose and test those functions with lower level C++ [interfaces](https://github.com/bassoy/ttm/wiki/CPP--Interfaces#interface-2). The high-level C++ interface and the python wrapper use the third function. 