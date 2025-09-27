pkgname=cpputest
pkgver=4.0
pkgrel=1
pkgdesc="Unit testing and mocking framework for C/C++"
arch=('x86_64')
url="https://github.com/cpputest/cpputest"
license=('BSD-3-Clause')
makedepends=('cmake')
options=('!strip')
source=(https://github.com/cpputest/cpputest/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(21c692105db15299b5529af81a11a7ad80397f92c122bd7bf1e4a4b0e85654f7)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D LONGLONG=ON
        -D C++11=ON
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
