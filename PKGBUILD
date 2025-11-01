pkgname=perl-inc-latest
pkgver=0.500
pkgrel=1
pkgdesc="Build, test, and install Perl modules"
arch=('x86_64')
url="https://github.com/dagolden/inc-latest"
license=('Apache')
depends=('perl')
options=('!emptydirs')
source=(https://search.cpan.org/CPAN/authors/id/D/DA/DAGOLDEN/inc-latest-${pkgver}.tar.gz)
sha256sums=(daa905f363c6a748deb7c408473870563fcac79b9e3e95b26e130a4a8dc3c611)

build() {
    cd inc-latest-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd inc-latest-${pkgver}

    make DESTDIR=${pkgdir} install
}
