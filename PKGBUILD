# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-patchpanel-client
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS patchpanel D-Bus client library (libpatchpanel-client)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/patchpanel/dbus'
license=('BSD-3-Clause')
depends=('cros-dbus-client-headers' 'cros-libbrillo' 'cros-libchrome' 'cros-libnet-base' 'cros-system-api' 'gcc-libs' 'glibc' 'protobuf')
makedepends=('clang' 'compiler-rt' 'cros-common-mk' 'cros-dbus-bindings' 'git' 'gn' 'lld' 'llvm' 'ninja' 'pkgconf' 'python' 'cros-protofiles' )
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0

  local _candidate _base
  _base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  for _candidate in \
    "${_base}/tree/src/platform2" \
    "${_base}/src/platform2" \
    "${_base}/platform2" \
    "${_base}"; do
    if [[ -d "${_candidate}/patchpanel/dbus" && -f "${_candidate}/patchpanel/dbus/BUILD.gn" ]]; then
      _local_src_dir="${_candidate}"
      return 0
    fi
  done
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=()
  sha256sums=()
else
  source=("platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main")
  sha256sums=('SKIP')
fi

prepare() {
  local _src_dir="${srcdir}/platform2"

  _resolve_local_src
  [[ -z "${_local_src_dir}" ]] || _src_dir="${_local_src_dir}"

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"

  install -Dm644 "${_src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${_src_dir}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - patchpanel | tar -C "${srcdir}/work" -xf -

  cat > "${srcdir}/work/patchpanel/BUILD.gn" <<'GN'
# Minimal BUILD.gn for building libpatchpanel-client only.
group("all") {
  deps = [ "//patchpanel/dbus:libpatchpanel-client" ]
}
GN
}

build() {
  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  # libc++ no longer includes <cstring>/<cstdint> transitively.
  export CXXFLAGS="${CXXFLAGS:-} -include cstring -include cstdint"

  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg patchpanel \
    --src "${srcdir}/work/patchpanel" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --use-flags "" \
    --action configure

  ninja -C "${srcdir}/out/out/Default" patchpanel/dbus:libpatchpanel-client
}

package() {
  install -Dm755 "${srcdir}/out/out/Default/lib/libpatchpanel-client.so" \
    "${pkgdir}/usr/lib/libpatchpanel-client.so"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
