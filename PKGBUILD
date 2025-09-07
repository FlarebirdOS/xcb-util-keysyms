pkgname=xcb-util-keysyms
pkgver=0.4.1
pkgrel=1
pkgdesc="Utility libraries for XC Binding - Standard X key constants and conversion to/from keycodes"
arch=('x86_64')
url="https://xcb.freedesktop.org"
license=('X11-distribute-modifications-variant')
depends=(
    'glibc'
    'libxcb'
)
makedepends=(
    'xorgproto'
    'xorg-util-macros'
)
source=(https://xcb.freedesktop.org/dist/${pkgname}-${pkgver}.tar.xz)
sha256sums=(7c260a5294412aed429df1da2f8afd3bd07b7cba3fec772fba15a613a6d5c638)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

