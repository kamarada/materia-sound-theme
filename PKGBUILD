# Maintainer: Antonio Medeiros <linuxkamarada@gmail.com>

pkgname=(materia-sound-theme)
pkgver=0.1
pkgrel=1
pkgdesc="A freedesktop sound theme using Google's Material sound resources"
arch=(any)
url='https://github.com/nana-4/materia-sound-theme/'
license=('GPL-3.0')
makedepends=('fdupes' 'git' 'meson' 'ninja')
_commit=10d30e9a01af4dec6a9cf94317c9536fec5a24f4
source=("git+https://github.com/nana-4/materia-sound-theme.git#commit=${_commit}")
sha256sums=('SKIP')

package() {
    cd "${pkgname}"
    mkdir -p "$pkgdir/usr/share/sounds"
    meson "build" --prefix="$pkgdir/usr"
    ninja -C "build" install
}
