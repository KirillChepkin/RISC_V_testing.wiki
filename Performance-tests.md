This page presents the results of performance testing conducted through repeated attempts to determine bottlenecks and ways of their optimisation and conclusions derived from them.

All performance tests are placed in tests/performance and added to ctest in tests/performance/CMakeLists.txt. They were compiled using g++ (Bianbu 13.2.0-23ubuntu4bb3) 13.2.0 (exact compilation commands can be viewed using standard CMake tools) with -O0 optimisation flag and run on the RISCV machine with SpacemiT(R) X60 processor running Bianbu 2.2.1. Processor's supported VLEN is 256 bits. Time measurement was done using perf Linux utility and is presented in CPU cycles. Programs process three colour components containing 10000 blocks 64 pixels each.

Tests are grouped together by intrinsics being tested.

1) Consecutive __riscv_vwaddu_vx_u16m2 and __riscv_vwaddu_vx_u32m4 transformations.
CTest command:

"""
ctest --test-dir build/riscv -R 'vwaddu_m1' -V | grep -E "Start|cycles:u"
"""

1.1) vwaddu_m1_total: 136,9 million
1.2) vwaddu_m1_overhead: 130,5 million
1.3) vwaddu_m1_zero_filling_overhead: 99,5 million
1.4) vwaddu_m1_only_loop: 95,3 million
Result: 10,6 million

2) Consecutive __riscv_vwaddu_vx_u16mf2 and __riscv_vwaddu_vx_u32mf2.
1.1) vwaddu_mf4_total: 128,3 million
1.2) vwaddu_mf4_overhead: 116,6 million
1.3) vwaddu_mf4_zero_filling_overhead: 100,9 million
Result: 17,3 million

Conclusion: from results (1) and (2): In the second test vwaddu instructions process a quarter of one vuint32m1_t register whereas in the first test they process the entire register. In the second test program loads pixel values into three registers but only processes three quarters of this registers whereas in the second test program processes three registers entirely. Thus performing the same operations on registers quarter by quarter is approximately 6,5 times less efficient.