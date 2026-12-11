# sslscan

Container images with [sslscan](https://github.com/rbsec/sslscan) by rbsec. sslscan connects to a TLS server and lists the SSL and TLS versions, cipher suites and key exchange groups it accepts, then prints its certificate. It also checks for TLS fallback SCSV, renegotiation, TLS compression and Heartbleed. sslscan is compiled from the release tag and linked against the distro's OpenSSL. The images also have the `openssl` command, and the default image adds Nmap. The images are rebuilt when sslscan publishes a release and when the base image changes, for `linux/amd64` and `linux/arm64`.

This is an unofficial build, not affiliated with or endorsed by the sslscan project. Report problems with the image in this repository and sslscan bugs at [rbsec/sslscan](https://github.com/rbsec/sslscan/issues).

## Quick start

Scan the HTTPS server of a host, with its name or IP address in place of `<host>`:

```sh
docker run --rm ghcr.io/randomcontainers/sslscan <host>
```

sslscan connects to port 443 unless you add another one, as in `<host>:8443`. Write IPv6 addresses in brackets, `[2001:db8::1]:443`; Docker's default network has no IPv6, so add `--network host` on Linux for those. sslscan sends the host name as the SNI name, and `--sni-name=<name>` sets another one, for example when you scan an IP address.

The output is colored even when it goes to a file or a pipe. Pass `--no-colour` to leave out the escape codes. Scan only servers you are allowed to test.

A few more commands:

```sh
# Save the results as XML and as text in the current directory
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/sslscan \
  --no-colour --xml=results.xml <host> > results.txt

# A mail server that switches to TLS with STARTTLS on port 587
docker run --rm ghcr.io/randomcontainers/sslscan --starttls-smtp <host>:587

# Every target in hosts.txt, one host or host:port per line
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/sslscan \
  --no-colour --targets=hosts.txt

# A server on the Docker host itself (Linux)
docker run --rm --network host ghcr.io/randomcontainers/sslscan 127.0.0.1:8443

# Check with OpenSSL that the certificate chain verifies against the image's CA certificates
docker run --rm --entrypoint openssl ghcr.io/randomcontainers/sslscan \
  s_client -connect <host>:443 -servername <host> -verify_return_error -brief
```

STARTTLS also works for FTP, IMAP, IRC, LDAP, MySQL, POP3, PostgreSQL and XMPP (`--starttls-ftp`, `--starttls-imap` and so on), and `--rdp` scans the TLS of a Remote Desktop server. `--show-certificates` prints every certificate the server sends. Running the image without arguments prints every option.

sslscan exits with 0 even when it cannot connect to a host. It prints those errors on standard error, starting with `ERROR:`, and as `<error>` elements in the XML file, so check one of them in scripts. With `--targets`, sslscan 2.2.4 also ends the XML file with an `<error>` element saying that the targets file does not exist, even when it was read; standard error has no such line. A targets file needs a newline at the end of its last line, or sslscan skips that line.

## Nmap in the default image

The default image adds Nmap, Ncat and Nping. Use Nmap to find the TLS ports of a host, then check them with sslscan and with Nmap's own TLS scripts:

```sh
# Find open ports and the services on them
docker run --rm --entrypoint nmap ghcr.io/randomcontainers/sslscan -Pn -sV <host>

# Grade the cipher suites of a port with the ssl-enum-ciphers script
docker run --rm --entrypoint nmap ghcr.io/randomcontainers/sslscan -Pn -p 443 --script ssl-enum-ciphers <host>
```

The image runs as UID 1000, so Nmap uses TCP connect scans. [randomcontainers/nmap](https://github.com/randomcontainers/nmap#scans-that-need-root) explains the scans that need root and how to run them.

## What is in the image

| Area | Details |
|---|---|
| Tools | `sslscan` in `/usr/local/bin`, and `openssl` from the distro |
| OpenSSL | The distro's libssl and libcrypto, OpenSSL 3.5 on Ubuntu 26.04 and Alpine 3.24, loaded at run time |
| Checks | SSLv2 to TLS 1.3, cipher suites, key exchange groups, the certificate, TLS fallback SCSV, renegotiation, Heartbleed, and TLS compression on Ubuntu |
| Default image | Nmap, Ncat and Nping |

sslscan tests SSLv2, SSLv3 and the cipher suites that OpenSSL leaves out with handshakes of its own, so the distro's OpenSSL finds them as well. The TLS compression (CRIME) check needs OpenSSL with zlib. Ubuntu's OpenSSL has it; Alpine's is built without compression, so on Alpine sslscan prints `OpenSSL version does not support compression` and the XML has no `<compression>` element. sslscan runs the renegotiation and compression checks over TLS 1.0, so a server without TLS 1.0 shows renegotiation as not supported and, on Ubuntu, compression as disabled.

Not included: the man page (`sslscan --help` lists every option), and upstream's static build, which compiles its own OpenSSL. `sslscan --version` prints the OpenSSL version in use. The commit and the compiler flags are in `/usr/local/share/randomcontainers/sslscan/buildinfo`.

## Default or slim

Use the default image (`latest`) for general work. It adds Nmap, so one image finds the TLS ports of a host and checks them (see [Nmap in the default image](#nmap-in-the-default-image)). `slim` has sslscan, `openssl` and the libraries they need, without Nmap. Use it to build your own image or for scans of known ports.

The default image includes Nmap, which is licensed under the Nmap Public Source License (NPSL). Use `slim` if your policy does not allow the NPSL. The default image is also published as `ghcr.io/randomcontainers/sslscan-nmap`, built in the [sslscan-nmap](https://github.com/randomcontainers/sslscan-nmap) repository with the same contents and a different digest.

## Tags

`<version>` is an sslscan release such as `2.2.4`. `<minor>` and `<major>` are its shorter forms, `2.2` and `2`, and follow the newest release in that series.

| Default (with Nmap) | Slim | Base |
|---|---|---|
| `latest`, `<version>`, `<minor>`, `<major>` | `slim`, `<version>-slim`, `<minor>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<minor>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<minor>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<minor>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<minor>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current sslscan version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

Mount a directory only for the files that sslscan reads or writes: `--xml`, `--targets`, and client certificates and keys (`--certs`, `--pk`). Text output on standard output needs no mount.

## Extending the slim image

Use a `slim` tag as the base for your own image. It has no Nmap, so Nmap updates do not rebuild it. The entrypoint is `["tini", "--", "sslscan"]`, so `CMD` holds sslscan's options. This image scans the hosts in a file you mount at `/work/hosts.txt` and writes XML:

```dockerfile
FROM ghcr.io/randomcontainers/sslscan:slim-alpine@sha256:...
CMD ["--no-colour", "--xml=/work/results.xml", "--targets=/work/hosts.txt"]
```

The image runs as UID 1000, so switch to `USER root` to install distro packages, then back to `USER 1000:1000`. The packages sslscan needs are listed in `/usr/local/share/randomcontainers/sslscan/runtime-deps`. To pick up new sslscan releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/sslscan:latest \
  --repo randomcontainers/sslscan --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/sslscan:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/sslscan
```

Images from `ghcr.io/randomcontainers/sslscan-nmap` are built in [randomcontainers/sslscan-nmap](https://github.com/randomcontainers/sslscan-nmap), so use `randomcontainers/sslscan-nmap` in `--repo` and `--certificate-github-workflow-repository`.

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/sslscan:latest --format '{{ json .SBOM }}'
```

sslscan is compiled here, so it is not in the SBOM and image scanners do not check it. Its version and commit are in `/usr/local/share/randomcontainers/sslscan/buildinfo`. OpenSSL is a distro package and is in the SBOM.

sslscan attaches only a Windows build to its releases and does not sign its tags, so each version is pinned to the commit of its tag. The build clones the `<version>` tag of [rbsec/sslscan](https://github.com/rbsec/sslscan) and stops unless the tag points to the commit recorded in `package.yml`, so a tag that is moved after the version was picked up fails the build. It also stops unless sslscan loads the distro's libssl and libcrypto and reports the version of the tag, and on Ubuntu unless OpenSSL has zlib compression.

## Updates

The project checks the releases of [rbsec/sslscan](https://github.com/rbsec/sslscan/releases) every 15 minutes. A release is picked up once it is 24 hours old. The new version and the commit of its tag are then committed to `package.yml` and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new Nmap image is published, and all of them at least every 7 days, so distro security fixes, including OpenSSL's, reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_COMMIT=<commit from package.yml> \
  -t sslscan:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs. The default image is generated from the `combos` entry in `package.yml` by [randomcontainers/ci](https://github.com/randomcontainers/ci).

## Licenses

sslscan is licensed under the GNU General Public License, version 3 or later, with an exception that allows linking it with OpenSSL. The exception is stated in the header of `sslscan.c`; its wording is the one SPDX lists as `cryptsetup-OpenSSL-exception`. Some of sslscan's code comes from OpenSSL and keeps OpenSSL's license, the Apache License 2.0. These are the functions that print OCSP responses (`--ocsp`) and certificate serial numbers (`--show-certificate`), taken from OpenSSL's `ocsp_prn.c` and `t_x509.c`, and the OCSP structure definitions in `sslscan.h`. The image's license label is `GPL-3.0-or-later WITH cryptsetup-OpenSSL-exception AND Apache-2.0`.

The license texts are in `/usr/local/share/randomcontainers/sslscan/licenses/`: `LICENSE` (sslscan's GPLv3), `NOTICE` (the header of `sslscan.c`, with the copyright holders and the exception), `LICENSE.openssl` (OpenSSL's Apache License 2.0, from the `openssl-3.5.0` tag) and `NOTICE.openssl`, which names the code taken from OpenSSL. The source tree has no copy of the last two, so they come from [`licenses/`](licenses/) in this repository. The OpenSSL library and the other Ubuntu and Alpine packages in the image keep their own licenses.

The corresponding source for each image:

- sslscan: every version has a GitHub release in this repository, named `v<version>`, with `sslscan-<version>.tar.gz`, an archive of the commit that was compiled. The build applies no patches. `/usr/local/share/randomcontainers/sslscan/source` names the upstream commit and links to that release.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label. The Dockerfiles hold every build option.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The default image adds Nmap, Ncat and Nping, licensed under the NPSL; see [randomcontainers/nmap](https://github.com/randomcontainers/nmap#licenses) for its sources and license files. The default image's license label is `GPL-3.0-or-later WITH cryptsetup-OpenSSL-exception AND Apache-2.0 AND LicenseRef-NPSL-0.95 AND BSD-2-Clause AND BSD-2-Clause-Patent AND BSD-3-Clause AND MIT`.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
