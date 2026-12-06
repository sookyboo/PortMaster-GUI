# EXPERIMENTAL: build an isolated ARMHF runtime bundle for RetroDECK testing.
# This image is deliberately not part of the regular PortMaster release build.

FROM ubuntu:24.04 AS build

ARG SDL_VERSION=2.32.10
ENV DEBIAN_FRONTEND=noninteractive
ENV TARGET=arm-linux-gnueabihf

RUN dpkg --add-architecture armhf \
 && apt-get update \
 && native_arch="$(dpkg --print-architecture)" \
 && apt-get install -y --no-install-recommends \
      ca-certificates binutils cmake curl gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf \
      make ninja-build pkg-config "python3:${native_arch}" "python3-minimal:${native_arch}" \
      libpulse-dev:armhf \
      libwayland-dev:armhf wayland-protocols \
      libxkbcommon-dev:armhf libdecor-0-dev:armhf \
      libgl-dev:armhf libegl-dev:armhf libgles-dev:armhf \
      libx11-dev:armhf libxext-dev:armhf libxfixes-dev:armhf \
      libxcursor-dev:armhf libxi-dev:armhf libxinerama-dev:armhf \
      libxrandr-dev:armhf libxrender-dev:armhf libxss-dev:armhf \
      libxxf86vm-dev:armhf \
      libc6:armhf libgcc-s1:armhf libstdc++6:armhf \
      libpulse0:armhf libwayland-client0:armhf libwayland-cursor0:armhf \
      libwayland-egl1:armhf libxkbcommon0:armhf libdecor-0-0:armhf \
      libgl1:armhf libegl1:armhf libgles2:armhf \
      libx11-6:armhf libxext6:armhf libxfixes3:armhf \
      libxcursor1:armhf libxi6:armhf libxinerama1:armhf \
      libxrandr2:armhf libxss1:armhf \
      libasound2t64:armhf \
      libsdl2-mixer-2.0-0:armhf libsdl2-image-2.0-0:armhf libsdl2-ttf-2.0-0:armhf \
      libpng16-16t64:armhf libjpeg-turbo8:armhf libfreetype6:armhf \
      libfontconfig1:armhf libopenal1:armhf \
 && rm -rf /var/lib/apt/lists/*

# Resolve target pkg-config metadata only from ARMHF packages.
ENV PKG_CONFIG_LIBDIR=/usr/lib/arm-linux-gnueabihf/pkgconfig:/usr/share/pkgconfig
ENV PKG_CONFIG_PATH=
ENV PKG_CONFIG_SYSROOT_DIR=/

WORKDIR /src
COPY runtime-probe.c /src/runtime-probe.c
COPY sdl-egl-probe.c /src/sdl-egl-probe.c
COPY sdl-glx-probe.c /src/sdl-glx-probe.c
RUN curl -fsSL "https://github.com/libsdl-org/SDL/releases/download/release-${SDL_VERSION}/SDL2-${SDL_VERSION}.tar.gz" \
      -o SDL2.tar.gz \
 && tar -xzf SDL2.tar.gz \
 && cmake -S "SDL2-${SDL_VERSION}" -B build-sdl -G Ninja \
      -DCMAKE_SYSTEM_NAME=Linux \
      -DCMAKE_SYSTEM_PROCESSOR=armv7 \
      -DCMAKE_C_COMPILER=${TARGET}-gcc \
      -DCMAKE_CXX_COMPILER=${TARGET}-g++ \
      -DCMAKE_FIND_ROOT_PATH=/usr/${TARGET} \
      -DCMAKE_FIND_ROOT_PATH_MODE_PROGRAM=NEVER \
      -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=BOTH \
      -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=BOTH \
      -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=ONLY \
      -DCMAKE_LIBRARY_PATH=/usr/lib/arm-linux-gnueabihf \
      -DCMAKE_INCLUDE_PATH=/usr/include \
      -DCMAKE_INSTALL_PREFIX=/opt/armhf-runtime \
      -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
      -DSDL_SHARED=ON -DSDL_STATIC=OFF -DSDL_TEST=OFF \
      -DSDL_X11=ON -DSDL_ALSA=OFF -DSDL_PULSEAUDIO=ON \
      -DSDL_WAYLAND=ON -DSDL_KMSDRM=OFF -DSDL_OPENGL=ON -DSDL_OPENGLES=ON \
 && cmake --build build-sdl --parallel 2 \
 && grep -q 'src/video/x11/SDL_x11video.c' build-sdl/compile_commands.json \
 && grep -q 'src/video/wayland/SDL_waylandvideo.c' build-sdl/compile_commands.json \
 && cmake --install build-sdl \
 && install -D /lib/ld-linux-armhf.so.3 /opt/armhf-runtime/lib/ld-linux-armhf.so.3 \
 && install -D "SDL2-${SDL_VERSION}/LICENSE.txt" /opt/armhf-runtime/share/licenses/libsdl2-copyright \
 && arm-linux-gnueabihf-gcc -I/opt/armhf-runtime/include/SDL2 \
      /src/runtime-probe.c -L/opt/armhf-runtime/lib -lSDL2 \
      -o /opt/armhf-runtime/armhf-probe \
 && arm-linux-gnueabihf-gcc -I/opt/armhf-runtime/include/SDL2 \
      /src/sdl-egl-probe.c -L/opt/armhf-runtime/lib -lSDL2 \
      -o /opt/armhf-runtime/sdl-egl-probe \
 && arm-linux-gnueabihf-gcc -I/opt/armhf-runtime/include/SDL2 \
      /src/sdl-glx-probe.c -L/opt/armhf-runtime/lib -lSDL2 -lGL -lX11 \
      -o /opt/armhf-runtime/sdl-glx-probe \
 && arm-linux-gnueabihf-readelf -d /opt/armhf-runtime/sdl-glx-probe \
      | grep -q 'Shared library: \[libSDL2-2.0.so.0\]' \
 && arm-linux-gnueabihf-readelf -d /opt/armhf-runtime/sdl-glx-probe \
      | grep -q 'Shared library: \[libGL.so.1\]'

# Ubuntu Noble's libjpeg-turbo8 has SONAME libjpeg.so.8. Install libjpeg62
# separately to also provide the common compatibility SONAME libjpeg.so.62.
RUN apt-get update \
 && apt-get install -y --no-install-recommends libjpeg62:armhf \
 && rm -rf /var/lib/apt/lists/*

COPY compat-packages.tsv /src/compat-packages.tsv

# Fetch the older Debian 11 SONAMEs recommended by the PortMaster CFW guide.
# Extract their runtime objects without installing or replacing the build
# image's newer Ubuntu libraries.
RUN set -eux; \
    mkdir -p /opt/compat-libs/lib /opt/compat-libs/packages /opt/compat-libs/root; \
    printf 'Package\tVersion\tArchitecture\tSHA256\n' > /opt/compat-libs/packages.tsv; \
    while IFS="$(printf '\t')" read -r package version soname url; do \
      [ -n "$package" ] || continue; \
      deb="/opt/compat-libs/packages/${package}_${version}_armhf.deb"; \
      echo "Fetching compatibility package $package ($version)"; \
      curl --http1.1 --retry 5 --retry-all-errors --retry-delay 2 \
        --connect-timeout 30 -fsSL "$url" -o "$deb"; \
      test "$(dpkg-deb -f "$deb" Package)" = "$package"; \
      test "$(dpkg-deb -f "$deb" Version)" = "$version"; \
      test "$(dpkg-deb -f "$deb" Architecture)" = armhf; \
      sha256=$(sha256sum "$deb" | cut -d ' ' -f 1); \
      printf '%s\t%s\tarmhf\t%s\n' "$package" "$version" "$sha256" >> /opt/compat-libs/packages.tsv; \
      dpkg-deb -x "$deb" /opt/compat-libs/root; \
      test -e "/opt/compat-libs/root/usr/lib/arm-linux-gnueabihf/$soname"; \
      copyright="/opt/compat-libs/root/usr/share/doc/${package}/copyright"; \
      if [ -f "$copyright" ]; then \
        install -D "$copyright" "/opt/compat-libs/licenses/${package}-copyright"; \
      fi; \
    done < /src/compat-packages.tsv; \
    find /opt/compat-libs/root/usr/lib/arm-linux-gnueabihf -maxdepth 1 \
      \( -type f -o -type l \) -name '*.so.*' -exec cp -a -t /opt/compat-libs/lib/ {} +

# Export only runtime libraries, not the cross-compiler or development files.
# These packages provide SDL2's direct and transitive runtime dependencies.
RUN mkdir -p /out/armhf-runtime/lib /out/armhf-runtime/bin/readelf-libs /out/armhf-runtime/share/licenses \
 && install -D /usr/bin/readelf /out/armhf-runtime/bin/readelf \
 && ldd /usr/bin/readelf \
      | sed -n 's/.*=> \(\/[^ ]*\).*/\1/p' \
      | while IFS= read -r library; do \
          case "${library##*/}" in libc.so.*|ld-linux*.so.*) continue ;; esac; \
          cp -L "$library" /out/armhf-runtime/bin/readelf-libs/; \
        done \
 && for d in /lib/arm-linux-gnueabihf /usr/lib/arm-linux-gnueabihf; do \
      if [ -d "$d" ]; then \
        find "$d" -maxdepth 1 \( -type f -o -type l \) -name '*.so.*' \
          -exec cp -a -t /out/armhf-runtime/lib/ {} +; \
      fi; \
    done \
 && find /opt/armhf-runtime/lib -maxdepth 1 \( -type f -o -type l \) -name '*.so.*' \
      -exec cp -a -t /out/armhf-runtime/lib/ {} + \
 && find /opt/compat-libs/lib -maxdepth 1 \( -type f -o -type l \) -name '*.so.*' \
      -exec cp -a -t /out/armhf-runtime/lib/ {} + \
 && cp -a /opt/compat-libs/packages.tsv /out/armhf-runtime/compat-packages.tsv \
 && find /opt/compat-libs/licenses -maxdepth 1 -type f \
      -exec cp -a -t /out/armhf-runtime/share/licenses/ {} + \
 && for link in /out/armhf-runtime/lib/*.so.*; do \
      [ -L "$link" ] || continue; \
      target=$(basename "$(readlink "$link")"); \
      for d in /lib/arm-linux-gnueabihf /usr/lib/arm-linux-gnueabihf /opt/armhf-runtime/lib; do \
        [ -d "$d" ] || continue; \
        find "$d" -maxdepth 1 -type f -name "$target" \
          -exec cp -a -t /out/armhf-runtime/lib/ {} +; \
      done; \
    done \
 && pulse_common=$(find /usr/lib/arm-linux-gnueabihf -type f \
      -name 'libpulsecommon-*.so' -print -quit) \
 && test -n "$pulse_common" \
 && cp -a "$pulse_common" /out/armhf-runtime/lib/ \
 && cp -a /opt/armhf-runtime/share/licenses/libsdl2-copyright /out/armhf-runtime/share/licenses/ \
 && cp -a /opt/armhf-runtime/armhf-probe /out/armhf-runtime/armhf-probe \
 && cp -a /opt/armhf-runtime/sdl-egl-probe /out/armhf-runtime/sdl-egl-probe \
 && cp -a /opt/armhf-runtime/sdl-glx-probe /out/armhf-runtime/sdl-glx-probe \
 && dpkg-query -W -f='${binary:Package}\t${Version}\t${Architecture}\n' \
      | awk -F '\t' '$3 == "armhf" { print $1 "\t" $2 }' \
      > /out/armhf-runtime/armhf-packages.tsv \
 && while IFS="$(printf '\t')" read -r package version; do \
      package=${package%:armhf}; \
      copyright="/usr/share/doc/${package}/copyright"; \
      if [ -f "$copyright" ]; then \
        install -D "$copyright" "/out/armhf-runtime/share/licenses/${package}-copyright"; \
      fi; \
    done < /out/armhf-runtime/armhf-packages.tsv \
 && max_glibc=$(for library in /out/armhf-runtime/lib/*.so.* /out/armhf-runtime/armhf-probe /out/armhf-runtime/sdl-egl-probe /out/armhf-runtime/sdl-glx-probe; do \
      [ -f "$library" ] || continue; \
      arm-linux-gnueabihf-readelf --version-info "$library" \
        | sed -n '/Version needs section/,/Version definition section/p' \
        | grep -oE 'GLIBC_[0-9]+([.][0-9]+)+' || true; \
    done | sed 's/GLIBC_//' | sort -Vu | tail -n 1) \
 && test -n "$max_glibc" \
 && printf '%s\n' "$max_glibc" > /out/armhf-runtime/GLIBC_MAX_VERSION \
 && { \
      echo 'EXPERIMENTAL ARMHF runtime bundle'; \
      echo "SDL2 source release: ${SDL_VERSION}"; \
      echo 'Build base: Ubuntu 24.04'; \
      echo "Cross compiler: ${TARGET}"; \
      echo 'SDL video backends: X11, Wayland'; \
      echo 'SDL audio backend: PulseAudio'; \
      echo 'Includes a diagnostic SDL EGL/GLES window/context probe.'; \
      echo 'Includes a diagnostic SDL desktop OpenGL/GLX window/context probe.'; \
      echo "Maximum GLIBC symbol requirement: ${max_glibc}"; \
      echo 'Not a supported PortMaster runtime; validate on the target device.'; \
    } > /out/armhf-runtime/EXPERIMENTAL.txt \
 && for library in /out/armhf-runtime/lib/*.so.*; do \
      [ -f "$library" ] || continue; \
      arm-linux-gnueabihf-readelf -h "$library" | grep -q 'Machine:.*ARM' || { \
        echo "Unexpected non-ARM library in ARMHF bundle: $library" >&2; exit 1; \
      }; \
    done \
 && if find /out/armhf-runtime -type l ! -exec test -e {} \; -print | grep -q .; then \
      echo 'ARMHF runtime contains dangling symlinks' >&2; exit 1; \
    fi \
 && printf '%s\n' \
      '#!/bin/sh' \
      '# EXPERIMENTAL: invoke an ARMHF binary using this bundle loader.' \
      'set -eu' \
      'root=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)' \
      'if [ "$#" -lt 1 ]; then echo "usage: $0 ARMHF_BINARY [ARGS...]" >&2; exit 2; fi' \
      'exec "$root/lib/ld-linux-armhf.so.3" --library-path "$root/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" "$@"' \
      > /out/armhf-runtime/armhf-run \
 && chmod 755 /out/armhf-runtime/armhf-run \
 && cd /out/armhf-runtime \
 && find . -type f ! -name SHA256SUMS -print0 | sort -z | xargs -0 sha256sum > SHA256SUMS

FROM scratch AS artifact
COPY --from=build /out/ /
