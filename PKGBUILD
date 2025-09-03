pkgname=python-mdit-py-plugins
pkgver=0.5.0
pkgrel=1
pkgdesc="Collection of core plugins for markdown-it-py"
arch=('x86_64')
url="https://github.com/executablebooks/mdit-py-plugins"
license=('MIT')
depends=('python-markdown-it-py')
makedepends=(
    'python-build'
    'python-installer'
    'python-flit-core'
)
source=(https://github.com/executablebooks/mdit-py-plugins/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(f9563423e4e4b4b4e4b6c8372b02cf403bc6adb7a5e1f8268ebab3c494732eda)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
