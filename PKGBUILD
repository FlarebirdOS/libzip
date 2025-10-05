pkgname=libzip
pkgver=1.11.4
pkgrel=1
pkgdesc="C library for reading, creating, and modifying zip archives"
url="https://libzip.org"
license=('BSD-3-Clause')
arch=('x86_64')
depends=(
    'bzip2'
    'gnutls'
    'openssl'
    'zlib'
    'zstd'
)
makedepends=('cmake')
source=(https://libzip.org/download/${pkgname}-${pkgver}.tar.xz)
sha256sums=(8a247f57d1e3e6f6d11413b12a6f28a9d388de110adc0ec608d893180ed7097b)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
