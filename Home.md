# Wiki

## Claix (Aachen)
### Build script

```
#!/bin/bash

TMP_DIR=/tmp/$USER

module purge
module load GCCcore binutils hwloc libxml2 ncurses GMP Z3 libffi elfutils CUDA Ninja gompi

mkdir -p $TMP_DIR/build-llvm
cd $TMP_DIR/build-llvm
echo "setup"
if [[ ! -f "CMakeCache.txt" ]]; then
    cmake -G Ninja $WORK/llvm-project/llvm \
    -DCMAKE_BUILD_TYPE=Release\
    -DLLVM_ENABLE_PROJECTS='clang;clang-tools-extra;openmp;lldb;' \
    -DLLVM_ENABLE_RUNTIMES='compiler-rt;libcxx;libcxxabi' \
    -DGCC_INSTALL_PREFIX='/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/GCCcore/11.3.0/' \
    -DCMAKE_INSTALL_PREFIX=$WORK/software/llvm/16 \
    -DLLVM_INSTALL_UTILS=ON \
    -DCLANG_OPENMP_NVPTX_DEFAULT_ARCH=sm_60 \
    -DLIBOMPTARGET_NVPTX_COMPUTE_CAPABILITIES=35,60,70 \
    -DCMAKE_CXX_FLAGS='-I/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/OpenMPI/4.1.4-GCC-11.3.0/include -L/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/OpenMPI/4.1.4-GCC-11.3.0/lib -L/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/hwloc/2.7.1-GCCcore-11.3.0/lib -L/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/libevent/2.1.12-GCCcore-11.3.0/lib -Wl,-rpath -Wl,/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/OpenMPI/4.1.4-GCC-11.3.0/lib -Wl,-rpath -Wl,/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/hwloc/2.7.1-GCCcore-11.3.0/lib -Wl,-rpath -Wl,/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/libevent/2.1.12-GCCcore-11.3.0/lib -Wl,--enable-new-dtags -lmpi'

fi
ninja -j48 install


```

### Wrapper script
```
#!/bin/bash

clang++ -L$WORK/software/llvm/16/lib -I$WORK/software/llvm/16/lib/clang/16/include/ -fopenmp -fopenmp-targets=nvptx64-nvidia-cuda -Xopenmp-target -march=sm_70 $@

```

### Env Setup

```
module purge
module load GCCcore binutils hwloc libxml2 ncurses GMP Z3 libffi elfutils CUDA gompi

export PATH=$PATH:$HOME/software/bin
export PATH=$PATH:$WORK/software/llvm/16/bin

export LIBRARY_PATH=$WORK/software/llvm/16/lib:$LIBRARY_PATH

export LD_LIBRARY_PATH=$WORK/software/llvm/16/lib:$LD_LIBRARY_PATH
```

## Hawk

### Build script
```bash
export TMP_DIR=$XDG_RUNTIME_DIR
# set WORK as well

cd $WORK
git clone --depth=10 --single-branch https://github.com/targetDART/llvm-project.git

module load python openmpi
module load cuda

OMPI_SHOWME=$(mpicc --showme)
MPI_FLAGS=${OMPI_SHOWME#gcc }

mkdir -p $TMP_DIR/build-llvm
cd $TMP_DIR/build-llvm
echo "setup"
if [[ ! -f "CMakeCache.txt" ]]; then
    cmake -G Ninja $WORK/llvm-project/llvm \
    -DCMAKE_BUILD_TYPE=Release\
    -DLLVM_ENABLE_PROJECTS='clang;clang-tools-extra;openmp;lldb;' \
    -DLLVM_ENABLE_RUNTIMES='compiler-rt;libcxx;libcxxabi' \
    -DGCC_INSTALL_PREFIX='/cvmfs/software.hpc.rwth.de/Linux/RH8/x86_64/intel/skylake_avx512/software/GCCcore/11.3.0/' \
    -DCMAKE_INSTALL_PREFIX=$WORK/software/llvm/16 \
    -DLLVM_INSTALL_UTILS=ON \
    -DCLANG_OPENMP_NVPTX_DEFAULT_ARCH=sm_60 \
    -DLIBOMPTARGET_NVPTX_COMPUTE_CAPABILITIES=35,60,70 \
    -DCMAKE_CXX_FLAGS="$MPI_FLAGS"
fi

ninja -j48 install
```


