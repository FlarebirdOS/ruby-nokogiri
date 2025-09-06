pkgname=ruby-nokogiri
pkgver=1.18.9
pkgrel=1
pkgdesc="Nokogiri (鋸) is an HTML, XML, SAX, and Reader parser"
arch=('x86_64')
url="https://nokogiri.org"
license=('MIT')
depends=(
    'libxslt'
    'ruby'
    'ruby-mini_portile2'
)
options=('!emptydirs')
source=(https://github.com/sparklemotion/${pkgname#*-}/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    https://github.com/sparklemotion/${pkgname#*-}/commit/af5b1b0590e2f365763d1801a4a5106198b47a53.patch)
sha256sums=(9515361604d3badd87aac9b1c76c8c48758ac01333e97c54e314178594500d4f
    673f815e17fedd1d0cbd42f29699bda468a6196c60e1072ffe5c52836384fc04)

prepare() {
    cd ${pkgname#*-}-${pkgver}

    patch --verbose --strip=1 --input=${srcdir}/af5b1b0590e2f365763d1801a4a5106198b47a53.patch

    # update gemspec/Gemfile to allow newer version of the    dependencies
    sed --in-place --regexp-extended 's|~>|>=|g' ${pkgname#*-}.gemspec

    # we don't do jruby
    sed --in-place               \
        --expression '/\.java/d' \
        --expression '/\.jar/d'  \
        ${pkgname#*-}.gemspec

    # we don't have rubocop in the repos
    rm --verbose rakelib/rubocop.rake
}

build() {
    cd ${pkgname#*-}-${pkgver}

    local _gemdir=$(gem env gemdir)

    export CFLAGS+=' -ffat-lto-objects'

    gem build ${pkgname#*-}.gemspec -- --use-system-libraries

    gem install                               \
        --local                               \
        --verbose                             \
        --ignore-dependencies                 \
        --no-user-install                     \
        --install-dir tmp_install/${_gemdir}  \
        --bindir tmp_install/usr/bin          \
        ${pkgname#*-}-${pkgver}.gem           \
        --                                    \
        --use-system-libraries

    # remove unrepreducible files
    rm --force --recursive --verbose                                 \
        tmp_install/${_gemdir}/cache/                                \
        tmp_install/${_gemdir}/gems/${pkgname#*-}-${pkgver}/vendor/  \
        tmp_install/${_gemdir}/doc/${pkgname#*-}-${pkgver}/ri/ext/

    find tmp_install/${_gemdir}/gems/       \
        -type f                             \
        \(                                  \
            -iname "*.o" -o                 \
            -iname "*.c" -o                 \
            -iname "*.so" -o                \
            -iname "*.time" -o              \
            -iname "gem.build_complete" -o  \
            -iname "Makefile"               \
        \)                                  \
        -delete

    find tmp_install/${_gemdir}/extensions/   \
        -type f                               \
        \(                                    \
            -iname "mkmf.log" -o              \
            -iname "gem_make.out"             \
        \)                                    \
        -delete
}

package() {
    cd ${pkgname#*-}-${pkgver}

    cp --archive --verbose tmp_install/* ${pkgdir}
}
