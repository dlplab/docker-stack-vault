# docker-stack-vault

Deploy `stack.yaml` as Portainer stack `vault` on external network `frontend`.
Set variables separately in Portainer. Keep the original Raft config and AWS KMS
seal key. Cloudflare handles certificates only. Restore the snapshot with
`VAULT_VERSION=2.2.2`, verify unseal and Raft health, take a new snapshot,
then upgrade to 2.2.3. Restrict access during initialization.
