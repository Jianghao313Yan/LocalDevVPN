# Apple Development signing

The manual GitHub Actions workflow builds a development-signed IPA for the two registered bundle IDs and checks the app and VPN extension signatures before uploading the artifact.

## Required repository Actions secrets

Add these under **Settings → Secrets and variables → Actions**:

- `BUILD_CERTIFICATE_BASE64`: the Base64 form of the Apple Development `.p12` file.
- `P12_PASSWORD`: the export password for that `.p12` file.
- `BUILD_PROVISION_PROFILE_BASE64`: the Base64 form of the `LocalDevVPN_Profile.mobileprovision` profile.
- `BUILD_TUNNEL_PROFILE_BASE64`: the Base64 form of the `LocalDevVPN_Tunnel_Profile.mobileprovision` profile.

Keep the certificate and profile contents in encrypted Actions secrets. Do not commit those files or their values to the repository.

## Run the build

Open **Actions → Build signed development IPA → Run workflow**. After the run passes signature verification, download the `LocalDevVPN-development-IPA` artifact.

This is an Apple Development build. It can be installed only on devices listed in the provisioning profiles, while the certificate and profiles remain valid.
