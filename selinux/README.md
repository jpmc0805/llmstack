# SELinux Policy — NVIDIA GPU Access for Docker

## Why this exists

This system runs **SELinux in Enforcing mode** (Fedora default).
When Docker tries to access NVIDIA GPU devices (`/dev/nvidia*`,
`/dev/nvidiactl`, etc.), the kernel classifies them as
`xserver_misc_device_t`. Without an explicit policy, SELinux denies that
access and the container fails to use the GPU.

This module grants the Docker init process (`init_t`) permission to
`open`, `read`, and `write` those character devices.

---

## Files

| File | Description |
|---|---|
| `ollama-nvidia2.te` | Type Enforcement source — human-readable policy definition |
| `ollama-nvidia2.pp` | Compiled Policy Package — binary, ready to load |

---

## What the policy allows

```
# ollama-nvidia2.te
allow init_t xserver_misc_device_t:chr_file { open read write };
```

| Subject | Object | Class | Permissions |
|---|---|---|---|
| `init_t` (Docker container init) | `xserver_misc_device_t` (character devices) | `chr_file` | `open`, `read`, `write` |

> **Scope warning.** `xserver_misc_device_t` is a device class, not an
> NVIDIA-only label: this rule can cover more character devices than the
> NVIDIA ones it was written for, and `init_t` is a broad subject. Review
> the `.te` source and your own AVC denials before loading it, and prefer
> a narrower local policy if your system allows one. Policy generated
> with `audit2allow` always needs this review; it is a starting point,
> not a least-privilege guarantee.

---

## Installation (compile from source — preferred)

> Requires `root`. Run once per machine. Compiling from the `.te` source
> means you load exactly the policy you reviewed, with no need to trust a
> prebuilt binary.

```bash
# Fedora / RHEL
sudo dnf install checkpolicy policycoreutils-python-utils

# Build the module from source
checkmodule -M -m -o /tmp/ollama-nvidia2.mod selinux/ollama-nvidia2.te
semodule_package -o /tmp/ollama-nvidia2.pp -m /tmp/ollama-nvidia2.mod

# Install and verify
sudo semodule -i /tmp/ollama-nvidia2.pp
sudo semodule -l | grep ollama
```

Expected output:

```
ollama-nvidia2
```

## Installation (prebuilt package)

If you use the committed `ollama-nvidia2.pp`, verify it first. Its
SHA-256 at the time of writing is:

```
3a565b2d9381095e4715c2508deead4fbe4cbc43844e0469113149e78c6dd1b6  selinux/ollama-nvidia2.pp
```

```bash
sha256sum selinux/ollama-nvidia2.pp   # must match the hash above
sudo semodule -i selinux/ollama-nvidia2.pp
sudo semodule -l | grep ollama
```

If the hash differs, do not install it; compile from source instead.

---

## Removing the policy

```bash
sudo semodule -r ollama-nvidia2
```

---

## How this module was generated

The initial policy was generated using `audit2allow`, a tool that reads
SELinux AVC denial logs and produces a policy that would allow the
blocked operations:

```bash
sudo ausearch -c 'docker' --raw | audit2allow -M ollama-nvidia
```

The module was then refined to include the `open` permission that was
missing from the first generated version. As noted above, treat
`audit2allow` output as a draft to review and narrow, not as a finished
policy.
