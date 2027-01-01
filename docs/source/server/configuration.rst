Server Configuration File
=========================

Start the Merlin server with ``-config /path/to/server.json`` to load a local JSON configuration file. If the file does not exist, Merlin creates it with the effective launch settings before serving CLI connections. Without ``-config``, Merlin keeps its usual in-memory listener behavior and writes no configuration file.

Keep this file outside source control. It contains the RPC password, listener PSKs, and HTTP JWT keys. For a local checkout, ``data/config/server.json`` is ignored by Git.

Format
------

The top-level object has exactly three keys: ``version`` (currently ``1``), ``server``, and ``listeners``. Each listener entry has ``options`` (string keys and values) and ``running`` (a boolean). Unknown or duplicate keys, unsupported versions, invalid values, duplicate listener IDs, and options for the wrong protocol cause startup to fail with a field path. A future version can add validated sections; Merlin does not silently ignore unfamiliar settings.

The ``server`` object accepts these launch settings:

.. list-table:: Server settings
   :header-rows: 1

   * - Key
     - Meaning
   * - ``addr``
     - Address for TLS gRPC CLI connections.
   * - ``password``
     - Password for CLI RPC authentication.
   * - ``secure``
     - Require CLI client certificates.
   * - ``tlsKey``
     - CLI gRPC TLS private key file path.
   * - ``tlsCert``
     - CLI gRPC TLS certificate file path.
   * - ``tlsCA``
     - CA file path for CLI client certificate verification.
   * - ``debug``
     - Enable debug logging.
   * - ``trace``
     - Enable trace logging.
   * - ``extra``
     - Enable extra debug logging.
   * - ``fileTransferChunkSize``
     - Default raw bytes per file chunk: 524288; allowed range 1024–1048576.
   * - ``dotnetBin``
     - SharpGen dotnet executable path; set only at launch, never by RPC.

Omitted server keys use the normal flag defaults. Explicit launch flags override file values for that run. The next successful automatic save records the effective values. ``-config`` selects the file and ``-version`` prints a version; neither is a saved server setting.

Automation tokens use a separate ``-token-store`` file, and the optional
loopback MCP endpoint uses ``-mcp-addr``. Neither is a key in this configuration
document. Keep the token store private and outside source control. See
:doc:`operator-access` for issuance, revocation and result retention.

Each listener ``options`` map uses the same names as :doc:`the listener reference </cli/listeners>`. ``Protocol`` is required and is one of ``HTTP``, ``HTTPS``, ``H2C``, ``HTTP2``, ``HTTP3``, ``SMB``, ``TCP``, or ``UDP``. Common keys are ``ID``, ``Protocol``, ``Name``, ``Description``, ``Authenticator``, ``PSK``, and ``Transforms``. ``ID`` is a UUID and may be omitted for a new definition. ``Transforms`` is an ordered, comma-separated list.

HTTP, HTTPS, H2C, HTTP2, and HTTP3 also accept ``Interface``, ``Port``, ``JWTKey``, ``JWTLeeway``, and ``URLS``. HTTPS, HTTP2, and HTTP3 additionally accept ``X509Cert`` and ``X509Key`` paths. SMB accepts ``Pipe``. TCP and UDP accept ``Interface`` and ``Port``. Omitted listener options are filled from the same defaults shown by the CLI. Merlin saves the effective options, including generated IDs and JWT keys, before a restored listener begins serving agents. Certificate paths are saved; certificate bytes generated only in memory are not.

Saving and restoring
--------------------

With ``-config`` enabled, successful listener creation, option edits, starts, stops, and deletion update the file before the RPC reports success. A rejected option or listener startup failure leaves the previous file intact. Merlin writes a restricted temporary file in the same directory, syncs it, replaces the target, and syncs the directory where supported. An unchanged restart leaves the file untouched.

On restart, Merlin restores each listener's ID, effective options, and saved running or stopped state. Running HTTP-family listeners bind again and serve agent traffic on their saved routes. SMB, TCP, and UDP listeners retain their IDs and state but do not open server sockets. Agent sessions and jobs are not persisted by this file.

File protection and errors
--------------------------

New configuration files are owner-only (mode ``0600`` on POSIX). Merlin refuses existing files with group or other permissions and refuses symlink targets. Place the file in a directory writable by the Merlin process. A save failure is reported to the operator; Merlin attempts to restore the previous live listener state. If rollback fails, or replacement occurred but directory sync failed, the error explicitly reports partial application or uncertain durability. Inspect the live listener list and the file before retrying. Manual file edits take effect on the next server start; there is no live reload.

Agent message limits and recovery
---------------------------------

Raw Agent HTTP request bodies are limited to **64 MiB**, including encoding and
encryption overhead, whether their length is declared or unknown. Oversized
messages are rejected as a whole, not truncated. Ordinary multi-megabyte output
remains supported; use bounded file transfers for large files. The stricter
file-envelope and retained-buffer limits remain unchanged. At most four legacy
request decoders that cannot use the file-envelope reservation budget run at
once; further requests receive busy backpressure and retry through the normal
Agent schedule.

Callback padding must be between **0 and 1048576 bytes (1 MiB)**. The server
rejects larger or negative values in reported Agent information and operator
padding commands rather than clamping them. Invalid padding metadata leaves the
previous Agent information intact. Keep Agent launch/build padding within this
range; the default remains 4096 bytes.

Malformed traffic never clears an established callback's authentication or
replaces its listener association. A callback with genuinely stale enrollment
requires an explicit recovery decision: in the password-authenticated CLI main
menu, use ``remove CALLBACK_UUID`` to remove the stale server record before
allowing that callback to enroll again. This removes its recorded callback
metadata; verify the identity and preserve needed notes first. Fresh enrollment
and authenticated messages continue normally. An empty peer-link refresh can
use an existing operator-approved or child-authenticated relationship, but cannot
claim a new child route by naming its UUID.

Examples
--------

This minimal file lets Merlin fill the remaining server and listener defaults, assign a listener ID, and save the effective result:

.. code-block:: json

   {
     "version": 1,
     "server": {
       "addr": "127.0.0.1:50051",
       "password": "replace-with-a-private-password"
     },
     "listeners": [
       {
         "options": {
           "Protocol": "HTTP",
           "Name": "Operations",
           "Interface": "127.0.0.1",
           "Port": "8080",
           "URLS": "/one,/two",
           "PSK": "replace-with-a-private-psk"
         },
         "running": true
       }
     ]
   }

.. code-block:: text

   mkdir -p data/config && chmod 700 data/config
   ./merlinServer -config data/config/server.json
   ./merlinServer -config data/config/server.json -addr 127.0.0.1:50651

File transfers use ``-file-transfer-chunk-size`` as the explicit launch override.
Omitted ``fileTransferChunkSize`` uses 524288. Transfer state is not saved in this
configuration file. See :doc:`/cli/file-transfers` for command overrides and
staging/storage requirements.
