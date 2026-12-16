---
layout: default
title: Continuous Integration
permalink: /documentation/support/ci/
---

# Continuous Integration

<!-- Upcoming with the next release -->

GitHub Actions builds and tests GEMC on ARM64 and AMD64 platforms. Select a badge to inspect a workflow,
download a package, or check a deployment.

{% assign github = "https://github.com/gemc" %}

<table class="ci-badges">
  <thead>
    <tr>
      <th width="33%">Quality</th>
      <th width="34%">Deploy</th>
      <th width="33%">Docs</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="middle">
        <a href="{{ github }}/src/actions/workflows/test.yml">
          <img alt="Test" src="{{ github }}/src/actions/workflows/test.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/sanitize.yml">
          <img alt="Sanitize" src="{{ github }}/src/actions/workflows/sanitize.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/codeql.yml">
          <img alt="CodeQL" src="{{ github }}/src/actions/workflows/codeql.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/thread_scaling.yml">
          <img alt="Thread Scaling"
               src="{{ github }}/src/actions/workflows/thread_scaling.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/valgrind_profile.yml">
          <img alt="Valgrind Profile"
               src="{{ github }}/src/actions/workflows/valgrind_profile.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/pygemc/actions/workflows/pygemc_tests.yml">
          <img alt="pygemc tests"
               src="{{ github }}/pygemc/actions/workflows/pygemc_tests.yml/badge.svg">
        </a><br/>
        <a href="https://hub.docker.com/r/gemc/gemc">
          <img alt="Docker Pulls" src="https://img.shields.io/docker/pulls/gemc/gemc.svg">
        </a>
      </td>
      <td align="center" valign="middle">
        <a href="{{ github }}/src/actions/workflows/deploy.yml">
          <img alt="Deploy" src="{{ github }}/src/actions/workflows/deploy.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/binary_tarballs.yml">
          <img alt="Binary Tarballs"
               src="{{ github }}/src/actions/workflows/binary_tarballs.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/release_tarballs.yml">
          <img alt="Release Tarballs"
               src="{{ github }}/src/actions/workflows/release_tarballs.yml/badge.svg?event=release">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/macos_tarball.yml">
          <img alt="macOS Tarball"
               src="{{ github }}/src/actions/workflows/macos_tarball.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/dev_release.yml">
          <img alt="Nightly gemc Release"
               src="{{ github }}/src/actions/workflows/dev_release.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/pygemc/actions/workflows/publish_pypi.yml">
          <img alt="Publish PyPI"
               src="{{ github }}/pygemc/actions/workflows/publish_pypi.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/pygemc/actions/workflows/dev_release.yml">
          <img alt="Nightly pygemc Release"
               src="{{ github }}/pygemc/actions/workflows/dev_release.yml/badge.svg">
        </a><br/>
        <a href="https://pypi.org/project/pygemc/">
          <img alt="pygemc PyPI" src="https://img.shields.io/pypi/v/pygemc.svg?cacheSeconds=300">
        </a>
      </td>
      <td align="center" valign="middle">
        <a href="https://gemc.github.io/home/">
          <img alt="GEMC documentation" src="https://img.shields.io/badge/docs-gemc.github.io-blue.svg">
        </a><br/>
        <a href="{{ github }}/src/actions/workflows/doxygen.yml">
          <img alt="Doxygen" src="{{ github }}/src/actions/workflows/doxygen.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/home/actions/workflows/jekyll.yml">
          <img alt="Homepage" src="{{ github }}/home/actions/workflows/jekyll.yml/badge.svg">
        </a><br/>
        <a href="{{ github }}/binder-tutorials/actions/workflows/publish-image.yml">
          <img alt="Publish Jupyter Image"
               src="{{ github }}/binder-tutorials/actions/workflows/publish-image.yml/badge.svg">
        </a>
      </td>
    </tr>
  </tbody>
</table>
