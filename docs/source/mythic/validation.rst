Validation and limitations
==========================

Validation completed on 2026-12-31 with released Merlin Agent **v2.6.0** and
Server libraries **v2.3.0**, without local dependency replacements.

* Mythic **3.4.36**, image tag ``v3.4.0.62``, SDK ``v1.6.4``: **10/10** declared
  native cases passed.
* Mythic **v4.0.0rc10**, SDK ``v1.7.0-rc5``: **10/10** declared native cases passed.

Each case executed a released standalone Agent on **Linux ARM64**, required
registration and accurate callback metadata, and verified a completed successful
``pwd`` response correlated to that callback/task and the exact expected directory.
Every case also passed an ordinary Mythic HTTP payload build/callback/``pwd``
control. Native association payloads were built but were not executed.

.. list-table:: Ten live cases on each backend
   :header-rows: 1
   :class: mythic-table
   :widths: 20 40 40

   * - Transport
     - ``opaque`` chain
     - ``none`` chain
   * - ``http``
     - ``jwe,gob-base``
     - ``aes,gob-base``
   * - ``https``
     - ``rc4,gob-base``
     - ``xor,gob-base``
   * - ``h2``
     - ``base64-byte,gob-base``
     - ``base64-string,gob-base``
   * - ``h2c``
     - ``hex-byte,gob-base``
     - ``hex-string,gob-base``
   * - ``http3``
     - ``gob-string,gob-base``
     - ``gob-base``

This is **20 declared live cases total**, covering each transport with both
authentication modes and all ten chains across the cases. It is not a live
test of every transport/authentication/transform combination.

The separate **100/100 offline matrix** covers five transports × two
authentication modes × ten chains using released native code and a Mythic
protocol fixture. Both SDK builds and a standalone process smoke check also
passed. File and SOCKS mappings have protocol-fixture coverage only.

Limits
------

* Exact tested backends only; final Mythic v4 and every patch version are not
  established by this result.
* Windows runtime, execution of Mythic-built native artifacts, restart recovery
  and live file-transfer/SOCKS behavior remain unverified.
* Peer-to-peer delegates, including TCP/UDP/SMB bind or reverse communication,
  are outside this integration and are rejected.
* TLS used ephemeral local certificates. Production certificate provisioning,
  validation and proxy arrangements need their own verification. HTTP/3 needs
  UDP reachability.
* Callback, authentication and SOCKS state are held in memory. Native requests
  are limited to 8 MiB and backend responses to 16 MiB. A timeout after Mythic
  accepts a response can leave delivery uncertain.
* The stale profile running-state issue described in :doc:`troubleshooting`
  remains unresolved upstream.

The native C2 repository's ``VALIDATION.md`` records the same public coverage
and boundaries. These checks support the unpublished development integration;
they do not constitute image publication or a general compatibility guarantee.

The December 2026 live results used the development profile name
``merlin_native``. The profile is now named ``merlin_c2``; the rename and
configuration-editor checks are separate from those historical live cases.
