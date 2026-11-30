# OBN Ghost Explorer

An interactive ocean-bottom node (OBN) seismic visualization for exploring source-ghost behavior in rich-azimuth acquisition, including the dependence on source take-off angle.

**Author:** Ameur Hamdane

[Open the GitHub Pages site](https://amham2018.github.io/OBN-Ghost-Explorer/) (requires Pages deployment).

## Features

- Linked source depth, water depth, water velocity, horizontal offset and take-off angle controls.
- Angle–frequency amplitude and phase maps, selected-angle spectra, ghost delay curves and an angle reference table.
- Direct, source-ghost and combined pressure responses.
- Ricker wavelets, Ormsby filter parameters and Klauder sweep parameters.
- Selected-angle and trace-gather displays, including line, wiggle and color modes.
- Sampling interval, Nyquist frequency and spectral notch exploration.

## Getting started

Download or clone this repository and open `index.html` in a modern browser. The application is self-contained HTML, CSS and JavaScript; no package installation, build step or server is required.

To host with GitHub Pages, open Settings → Pages, select Deploy from a branch, then choose `main` and `/ (root)`.

## Physical model

The angle is measured from vertical. With source depth z, water velocity c, take-off angle θ and frequency f:

- Ghost delay: τ = 2z cos(θ)/c.
- Combined pressure response: G(f) = 1 − exp(−i2πfτ).
- Amplitude ratio: |G(f)| = 2|sin(πfτ)|.
- Positive notch frequencies: fₙ = n/τ for positive integers n when τ > 0.
- Nyquist frequency: 1/(2Δt), with sampling interval Δt in seconds.

The model uses a far-field point-source approximation, constant water velocity and a flat free surface with pressure reflection coefficient −1. Zero frequency cancels; when τ = 0, all frequencies cancel. This is an exploratory model, not a full survey simulator or a validated acquisition-design tool.

## Repository files

- `index.html`: standalone application.
- `.nojekyll`: static GitHub Pages configuration marker.
- `.gitignore`, `.gitattributes`, `.editorconfig`: repository hygiene and editor conventions.
- `robots.txt`: requests that compliant crawlers not index the site.
- `THIRD_PARTY_NOTICES.md` and `licenses/Apache-2.0.txt`: embedded font attribution and license.
- `CONTRIBUTING.md`: guidance for reporting issues and proposing changes.

## Licensing and attribution

The embedded Open Sans Condensed fonts carry an Apache 2.0 notice; see [third-party notices](THIRD_PARTY_NOTICES.md). No separate project-wide software license has been specified. Public visibility does not grant a general reuse license for the application itself.

The application is intended for hosting on GitHub Pages.
