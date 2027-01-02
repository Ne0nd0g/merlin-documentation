Mythic integration
==================

Merlin can use Mythic for payload creation, callback management and tasking.
Choose the integration that matches the agent you intend to run:

.. list-table::
   :header-rows: 1
   :class: mythic-table
   :widths: 20 40 40

   * - Path
     - Agent and listener
     - Configuration
   * - Ordinary Mythic HTTP
     - A Mythic-built Merlin payload talks to Mythic's separate ``http`` C2 profile.
     - Uses the Mythic message format and the profile's ``AESPSK`` settings.
   * - Native standalone Merlin
     - A released standalone Merlin Agent talks to ``merlin_c2`` using Merlin's native wire format.
     - Uses matching native protocol, PSK, authentication and transform settings.
   * - Mythic-built native payload
     - Select ``merlin_c2`` when building a Merlin payload in Mythic. The wrapper selects the native Merlin client.
     - Default native workflow: each artifact supplies its own payload association automatically. No listener UUID copy is needed.

The native C2 service owns its listeners, authentication and translation to
Mythic's ``/agent_message`` endpoint. It does not require the ordinary ``http``
container or a separate Translation Container. The Merlin payload-type
container provides build options and Mythic commands; it is still needed for
the native path. A Merlin Server or Merlin CLI is not needed in this topology.

For the default native workflow, configure and start ``merlin_c2``, build a
Merlin payload using that profile, and run the downloaded artifact. Each build
carries its own Mythic payload association.

Released standalone agents are also supported. They use an explicitly configured
``payload_uuid`` fallback referring to a completed Mythic payload record; that
record's generated binary does not have to run. The listener never selects the
newest payload or guesses an association.

.. toctree::
   :maxdepth: 1

   setup
   troubleshooting
   validation

Release status
--------------

The native integration is an **unpublished development candidate**. Its local
source and validation do not imply that a native repository, registry image or
installation release is available. The existing
`Merlin payload repository <https://github.com/MythicAgents/merlin>`_ and
`Mythic HTTP profile <https://github.com/MythicC2Profiles/http>`_ cover the
ordinary HTTP path. Follow their version-specific released instructions for
that path; do not assume a released ordinary HTTP image contains native changes.

Mythic 3.x and v4 need different container SDK builds. See :doc:`setup` before
selecting a source tree or image, and :doc:`validation` for the exact tested
versions and limits. The tested v4 release candidate does not establish support
for a final v4 release.

Documentation inside Mythic
---------------------------

Mythic installs the payload's ``documentation-payload/merlin`` pages under
**Agents → merlin**, including the existing command reference. The native C2
package installs ``documentation-c2/merlin_c2`` under **C2 Profiles → Merlin C2
profile**. Both packages enable the corresponding documentation in
their root ``config.json``. The native profile page is present only when its
package is installed. Use Mythic's documentation navigation rather than a
hard-coded host or port.
