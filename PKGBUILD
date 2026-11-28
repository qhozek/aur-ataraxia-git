# Maintainer: qhoz <qhoz@play2go.cloud>

pkgname=ataraxia-git
pkgver=r320.122c269
pkgrel=1
pkgdesc='Modular Telegram userbot built on ataraxia-tl'
arch=('any')
url='https://git.break.wtf/xenside/ataraxia'
license=('AGPL-3.0-only')
depends=(
  'python'
  'python-aiohttp'
  'python-requests'
  'python-emoji'
  'python-psutil'
  'python-ruamel-yaml'
  'python-orjson'
  'python-uvloop'
  'python-cryptography'
  'python-grapheme'
  'python-segno'
)
makedepends=('git')
optdepends=(
  'nodejs: JavaScript evaluation in .enode'
  'python-cryptg: faster AES-IGE backend'
  'ffmpeg: voice and video rendering in modules'
)
provides=('ataraxia')
conflicts=('ataraxia')
options=(!strip)

_mevalver=2.5

source=(
  'git+https://git.break.wtf/xenside/ataraxia.git'
  'git+https://git.break.wtf/xenside/ataraxia-tl.git'
  "meval-${_mevalver}.tar.gz::https://files.pythonhosted.org/packages/a0/58/2bfffe5a6a1d3d7e9fe2888807a11d220f6cda11af0a41db1170ca9ae6b7/meval-${_mevalver}.tar.gz"
  'ataraxia-launcher'
  'ataraxia.service'
)
sha256sums=('SKIP' 'SKIP' 'a5aa481617f1fd07a5972076cd3aa14e38515ac84b3ff028efdf76371a856765'
            '97381024827103884f7833b3081e0269c99dc3ca28bfdde76a7359752fd5049b'
            'd10f2ab569d31b58ea0ecae86fd4ce1efb3ca3a6bbb31c562e7df0ac6952d666')

pkgver() {
  cd "$srcdir/ataraxia"
  printf 'r%s.%s' "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

package() {
  local libdir="$pkgdir/usr/lib/ataraxia"

  install -dm755 "$libdir" "$pkgdir/usr/bin" \
    "$pkgdir/usr/lib/systemd/user" \
    "$pkgdir/usr/share/doc/ataraxia" \
    "$pkgdir/usr/share/licenses/ataraxia"

  cp -a "$srcdir/ataraxia/ataraxia" "$libdir/"
  find "$libdir/ataraxia" -name '__pycache__' -type d -prune -exec rm -rf {} +
  cp -a "$srcdir/ataraxia/assets" "$libdir/"
  install -m644 "$srcdir/ataraxia/pyproject.toml" "$libdir/pyproject.toml"
  install -m644 "$srcdir/ataraxia/README.md" "$pkgdir/usr/share/doc/ataraxia/README.md"

  # ataraxia-tl exists as a git checkout only: vendor it, the package must run
  # on the distro interpreter without a virtualenv
  cp -a "$srcdir/ataraxia-tl/ataraxiatl" "$libdir/vendor_ataraxiatl"
  find "$libdir/vendor_ataraxiatl" -name '__pycache__' -type d -prune -exec rm -rf {} +
  install -m644 "$srcdir/ataraxia-tl/LICENSE" \
    "$pkgdir/usr/share/licenses/ataraxia/LICENSE.ataraxia-tl"

  # meval is not packaged in the repos and dirties nothing: one module, vendored
  install -Dm644 "$srcdir/meval-${_mevalver}/meval/__init__.py" \
    "$libdir/vendor_meval/meval/__init__.py"
  install -Dm644 "$srcdir/meval-${_mevalver}/PKG-INFO" \
    "$pkgdir/usr/share/licenses/ataraxia/LICENSE.meval"

  install -m755 "$srcdir/ataraxia-launcher" "$pkgdir/usr/bin/ataraxia"
  install -m644 "$srcdir/ataraxia.service" \
    "$pkgdir/usr/lib/systemd/user/ataraxia.service"

  if [[ -f /usr/share/licenses/common/AGPL3.txt ]]; then
    install -m644 /usr/share/licenses/common/AGPL3.txt \
      "$pkgdir/usr/share/licenses/ataraxia/LICENSE"
  elif [[ -f "$srcdir/ataraxia/COPYING" ]]; then
    install -m644 "$srcdir/ataraxia/COPYING" \
      "$pkgdir/usr/share/licenses/ataraxia/LICENSE"
  fi
}
