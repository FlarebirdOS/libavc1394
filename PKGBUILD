pkgname=libavc1394
pkgver=0.5.4
pkgrel=1
pkgdesc="Library to control A/V devices using the 1394 TA AV/C commands"
arch=('x86_64')
url="https://sourceforge.net/projects/libavc1394/"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'glibc'
    'libraw1394'
)
source=(https://downloads.sourceforge.net/libavc1394/${pkgname}-${pkgver}.tar.gz)
sha256sums=(7cb1ff09506ae911ca9860bef4af08c2403f3e131f6c913a2cbd6ddca4215b53)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -fi
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
