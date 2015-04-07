*We have taken the output of the command `engine-iso-uploader --help` and made it a bit more readable to help us develop the plugin.*

Introduction
============

The ISO uploader can be used to list ISO storage domains and upload files to storage domains.

USAGE
=====

`ovirt-iso-uploader [<options>] <action>`

Available actions:
==================

| Actions | Description                                  |
|---------|----------------------------------------------|
| list    | List all the ISO storage domains             |
| upload  | Upload ISO files to the ISO storage domains  |

List
----

`ovirt-iso-uploader [options] list`

```
ovirt-iso-uploader list
Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort): 
ERROR: There are no ISO storage domains.
```

```
ovirt-iso-uploader list
Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort): 
ISO Storage Domain Name   | Datacenter                | ISO Domain Status
ISO_DOMAIN                | Default                   | active
```

Upload
------

`ovirt-iso-uploader [options] upload FILE [FILE]...[FILE]`
 The upload operation supports multiple files (separated by spaces) and wildcarding.

```
ovirt-iso-uploader -i ISO_DOMAIN upload ubuntukylin-14.10-desktop-amd64.iso 
Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort): 
Uploading, please wait...
INFO: Start uploading ubuntukylin-14.10-desktop-amd64.iso 
INFO: ubuntukylin-14.10-desktop-amd64.iso uploaded successfully
```

```
ovirt-iso-uploader -v -i ISO_DOMAIN upload ubuntukylin-14.10-desktop-amd64.iso 
Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort): 
DEBUG: API Vendor(ovirt.org)	API Version(3.5.0)
DEBUG: id=4f097f3b-bbb9-494e-b939-2ae9de6f0ea1 address=localhost.localdomain path=/var/lib/exports/iso
Uploading, please wait...
DEBUG: local NFS mount point is /tmp/tmppnAmkg
DEBUG: NFS mount command (/bin/mount -t nfs -o rw,sync,soft localhost.localdomain:/var/lib/exports/iso /tmp/tmppnAmkg)
DEBUG: /bin/mount -t nfs -o rw,sync,soft localhost.localdomain:/var/lib/exports/iso /tmp/tmppnAmkg
DEBUG: _cmds(['/bin/mount', '-t', 'nfs', '-o', 'rw,sync,soft', 'localhost.localdomain:/var/lib/exports/iso', '/tmp/tmppnAmkg'])
DEBUG: returncode(0)
DEBUG: STDOUT()
DEBUG: STDERR()
INFO: Start uploading ubuntukylin-14.10-desktop-amd64.iso 
DEBUG: Size of ubuntukylin-14.10-desktop-amd64.iso:	1375731712 bytes	1343488.0 1K-blocks	1312.0 MB
DEBUG: Available space in /tmp/tmppnAmkg/4f097f3b-bbb9-494e-b939-2ae9de6f0ea1/images/11111111-1111-1111-1111-111111111111:	13114540032 bytes	12807168.0 1K-blocks	12507.0 MB
DEBUG: euid(0) egid(0)
DEBUG: euid(0) egid(0)
DEBUG: Renaming /tmp/tmppnAmkg/4f097f3b-bbb9-494e-b939-2ae9de6f0ea1/images/11111111-1111-1111-1111-111111111111/.ubuntukylin-14.10-desktop-amd64.iso to /tmp/tmppnAmkg/4f097f3b-bbb9-494e-b939-2ae9de6f0ea1/images/11111111-1111-1111-1111-111111111111/ubuntukylin-14.10-desktop-amd64.iso
INFO: ubuntukylin-14.10-desktop-amd64.iso uploaded successfully
DEBUG: /bin/umount -t nfs -f  /tmp/tmppnAmkg
DEBUG: /bin/umount -t nfs -f  /tmp/tmppnAmkg
DEBUG: _cmds(['/bin/umount', '-t', 'nfs', '-f', '/tmp/tmppnAmkg'])
DEBUG: returncode(0)
DEBUG: STDOUT()
DEBUG: STDERR()
```

```
ovirt-iso-uploader --quiet -i ISO_DOMAIN upload ubuntukylin-14.10-desktop-amd64.iso 
Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort): 
Uploading, please wait...
[root@localhost uploads]# rm /var/lib/exports/iso/4f097f3b-bbb9-494e-b939-2ae9de6f0ea1/images/11111111-1111-1111-1111-111111111111/ubuntukylin-14.10-desktop-amd64.iso 
rm: remove regular file `/var/lib/exports/iso/4f097f3b-bbb9-494e-b939-2ae9de6f0ea1/images/11111111-1111-1111-1111-111111111111/ubuntukylin-14.10-desktop-amd64.iso'? yes
[root@localhost uploads]# ovirt-iso-uploader -v --insecure -i ISO_DOMAIN upload ubuntukylin-14.10-desktop-amd64.iso Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort): 
DEBUG: API Vendor(ovirt.org)	API Version(3.5.0)
DEBUG: id=4f097f3b-bbb9-494e-b939-2ae9de6f0ea1 address=localhost.localdomain path=/var/lib/exports/iso
Uploading, please wait...
DEBUG: local NFS mount point is /tmp/tmpH0syJn
DEBUG: NFS mount command (/bin/mount -t nfs -o rw,sync,soft localhost.localdomain:/var/lib/exports/iso /tmp/tmpH0syJn)
DEBUG: /bin/mount -t nfs -o rw,sync,soft localhost.localdomain:/var/lib/exports/iso /tmp/tmpH0syJn
DEBUG: _cmds(['/bin/mount', '-t', 'nfs', '-o', 'rw,sync,soft', 'localhost.localdomain:/var/lib/exports/iso', '/tmp/tmpH0syJn'])
DEBUG: returncode(0)
DEBUG: STDOUT()
DEBUG: STDERR()
INFO: Start uploading ubuntukylin-14.10-desktop-amd64.iso 
DEBUG: Size of ubuntukylin-14.10-desktop-amd64.iso:	1375731712 bytes	1343488.0 1K-blocks	1312.0 MB
DEBUG: Available space in /tmp/tmpH0syJn/4f097f3b-bbb9-494e-b939-2ae9de6f0ea1/images/11111111-1111-1111-1111-111111111111:	13107200000 bytes	12800000.0 1K-blocks	12500.0 MB
DEBUG: euid(0) egid(0)
DEBUG: euid(0) egid(0)
DEBUG: Renaming /tmp/tmpH0syJn/4f097f3b-bbb9-494e-b939-2ae9de6f0ea1/images/11111111-1111-1111-1111-111111111111/.ubuntukylin-14.10-desktop-amd64.iso to /tmp/tmpH0syJn/4f097f3b-bbb9-494e-b939-2ae9de6f0ea1/images/11111111-1111-1111-1111-111111111111/ubuntukylin-14.10-desktop-amd64.iso
INFO: ubuntukylin-14.10-desktop-amd64.iso uploaded successfully
DEBUG: /bin/umount -t nfs -f  /tmp/tmpH0syJn
DEBUG: /bin/umount -t nfs -f  /tmp/tmpH0syJn
DEBUG: _cmds(['/bin/umount', '-t', 'nfs', '-f', '/tmp/tmpH0syJn'])
DEBUG: returncode(0)
DEBUG: STDOUT()
DEBUG: STDERR()
```

```
ovirt-iso-uploader --quiet -i ISO_DOMAIN upload ubuntukylin-14.10-desktop-amd64.iso 
Please provide the REST API password for the admin@internal oVirt Engine user (CTRL+D to abort): 
Uploading, please wait...

```

Options
=======

| Options                                    | Description                                                                                                |
|--------------------------------------------|------------------------------------------------------------------------------------------------------------|
| `--version`                                | show program's version number and exit                                                                     |
| `-h, --help`                               | show this help message and exit                                                                            |
| `--quiet`                                  | intended to be used with "upload" operations to reduce console output. (default=False)                     |
| `--log-file=PATH`                          | path to log file (default=/var/log/ovirt-engine/ovirt- iso-uploader/ovirt-iso-uploader-20150331122344.log) |
| `--conf-file=PATH`                         | path to configuration file (default=/etc/ovirt- engine/isouploader.conf)                                   |
| `--cert-file=/etc/pki/ovirt-engine/ca.pem` | The CA certificate used to validate the engine.(default=/etc/pki/ovirt-engine/ca.pem)                      |
| `--insecure`                               | Do not make an attempt to verify the engine.                                                               |
| `-v, --verbose`                            | Provide additional details during the execution                                                                                                            |
| `-f, --force`                              | replace like named files on the target file server (default=off)                                           |

Configuration
=============

oVirt Engine Configuration
--------------------------

The options in the oVirt Engine group are used by the tool to gain authorization to the oVirt Engine REST API. The options in this group are available for both list and upload commands.

| Configuration                                                 | Description                                                                   |
|---------------------------------------------------------------|-------------------------------------------------------------------------------|
| `-u user@engine.example.com` `--user=user@engine.example.com` | username to use with the oVirt Engine REST API. This should be in UPN format. |
| `-r engine.example.com` `--engine=engine.example.com`         | hostname or IP address of the oVirt Engine (default=localhost:443).           |

ISO Storage Domain Configuration
--------------------------------

The options in the upload configuration group should be provided to specify the ISO storage domain to which files should be uploaded.

| Configuration                           | Description                                                                                                                                                                                                                                                      |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `-i ISODOMAIN` `--iso-domain=ISODOMAIN` | the ISO domain to which the file(s) should be uploaded                                                                                                                                                                                                           |
| `-n NFSSERVER` `--nfs-server=NFSSERVER` | the NFS server to which the file(s) should be uploaded. This option is an alternative to iso-domain and should not be combined with iso-domain. Use this when you want to upload files to a specific NFS server (e.g.--nfs-server=example.com:/path/to/some/dir) |

##Connection Configuration

By default the program uses NFS to copy files to the ISO storage domain. To use SSH file transfer, instead of NFS, provide a ssh-user.

| Configuration                     | Description                                                                                                                                                                                                                                                                                                                         |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--ssh-user=root`                 | the SSH user that the program will use for SSH file transfers. This user must either be root or a user with a UID and GID of 36 on the target file server.                                                                                                                                                                          |
| `--ssh-port=PORT`                 | the SSH port to connect on                                                                                                                                                                                                                                                                                                          |
| `-k KEYFILE` `--key-file=KEYFILE` | the identity file (private key) to be used for accessing the file server. If a identity file is not supplied the program will prompt for a password. It is strongly recommended to use key based authentication with SSH because the program may make multiple SSH connections resulting in multiple requests for the SSH password. |

Return values
=============

| Returned Value | Description                                                                         |
|----------------|-------------------------------------------------------------------------------------|
| `0`            | The program ran to completion with no errors.                                       |
| `1`            | The program encountered a critical failure and stopped.                             |
| `2`            | The program did not discover any ISO domains.                                       |
| `3`            | The program encountered a problem uploading to an ISO domain.                       |
| `4`            | The program encountered a problem un-mounting and removing the temporary directory. |