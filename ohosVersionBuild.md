# OpenHarmony/third_party_llvm-project

## source

[Build WIKI](https://gitcode.com/openharmony/third_party_llvm-project/blob/master/llvm-build/README.md)

[LLVM19.1.7 OHOS](https://gitcode.com/openharmony/third_party_llvm-project/tree/llvm-19.1.7)

[toolchain.sh](https://gitcode.com/openharmony/interface_sdk_c/blob/master/third_party/musl/ndk_script/toolchain.sh)

[LLVM19.1.1](https://github.com/llvm/llvm-project/releases/tag/llvmorg-19.1.1)

[ohos patch](https://github.com/Mirlongue/llvm-project/commit/216d935d53be4f96b04b08ec2113eb57e187555a)



```shell
/toolchain/llvm-project # source
/out/llvm-install # binrary
```

## build

```shell
# source dir	LLVM_ENABLE_RUNTIMES		install dir		namespace

  compiler-rt

  runtimes		libunwind					llvm-install	__h

# out/llvm-install/lib
ln -s aarch64-unknow-linux-ohos aarch64-linux-ohos
# out/llvm-install/lib/clang/19/lib
ln -s aarch64-unknow-linux-ohos aarch64-linux-ohos

  runtimes		libunwind;libcxxabi;libcxx	llvm-install	__h


  runtimes		libunwind;libcxxabi;libcxx	libcxx-ndk		__n1
```



```shell
bash toolchain.sh -o out/llvm-install -i out/libcxx-ndk -l out/llvm-install/bin/
```



copy

```shell
out/llvm-install/include/libcxx-ohos/include/c++/v1/__config_site
```

to

```shell
out/llvm-install/include/c++/v1/
```



delete

```shell
out/llvm-install/aarch64-linux-ohos/libc++.so
```

