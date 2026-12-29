# Fedora Atomic TUXEDO

A local BlueBuild image recipe for Fedora Silverblue GNOME 45, targeting the
TUXEDO InfinityBook Pro 14 Gen9 AMD with Ryzen 7 8845HS. TUXEDO marks this
model as archived. The image includes Microsoft Visual Studio Code (stable)
and TUXEDO's `tuxedo-drivers` DKMS package. It is a community image, not a
TUXEDO-supported Fedora edition.

## Build locally

Build on the target laptop, or on a Fedora 45 machine with a matching kernel.
The DKMS modules must be compiled and signed for the kernel in the image. The
BlueBuild CLI requires Podman 4+, Docker 23+, or Buildah 1.29+; `openssl` is
also needed to create the local signing key. See the
[BlueBuild CLI installation guide](https://github.com/blue-build/cli#installation).

Create a local MOK key pair before building. Keep the private key only on the
build machine and do not commit it:

```bash
umask 077
mkdir -p secrets
chmod 700 secrets
openssl req -new -x509 -newkey rsa:2048 -nodes \
  -keyout secrets/mok.key \
  -outform DER -out secrets/mok.der \
  -days 3650 -subj "/CN=Fedora Atomic TUXEDO DKMS/"
chmod 600 secrets/mok.key
bluebuild build ./recipes/recipe.yml
```

The recipe passes those files to its DKMS package-build step as BlueBuild
secrets. It copies the public certificate to `/etc/pki/dkms/MOK.der`, configures
DKMS to sign the built modules with the mounted private key, and removes the
temporary DKMS configuration afterward. The private key is not copied into the
image filesystem. `/secrets/` is git-ignored as a safeguard.

To build and switch the current machine to the image, run
`bluebuild switch ./recipes/recipe.yml`. This changes the booted OS deployment;
back up important data first and be prepared to select the previous deployment
from the boot menu if needed.

## Enroll the MOK

After switching to the image, enroll the public certificate with shim:

```bash
sudo mokutil --import /etc/pki/dkms/MOK.der
```

Set the one-time enrollment password, reboot, choose **Enroll MOK** in MOK
Manager, and confirm the enrollment. Verify Secure Boot and the driver module
signature after boot:

```bash
sudo mokutil --sb-state
sudo mokutil --test-key /etc/pki/dkms/MOK.der
modinfo -F signer tuxedo_keyboard
```

Keep the private key safe and use the same key for later local image builds.
Rebuild the image locally whenever the kernel or TUXEDO driver package changes,
so DKMS can sign the new modules with the enrolled key. If you replace the key,
the new public certificate must be enrolled before those modules can load.
Do not install/update the DKMS package directly on the running image.

Secure Boot of the Fedora boot chain and Secure Boot acceptance of third-party
kernel modules are separate checks. TUXEDO's driver source is DKMS-based, and
TUXEDO states that it does not officially support Secure Boot. This recipe
signs its DKMS modules with a locally managed MOK, but the repository has not
been boot-tested on this laptop. TUXEDO also cautions that its EC-facing
drivers must be used only on compatible, tested devices; inclusion here does
not establish hardware certification or guarantee every driver feature.

## Image maintenance and scope

The recipe is pinned to Fedora 45 and the TUXEDO repository RPM for that
release. When changing Fedora major versions, update `image-version` and the
TUXEDO repository RPM URL together, then rebuild locally with the same MOK
key.

VS Code is installed from Microsoft's official stable RPM repository. This
repository does not publish images from GitHub Actions or configure cosign
container-image signing. That is independent of firmware Secure Boot and the
DKMS MOK signing described above.

References: [BlueBuild local builds](https://github.com/blue-build/cli#local-builds),
[DKMS module signing](https://github.com/dkms-project/dkms#module-signing),
[TUXEDO driver source](https://github.com/tuxedocomputers/tuxedo-drivers),
[TUXEDO InfinityBook Pro 14 Gen9 AMD](https://www.tuxedocomputers.com/en/TUXEDO-InfinityBook-Pro-14-Gen9-AMD.tuxedo),
[TUXEDO Secure Boot guidance](https://github.com/tuxedocomputers/Tuxedo-Linux-Kernel-Self-Signed-Certificate),
[Fedora MOK enrollment](https://docs.fedoraproject.org/en-US/quick-docs/mok-enrollment/).
