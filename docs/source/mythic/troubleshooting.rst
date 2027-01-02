Troubleshooting
===============

No callback or immediate exit
-----------------------------

Check the process exit state and expiration first. The Mythic builder converts
its ``YYYY-MM-DD`` kill date to **00:00:00 UTC at the start of that date**.
Selecting today's local date may therefore produce an already expired payload.
The standalone Agent's ``-killdate`` is a Unix-epoch timestamp. Calculate it from
UTC and confirm it is still in the future immediately before launch. An expired
agent can exit before any callback, even when the listener is healthy.

Enable ``verbose`` and ``debug`` in the payload build, or ``-v -debug`` for a
standalone Agent. Keep a bounded, secret-safe diagnostic record: UTC start/end,
HTTP status codes, actual response protocol and process exit state. Raw debug
output can contain secrets or sensitive task data; do not publish it. Logs
explain transport behavior but do not substitute for Mythic callback/task data.

Check which listener the URL reaches
------------------------------------

The ordinary ``http`` container may listen on port 80. Its availability does
not establish that ``merlin_c2`` is listening. Check the native profile's
internal server, configured bind address, port exposure and exact request path.
For HTTP/3, check UDP exposure; a successful TCP connection proves nothing about
the QUIC listener. Also verify that the C2 service can reach its configured
Mythic backend endpoint.

For configuration-check failures, compare protocol, URL scheme, port, path,
native PSK, authenticator and the ordered transform chain. The payload UUID
must be assigned before starting the internal server. A request's default or
pre-send protocol field does not prove negotiation: inspect the response
protocol paired with an HTTP status, especially for ``h2`` listeners that also
accept HTTP/1.1.

Callback exists but a checker reports failure
---------------------------------------------

Mythic normalizes callback hostnames to uppercase. Compare the documented
normalized hostname while still requiring the correct process ID, user, OS and
architecture. Do not treat an unrelated callback as success.

The verified ``pwd`` result uses task status ``success``, a true completion
flag, and response text ``Current working directory: <expected directory>``.
Correlate response → task → callback and compare the exact expected directory
after interpreting that fixed label. A successful task must not fail merely
because a checker expected a different status word or omitted the label;
wrong directories, wrong IDs, incomplete tasks and errors must still fail.

Profile says running after its service was removed
--------------------------------------------------

The tested Mythic versions can retain a stale profile running flag after a
temporary C2 service is removed. A green UI flag alone does not prove a live
listener. Compare the profile state, service state and actual port ownership.

The validation recovered owned profiles by bringing back their matching C2
service long enough to send Mythic's normal internal-server stop request, then
confirming the profile was inactive before removing the owned service. Apply
that recovery only to a profile you own and are authorized to stop; do not
reset the Mythic stack or stop another operation's services. The upstream
lifecycle issue remains unresolved. Waiting for startup reduced exposure but
did not eliminate it, and recovery does not establish agent restart continuity.

Configuration editor rejects its own file
-----------------------------------------

Early development images registered a relative server folder. With the v4 SDK,
opening ``config.json`` failed with "not within the container's C2 server folder
path". Updated images let the SDK derive an absolute folder. Rebuild the matching
C2 image and replace only that service. Changing secrets or filesystem permissions
does not repair this registration error. The current service is ``merlin_c2``.
