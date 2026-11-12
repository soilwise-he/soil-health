# Legacy Soil Health Knowledge Graph links

This repository keeps existing browser links under
<https://soilwise-he.github.io/soil-health/> working. The source RDF, WIDOCO
build, and documentation publication are maintained in
[soil-health-knowledge-graph](https://github.com/soilwise-he/soil-health-knowledge-graph).

The destination is <https://soilwise-he.github.io/soil-health-knowledge-graph/>.
The static page preserves paths, query strings, and fragments such as
`#SoilHealth` and `#Cornu2021`. The old `index-en.html` path goes to the new
homepage; the old `ontology.xml` link goes to `ontology.owl`. The same page
is deployed as `404.html` to forward browser requests for old sub-paths.

## Deployment order

1. Enable GitHub Actions as the Pages source in `soil-health-knowledge-graph`
   and deploy its new documentation workflow.
2. Verify the new homepage, term links, and RDF downloads.
3. Use GitHub Actions as this repository's Pages source, then push the redirect
   changes to `main`. The `.github/workflows/pages.yml` workflow checks the new
   homepage and Turtle download before replacing the legacy site.

No RDF or WIDOCO build is performed here. The historical `gh-pages` branch
is not used by the Actions deployment.

## Redirect scope

GitHub Pages serves static files, so this is a JavaScript browser redirect,
with a homepage fallback for browsers without JavaScript. It does not issue
HTTP 301/302 responses: RDF clients should use the new download URLs directly
or the planned content-negotiated w3id identifier. A missing old sub-path is
served with HTTP 404 before the browser follows the redirect.
