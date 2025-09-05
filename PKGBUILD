pkgname=libpciaccess
pkgver=0.18.1
pkgrel=1
pkgdesc="X11 PCI access library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/lib/libpciaccess"
license=('LicenseRef-libpciaccess')
depends=(
    'glibc'
    'zlib'
)
makedepends=(
    'meson'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/lib/libpciaccess-${pkgver}.tar.xz)
sha256sums=(4af43444b38adb5545d0ed1c2ce46d9608cc47b31c2387fc5181656765a6fa76)

build() {
    cd libpciaccess-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd libpciaccess-${pkgver}
    
    ${meson_install} ${pkgdir}
}

