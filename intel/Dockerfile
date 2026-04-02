# =============================================================================
# ffmpeg-intel-base
#
# Jellyfin FFmpeg 7 base image with full Intel hardware acceleration stack.
#
# Supports all Intel GPU generations:
#   Gen <=8  (Broadwell and older) ........... i965 VAAPI driver (legacy)
#   Gen 9-11 (Coffee Lake / Ice Lake /
#             Rocket Lake)  .................. iHD driver + MSDK runtime
#   Gen 12+  (Tiger Lake / Alder Lake /
#             Raptor Lake / Meteor Lake) ..... iHD driver + VPL-GPU-RT
#   Arc      (Alchemist DG2+) ............... iHD driver + VPL-GPU-RT
#
# Hardware stack bundled inside jellyfin-ffmpeg7:
#   libva 2.23.0        VAAPI abstraction layer
#   libdrm 2.4.131      DRM access
#   libvpl 2.16.0       oneVPL / QSV dispatcher
#   libmfxhw64 23.2.2   Legacy MSDK runtime (<=11th Gen Rocket Lake)
#   libmfx-gen 25.4.6   Modern VPL-GPU-RT (>=11th Gen Tiger Lake)
#   iHD 25.4.6          Intel media driver (Gen9+)
#   i965                Legacy Intel VAAPI driver (<=Gen8)
#   gmmlib 22.9.0       Intel GPU memory management
#   libvulkan 1.4.337   Vulkan loader
#   Mesa ANV 25.0.7     Intel Vulkan driver
#   libplacebo 7.351.0  Advanced GPU filtering
#   FFmpeg 7.1.3        Main binary
#
# OpenCL runtime packages (added here, NOT in the .deb) enable:
#   - Tone mapping (HDR->SDR via OpenCL)
#   - OpenCL-accelerated video filters
#
# Runtime device mounts required:
#   --device /dev/dri/renderD128     (Intel GPU render node)
#   --device /dev/dri/card0          (Intel GPU KMS node, some ops)
# =============================================================================

FROM debian:trixie-slim

# ── Version pins ─────────────────────────────────────────────────────────────
# https://github.com/intel/compute-runtime/releases
# https://github.com/intel/intel-graphics-compiler/releases
ARG GMMLIB_VER=22.8.1

# >= Gen12 graphics (current)
ARG IGC2_VER=2.18.5
ARG IGC2_BUILD=19820
ARG NEO_VER=25.35.35096.9

# <= Gen11 graphics (legacy)
ARG IGC1_LEGACY_VER=1.0.17537.24
ARG NEO_LEGACY_VER=24.35.30872.36

ARG FFMPEG_PACKAGE=jellyfin-ffmpeg7
ARG DEBIAN_OS_VERSION=trixie

# ── Environment ──────────────────────────────────────────────────────────────
ENV DEBIAN_FRONTEND=noninteractive \
    # Add jellyfin-ffmpeg binaries to PATH
    PATH=/usr/lib/jellyfin-ffmpeg/bin:/usr/lib/jellyfin-ffmpeg:${PATH} \
    # Runtime library path (includes MFX plugin dir)
    LD_LIBRARY_PATH=/usr/lib/jellyfin-ffmpeg/lib:/usr/lib/jellyfin-ffmpeg/lib/mfx \
    # Convenience variable for downstream images / entrypoints
    FFMPEG=/usr/lib/jellyfin-ffmpeg/ffmpeg \
    # Point libva at jellyfin's bundled drivers, falling back to system paths
    LIBVA_DRIVERS_PATH=/usr/lib/jellyfin-ffmpeg/lib/dri:/usr/lib/x86_64-linux-gnu/dri:/usr/lib/dri \
    # Prefer the modern Intel iHD driver; jellyfin-ffmpeg reads this custom env var
    LIBVA_DRIVER_NAME_JELLYFIN=iHD \
    # NVIDIA passthrough (no-op without NVIDIA runtime, harmless to have)
    NVIDIA_VISIBLE_DEVICES=all \
    NVIDIA_DRIVER_CAPABILITIES=compute,video,utility

# ── Step 1: Add Jellyfin apt repository ──────────────────────────────────────
RUN apt-get update \
 && apt-get install --no-install-recommends --no-install-suggests -y \
    ca-certificates \
    gnupg \
    curl \
 && curl -fsSL https://repo.jellyfin.org/jellyfin_team.gpg.key \
    | gpg --dearmor -o /etc/apt/keyrings/jellyfin.gpg \
 && printf '%s\n' \
    'Types: deb' \
    'URIs: https://repo.jellyfin.org/debian' \
    "Suites: ${DEBIAN_OS_VERSION}" \
    'Components: main' \
    'Architectures: amd64' \
    'Signed-By: /etc/apt/keyrings/jellyfin.gpg' \
    > /etc/apt/sources.list.d/jellyfin.sources \
 && apt-get clean autoclean -y \
 && rm -rf /var/cache/apt/archives* /var/lib/apt/lists*

# ── Step 2: Install jellyfin-ffmpeg7 (ships the full Intel HW stack) ─────────
RUN apt-get update \
 && apt-get install --no-install-recommends --no-install-suggests -y \
    ${FFMPEG_PACKAGE} \
    # Runtime shared libs expected by some libva backends
    libpciaccess0 \
    # Needed for proper locale / font handling in downstream images
    locales \
    libfontconfig1 \
    libfreetype6 \
 && sed -i 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
 && locale-gen \
 && apt-get remove gnupg -y \
 && apt-get clean autoclean -y \
 && rm -rf /var/cache/apt/archives* /var/lib/apt/lists*

# ── Step 3: Intel OpenCL runtime (tone mapping + OpenCL compute) ──────────────
#
# Two sets:
#   - Gen12+ (current):  intel-igc-core-2 / intel-igc-opencl-2 / intel-opencl-icd
#   - Gen11  (legacy):   intel-igc-core   / intel-igc-opencl   / intel-opencl-icd-legacy1
#   - Both   share:      libigdgmm12
#
RUN mkdir /tmp/intel-ocl \
 && cd /tmp/intel-ocl \
 && curl -fsSL \
    "https://github.com/intel/compute-runtime/releases/download/${NEO_VER}/libigdgmm12_${GMMLIB_VER}_amd64.deb" \
    -O \
    "https://github.com/intel/intel-graphics-compiler/releases/download/v${IGC2_VER}/intel-igc-core-2_${IGC2_VER}+${IGC2_BUILD}_amd64.deb" \
    -O \
    "https://github.com/intel/intel-graphics-compiler/releases/download/v${IGC2_VER}/intel-igc-opencl-2_${IGC2_VER}+${IGC2_BUILD}_amd64.deb" \
    -O \
    "https://github.com/intel/compute-runtime/releases/download/${NEO_VER}/intel-opencl-icd_${NEO_VER}-0_amd64.deb" \
    -O \
    "https://github.com/intel/intel-graphics-compiler/releases/download/igc-${IGC1_LEGACY_VER}/intel-igc-core_${IGC1_LEGACY_VER}_amd64.deb" \
    -O \
    "https://github.com/intel/intel-graphics-compiler/releases/download/igc-${IGC1_LEGACY_VER}/intel-igc-opencl_${IGC1_LEGACY_VER}_amd64.deb" \
    -O \
    "https://github.com/intel/compute-runtime/releases/download/${NEO_LEGACY_VER}/intel-opencl-icd-legacy1_${NEO_LEGACY_VER}_amd64.deb" \
    -O \
 && apt-get install --no-install-recommends --no-install-suggests -f -y ./*.deb \
 && cd / \
 && rm -rf /tmp/intel-ocl \
 && apt-get clean autoclean -y \
 && rm -rf /var/cache/apt/archives* /var/lib/apt/lists*

# ── Step 4: Smoke-test the build ──────────────────────────────────────────────
RUN /usr/lib/jellyfin-ffmpeg/ffmpeg -version \
 && /usr/lib/jellyfin-ffmpeg/ffmpeg -hide_banner -encoders 2>/dev/null | grep -E 'qsv|vaapi' \
 && /usr/lib/jellyfin-ffmpeg/ffmpeg -hide_banner -hwaccels 2>/dev/null

# ── Metadata ──────────────────────────────────────────────────────────────────
LABEL org.opencontainers.image.title="ffmpeg-intel-base" \
      org.opencontainers.image.description="Jellyfin FFmpeg 7 with Intel QSV/VAAPI/Vulkan/OpenCL — all generations" \
      org.opencontainers.image.source="https://github.com/jellyfin/jellyfin-ffmpeg" \
      org.opencontainers.image.licenses="GPL-2.0-or-later"
