# Boom APIs

Boom supports two APIs that expose functionality in different ways:

* The procedural "Command API" found in `boom.command`
* The "Object API" you can get at by importing the various public classes from `boom.*` directly.

Command API docs are [here](https://boom.readthedocs.io/en/latest/boom.html#module-boom.command).

The object API is documented in various modules that are part of the boom package:

  * [`boom.bootloader`](https://boom.readthedocs.io/en/latest/boom.html#module-boom.bootloader) [BootEntry](https://boom.readthedocs.io/en/latest/boom.html#boom.bootloader.BootEntry) [BootParams](https://boom.readthedocs.io/en/latest/boom.html#boom.bootloader.BootParams) 
  * [`boom.osprofile`](https://boom.readthedocs.io/en/latest/boom.html#module-boom.osprofile) [OsProfile](https://boom.readthedocs.io/en/latest/boom.html#boom.osprofile.OsProfile)

## Command API
The command API is the easiest to use and mirrors the boom command-line workflow. The object API is more flexible and gives complete control over customizing boot entries but requires a bit more boilerplate to set up a given configuration.

The equivalent of `boom profile create --from-host` using the command API would look like:

```python
>>> import boom.command
>>> osp = boom.command.create_profile(None, None, None, None, options=boom.command.os_options_from_cmdline(), profile_file="/etc/os-release")
>>> osp
OsProfile(profile_data={BOOM_OS_ID:"5ea08f4d8c4d6fbdfdb2c0b79829e7ff4dfce7d4", BOOM_OS_NAME:"Fedora Linux", BOOM_OS_SHORT_NAME:"fedora", BOOM_OS_VERSION:"40 (Server Edition)", BOOM_OS_VERSION_ID:"40", BOOM_OS_KERNEL_PATTERN:"/vmlinuz-%{version}", BOOM_OS_INITRAMFS_PATTERN:"/initramfs-%{version}.img", BOOM_OS_ROOT_OPTS_LVM2:"rd.lvm.lv=%{lvm_root_lv}", BOOM_OS_ROOT_OPTS_BTRFS:"rootflags=%{btrfs_subvolume}", BOOM_OS_OPTIONS:"root=%{root_device} ro %{root_opts} rhgb quiet", BOOM_OS_TITLE:"%{os_name} %{os_version_id} (%{version})", BOOM_OS_OPTIONAL_KEYS:"grub_users grub_arg grub_class id", BOOM_OS_UNAME_PATTERN:"fc40"})
>>> print(osp)
Name: "Fedora Linux", Short name: "fedora",
Version: "40 (Server Edition)", Version ID: "40",
Kernel pattern: "/vmlinuz-%{version}", Initramfs pattern: "/initramfs-%{version}.img",
Root options (LVM2): "rd.lvm.lv=%{lvm_root_lv}",
Root options (BTRFS): "rootflags=%{btrfs_subvolume}",
Options: "root=%{root_device} ro %{root_opts} rhgb quiet",
Title: "%{os_name} %{os_version_id} (%{version})",
UTS release pattern: "fc40"
```

The `create_profile()` function automatically writes the profile to disk when it's done.

The first four arguments to `create_profile()` set the `name`, `short_name`, `version`, and `version_id` values. This was a bit of an interface mistake - these are almost always taken from the `os-release` file instead. A future "boom-2.0" would probably get rid of these and make them kwargs, but we're stuck with it for the time being until we make a major breaking change.

To create a new entry, like `boom create --title "My Title" --root-lv fedora/root-snap`, defaulting everything from the environment except the title, version, machine-id and root device, and passing in the OsProfile created in the previous step as `profile=`:

```python
>>> be = boom.command.create_entry("My Title", "6.11.10-200.fc40.x86_64", open("/etc/machine-id").read().strip(), "/dev/fedora/root-snap", profile=osp, lvm_root_lv="fedora/root-snap", add_opts="some_extra_opt")
>>> be
BootEntry(entry_data={BOOM_ENTRY_TITLE: "My Title", BOOM_ENTRY_MACHINE_ID: "ee93394d4679490ba0f2bf206fe56f09", BOOM_ENTRY_VERSION: "6.11.10-200.fc40.x86_64", BOOM_ENTRY_LINUX: "/vmlinuz-6.11.10-200.fc40.x86_64", BOOM_ENTRY_INITRD: "/initramfs-6.11.10-200.fc40.x86_64.img", BOOM_ENTRY_OPTIONS: "root=/dev/fedora/root-snap ro rd.lvm.lv=fedora/root-snap rhgb quiet some_extra_opt", BOOM_ENTRY_BOOT_ID: "0032d45858bcc2a26d47b89823e35f152adaca28"})
>>> print(be)
title My Title
machine-id ee93394d4679490ba0f2bf206fe56f09
version 6.11.10-200.fc40.x86_64
linux /vmlinuz-6.11.10-200.fc40.x86_64
initrd /initramfs-6.11.10-200.fc40.x86_64.img
options root=/dev/fedora/root-snap ro rd.lvm.lv=fedora/root-snap rhgb quiet some_extra_opt
>>> be.boot_id
'0032d45858bcc2a26d47b89823e35f152adaca28'
```

The `version` can be passed as `boom.command.get_uts_release()` to specify the running kernel version.

The `machine_id` can be passed as `boom.command._get_machine_id()` to specify the running machine ID (this function should probably be public... #76).

Like `create_profile()` the `create_entry()` function automatically writes the new entry to disk before returning. You can override this by passing `write=False`: this allows modifications to be made to the new `BootEntry` before calling `write_entry()` to persist the data.

## Object API

The object API is a bit more laborious and is only suggested if you need more control over the generated entries. The equivalent of the above would be something like:

```python
# Import modules
>>> import boom
>>> from boom.bootloader import BootEntry, BootParams
>>> from boom.osprofile import OsProfile
```

```python
# Create the profile from /etc/os-release values
>>> osp = OsProfile.from_os_release_file("/etc/os-release")
# Set kernel command line template
>>> osp.options = "root=%{root_device} ro %{root_opts} rhgb quiet"
# OR
>>> import boom.command
>>> osp.options = boom.command.os_options_from_cmdline() # get template from running host
# Set a uname_pattern
>>> osp.uname_pattern = "fc40"
>>> # OR
>>> import boom.command
>>> osp.uname_pattern = boom.command._uname_heuristic(osp.os_name, osp.os_version_id)
# Write the profile to /boot/boom/profiles
>>> osp.write_profile()
>>> osp
OsProfile(profile_data={BOOM_OS_ID:"5ea08f4d8c4d6fbdfdb2c0b79829e7ff4dfce7d4", BOOM_OS_NAME:"Fedora Linux", BOOM_OS_SHORT_NAME:"fedora", BOOM_OS_VERSION:"40 (Server Edition)", BOOM_OS_VERSION_ID:"40", BOOM_OS_KERNEL_PATTERN:"/vmlinuz-%{version}", BOOM_OS_INITRAMFS_PATTERN:"/initramfs-%{version}.img", BOOM_OS_ROOT_OPTS_LVM2:"rd.lvm.lv=%{lvm_root_lv}", BOOM_OS_ROOT_OPTS_BTRFS:"rootflags=%{btrfs_subvolume}", BOOM_OS_OPTIONS:"root=%{root_device} ro %{root_opts}", BOOM_OS_TITLE:"%{os_name} %{os_version_id} (%{version})", BOOM_OS_UNAME_PATTERN:"fc40"})
>>> print(osp)
Name: "Fedora Linux", Short name: "fedora",
Version: "40 (Server Edition)", Version ID: "40",
Kernel pattern: "/vmlinuz-%{version}", Initramfs pattern: "/initramfs-%{version}.img",
Root options (LVM2): "rd.lvm.lv=%{lvm_root_lv}",
Root options (BTRFS): "rootflags=%{btrfs_subvolume}",
Options: "root=%{root_device} ro %{root_opts} rhgb quiet",
Title: "%{os_name} %{os_version_id} (%{version})",
UTS release pattern: "fc40"
```

Create the boot entry by initialising `BootParams` with the boot parameters, and then combining the params with an `OsProfile` to create a `BootEntry`:

```python
# Set up boot parameters
>>> bp = BootParams(
...     "6.11.10-200.fc40.x86_64",
...     "/dev/fedora/root-snap",
...     lvm_root_lv="fedora/root-snap",
...     add_opts = ["some_extra_opt"]
... )
# Create boot entry
>>> be = BootEntry(
...     title="My Title",
...     machine_id=open("/etc/machine-id").read().strip(),
...     osprofile=osp,
...     boot_params=bp,
... )
# Verify the created BootEntry
>>> be
BootEntry(entry_data={BOOM_ENTRY_TITLE: "My Title", BOOM_ENTRY_MACHINE_ID: "ee93394d4679490ba0f2bf206fe56f09", BOOM_ENTRY_VERSION: "6.11.10-200.fc40.x86_64", BOOM_ENTRY_LINUX: "/vmlinuz-6.11.10-200.fc40.x86_64", BOOM_ENTRY_INITRD: "/initramfs-6.11.10-200.fc40.x86_64.img", BOOM_ENTRY_OPTIONS: "root=/dev/fedora/root-snap ro rd.lvm.lv=fedora/root-snap rhgb quiet some_extra_opt", BOOM_ENTRY_BOOT_ID: "0032d45858bcc2a26d47b89823e35f152adaca28"})
>>> print(be)
title My Title
machine-id ee93394d4679490ba0f2bf206fe56f09
version 6.11.10-200.fc40.x86_64
linux /vmlinuz-6.11.10-200.fc40.x86_64
initrd /initramfs-6.11.10-200.fc40.x86_64.img
options root=/dev/fedora/root-snap ro rd.lvm.lv=fedora/root-snap rhgb quiet some_extra_opt
>>> be.boot_id
'0032d45858bcc2a26d47b89823e35f152adaca28'
# Write the entry to /boot/loader/entries
>>> be.write_entry()
```

Note that both processes produce exactly the same boot entry on-disk (`boot_id=0032d45`), they just use the different levels of the API to set things up.

Finally the entry can be removed via the `delete_entry()` method:

```python
>>> be.delete_entry()
>>> 
```