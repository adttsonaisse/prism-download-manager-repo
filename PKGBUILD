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
  "prism-${pkgver}-amd64.deb::https://github.com/FortoGraphy/prism-download-manager/releases/download/v1.4.2/Prism_1.4.2_amd64.deb"
  "LICENSE-${pkgver}::https://raw.githubusercontent.com/FortoGraphy/prism-download-manager/v1.4.2/LICENSE"
  "README-${pkgver}.md::https://raw.githubusercontent.com/FortoGraphy/prism-download-manager/v1.4.2/README.md"
)
sha256sums=(
  'ff680f562a75ec375b9365937344f966973e7b9c872e75bdb880e799f9234066'
  '25a36f52335b77308ed7ed587d1b70e074e1757d997686ef6eb936952c5da956'
  'fac4b9b64b882d101f9484f7629bba10cd8b3fc528e261e783564a5c29cde2c7'
)

package() {
  bsdtar -xOf "${srcdir}/prism-${pkgver}-amd64.deb" 'data.tar.*' | bsdtar -xpf - -C "${pkgdir}"
  install -Dm644 "${srcdir}/README-${pkgver}.md" "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${srcdir}/LICENSE-${pkgver}" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
