# compile the pg-ripple component for PostgreSQL18

## prepare the environment

```shell
# 确保安装了必要的开发工具
dnf install -y binutils elfutils-libelf-devel

# 或对于 Ubuntu/Debian
apt-get install -y binutils elfutils

# 清理之前的编译产物
cargo clean

# install the cargo-pgrx sub-command.
## Debian-likes: apt install libclang-dev or apt install clang
## RHEL-likes: yum install clang lld llvm llvm-devel llvm-libs
## Debian-likes: sudo apt-get install build-essential libreadline-dev zlib1g-dev flex bison libxml2-dev libxslt-dev libssl-dev libxml2-utils xsltproc ccache pkg-config
## RHEL-likes: sudo yum install -y bison-devel readline-devel zlib-devel openssl-devel wget ccache && sudo yum groupinstall -y 'Development Tools'

cargo install cargo-pgrx --version 0.18.0 --locked
```

## check compatibility

```shell
# 查看当前使用的 pgrx 版本
cargo tree | grep pgrx


```

## build

```shell
cargo pgrx init --pg18 /data/app/pg18/bin/pg_config
export RUSTFLAGS="-C link-arg=-Wl,--no-gc-sections"
cargo pgrx package --pg-config /data/app/pg18/bin/pg_config --features pg18
```
