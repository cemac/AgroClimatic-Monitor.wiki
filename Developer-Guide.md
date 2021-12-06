# QuickStart

# Logging in to VM

This work is all done under a central user account `earagc`

Either add your ssh key or log on via password:

`ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no -A earagc@env-lnx-cemac01.leeds.ac.uk`

The above command forces password login but still forwards your keys so you can use github etc

# Installing python environment


## pip

Recomended pip install using system python to create virtual environment

```bash
/usr/bin/python3 -m venv agro-python
source agro-python/bin/activate
pip install -r requirements.txt
```

**must use system python**

# WebServer

Production app is found here: `/var/www/AgroClimatic-Monitor` using this python environment: `/var/www/agro-python` the app here will appear
[agclimatebr.leeds.ac.uk](http://agclimatebr.leeds.ac.uk)


Development app is found here `/var/www/dev-AgroClimatic-Monitor` using this python environment `/var/www/dev-agro-python`


To activate the python environments `source /var/www/agro-python/bin/activate` and simply `deactivate`. The enviroments where set up using the following commands

```bash
cd  /var/www/
python -m venv agro-python
source /var/www/agro-python/bin/activate
cd /var/www/AgroClimatic-Monitor
pip install -r requirements.txt
# Do your python coding
deactivate # deactivates the venv
```

Please test in the dev app before pushing changes to production/

# Storage

On the VM `/nfs/b0139/` is mounted as `/uolstore/Research/b/b0139/` . `earagc` has read write access and all development work should be done via this account to ensure no permissions errors arise in the future.

On leeds systems files mounted rely on the kerberos system and normally you need to repeatedly log in. To get round this we have key tab that must be loaded in the session running the app to persist the storage access:

`kinit -k -t /etc/uol_keytabs/uitkt001.keytab uitkt001@DS.LEEDS.AC.UK`

The Earth and Environment system are ntfs3 rather than ntfs4 and for some bizzare reasons inspecting `/nfs/b0139/` on foe linux wreaks havoc on the system and may lead to later issues on the VM. If the system is not behaving as expecting try:

`kdestroy -A`

before reloading the keytab