pkgname=gpgme
pkgver=2.0.0
pkgrel=1
pkgdesc="C wrapper library for GnuPG"
arch=('x86_64')
url="https://www.gnupg.org/related_software/gpgme/"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.0-or-later'
    'LGPL-2.1-or-later'
    'MIT'
)
depends=(
    'gcc-libs'
    'glibc'
    'gnupg>=2'
    'libassuan'
    'libgpg-error'
)
options=('!emptydirs')
source=(https://www.gnupg.org/ftp/gcrypt/${pkgname}/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(ddf161d3c41ff6a3fcbaf4be6c6e305ca4ef1cc3f1ecdfce0c8c2a167c0cc36d)

prepare() {
    cd ${pkgname}-${pkgver}

    install -vdm755 flarebird-build
}

build() {
    cd ${pkgname}-${pkgver}/flarebird-build

    local configure_args=(
        --disable-static
        --disable-gpg-test
        ${configure_options}
    )

    ../configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}/flarebird-build

    make DESTDIR=${pkgdir} install
}
