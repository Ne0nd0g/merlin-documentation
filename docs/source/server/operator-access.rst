Scoped operator access and local MCP
====================================

The existing Merlin operator password continues to authorize every gRPC operation and
returns the full legacy responses. Use it for normal CLI work. An operator can issue
an expiring automation token for another program, including Codex. Each token has
named grants and optional callback and listener UUID limits. Tokens cannot issue,
list, or revoke other tokens.

Issue and revoke tokens
-----------------------

Start the server with its normal TLS gRPC address. ``-mcp-addr 127.0.0.1:50662``
enables a separate, loopback-only Streamable HTTP endpoint. MCP is off by default.
The endpoint is a local operator control endpoint, not an Agent listener. The
server rejects cross-origin browser requests and requires a bearer token on each
MCP request. Start Merlin from a private working directory and protect local
process access, because this first MCP endpoint uses HTTP on loopback.

In the password-authenticated CLI main menu, run:

.. code-block:: text

   tokens create codex-read callbacks.read,listeners.read,jobs.read,job_results.read,transfers.read,modules.read --days 30 --callbacks CALLBACK_UUID --listeners LISTENER_UUID
   tokens list
   tokens revoke TOKEN_UUID

The callback and listener filters are optional. ``--days`` defaults to 30 and
accepts 1 through 365. The server requires a token expiry between one hour and
one year. ``tokens create`` prints the secret once to the terminal; ``tokens
list`` shows only metadata. Record the secret in an approved secret manager or
transfer it directly to the program that needs it. Do not place it in shell
history, project files, CLI command arguments, screenshots, or logs. Rotate by
creating a replacement token, changing the automation's credential, then
revoking the old token. Revocation takes effect on new requests and checked
stream frames. Expired tokens are rejected.

The default token record path is ``data/operator-tokens.json`` under the
server's working directory. ``-token-store PATH`` changes it. The file contains
metadata and a verifier, never the original token secret. It is replaced
atomically with owner-only permissions. Merlin refuses malformed or
over-permissive existing records at startup. Protect the directory and back up
the file only under the same controls as server configuration.

Grants
------

.. list-table:: Initial automation grants
   :header-rows: 1

   * - Grant
     - Permits
   * - ``callbacks.read`` / ``callbacks.write`` / ``callbacks.remove``
     - Callback inventory and detail / notes and groups / callback removal.
   * - ``listeners.read`` / ``listeners.write``
     - Listener inventory, status and options / creation and management.
   * - ``listeners.secrets.read``
     - Credential-bearing listener options, together with ``listeners.read``.
   * - ``jobs.read`` / ``job_results.read``
     - Agent task metadata and status / correlated task result chunks.
   * - ``jobs.clear`` / ``jobs.clear.all``
     - Clear one callback's created jobs / clear all callbacks' created jobs.
   * - ``tasks.submit`` / ``tasks.arbitrary``
     - Bounded Agent commands / additional arbitrary or higher-risk commands.
   * - ``transfers.read`` / ``transfers.write``
     - File transfer status / upload, download and cancellation operations.
   * - ``modules.read`` / ``modules.run``
     - Module catalog / module execution. Execution also needs tasking grants.
   * - ``tunnels.read`` / ``tunnels.write``
     - SOCKS status / start and stop.

Grants do not imply one another. In particular, ``jobs.read`` and
``job_results.read`` never submit a task. A token without
``listeners.secrets.read`` receives listener options without PSK, JWT key,
password, token, secret, or private key fields. The password receives the
existing complete response. Callback and listener limits apply to global lists
and detail reads as well as writes. A guessed job ID from another callback is
reported as missing. Unclassified future RPCs and the shared ``Listen`` event
stream are denied to tokens.

A token with listener UUID limits cannot create listeners: creation assigns a new
identity outside its existing-listener list. It can still manage the permitted
existing listeners. Use the password or an authorized token without listener
UUID limits when creating a listener. Link and unlink operations require both
callback UUIDs to be permitted, including unlink commands sent through the
arbitrary-command RPCs.

Task results
------------

``jobs all`` in the password CLI lists retained tasks. ``jobs result JOB_UUID
[stdout|stderr|summary]`` reads one task's correlated result and displays it
without adding the retrieved body to the CLI message log. Direct gRPC uses
``ListJobs`` (stable pages of at most 100) and ``GetJobResult``; MCP uses
``list_jobs`` and ``get_job_result``. Output is separate from job metadata and
returned in chunks of at most 256 KiB. Follow ``next_offset`` until
``finished``. ``received_unix`` records verified Agent result receipt when
available. Result states are ``pending``, ``complete``, ``missing`` and
``unavailable``. An empty completed channel is still complete. Ordinary Agent
stdout and stderr are separate; Agent-info, SOCKS and transfer tasks expose a
typed or summary outcome where applicable. Reads never poll or queue an Agent
job. Invalid channels are rejected consistently for missing and forbidden job
IDs. Merlin accepts ordinary results only when the authenticated callback,
result callback ID, stored job owner, task token and task state agree; rejected
output is neither published nor written to callback logs, and does not complete
a task.

Merlin keeps jobs for the running server's lifetime. Verified output is spooled
in ``data/temp/job-results/`` with owner-only access and cleared on a clean
server start. The total cap is 1 GiB. When output cannot be stored, a result
returns ``unavailable`` with a reason rather than silently truncating data.
Transfer file bytes remain in their separate transfer storage.

Connect Codex locally
---------------------

Give Codex a token with only the read grants needed. Set
``MERLIN_AUTOMATION_TOKEN`` in the environment of the Codex process using your
secret manager or another private environment injection method. Configure the
local endpoint without writing the token value into Codex configuration:

.. code-block:: text

   codex mcp add merlin --url http://127.0.0.1:50662 --bearer-token-env-var MERLIN_AUTOMATION_TOKEN

The first MCP catalog contains read tools for callbacks, listeners, jobs,
job results, transfers and modules according to the token's grants. The
catalog and each call are checked again when used. MCP does not expose Agent
tasking, writes or token management. Direct gRPC automation may use granted
write operations; it connects to Merlin's existing TLS gRPC endpoint.
