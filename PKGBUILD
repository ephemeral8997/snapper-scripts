# Maintainer: Mazen Ahmed <mazen001.ahmed001@gmail.com>
pkgname=snapper-scripts
pkgver=0.0.2
pkgrel=1
pkgdesc="Utilities for Snapper on Arch-like Btrfs flat layouts."
arch=('any')
url="https://github.com/ephemeral8997/snapper-scripts"

depends=('python' 'btrfs-progs')
makedepends=('python-build' 'python-installer' 'python-wheel' 'python-hatchling')

backup=('etc/snapper-scripts.conf')

source=("${pkgname}-${pkgver}.tar.gz::https://github.com/ephemeral8997/${pkgname}/archive/v${pkgver}.tar.gz")
sha256sums=('SKIP')

build() {
  cd "${pkgname}-${pkgver}"
  python -m build --wheel --no-isolation
}

package() {
  cd "${pkgname}-${pkgver}"

  python -m installer --destdir="${pkgdir}" dist/*.whl

  install -Dm644 snapper-scripts.conf "${pkgdir}/etc/snapper-scripts.conf"

  install -Dm644 LICENSE -t "${pkgdir}/usr/share/licenses/${pkgname}/"
}
