Each release has three independent checks:

```mermaid
flowchart LR
    Z["Release files"] --> H["1. Hashes<br/>SHA256SUMS"]
    Z --> P["2. Build provenance<br/>gh attestation verify"]
    Z --> S["3. Maintainer signature<br/>SHA256SUMS.sig"]
    H --> H2["Files are the ones listed"]
    P --> P2["Built by this repository's<br/>release workflow, from a known commit"]
    S --> S2["The maintainer checked the<br/>release and signed the list"]
```

1. **Hashes.** `SHA256SUMS` lists the SHA-256 of both zips and of every exe and dll inside them. Put it next to the zips, extract the zips there, and run `sha256sum -c --ignore-missing SHA256SUMS`, or compare `Get-FileHash <file>` in PowerShell.
2. **Build provenance.** GitHub attests that each file was built by this repository's release workflow, from a given commit:
   ```bash
   gh attestation verify Redis-8.12.2-r2-Windows-x64-msys2-with-Service.zip --repo pveiga2/redis-windows
   ```
   This works for the zips and for every exe and dll extracted from them.
3. **Maintainer signature.** Once a release has been checked, the maintainer signs `SHA256SUMS` with an SSH key and attaches `SHA256SUMS.sig`. Verify it against the public keys on the maintainer's GitHub profile:
   ```bash
   curl -s https://github.com/pveiga2.keys | sed 's/^/pveiga2 /' > allowed_signers
   ssh-keygen -Y verify -f allowed_signers -I pveiga2 -n file -s SHA256SUMS.sig < SHA256SUMS
   ```

Maintainers sign with `scripts/sign-release.ps1 -Tag <release>`, for example `-Tag 8.12.2-r2`. It downloads the release, checks every hash and the build provenance, signs `SHA256SUMS` with the local SSH key (which never leaves the machine), verifies the signature against the GitHub profile keys, and with `-Upload` attaches `SHA256SUMS.sig` to the release.
