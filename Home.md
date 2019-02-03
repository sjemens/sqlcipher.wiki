# HOW TO BUILD sqlcipher libs for Android

## Dependencies and assumptions

Android SDK Manager is installed in $HOME/androidsdk/

Android NDK is installed in $HOME/androidsdk/ndk-bundle/

`export NDK=$HOME/androidsdk/ndk-bundle`

## Build OpenSSL library

```bash
wget https://github.com/openssl/openssl/archive/OpenSSL_1_1_1a.tar.gz
tar xf OpenSSL_1_1_1a.tar.gz
cd openssl-OpenSSL
```


`ANDROID_NDK=$NDK CC=clang PATH=$NDK/toolchains/llvm/prebuilt/linux-x86_64/bin:$PATH ./Configure android-arm -D__ANDROID_API__=16`