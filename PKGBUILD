# Maintainer: Super Tecno Gym <banana@grrlz.net>
# Contributor: Sam Day <me@samcday.com>

pkgname="qrtr"
pkgdesc="Userspace reference for net/qrtr in the Linux kernel"
pkgver=1.2
pkgrel=2
arch=(aarch64 armv7h x86_64)
url="https://github.com/linux-msm/qrtr"
license=("BSD-3-Clause")
conflicts=("${pkgname%-git}")
groups=(qcom-icnss-wlan)
source=("git+https://gitea.classfun.cn:4443/mirrors/qrtr.git")
md5sums=("SKIP")
makedepends=(meson)

prepare() {
	cd "$pkgname"
	git checkout $(git describe --tags --abbrev=0)
}

pkgver() {
	cd "$pkgname"
	git describe --tags --abbrev=0 | sed 's/^v//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

build() {
        cd "$pkgname"

        mkdir -p build
        meson setup build --prefix=/usr
        meson compile -C build
}

package() {
        cd "$pkgname"

        meson install -C build --destdir "$pkgdir"
        install -Dm644 LICENSE "$pkgdir"/usr/share/licenses/$pkgname/COPYING
}
