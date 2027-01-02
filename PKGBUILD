# Maintainer: Benzene Studios <harsh@benzenestudio.com>
pkgname=fylia
pkgver=0.18.2
pkgrel=1
pkgdesc="Your phone and computer as one"
arch=('any')
url="https://www.benzenestudio.com"
license=('custom')
depends=('python')
optdepends=('python-gobject: own app window' 'webkit2gtk-4.1: own app window' 'python-pillow: smoother screen sharing' 'xclip: clipboard' 'wl-clipboard: clipboard on Wayland' 'xdotool: mouse and keyboard' 'playerctl: music controls' 'libnotify: notifications' 'libpulse: computer sound on the phone' 'ffmpeg: camera fallback' 'v4l2loopback-dkms: phone as webcam')
source=("https://github.com/gamestatue123/fylia-releases/raw/main/fylia-0.18.2.tar.gz")
sha256sums=('84e1c9f4ca11fb38a021341ee7b4ef8f383cca89389aaf15e604de187225c8a1')
package() {
  cd "$srcdir/fylia-$pkgver"
  install -d "$pkgdir/usr/lib/fylia"
  cp -r desktop/fylia "$pkgdir/usr/lib/fylia/"
  install -m644 desktop/icon.svg desktop/icon.png "$pkgdir/usr/lib/fylia/"
  [ -f Fylia.apk ] && install -m644 Fylia.apk "$pkgdir/usr/lib/fylia/Fylia.apk"
  find "$pkgdir" -name __pycache__ -exec rm -rf {} + 2>/dev/null || true
  install -Dm755 /dev/stdin "$pkgdir/usr/bin/fylia" <<'EOS'
#!/bin/sh
PYTHONPATH=/usr/lib/fylia exec python3 -m fylia "$@"
EOS
  install -Dm644 desktop/icon.svg "$pkgdir/usr/share/icons/hicolor/scalable/apps/fylia.svg"
  install -Dm644 /dev/stdin "$pkgdir/usr/share/applications/fylia.desktop" <<'EOS'
[Desktop Entry]
Type=Application
Name=Fylia
Comment=Your phone and computer as one, by Benzene Studios
Exec=fylia
Icon=fylia
StartupWMClass=Fylia
Terminal=false
Categories=Utility;Network;
EOS
}
