Release notes
=============

All notable changes are listed here, newest first. The project follows
`Semantic Versioning <https://semver.org>`_ and the layout of
`Keep a Changelog <https://keepachangelog.com>`_.

Unreleased
----------

Added
^^^^^

* Sphinx documentation (Furo theme, MyST, autodoc) published to GitHub Pages.
* ``just docs``, ``just docs-live`` and ``just docs-clean`` recipes.

0.1.0
-----

Initial template release.

Added
^^^^^

* ``geoapp`` package skeleton: ``config``, ``io``, ``processing``, ``modeling``,
  ``visualization`` and ``db``.
* Devcontainer, Docker image and ``docker-compose.yml`` with a PostGIS service.
* ``uv``-managed dependencies with ``db``, ``seismic``, ``raster`` and ``viz``
  extras.
* ``ruff``, ``pytest`` and GitHub Actions CI.
* ``scripts/init_project.py`` to rename the template for a new application.
