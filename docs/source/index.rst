Merlin Command and Control framework
====================================

.. image:: ./images/merlin-horizontal.png
   :align: center
   :width: 300px
   :alt: Merlin Banner

Merlin is a post-exploit Command & Control (C2) tool, also known as a Remote Access Tool (RAT), that communicates using
the HTTP/1.1, HTTP/2, and HTTP/3 protocols. HTTP/3 is the combination of HTTP/2 over the Quick UDP Internet Connections
(QUIC) protocol. This tool was the result of my work evaluating HTTP/2 in a paper titled
`Practical Approach to Detecting and Preventing Web Application Attacks over HTTP/2 <https://www.sans.org/reading-room/whitepapers/protocols/practical-approach-detecting-preventing-web-application-attacks-http-2-36877/>`_.

.. important::
    This tool is intended to only be used during research and authorized testing.

.. raw:: html

   <script id="asciicast-166722" src="https://asciinema.org/a/166722.js" async></script>

.. toctree::
   :maxdepth: 2
   :caption: FAQ

   faq/faq

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Quick Start

   quickStart/quickstart

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Merlin Agent

   agent/cli
   agent/dll
   agent/custom

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Mythic

   mythic/index

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: Merlin CLI

   cli/faq
   cli/cli
   cli/tls
   cli/listeners
   cli/commands
   cli/logging
   cli/menu/main
   cli/menu/agents
   cli/menu/listeners
   cli/menu/modules

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: Merlin Server

   server/server
   server/configuration
   server/operator-access
   server/logging
   server/x509

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Modules

   modules/build

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Misc.

   misc/blogs
   misc/contrib
