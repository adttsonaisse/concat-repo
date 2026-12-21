# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
pkgname=concat-bin
pkgver=0.2.14
pkgrel=1
pkgdesc='Free and open-source CapCut replacement, a video editor with a Rust engine (upstream binary)'
arch=('x86_64')
url='https://github.com/jub0t/Concat'
license=('AGPL-3.0-or-later' 'GPL-3.0-or-later')
depends=(
  'alsa-lib'
  'fontconfig'
  'freetype2'
  'libglvnd'
  'libxkbcommon'
  'libxkbcommon-x11'
  'libx11'
  'libxcursor'
  'libxi'
  'libxrender'
  'wayland'
  'dbus'
  'gcc-libs'
  'glibc'
  'hicolor-icon-theme'
)
provides=('concat')
conflicts=('concat')
options=('!strip' '!debug')
noextract=("concat-${pkgver}-x86_64.deb")
source=(
  "concat-${pkgver}-x86_64.deb::https://github.com/jub0t/Concat/releases/download/v0.2.14/Concat-0.2.14-linux-x86_64.deb"
)
sha256sums=(
  '919f78b2defc31f43ccf665010990ccb5f136836c2ef58bff02e657c62e7f9d2'
)

package() {
  bsdtar -xOf "${srcdir}/concat-${pkgver}-x86_64.deb" 'data.tar.*' \
    | bsdtar -xpf - -C "${pkgdir}" ./opt ./usr
  if [[ -d "${pkgdir}/usr/share/doc/concat" ]]; then
    install -d "${pkgdir}/usr/share/licenses"
    mv "${pkgdir}/usr/share/doc/concat" "${pkgdir}/usr/share/licenses/${pkgname}"
    rmdir "${pkgdir}/usr/share/doc" 2>/dev/null || true
  fi
}
