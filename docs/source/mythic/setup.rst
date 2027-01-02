Installation and configuration
==============================

Version selection
-----------------

.. list-table:: Verified development sources
   :header-rows: 1
   :class: mythic-table
   :widths: 30 30 40

   * - Mythic backend
     - Native C2 build
     - Merlin payload-type source
   * - 3.4.36 (image tag ``v3.4.0.62``)
     - ``MYTHIC_MAJOR=3``; SDK ``v1.6.4``
     - The 3.x native integration, based on the ``dev`` line, using SDK ``v1.6.4``.
   * - ``v4.0.0rc10``
     - ``MYTHIC_MAJOR=4``; SDK ``v1.7.0-rc5``
     - The native integration based on ``Mythic-v4.0.0``, using SDK ``v1.7.0-rc5``.

Do not mix the SDK builds. The source branch name ``Mythic-v4.0.0`` does not
change the tested backend's release-candidate status.

Local development installation
------------------------------

These steps require access to the verified unpublished source checkouts. They
are not registry installation instructions. Use an isolated Mythic deployment
you own: Mythic installation can start services and update documentation.

1. Export clean copies of the native C2 and matching payload-type source trees
   to staging directories. Keep both repositories' root ``config.json`` and
   documentation directories; installing only the Docker build contexts omits
   the bundled documentation.
2. In the staged 3.x payload manifest, remove ``remote_images`` when testing
   unpublished native sources. Its released ordinary HTTP image must not
   override the local source. The v4 manifest already omits ``remote_images``.
   Ensure the deployment uses local build contexts for both services, including
   any existing ``merlin_use_build_context`` or
   ``merlin_c2_use_build_context`` setting.
3. The C2 Dockerfile defaults to major 3. For a local v4 installation, set the
   staged ``C2_Profiles/merlin_c2/Dockerfile`` default
   ``ARG MYTHIC_MAJOR=4`` before Mythic builds it. The payload source must also
   be from the v4 integration; a C2 build argument does not switch the payload SDK.
4. Install each complete staged folder from the isolated Mythic checkout:

   .. code-block:: sh

      ./mythic-cli install folder /path/to/staged-native-c2
      ./mythic-cli install folder /path/to/staged-merlin-payload

5. Check that both services registered and that the installed documentation
   contains the native profile and Merlin payload pages. The internal native
   server cannot start until a listener has its real payload UUID and settings.

For an explicit local C2 image build from the native repository root:

.. code-block:: sh

   docker build --build-arg MYTHIC_MAJOR=3 -t merlin-c2:mythic3-local C2_Profiles/merlin_c2
   docker build --build-arg MYTHIC_MAJOR=4 -t merlin-c2:mythic4-local C2_Profiles/merlin_c2

These are local example tags, not published images. The payload image builds
from ``Payload_Type/merlin`` in its matching source tree. Building images alone
does not install Mythic metadata or documentation. The selected repository
destination is ``MythicC2Profiles/merlin``; publication is pending. Published
image names/tags/platforms and final v4 publication remain release decisions.

Configure the native listener
-----------------------------

Edit the installed C2 service's ``merlin_c2/config.json`` before starting
its internal server. The root ``backend`` is the reachable Mythic HTTP(S)
``/agent_message`` URL. It is a separate connection from the agent-facing
listener. The ``instances`` array contains one or more listeners:

.. list-table:: Matching settings
   :header-rows: 1
   :class: mythic-table
   :widths: 25 35 40

   * - Listener field
     - Mythic payload field
     - Meaning
   * - ``protocol``
     - ``protocol``
     - Exact native transport from the table below.
   * - ``address``
     - ``callback_host``, ``callback_port``
     - Bind host:port versus agent-reachable scheme/host and separate port. The build check currently requires the listener port to equal ``callback_port``.
   * - ``paths``
     - ``post_uri``
     - Exact paths with a leading slash in the listener; payload URI without the leading slash. Empty URI means ``/``.
   * - ``psk``
     - ``native_psk``
     - The same privately supplied native secret; separate from ordinary HTTP's ``AESPSK``.
   * - ``authenticator``
     - ``authenticator``
     - ``opaque`` or ``none``, identical on both sides.
   * - ``transforms``
     - ``transforms``
     - Identical ordered comma-separated chain ending in ``gob-base``.
   * - ``payload_uuid``
     - UUID of the completed native payload record
     - Associates initially unknown native agents with that record.
   * - ``cert_file``, ``key_file``
     - Listener-side TLS files
     - Required for ``https``, ``h2`` and ``http3``; paths are relative to the internal server working directory.

``callback_host`` contains only scheme and host, for example
``https://listener.example``. Put the port in ``callback_port`` and the path in
``post_uri``. Do not embed a port, path, credentials or query in ``callback_host``.
Use distinct bind addresses for separate listeners on the same network protocol.
The current build check does not establish support for a different external
port translated to an internal listener port.

.. list-table:: Native transports
   :header-rows: 1
   :class: mythic-table
   :widths: 20 20 20 40

   * - Protocol
     - URL scheme
     - Exposure
     - TLS
   * - ``http``
     - ``http``
     - TCP
     - None; HTTP/1.1.
   * - ``https``
     - ``https``
     - TCP
     - Certificate and key; HTTP/1.1.
   * - ``h2``
     - ``https``
     - TCP
     - Certificate and key; the listener also accepts HTTP/1.1, so verify the negotiated response protocol.
   * - ``h2c``
     - ``http``
     - TCP
     - Cleartext HTTP/2.
   * - ``http3``
     - ``https``
     - UDP
     - Certificate and key; QUIC. A TCP-only mapping or ordinary HTTP proxy is insufficient.

Expose the selected port on the correct network protocol and make TLS files
readable by the C2 service. Local certificate tests do not establish production
certificate validation or proxy compatibility. For Mythic-built native payloads,
HTTP/2 and HTTP/3 require the ``go`` HTTP client.

``opaque`` with ``jwe,gob-base`` is the ordinary native configuration. Other
supported chains and their evidence are listed in :doc:`validation`. ``none``
does not make PSK matching optional; a transform's encoding is not a claim of
confidentiality. Keep native secrets out of source control, shared diagnostics
and command history.

Associate the payload and run the intended agent
------------------------------------------------

1. Configure the listener settings. ``payload_uuid`` may be empty while
   creating the first payload record; the build check permits this bootstrap.
2. In Mythic, build a Merlin payload using ``merlin_c2`` with matching
   settings. Enable the ``verbose`` and ``debug`` build options when diagnosing
   that artifact. Choose a future UTC kill date.
3. Copy the completed payload record's UUID into the listener. A missing, nil
   or invalid UUID prevents the native server from starting.
4. Start the native profile's internal server using Mythic's normal controls.
5. For a standalone Agent, set its existing ``-proto``, ``-url``, ``-auth``,
   ``-transforms`` and ``-psk`` settings to match. ``-url`` is the full reachable
   URL, including port and path. Use ``-v`` and ``-debug`` and a future Unix-epoch
   ``-killdate`` for a bounded diagnostic run. Supply secrets through a private
   launch mechanism; the released Agent supports arguments on standard input
   when it is started with no command-line arguments.
6. Verify the callback and a benign ``pwd`` task in Mythic. Match callback ID,
   task ID, successful completion and the expected directory; see
   :doc:`troubleshooting`.

Executing a Mythic-built native artifact instead is a separate path. Its build
support does not extend the recorded standalone live coverage to that artifact
or to Windows. For ordinary HTTP payloads, retain the separate ``http`` profile
and its own configuration; these native settings do not replace it.
