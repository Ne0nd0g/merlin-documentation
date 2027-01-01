File transfers
==============

Upload and download use the standalone CLI, server and Agent. All components,
including every parent Agent on a peer route, must support
``merlin-file-transfer/1``. Older components receive an upgrade-required error;
there is no whole-file or legacy RPC fallback. Ordinary commands and authentication
remain available while planning an upgrade.

Commands and locations
----------------------

In an Agent menu::

    upload "local fixture.bin" "remote fixture.bin"
    upload --chunk-size 65536 -- "-local fixture.bin" "remote fixture.bin"
    download --chunk-size 1048576 "remote fixture.bin"
    transfers
    transfer JOB_ID
    transfer cancel JOB_ID

An upload reads the source on the **CLI host**, stages it on the server, then
writes the specified destination on the Agent host. The CLI returns a job ID
before staging completes and remains interactive. A queued upload waits for its
staging grant. Disconnecting the CLI during incomplete staging fails that upload
and removes its owned spool; delivery continues independently after staging has
finished.

A download reads the source on the Agent host. Its final destination is on the
**server**, under ``data/agents/<agent-id>/<source-basename>`` relative to the
server working directory. It does not copy the file onto the CLI host. Windows
and POSIX source names are reduced to their final filename component.

Generated output from an existing producer task, such as a minidump, instead
uses ``data/agents/<agent-id>/artifacts/<job-id>/<source-basename>`` on the
server. The job directory is assigned by the server and created privately after
transfer admission. A generated filename cannot select the callback's
``log.txt`` audit file. Use ``transfer JOB_ID`` to inspect the actual destination.

Quote paths containing spaces. Use doubled backslashes where the CLI parser
uses backslash escaping. Put ``--`` before positional paths beginning with ``-``.
The optional ``--chunk-size`` can appear before or after positional arguments,
but must precede ``--``.

``transfers`` lists the current Agent's transfers in an Agent menu, or all
transfers in the main menu. ``transfer JOB_ID`` and ``transfer cancel JOB_ID``
are available in both menus. The existing ``jobs`` display uses the same job ID.

Chunk size, timing and progress
-------------------------------

Chunk sizes are integer **raw file bytes**, before encoding, encryption and
padding. The server default is **524288 bytes (512 KiB)**. Set
``-file-transfer-chunk-size`` at launch or ``server.fileTransferChunkSize`` in
the :doc:`server configuration </server/configuration>`. A command's
``--chunk-size`` overrides that default for its entire transfer. Valid sizes are
1024 through 1048576 bytes inclusive. Invalid sizes are rejected rather than
clamped. A route's padding, transforms or nested peer wrappers can require a
smaller selection; an over-budget selection fails before file delivery.

Transfers use the Agent's normal sleep and jitter, including its existing zero
and negative-wait modes. Progress queries do not trigger check-ins or change
those settings. Only one transfer is active for an Agent at a time. Across the
server, eight transfers may stage or run, with 32 further queued descriptors;
excess requests are rejected before opening a partial file. Ordinary jobs remain
eligible between transfer phases.

Detail reports the direction, paths, state, selected chunk size, confirmed bytes
and chunks, totals, percentage, last confirmation, and error/cleanup information.
Upload staging progress is separate from bytes confirmed by the Agent. Unknown
totals remain explicit until the source has been captured. A zero-byte file has
zero data chunks and still requires successful finalization. Confirmed bytes
mean contiguous writes to the receiving partial file, not restart durability.
All bytes confirmed does not itself mean ``Complete``: final length and SHA-256
verification and destination replacement must also succeed.

Storage and replacement
-----------------------

File data is read, hashed and written incrementally. The sender retains one
unacknowledged raw chunk per transfer. A file-bearing encoded message is limited
to 4 MiB, and retained encoded storage, including construction, queues and retries,
is limited to 8 MiB per hop. Large ordinary output travels separately. These
limits do not impose a small total-file ceiling; disk space and supported 64-bit
file lengths still apply.

Uploads use server disk space under ``data/temp/file-transfers/`` proportional
to their staged size. Unknown-length/read-to-EOF sources are captured to an owned
disk snapshot before announcing a total. CLI snapshots use its user cache;
Agent snapshots use its temporary directory. Keep a source unchanged throughout
capture. A detected identity, length or modification-time change fails the
transfer; the digest checks the actual streamed bytes.

Each receiver creates a restricted ``.merlin-transfer-<uuid>.partial`` beside
the destination. The destination directory must permit creation and replacement.
A writable existing file without those directory rights is insufficient.
Existing destination permission bits and applicable Windows access-control
metadata are preserved. Symlink aliases resolve consistently; detected path
substitution and existing destinations with multiple hard links are rejected.
Original contents and their hard links remain intact on rejection. Windows file
work uses the Agent's existing command access context.

Cancellation, retry and restart
-------------------------------

Cancellation stops further data scheduling and cancels an active CLI staging
stream. ``Cancel requested`` remains visible until the remote peer confirms
cleanup at an ordinary communication opportunity. Only files owned by the
transfer are removed. A pre-existing destination remains unchanged when
cancellation wins before replacement. If replacement has already completed, the
result stays complete and the final file remains. Cleanup errors are shown
explicitly; an unavailable Agent leaves remote cleanup unconfirmed. Confirmed
byte progress remains the receiver's recorded value even when a lost
acknowledgement leaves the sender at an earlier offset during cancellation.

A temporary network interruption replays the outstanding phase at the next
normal opportunity. Exact repeated phases reuse their ready reply, and duplicate
chunks are checked and acknowledged without appending twice. Replays do not
change the configured check-in timing. Existing retry limits and kill-date
behavior still apply.
There is **no restart recovery or resume**. Graceful shutdown attempts cleanup;
an abrupt crash may leave partials, staging files or
``.merlin-transfer-snapshot-*.partial`` files. They are never resumed or deleted
by an automatic startup scan. Inspect ownership before manually removing an
abandoned file.

Upgrade order
-------------

The first compatible standalone release set uses these minimum versions once
published:

.. list-table:: First releases with ``merlin-file-transfer/1`` support
   :header-rows: 1
   :widths: 35 25 40

   * - Component
     - First release
     - Go module family
   * - Shared message
     - ``v1.5.0``
     - ``github.com/Ne0nd0g/merlin-message``
   * - Server
     - ``v2.4.0``
     - ``github.com/Ne0nd0g/merlin/v2``
   * - Agent
     - ``v2.7.0``
     - ``github.com/Ne0nd0g/merlin-agent/v2``
   * - CLI
     - ``v1.4.0``
     - ``github.com/Ne0nd0g/merlin-cli``
   * - Agent DLL wrapper, when used
     - ``v2.6.0``
     - ``github.com/Ne0nd0g/merlin-agent-dll/v2``

Publish the shared message contract first. Land the server RPC contract before
building the CLI generated from it. Publish the compatible Agent and CLI code
on their default branches and tag their releases. Build and publish the DLL
wrapper against Agent ``v2.7.0``. Tag server ``v2.4.0`` after those companion
versions are available: the server release archives build and include Agent,
DLL and CLI binaries from their default branches. The existing Go module paths
remain unchanged. The shared contract is additive, but retiring legacy
file-transfer RPC behavior is an intentional compatibility break. Install the
matching server, Agent and CLI set, and upgrade all routing parents before
transferring files through peers. Standalone transfer support does not change
Mythic integration dependencies.
