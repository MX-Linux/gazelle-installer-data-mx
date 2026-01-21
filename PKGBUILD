pkgname=gazelle-installer-data-mx
pkgver=25.10.02mx25
pkgrel=1
pkgdesc="Branding and installer.conf data for gazelle-installer (MX Linux)"
arch=('any')
url="https://github.com/MX-Linux/gazelle-installer-data-mx"
license=('GPL3')
source=(
  "installer.conf"
  "services.list"
  "live-to-installed"
  "rc.local.install"
  "logo.png"
  "backdrop-textbox.png"
  "LICENSE"
)
sha256sums=(
  "SKIP"
  "SKIP"
  "SKIP"
  "SKIP"
  "SKIP"
  "SKIP"
  "SKIP"
)

package() {
  install -Dm644 installer.conf "$pkgdir/usr/share/gazelle-installer-data/installer.conf"
  install -Dm644 services.list "$pkgdir/usr/share/gazelle-installer-data/services.list"
  install -Dm644 logo.png "$pkgdir/usr/share/gazelle-installer-data/logo.png"
  install -Dm644 backdrop-textbox.png "$pkgdir/usr/share/gazelle-installer-data/backdrop-textbox.png"
  install -Dm755 live-to-installed "$pkgdir/usr/bin/live-to-installed"
  install -Dm644 rc.local.install "$pkgdir/usr/share/antiX/rc.local.install"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
