
### Checklist for all releases

 - Create the release on GitHub. (@ntamas)
 - Update website, including docs and announcement. (@ntamas)
 - Release announcement on [Discourse](https://igraph.discourse.group/c/announcements/)
 - Updates in package managers:
   * [Homebrew formula](https://formulae.brew.sh/formula/igraph): Refresh the URL and the sha256 hash, `brew bump-formula-pr`. (@ntamas)
   * [MacPorts](https://github.com/macports/macports-ports/blob/master/math/igraph/Portfile): Update version and checksums, test locally, submit PR. (@szhorvat)
   * [vcpkg](https://github.com/microsoft/vcpkg/tree/master/ports/igraph): Update URLS, FILENAME and SHA512 in `portfile.cmake`, update version in `vcpkg.json`, test locally, commit to a new branch (before `x-add-version`!!), run `./vcpkg x-add-version igraph --overwrite-version` and commit again, submit PR. (@szhorvat)
   * [Anaconda](https://anaconda.org/conda-forge/igraph). (@vtraag)
 - Update Dash docset: run [docset generator](https://github.com/igraph/igraph-dash-docset), [create PR](https://github.com/Kapeli/Dash-User-Contributions) from files in `submission` directory. (@szhorvat)
 - Trigger reindex on Gurubase.io (@szhorvat)

Additionally:

 - Do we need a new python-igraph, R/igraph, IGraph/M release?

For reference: [Repology's igraph page](https://repology.org/project/igraph/versions).

### Checklist for major releases

TODO