# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
pkgname=prism-download-manager-bin
pkgver=1.4.2
pkgrel=1
pkgdesc='Fast open-source download manager with browser integration and resume support'
arch=('x86_64')
url='https://prismdl.site/'
license=('MIT')
depends=(
  'glibc'
  'libgcc'
  'glib2'
  'gtk3'
  'gdk-pixbuf2'
  'cairo'
  'dbus'
  'openssl'
  'libsoup3'
  'webkit2gtk-4.1'
  'libayatana-appindicator'
  'hicolor-icon-theme'
)
provides=('prism-download-manager')
conflicts=('prism-download-manager')
options=('!strip' '!debug')
noextract=("prism-${pkgver}-amd64.deb")
source=(
  "prism-${pkgver}-amd64.deb::https://github.com/FortoGraphy/prism-download-manager/releases/download/v${pkgver}/Prism_${pkgver}_amd64.deb"
  "LICENSE-${pkgver}::https://raw.githubusercontent.com/FortoGraphy/prism-download-manager/v${pkgver}/LICENSE"
  "README-${pkgver}.md::https://raw.githubusercontent.com/FortoGraphy/prism-download-manager/v${pkgver}/README.md"
)
sha256sums=(
  'SKIP'
  'SKIP'
  'SKIP'
)

package() {
  bsdtar -xOf "${srcdir}/prism-${pkgver}-amd64.deb" 'data.tar.*' | bsdtar -xpf - -C "${pkgdir}"
  install -Dm644 "${srcdir}/README-${pkgver}.md" "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${srcdir}/LICENSE-${pkgver}" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
