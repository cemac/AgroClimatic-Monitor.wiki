# QuickStart

# Logging in to VM

# WebServer

# Storage

On the VM `/nfs/b0139/` is mounted as `/uolstore/Research/b/b0139/` . `earagc` has read write access and all development work should be done via this account to ensure no permissions errors arise in the future.

On leeds systems files mounted rely on the kerberos system and normally you need to repeatedly log in. To get round this we have key tab that must be loaded in the session running the app to persist the storage access:

`kinit -k -t /etc/uol_keytabs/uitkt001.keytab uitkt001@DS.LEEDS.AC.UK`

The Earth and Environment system are ntfs3 rather than ntfs4 and for some bizzare reasons inspecting `/nfs/b0139/` on foe linux wreaks havoc on the system and may lead to later issues on the VM. If the system is not behaving as expecting try:

`kdestroy -A`

before reloading the keytab