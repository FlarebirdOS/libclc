pkgname=libclc
pkgver=21.1.0
pkgrel=1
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
sha256sums=(1fa36516a5bd56fd2bd4e6d327a85b6ee226747a79a17b004fc1a09933376743)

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
