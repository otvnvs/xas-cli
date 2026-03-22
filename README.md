# xas

A command-line client for the Mendix `/xas/` runtime endpoint.

The Mendix browser client communicates with the runtime entirely over `/xas/` — session management, authentication, object CRUD, XPath queries, association traversal, and microflow execution. `xas-cli` exposes all of that from the terminal.

---

## Requirements

- `bash`
- `curl`
- `jq`
- `awk` (standard, no gawk extensions needed)

---

## Installation

```bash
chmod +x xas
sudo mv xas /usr/local/bin/
```

---

## Configuration

State is stored in two files in your home directory:

| File | Contents |
|---|---|
| `~/.mxcli.json` | Target host, username, password, active session cookie path and CSRF token |
| `~/.mxcli.session.json` | Full session data cached at login — used by schema commands without network calls |

---

## Quickstart

```bash
xas target http://localhost:8080 MxAdmin secret
xas login
xas modules
xas entities Main
xas describe Main.Customer
xas query "//Main.Customer"
xas logout
```

Or drop into the interactive REPL:

```bash
xas repl
```

---

## Commands

### Session

```
xas target <host> <user> <password>
```
Set the server URL and credentials. Clears any existing session.

```
xas login
```
Authenticate and cache the session. The full session response (including domain model metadata) is written to `~/.mxcli.session.json` for use by schema commands.

```
xas logout
```
End the session and clear the cache files.

```
xas status
```
Show the current target, login state, and user roles.

---

### Schema

These commands read from the local session cache — no network calls required.

```
xas modules
```
List all modules in the app.

```
xas entities [module]
```
List all entities, optionally filtered to a single module.

```
xas describe <Module.Entity>
```
Show full entity detail: attributes with types, readonly flags, default values, associations with target entity and cardinality, and the inheritance chain.

```
xas enums [Module.EnumName]
```
List all enumeration names, or show the values of a specific enumeration.

```
xas roles
```
List the user roles available in the current session.

```
xas users
```
List demo users and their roles. Only populated when the app is running in development mode.

---

### Objects

```
xas create <Module.Entity> [key=value ...]
```
Instantiate and commit a new object in one step. Attribute values are passed as `key=value` pairs.

```bash
xas create Main.Customer Name=Acme Status=Active
```

```
xas get <guid>
```
Retrieve a single object by its guid.

```
xas set <guid> <Module.Entity> key=value [key=value ...]
```
Update attributes on an existing object. Fetches the current hash automatically.

```bash
xas set 281474976710657 Main.Customer Status=Inactive
```

```
xas delete <guid> [guid ...]
```
Delete one or more objects by guid.

```
xas drop <Module.Entity> [--yes]
```
Delete **all** objects of an entity type. Paginates through the full result set automatically. Prompts for confirmation unless `--yes` is passed.

```bash
xas drop Main.Customer          # prompts: Delete 47 object(s) of type Main.Customer? [y/N]
xas drop Main.Customer --yes    # no prompt
```

---

### Query

```
xas query <xpath> [offset] [amount]
```
Retrieve objects by XPath. Defaults to offset `0`, page size `50`.

```bash
xas query "//Main.Customer[Status = 'Active']"
xas query "//Main.Customer" 100 50
```

```
xas path <guid> <Module.Association> <Module.TargetEntity> [forward|reverse]
```
Traverse an association from a known object. Direction defaults to `forward`.

```bash
xas path 281474976710657 Main.Customer_Address Main.Address forward
xas path 281474976710657 Main.Customer_Address Main.Customer reverse
```

`forward` — from the owner of the association to the target.  
`reverse` — from the target back to the owner.

```
xas run <Module.Microflow> [guid]
```
Execute a microflow. If a guid is supplied it is passed as the context object — the entity type and hash are fetched automatically.

```bash
xas run Main.ProcessNewOrders
xas run Main.SendWelcomeEmail 281474976710657
```

---

### REPL

```
xas repl
```

Starts an interactive session with tab completion and in-memory history.

```
mx> _
```

Tab completion covers:

| Context | Completes |
|---|---|
| First word | All command names |
| `describe`, `create` | Entity names from session cache |
| `set <guid>` | Entity names |
| `entities` | Module names |
| `enums` | Enumeration names |
| `query` | `//Module.Entity` XPath skeletons |
| `path ... ... ...` | `forward` / `reverse` |

Type `help` for the command reference, `exit` or Ctrl-D to quit.

---

## Output Format

Single object commands (`get`, `create`, `set`) render as a vertical key/value table:

```
guid        281474976710657
objectType  Main.Customer
Name        Acme
Status      Active
```

Query commands (`query`, `path`) render as an aligned table:

```
guid               objectType      Name   Status
281474976710657    Main.Customer   Acme   Active
281474976710658    Main.Customer   Globex Inactive

2 row(s)
```

---

## The Hash Contract

The Mendix runtime signs every object with a SHA-256 HMAC when it is instantiated. When committing changes, the object must be echoed back with its original hash and empty attributes — changed values go in a separate `changes` map. `xas` handles this automatically; you never interact with hashes directly.

---

## Notes

- The `/xas/` endpoint is not officially documented as a public API and may change across major Mendix versions. It has been stable across several major releases.
- Access rules are enforced server-side. If a query returns fewer results than expected, check module roles and entity access settings in Mendix Studio Pro.
- Each session consumes a runtime licence slot. For bulk operations, reuse a single session rather than logging in per operation.
- For anything you intend to expose externally or maintain long-term, prefer Mendix's published REST or OData endpoints over `/xas/`.
