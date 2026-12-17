# Firmware Demo

A demo repository that shows how an ESP32 firmware file is signed automatically with GitHub Actions and the [Immutaverse Firmware Signing Action](https://github.com/immutaverse/Firmware-Signing).

## Files

| File | Description |
|---|---|
| `blinking_final.bin` | Original firmware, not signed |
| `signed_blinking_final.bin` | Signed firmware, added by the signing service |
| `.github/workflows/` | GitHub Actions workflow that starts the signing |
| `LICENSE` | MIT License |

## How it works

1. A `.bin` file is uploaded to the `main` branch with the commit message `Unsigned Firmware`.
2. The GitHub Actions workflow sends a signing request to Immutaverse.
3. The signing service signs the firmware.
4. The signed file is added to this repository with `signed_` at the start of its name.

```text
blinking_final.bin
↓
signed_blinking_final.bin
```

## Try it in your own repository

You need an active Immutaverse subscription and two repository secrets:

| Secret | Value |
|---|---|
| `IMT_TOKEN` | Your GitHub fine-grained personal access token |
| `SIGN_KEY` | Your private signing key (RSA 3072-bit) |

Follow the full setup guide in the [Firmware Signing repository](https://github.com/immutaverse/Firmware-Signing).

**Never upload your private key (`.pem`) to a repository.** Store it only as a repository secret.

## Verify the signed firmware

With the ESP-IDF tools installed, run this command with the public key that matches your signing key:

```bash
espsecure.py verify_signature -v 2 -k public.pem signed_blinking_final.bin
```

## License

Copyright (c) 2026 SHVX

Licensed under the MIT License. See [LICENSE](LICENSE).

The Immutaverse signing service is not covered by this license.
