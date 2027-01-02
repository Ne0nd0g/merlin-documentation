Validation and limitations
==========================

The default Mythic-built native workflow was validated on **2027-01-02 UTC**
with released Merlin Agent **v2.6.0** and Server libraries **v2.3.0**, without
local dependency replacements. The v4 candidate checkout is ``v4.0.0rc10``;
its server reports **4.0.16**.

* Mythic **3.4.36**, image tag ``v3.4.0.62``, SDK ``v1.6.4``: **10/10** declared
  generated native artifact cases passed.
* Mythic **v4.0.0rc10**, SDK ``v1.7.0-rc5``: **10/10** passed.

Each case started ``merlin_c2`` without a listener UUID, built and downloaded a
native payload, and executed that exact Mythic-generated artifact on **Linux
ARM64**. Its file hash matched Mythic's record. Independent payload, callback,
task and response evidence required the correct association, exact PID and
normalized host/user/OS/architecture, and a completed successful ``pwd`` with the
exact directory. Every case also passed an ordinary Mythic HTTP payload control.
Agents used verbose/debug diagnostics and future UTC kill dates.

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

This is **20 declared live cases total**, ten on each backend, covering every
transport with both authentication modes and all ten chains across the cases.
It is not a live test of every possible combination. Response diagnostics
confirmed the intended HTTP/1.1, HTTP/2 or HTTP/3 protocol.

Additional live controls
------------------------

Four scenarios passed on each backend:

* Two Mythic-built payloads ran concurrently on one listener with their own
  payload records, callbacks, PIDs, tasks and distinct working directories.
  Exact directory checks reject swapped results as well as incorrect IDs.
* Two simultaneous listeners used different chains: HTTP/OPAQUE/JWE and
  h2c/none/hex-string, both ending in ``gob-base``.
* A released standalone Agent used an explicit ``payload_uuid`` fallback and
  completed ``pwd``. Its association artifact was built but not run; this separate
  control is not counted among generated-artifact cases.
* A standalone Agent without an association received HTTP 428 and created no
  callback, while a Mythic-built agent on that listener registered and completed
  its own task.

The separate **100/100 offline combinations** cover five transports × two
authentication modes × ten chains using released native code and a Mythic
protocol fixture. Both SDK builds and actual-wrapper process fixtures pass.
Missing, malformed, duplicate, nil, unknown and changed association controls
remain separate from the live transport matrix. File/SOCKS mappings have
protocol-fixture coverage only.

Historical standalone result
----------------------------

The 2026-12-31 result separately passed the same twenty transport cases with
released standalone Agents. Native association artifacts were built but not
executed then. Those reports and verdicts remain historical; the new evidence
does not reinterpret them. The old profile identifier was ``merlin_native``;
current validation uses ``merlin_c2``.

Limits
------

* Exact tested backends only; final Mythic v4 and every patch version are not
  established by a release-candidate result.
* Windows runtime, restart continuity and live file-transfer/SOCKS behavior
  remain unverified for the native integration.
* P2P delegates, including TCP/UDP/SMB bind or reverse communication, remain
  outside scope and are rejected.
* TLS used ephemeral local certificates. Production certificate provisioning,
  validation and proxy arrangements need their own verification. HTTP/3 needs
  UDP reachability; the other four transports use TCP.
* Callback, authentication and SOCKS state are in memory. Native requests are
  limited to 8 MiB and backend responses to 16 MiB. A timeout after Mythic accepts
  a response can leave delivery uncertain.
* The stale profile running-state issue in :doc:`troubleshooting` remains
  unresolved upstream.

The native C2 repository's ``VALIDATION.md`` records the same coverage. These
checks support an unpublished development integration. Signing, publication,
registry installation and published-artifact verification are separate steps.
