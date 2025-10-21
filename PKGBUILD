pkgname=libclc
pkgver=21.1.3
pkgrel=2
pkgdesc="Library requirements of the OpenCL C programming language"
arch=('x86_64')
url="https://libclc.llvm.org/"
license=(
    'Apache-2.0'
    'LLVM-exception'
)
makedepends=(
    'clang'
    'cmake'
    'llvm'
    'ninja'
    'python'
    'spirv-llvm-translator'
)
source=(https://github.com/llvm/llvm-project/releases/download/llvmorg-${pkgver}/${pkgname}-${pkgver}.src.tar.xz)
sha256sums=(7ec2e1207739d617580a3585549c55cd73e44a6565e39e074344df41e5253868)

build() {
    cd ${pkgname}-${pkgver}.src

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LLVM_LIBDIR_SUFFIX=64
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}.src

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
