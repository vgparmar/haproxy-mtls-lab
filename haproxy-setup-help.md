# HAProxy Runtime API – Unix Socket Setup

## 1. Objective

Enable communication with the running HAProxy process through a Unix domain socket.

This allows administrators or an external management process to:
- Inspect live ACL entries.
- Add ACL entries dynamically.
- Remove ACL entries dynamically.
- Apply access-control changes without restarting or reloading HAProxy.

## 2. Configure the HAProxy socket

Edit `haproxy/haproxy.cfg`.

Add the following directive inside the `global` section:

```haproxy
global
    log stdout format raw local0
    maxconn 2000
    ca-base /usr/local/etc/haproxy/certs
    crt-base /usr/local/etc/haproxy/certs

    stats socket /tmp/haproxy-admin.sock mode 660 level admin
```

### Directive explanation

| Setting | Description |
|---|---|
| `stats socket` | Enables the HAProxy Runtime API through a Unix socket. |
| `/tmp/haproxy-admin.sock` | Socket file location inside the container. |
| `mode 660` | Owner and group have read/write permissions. |
| `level admin` | Enables administrative commands, including ACL modifications. |

**Note:** We initially used `/var/run/haproxy/admin.sock`, but HAProxy failed to start because `/var/run/haproxy` did not exist in the container. We changed the socket location to `/tmp/haproxy-admin.sock`.

## 3. Install socat in the HAProxy container

Our HAProxy container uses Alpine Linux. Its BusyBox `nc` utility does not support the `-U` option required for Unix socket communication.

There are two ways to install `socat`.

### Option A — Install in an already-running container

Useful for testing or temporarily adding the utility to an existing container.

Run:

```bash
docker compose exec haproxy apk add --no-cache socat
```

Verify installation:

```bash
docker compose exec haproxy command -v socat
```

Expected output:

```text
/usr/bin/socat
```

**Important:** This installation is temporary. It will be lost when the container is recreated or replaced.

### Option B — Install while building the Docker image (recommended)

For a permanent solution, include `socat` in the HAProxy Docker image.

Edit `haproxy/Dockerfile`.

For example:

```dockerfile
FROM haproxy:3.4-alpine

RUN apk add --no-cache socat
```

If the Dockerfile already contains other instructions, simply add:

```dockerfile
RUN apk add --no-cache socat
```

### Build the updated image

From the project root, run:

```bash
docker compose build haproxy
```

### Recreate the running container

Apply the newly built image:

```bash
docker compose up -d --force-recreate haproxy
```

### Verify installation

```bash
docker compose exec haproxy command -v socat
```

Expected output:

```text
/usr/bin/socat
```

**Recommendation:** Use Option A for quick lab testing. Use Option B for a repeatable deployment, ensuring `socat` is included whenever the HAProxy container is created.

## 4. Validate HAProxy configuration

Run:

```bash
docker compose run --rm --no-deps haproxy \
  haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg
```

Check the exit code:

```bash
echo $?
```

Expected result:

```text
0
```

## 5. Recreate the HAProxy container

Apply the updated image and configuration:

```bash
docker compose up -d --force-recreate haproxy
```

Check that the container is running:

```bash
docker compose ps haproxy
```

Expected status:

```text
Up
```

## 6. Verify socket creation and socat installation

Check the socket:

```bash
docker compose exec haproxy \
  ls -l /tmp/haproxy-admin.sock
```

Expected output resembles:

```text
srw-rw---- 1 root root 0 ... /tmp/haproxy-admin.sock
```

Check that `socat` is installed:

```bash
docker compose exec haproxy command -v socat
```

Expected output:

```text
/usr/bin/socat
```

## 7. Test Runtime API connectivity

Execute:

```bash
docker compose exec haproxy sh -c \
  'echo "show acl" | socat stdio /tmp/haproxy-admin.sock'
```

This sends the `show acl` command through the Unix socket.

To inspect a particular ACL file:

```bash
docker compose exec haproxy sh -c \
  'echo "show acl /usr/local/etc/haproxy/acl/admin.lst" | socat stdio /tmp/haproxy-admin.sock'
```

The output displays the currently loaded ACL entries.

## 8. Dynamically add an ACL entry

Example:

```bash
docker compose exec haproxy sh -c \
  'echo "add acl /usr/local/etc/haproxy/acl/admin.lst runtime-test@example.com" | socat stdio /tmp/haproxy-admin.sock'
```

Verify the entry:

```bash
docker compose exec haproxy sh -c \
  'echo "show acl /usr/local/etc/haproxy/acl/admin.lst" | socat stdio /tmp/haproxy-admin.sock'
```

The new email should appear immediately.

## 9. Dynamically remove an ACL entry

To remove the test entry:

```bash
docker compose exec haproxy sh -c \
  'echo "del acl /usr/local/etc/haproxy/acl/admin.lst runtime-test@example.com" | socat stdio /tmp/haproxy-admin.sock'
```

Verify removal using `show acl` again.

## 10. Important operational considerations

- Runtime API changes affect HAProxy's in-memory ACL only.
- Runtime API changes do not modify the original ACL file.
- Changes made through the Runtime API are lost when HAProxy restarts or reloads.
- For production, retain a persistent source of truth for ACL entries and synchronise it with HAProxy's live ACL.
- Do not expose the administrative socket to untrusted users or applications.
- Restrict socket access to authorised administrators or management processes.
- Include `socat` in the Docker image so it remains available after container recreation.

## 11. Useful commands summary

| Purpose | Command |
|---|---|
| Build image | `docker compose build haproxy` |
| Validate config | `haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg` |
| Check socket | `ls -l /tmp/haproxy-admin.sock` |
| Check socat | `command -v socat` |
| Show ACLs | `show acl` |
| Show ACL file entries | `show acl /usr/local/etc/haproxy/acl/admin.lst` |
| Add entry | `add acl /usr/local/etc/haproxy/acl/admin.lst email@example.com` |
| Delete entry | `del acl /usr/local/etc/haproxy/acl/admin.lst email@example.com` |

**Result:** HAProxy Runtime API is enabled and accessible through a Unix domain socket. `socat` is installed as part of the Docker image, making it available after container recreation. We successfully added a test email dynamically and verified that a client certificate containing that email was granted access without restarting or reloading HAProxy.