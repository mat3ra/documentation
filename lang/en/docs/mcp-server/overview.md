# Model Context Protocol Server

The Model Context Protocol (MCP)[^1] is an open standard that lets Artificial Intelligence (AI) assistants call external tools. The Mat3ra MCP server exposes the platform through this standard, so that an assistant such as Claude Code, Cursor or Visual Studio Code can find a material, set up a simulation job, submit it and read its results on behalf of the user.

The server is hosted by Mat3ra at the address below. No installation is required: an MCP client and a Mat3ra account are sufficient.

```text
https://mcp.mat3ra.com/mcp
```

For Claude Code and the Claude desktop application, a [plugin](#31-claude-plugin) runs the same server on the user's computer and signs in from the chat.

## 1. Capabilities

The tools below are available at the time of writing. The server itself is the authority on the current list, which every MCP client retrieves when it connects.

| Tool | Description | Sign-in |
| --- | --- | --- |
| `get_material` | Returns a material from [Standata](https://github.com/Exabyte-io/standata)[^2] by name, formula or identifier, for example `nickel` or `GaAs`. | Not required |
| `get_workflows` | Lists the Standata workflows that match a query, for example `total_energy` for the `espresso` application. | Not required |
| `save_material` | Saves a Standata material to the account, or reuses an identical one that is already there. | Required |
| `create_job` | Creates a job from saved materials and a workflow, with the cluster, queue and number of processors. | Required |
| `submit_job` | Submits a job to its cluster queue. | Required |
| `job_status` | Returns the status of a job and its compute errors, if any. | Required |
| `get_property` | Returns a stored property of a finished job, for example `total_energy`. | Required |

Jobs created through the server are regular [jobs]({{ reference_url }}/jobs/overview/) of the account: they appear in the web interface, and they are charged in the same way as jobs created there.


## 2. Authentication

The server holds no login of its own. Each request carries the credentials of its caller, the server passes them to the platform for the duration of that request, and stores nothing. Two forms of credentials are accepted.

### 2.1. API token

An API token is generated under [Account Preferences]({{ interface_url }}/accounts/ui/preferences/api/). It consists of an account identifier and a token, the same pair that the [REST API](../rest-api/authentication.md) uses, sent as two request headers:

```text
X-Account-Id: ACCOUNT_ID
X-Auth-Token: AUTH_TOKEN
```

This form is recommended for an MCP client that is configured once and used over time, because an API token stays valid until it is deleted.

### 2.2. Access token

The access token of a browser sign-in, as used by the [API client](../rest-api/api-client.md) and the [API examples](../rest-api/api-examples.md), is accepted in the `Authorization` header:

```text
Authorization: Bearer ACCESS_TOKEN
```

An access token expires, and the server does not renew it. When both forms are present in a request, the access token is used.

!!!warning "Clients without custom headers"
    A client that cannot send custom request headers cannot sign in. This currently applies to connectors added in the Claude web application. Such a client can still call the tools that require no sign-in.


## 3. Connect a client

The plugin in section 3.1 runs the server on the user's computer and needs neither custom headers nor an API token. Sections 3.2–3.5 connect to the hosted server, which accepts any MCP client that supports the HTTP transport and custom request headers; in their examples, `ACCOUNT_ID` and `AUTH_TOKEN` stand for the two values of an [API token](#21-api-token).

### 3.1. Claude plugin

The Mat3ra plugin is published in the mcp-server repository[^3]. It runs the server on the user's computer with `uvx --from mat3ra-mcp-server@latest python -m mat3ra.mcp_server`, so each start uses the latest release. The plugin requires the [uv](https://docs.astral.sh/uv/getting-started/installation/) package manager on the computer.

In Claude Code, the plugin is installed with two commands:

```bash
claude plugin marketplace add mat3ra/mcp-server
claude plugin install mat3ra@mat3ra
```

In the Claude desktop application, the plugin is installed as follows.

1. Open *Plugins* in the sidebar, or *Customize* → *Plugins*.
2. Click **Add**, then **Add marketplace**.
3. Type `mat3ra/mcp-server` in the repository field, click **Use "mat3ra/mcp-server"**, then **Sync**.
4. Open the *Mat3ra* plugin and click **Add**.

The server runs only in a task started with a folder selected under *Project or folder*. A chat without a folder has no Mat3ra tools.

The plugin requires no API token. The user asks `Sign in to Mat3ra` in the chat, and the `login` tool opens the platform sign-in page in the browser. Once the user confirms, the sign-in is kept on the computer.

Before a job is submitted, the plugin asks the user to confirm with the message "Mat3ra: submitting starts a paid run.", because a submitted job is charged.

### 3.2. Claude Code

The server is added with one command:

```bash
claude mcp add --transport http mat3ra https://mcp.mat3ra.com/mcp \
    --header "X-Account-Id: ACCOUNT_ID" \
    --header "X-Auth-Token: AUTH_TOKEN"
```

Alternatively, the server is declared in the `.mcp.json` file of a project. The values are read from environment variables, so that the file can be shared without the token:

```json
{
    "mcpServers": {
        "mat3ra": {
            "type": "http",
            "url": "https://mcp.mat3ra.com/mcp",
            "headers": {
                "X-Account-Id": "${MAT3RA_ACCOUNT_ID}",
                "X-Auth-Token": "${MAT3RA_AUTH_TOKEN}"
            }
        }
    }
}
```

### 3.3. Cursor

The server is declared in `~/.cursor/mcp.json`, or in `.cursor/mcp.json` inside a project:

```json
{
    "mcpServers": {
        "mat3ra": {
            "url": "https://mcp.mat3ra.com/mcp",
            "headers": {
                "X-Account-Id": "ACCOUNT_ID",
                "X-Auth-Token": "AUTH_TOKEN"
            }
        }
    }
}
```

### 3.4. Visual Studio Code

The server is declared in `.vscode/mcp.json` inside a workspace:

```json
{
    "servers": {
        "mat3ra": {
            "type": "http",
            "url": "https://mcp.mat3ra.com/mcp",
            "headers": {
                "X-Account-Id": "ACCOUNT_ID",
                "X-Auth-Token": "AUTH_TOKEN"
            }
        }
    }
}
```

### 3.5. Without a client

Each tool call is one HTTP request, so the server can be called from a command line terminal. The first command lists the tools, and the second one calls `job_status` for a job:

```bash
curl -s https://mcp.mat3ra.com/mcp \
    -H "Content-Type: application/json" \
    -H "Accept: application/json" \
    -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```bash
curl -s https://mcp.mat3ra.com/mcp \
    -H "Content-Type: application/json" \
    -H "Accept: application/json" \
    -H "X-Account-Id: ACCOUNT_ID" \
    -H "X-Auth-Token: AUTH_TOKEN" \
    -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"job_status","arguments":{"job_id":"JOB_ID"}}}'
```

The same lines, with the order in which the tools are called, are available as plain text at `https://mcp.mat3ra.com/llms.txt`.


## 4. Example

With the server connected, a calculation is requested in plain language, for example:

```text
Run a total energy calculation for silicon with Quantum ESPRESSO on Mat3ra and report the result.
```

The assistant then calls the tools in the following order.

1. `save_material` with the query `silicon` saves the Standata silicon structure to the account and returns its identifier.
2. `get_workflows` with the query `total_energy` and the application `espresso` returns the workflow name, `Total Energy`.
3. `create_job` creates the job from the material and the workflow, and returns the job identifier and the address of its page in the web interface.
4. `submit_job` submits the job to the queue.
5. `job_status` reports the status until it is `finished`.
6. `get_property` with the property `total_energy` returns the value and its units.

The assistant is instructed to show the job settings and the page address before it submits the job, so that the user can review them first.


## 5. Troubleshooting

The messages below are returned by a tool call when the credentials are missing or not accepted.

| Message | Cause |
| --- | --- |
| "Set the X-Account-Id and X-Auth-Token headers, or an Authorization: Bearer header" | The request carries no credentials, or only one of the two API token headers. |
| "Error 401: You must be logged in to do this." | The API token was deleted, the account identifier does not belong to the token, or the access token expired. |

The first call after a period without requests can take several seconds, because the server is started on demand.

## Links

[^1]: [Model Context Protocol, Website](https://modelcontextprotocol.io)

[^2]: [Standata repository, Github](https://github.com/Exabyte-io/standata)

[^3]: [Mat3ra MCP server repository, Github](https://github.com/mat3ra/mcp-server)

///FOOTNOTES GO HERE///
