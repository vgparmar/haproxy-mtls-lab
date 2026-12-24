# Integrating Spring Boot with HAProxy Runtime API

## 1. Overview

### Objective

Allow a Spring Boot application to dynamically manage HAProxy ACL entries through the HAProxy Runtime API.

The objective is to add and remove authorised users without restarting or reloading HAProxy.

For example, when an administrator adds a user to the Admin role through the application, Spring Boot sends a command to HAProxy to update its live ACL.

The same approach can be used for Operator and Viewer roles.

### Benefits

- ACL changes take effect immediately.
- No HAProxy restart or configuration reload is required.
- No need to execute Docker commands from Spring Boot.
- No need to expose an HTTP management endpoint on HAProxy.
- The integration uses a local Unix domain socket.
- Spring Boot can be responsible for validating and authorising ACL management requests.

## 2. Proposed architecture

The proposed architecture consists of three components:

1. Spring Boot API – receives user and role management requests.
2. HAProxy Runtime API – receives administrative commands through a Unix domain socket.
3. HAProxy ACL – maintains the active ACL entries in memory.

### Architecture diagram

```text
                 Administrator
                       |
                       |
                       v
              +------------------+
              |                  |
              |   Spring Boot    |
              |      API         |
              |                  |
              +------------------+
                       |
                       |
                 Java SocketChannel
                       |
                       |
              Unix Domain Socket
                       |
                       |
                       v
              +------------------+
              |                  |
              |     HAProxy      |
              |   Runtime API    |
              |                  |
              +------------------+
                       |
                       |
                       v
              +------------------+
              |                  |
              |   Live ACLs      |
              |                  |
              |   admin.lst      |
              |   operator.lst   |
              |   viewer.lst     |
              |                  |
              +------------------+
```

The Unix socket provides direct communication between Spring Boot and HAProxy.

Spring Boot sends commands to the socket, and HAProxy executes them against its in-memory ACL structures.

## 3. HAProxy configuration

Enable the Runtime API in `haproxy.cfg`.

Add the following directive to the `global` section:

```haproxy
global
    log stdout format raw local0
    maxconn 2000

    ca-base /usr/local/etc/haproxy/certs
    crt-base /usr/local/etc/haproxy/certs

    stats socket /run/haproxy/admin.sock mode 660 level admin
```

### Directive explanation

| Setting | Description |
|---|---|
| `stats socket` | Enables the HAProxy Runtime API. |
| `/run/haproxy/admin.sock` | Unix socket location. |
| `mode 660` | Owner and group have read/write permissions. |
| `level admin` | Allows administrative commands, including ACL modifications. |

### Important

The socket directory must exist before HAProxy starts.

In the current lab, we used `/tmp/haproxy-admin.sock` because `/var/run/haproxy` did not exist.

For the proposed Spring Boot integration, we will use a dedicated shared directory:

```text
/run/haproxy/admin.sock
```

This directory will be shared between the HAProxy and Spring Boot containers.

## 4. Docker Compose configuration

A Unix socket is a filesystem object. Two containers cannot communicate through it simply because they belong to the same Docker network.

Both containers must have access to the same socket filesystem.

We can achieve this using a Docker named volume.

### Create a shared volume

Add the following to the top-level Docker Compose configuration:

```yaml
volumes:
  haproxy-run:
```

### HAProxy service

Mount the shared volume into the HAProxy container:

```yaml
haproxy:
  container_name: haproxy
  image: haproxy-lab:latest
  build:
    context: ./haproxy
    dockerfile: Dockerfile
  ports:
    - "9443:443"
  volumes:
    - ./haproxy/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
    - ./haproxy/acl:/usr/local/etc/haproxy/acl:ro
    - haproxy-run:/run/haproxy
  networks:
    - haproxy-net
  depends_on:
    - backend
  restart: unless-stopped
```

The shared volume provides a common location for the socket.

**Note:** Retain all your existing certificate and error-page volume mappings. The example above focuses on the additional socket volume.

The `/run/haproxy` directory must be created before HAProxy starts. This can be done through the container entrypoint or startup command.

### Spring Boot service

Mount the same volume into the Spring Boot container:

```yaml
spring-api:
  container_name: spring-api
  image: spring-api:latest
  volumes:
    - haproxy-run:/run/haproxy
  networks:
    - haproxy-net
```

The Spring Boot application can now access:

```text
/run/haproxy/admin.sock
```

Both containers see the same socket.

### Socket permissions

Our current socket is owned by:

```text
root:root
```

with permissions:

```text
srw-rw----
```

This means a non-root Spring Boot process cannot automatically access it.

For production, configure a dedicated shared group and grant that group access to the socket.

For example, the HAProxy socket configuration can specify an appropriate group:

```haproxy
stats socket /run/haproxy/admin.sock group <shared-group> mode 660 level admin
```

Configure the Spring Boot container to run with membership of the same numeric group ID.

Do not solve this by making the socket world-writable (`666`).

The exact UID and GID should be established from the actual container images and deployment environment.

## 5. Spring Boot implementation

Java provides native Unix domain socket support through:

- `SocketChannel`
- `StandardProtocolFamily.UNIX`
- `UnixDomainSocketAddress`

These APIs are available from Java 16 onwards, so they are suitable for a Java 21 Spring Boot application.

This means we do not need `socat` in the Spring Boot container.

`socat` was useful for our command-line testing, but the Java application can communicate directly with HAProxy.

### 5.1 Create a HAProxy Runtime Service

Create a Spring service responsible for connecting to HAProxy and sending commands.

Example:

```java
import org.springframework.stereotype.Service;

import java.io.IOException;
import java.net.StandardProtocolFamily;
import java.net.UnixDomainSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.SocketChannel;
import java.nio.charset.StandardCharsets;
import java.nio.file.Path;

@Service
public class HAProxyRuntimeService {

    private static final Path SOCKET_PATH =
            Path.of("/run/haproxy/admin.sock");

    public String execute(String command) throws IOException {

        UnixDomainSocketAddress address =
                UnixDomainSocketAddress.of(SOCKET_PATH);

        try (SocketChannel channel =
                     SocketChannel.open(StandardProtocolFamily.UNIX)) {

            channel.connect(address);

            ByteBuffer request = ByteBuffer.wrap(
                    (command + "\n").getBytes(StandardCharsets.UTF_8)
            );

            while (request.hasRemaining()) {
                channel.write(request);
            }

            channel.shutdownOutput();

            ByteBuffer response = ByteBuffer.allocate(4096);
            StringBuilder result = new StringBuilder();

            while (channel.read(response) != -1) {
                response.flip();

                result.append(
                        StandardCharsets.UTF_8.decode(response)
                );

                response.clear();
            }

            return result.toString();
        }
    }
}
```

### How this works

1. Spring Boot opens a connection to the Unix socket.
2. It sends the requested HAProxy Runtime API command.
3. It closes the output side of the connection to indicate that the command has been sent.
4. It reads the response from HAProxy.
5. It closes the socket connection.

The implementation uses one socket connection per command.

For the simple ACL operations in this design, that is a straightforward approach.

For production, also implement sensible connection timeouts, response-size limits and error handling.

## 6. Add and remove ACL entries

The application should expose business-level methods rather than allowing callers to send arbitrary HAProxy commands.

For example:

```java
@Service
public class HAProxyAclService {

    private final HAProxyRuntimeService runtimeService;

    public HAProxyAclService(
            HAProxyRuntimeService runtimeService) {
        this.runtimeService = runtimeService;
    }

    public void addAdmin(String email) throws IOException {

        validateEmail(email);

        String command =
                "add acl /usr/local/etc/haproxy/acl/admin.lst "
                + email;

        runtimeService.execute(command);
    }

    public void removeAdmin(String email) throws IOException {

        validateEmail(email);

        String command =
                "del acl /usr/local/etc/haproxy/acl/admin.lst "
                + email;

        runtimeService.execute(command);
    }

    private void validateEmail(String email) {

        if (email == null ||
                !email.matches(
                    "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$")) {
            throw new IllegalArgumentException(
                    "Invalid email address");
        }
    }
}
```

The validation is important because user input must never be allowed to introduce additional Runtime API commands.

The example deliberately exposes only two controlled operations.

Equivalent methods can be implemented for Operator and Viewer.

## 7. HAProxy Runtime API commands

The following commands are used by the application.

### Add an Admin

```text
add acl /usr/local/etc/haproxy/acl/admin.lst user@example.com
```

### Remove an Admin

```text
del acl /usr/local/etc/haproxy/acl/admin.lst user@example.com
```

### Add an Operator

```text
add acl /usr/local/etc/haproxy/acl/operator.lst user@example.com
```

### Remove an Operator

```text
del acl /usr/local/etc/haproxy/acl/operator.lst user@example.com
```

### Add a Viewer

```text
add acl /usr/local/etc/haproxy/acl/viewer.lst user@example.com
```

### Remove a Viewer

```text
del acl /usr/local/etc/haproxy/acl/viewer.lst user@example.com
```

### Inspect ACL entries

```text
show acl /usr/local/etc/haproxy/acl/admin.lst
```

The application can also use `show acl` to inspect available ACLs.

**Important:** The ACL file paths in these commands refer to paths inside the HAProxy container, not paths inside the Spring Boot container.

## 8. Suggested REST API design

The Spring Boot application can expose endpoints to manage user roles.

For example:

| HTTP method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/acl/admin` | Add an Admin |
| DELETE | `/api/acl/admin/{email}` | Remove an Admin |
| POST | `/api/acl/operator` | Add an Operator |
| DELETE | `/api/acl/operator/{email}` | Remove an Operator |
| POST | `/api/acl/viewer` | Add a Viewer |
| DELETE | `/api/acl/viewer/{email}` | Remove a Viewer |

Example request:

```http
POST /api/acl/admin
Content-Type: application/json
```

```json
{
  "email": "user@example.com"
}
```

The Spring Boot controller would:

1. Authenticate the caller.
2. Verify that the caller has permission to manage roles.
3. Validate the email address.
4. Call the appropriate ACL service method.
5. Execute the Runtime API command.
6. Verify the resulting ACL state.
7. Return an appropriate HTTP response.

Only authorised administrators should be able to invoke these endpoints.

## 9. Persistence and synchronisation

One important consideration is that HAProxy Runtime API changes are held in memory.

They do not automatically update the original ACL files.

For example, if Spring Boot executes:

```text
add acl /usr/local/etc/haproxy/acl/admin.lst user@example.com
```

The entry is added to HAProxy's live ACL, but `admin.lst` on disk remains unchanged.

If HAProxy restarts, the runtime-only entry will disappear.

### Recommended production approach

Maintain a persistent source of truth for user-role assignments.

This could be a database or the existing ACL files.

A recommended workflow is:

```text
Administrator updates role
          |
          v
Spring Boot validates request
          |
          v
Update persistent source of truth
          |
          v
Send Runtime API command
          |
          v
Verify live ACL
          |
          v
Return success
```

On HAProxy startup or recovery, the application should ensure the live ACL matches the persistent source of truth.

This prevents the live ACL from becoming inconsistent with the stored user-role assignments.

Also consider duplicate additions, users already assigned to another role, and removal of users who do not exist.

## 10. Security considerations

The HAProxy Runtime API is highly privileged.

A process with access to an administrative socket can potentially execute commands beyond ACL management.

The following controls are recommended:

- Keep the socket on a private shared volume.
- Do not publish the socket through a host TCP port.
- Restrict socket access to the Spring Boot management process.
- Use a dedicated shared group and appropriate filesystem permissions.
- Authenticate and authorise all role-management requests.
- Validate all user input.
- Expose only approved ACL operations through Spring Boot.
- Log who changed a role, which user was affected and when.
- Handle socket connection failures and HAProxy restarts.
- Never expose arbitrary Runtime API command execution to external API callers.

## 11. Deployment considerations

The proposed Docker shared-volume approach works when HAProxy and Spring Boot containers run on the same Docker host.

Other deployment environments require a different approach:

| Deployment | Socket-sharing approach |
|---|---|
| Docker Compose, same host | Shared named volume |
| Kubernetes, same Pod | Shared `emptyDir` volume |
| Kubernetes, separate Pods | Unix socket sharing requires additional design; consider a secured network management interface |
| Separate physical servers | Unix socket cannot be directly shared; use a secured network-based management design |

For production RHEL deployments, the socket directory, ownership, group permissions and SELinux policy must also be considered.

## 12. Final architecture

The intended design is:

- Spring Boot is responsible for user and role management.
- HAProxy remains responsible for enforcing access through its ACLs.
- Spring Boot communicates with HAProxy through the Unix domain socket.
- Java handles socket communication directly.
- Persistent role assignments are maintained independently of HAProxy's in-memory state.
- Runtime API commands apply changes immediately without reloading HAProxy.

**Expected outcome:** An administrator can add or remove a user from a role through the Spring Boot API, and HAProxy applies that access change immediately without restarting or reloading its configuration.