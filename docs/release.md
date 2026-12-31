# Charm release process

The release workflow publishes the exact integration-tested charm artifact.
It does not rebuild the charm during release.

## Test an exact commit

Run `Charm Integration` from the repository `main` branch.
Provide the full commit SHA in `source_sha`.
Provide two distinct Bitcoin Core releases in `bitcoin_version` and
`bitcoin_updated_version`.

The workflow performs these steps:

1. It checks out the exact commit.
2. It builds one charm artifact for Ubuntu 24.04 and one for Ubuntu 26.04, each on a runner of that version.
3. It deploys each artifact to a temporary model.
4. It runs the regtest integration contract on each.
5. It uploads each tested artifact under a name bound to the commit and the Ubuntu version.

Record the successful workflow run ID.
Download both artifacts and calculate their SHA-256 digests.

```bash
sha256sum bitcoin-rpc_ubuntu@24.04-amd64.charm bitcoin-rpc_ubuntu@26.04-amd64.charm
```

## Publish the tested artifacts

Run `Release Tested Charm` from `main`.
Provide the source SHA, integration run ID, both artifact digests, and channel.

The workflow enforces these gates:

- the repository and workflow branch are canonical;
- the source commit belongs to `main`;
- the integration run completed successfully on `main` for the exact source SHA;
- source tests pass again at that commit;
- each downloaded artifact name includes the commit and the Ubuntu version;
- each artifact digest matches the operator-provided digest;
- the `charmhub-release` environment approves publication.

The workflow uploads each existing artifact once, and uploads both before it releases either.
It releases those exact Charmhub revisions to the selected channel.
It parses Charmhub status JSON.
The check binds each revision to the selected channel and its Ubuntu AMD64 base.

The workflow also attaches both artifacts and one provenance file per base to the unified GitHub release.
Each `bitcoin-rpc-charm-provenance-<version>.json` records the source SHA, artifact digest and Charmhub revision.

## Recover from a partial failure

Do not re-run a failed release run that already uploaded a file, because Charmhub refuses the same file twice.
If an upload failed, run `Charm Integration` again and release the new artifacts.
If `charmcraft release` failed for one base, release the revision from its provenance file with `charmcraft release`.

Do not use the legacy proxy release workflow for charm publication.
That workflow publishes the Go RPC proxy release assets.
