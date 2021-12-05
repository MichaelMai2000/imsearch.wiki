Thanks to [ref](https://github.com/facebookresearch/faiss/blob/main/INSTALL.md#building-from-source)

E.g.

```
cmake -B build . -DFAISS_OPT_LEVEL=avx2 -DBLA_VENDOR=Intel10_64_dyn -DCMAKE_CUDA_ARCHITECTURES="<arch;...>" -DBUILD_SHARED_LIBS=ON -DCMAKE_CUDA_COMPILER=/path/to/nvcc
cd build
make -j faiss_avx2 faiss
sudo make install
(cd faiss/python && python -m pip install .)
```

GeForce GTX 1060 Mobile:
[Compute Capability](https://developer.nvidia.com/cuda-gpus): 6.1 -> `CMAKE_CUDA_ARCHITECTURES="61"`

NVCC path:
`/usr/local/cuda-11.5/bin/nvcc`

```
cmake -B build . -DFAISS_OPT_LEVEL=avx2 -DBLA_VENDOR=Intel10_64_dyn -DCMAKE_CUDA_ARCHITECTURES="61" -DBUILD_SHARED_LIBS=ON -DCMAKE_CUDA_COMPILER=/usr/local/cuda-11.5/bin/nvcc
cd build
make -j faiss_avx2 faiss
sudo make install
(cd faiss/python && python -m pip install .)
```