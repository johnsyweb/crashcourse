# Crashcourse

How accessible is this 5km course? Will participants and the public be able to enjoy the space together? Let's find out!

## What

1. Upload a course GPS data file (supported formats: `.gpx`, `.fit`, `.kml`, `.kmz`).
2. See the course overlaid on OpenStreetMap.
3. Given a default path width, adjust it and specify narrower and wider sections.
4. Run simulations of walkers, joggers, and runners of varying paces and numbers following this course and highlight any areas of congestion. Add in some public path users with prams and bikes for good measure.
5. Tweak your course for accessibility, following the visualisations.
6. Share your course with others via a shareable URL that includes all course data, metadata, and lap detection parameters.

## Developing

Requires [mise](https://mise.jdx.dev/) with a pinned [aube](https://aube.sh/) and [hk](https://hk.jdx.dev/) (see `mise.toml`). `aube-lock.yaml` is the only lockfile.

To set up the development environment:

1. Clone the repository:

   ```bash
   git clone johnsyweb/crashcourse
   cd crashcourse
   ```

2. Install tools, dependencies, and git hooks:

   ```bash
   mise trust
   mise run setup
   ```

3. Start the development server:

   ```bash
   mise run dev
   ```

4. Open your browser and navigate to the provided local development URL.

Run checks locally with `mise run check` (or `mise run cibuild` for the same steps as CI). Git hooks are managed by hk; `mise run setup` runs `hk install --mise`. Within-range dependency bumps: `mise run update-deps`. `mise run todos` fails when a `TODO` is more than seven days old; it needs [Docker](https://docs.docker.com/get-docker/) and the full git history.

## Continuous integration and dependencies

GitHub Actions (`.github/workflows/ci-cd.yml`) runs format, lint, typecheck, and tests on pull requests, then builds and deploys `dist/` to GitHub Pages on `main`.

hk is pinned to 2.19.0 because mise currently rejects the 2.20.0 packslip, which is signed from `main` rather than a version tag. That pin, and the matching Renovate hold, are marked with a `TODO`. [glyptodont](https://github.com/johnsyweb/glyptodont) fails CI and `mise run cibuild` once a `TODO` is more than seven days old, so the pin is removed after mise can install current hk.

Dependency updates are handled by [Renovate](https://docs.renovatebot.com/) using the shared [johnsyweb/renovate-config](https://github.com/johnsyweb/renovate-config) preset, with the repository enrolled via [johnsyweb/github-infra](https://github.com/johnsyweb/github-infra). Renovate updates npm and GitHub Actions, then merges once every check is green.

Renovate does not update `aube-lock.yaml`, so the **aube-lock** workflow (`.github/workflows/aube-lock.yml`) runs on `renovate/**` branches: it regenerates the lockfile, runs `./script/cibuild`, and publishes a `renovate-verify` check. Package-manager policy lives in `aube-workspace.yaml`. See the decision records:

- [ADR 0001: aube with paranoid mode](docs/adr/0001-aube-paranoid-package-manager.md)
- [ADR 0002: Renovate for dependency updates](docs/adr/0002-renovate-for-dependency-updates.md)
- [ADR 0003: TypeScript 7 beside typescript-eslint](docs/adr/0003-typescript-7-side-by-side.md)

## Contributing

We welcome contributions! To contribute:

1. Fork the repository and create your branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes, run checks, and commit using [conventional commits](https://www.conventionalcommits.org/):

   ```bash
   mise run check
   git commit -m "feat: describe your change"
   ```

   hk runs `mise run check` on pre-commit and pre-push when hooks are installed via `mise run setup`.

3. Push to your fork:

   ```bash
   git push origin feature/your-feature-name
   ```

4. Open a pull request on the main repository.

Please ensure your code follows the project's coding standards and includes tests where applicable.

## Components and Responsibilities

### CourseSimulationApp

The main coordinator for the application flow. It handles the switching between the course data import and simulation stages, maintaining the state of the GPS course points.

### CourseDataImporter

Handles the importing and processing of GPS course data. It manages the file selection interface, handles parsing through the GPXFile, FITFile, and KMLFile components, and presents **course assembly** controls so ambassadors can set target length and mirroring before starting an assessment.

### Course assembly

Builds a full course (~5 km by default) from a submitted segment by repeating and/or mirroring the path. Features include:

- Target course length input (default 5000 m for parkrun assessment)
- Mirror between repetitions for out-and-back cycles
- Read-only repeat or cycle count derived from segment length and settings
- Truncation of the final leg along the path to hit the target exactly
- Controls on import and in the simulator; settings persist in the browser
- Shared URLs and GPX export use the assembled course plus assembly settings

### CourseSimulation

Manages the visualisation and interactive simulation of the course. It coordinates between the Map, Course, and Simulator components to provide a coherent simulation experience.

### FileUploadSection

A reusable component for the file upload interface, allowing users to select GPS files.

### GPXFile

A specialized component that handles parsing and processing of GPX files. Features include:

- Parsing XML data from GPX files
- Extracting track points with coordinates
- Error handling for malformed or incomplete GPS data
- Providing structured data (start/endpoints, track points) to parent components

### KMLFile

A specialised component that handles parsing and processing of KML and KMZ files exported from Google Maps. Features include:

- Parsing XML from `.kml` files and embedded KML inside `.kmz` archives
- Extracting Document metadata and LineString course paths
- Warning when multiple routes are present (uses the longest path)
- Error handling for malformed files, missing paths, and marker-only submissions

### FITFile

A specialized component that handles parsing and processing of FIT files. Features include:

- Parsing binary FIT file format
- Extracting position records with coordinates (converting from semicircles to degrees)
- Error handling for malformed or incomplete GPS data
- Providing structured data (start/endpoints, track points) to parent components

### Course

A model representing an event course, defined by a series of geographical points. Features include:

- Calculating the total course length using turf.js for accurate geodesic calculations
- Providing access to start and finish points
- Finding coordinates at any specific distance along the course
- Determining the distance of a given position relative to the course
- Calculating the left and right edges of the course
- Identifying the narrowest and widest parts of the course and their widths
- Modeling course width based on parallel paths and intersections
- Supporting dynamic width calculations at any point along the course

### CourseDisplay

A visualisation component for rendering a course on a map. Features include:

- Rendering the course path as a polyline
- Displaying start and finish markers
- Optional kilometre markers along the course
- Customisable line styling
- Marking the narrowest and widest points of the course with annotations

### Map

A reusable component that renders a Leaflet map with the ability to:

- Display geographical data using OpenStreetMap tiles
- Automatically fit map bounds to show all GPS points
- Accept children components like course paths and participant markers
- Customize initial center position and zoom level

### Simulator

Controls the simulation of participants' movement along a course. Features include:

- Start/stop/reset controls for the simulation
- Dynamic updating of participant positions based on elapsed time
- Real-time feedback on course length, width information, and participant count
- Integration with ElapsedTime for timing control
- Display of course width statistics (narrowest and widest points)

### ElapsedTime

A reusable timer component that displays and controls elapsed time. Features include:

- Start/stop/reset functionality with both button and keyboard controls (P, S, R keys)
- Visual display of elapsed time in minutes and seconds
- Callback support to notify parent components of time changes

### Participant

A model representing a participant in the simulation. Features include:

- Tracking position along a course based on clock ticks, pace, and tick duration
- Calculating cumulative distance travelled
- Supporting different paces (specified as minutes:seconds per kilometre)
- Reset capability to return to starting position
- Built to work directly with the Course class for efficient distance calculations and position determination

### FitBounds

A utility component that automatically adjusts the map view to fit all GPS points within the visible area.

### Course Sharing

Shareable course functionality that allows users to share courses via URL. Features include:

- Encodes course data (points, metadata, lap detection parameters) into a base64-encoded URL parameter
- Automatically loads course data from URL when app starts
- Generates shareable links that work across browsers
- Includes complete course configuration including lap detection settings
- Versioned data format for future compatibility

### Component Relationships

```mermaid
graph TD
    App[App] --> CSA[CourseSimulationApp]
    CSA --> CDI[CourseDataImporter]
    CDI --> FUS[FileUploadSection]
    CDI --> GPX[GPXFile]
    CSA --> CS[CourseSimulation]
    CS --> M[Map]
    M --> FB[FitBounds]
    M --> CD[CourseDisplay]
    M --> PD[ParticipantDisplay]
    CS --> C[Course]
    C --> CD
    CS --> S[Simulator]
    S --> ET[ElapsedTime]
    CS --> P[Participant]
    P -.uses.-> C
    PD --> P

    style ET stroke:#4CAF50,stroke-width:2px
    style GPX stroke:#4CAF50,stroke-width:2px
    style C stroke:#4CAF50,stroke-width:2px
    style CD stroke:#4CAF50,stroke-width:2px
    style P stroke:#4CAF50,stroke-width:2px
    style M stroke:#4CAF50,stroke-width:2px
    style S stroke:#4CAF50,stroke-width:2px
    style FB stroke:#4CAF50,stroke-width:2px
    style App fill:#f9f9f9,stroke:#333,stroke-width:1px
    style CSA fill:#e3f2fd,stroke:#333,stroke-width:1px
    style CDI fill:#e8f5e9,stroke:#333,stroke-width:1px
    style CS fill:#fff8e1,stroke:#333,stroke-width:1px
```

### Assets

Contains static assets such as icons for markers used in the map visualization.

## Licence

[MIT](LICENSE)

## Dependency audit

Dependencies are audited on every pull request and push to `main`, and weekly by the [`aube-audit`](.github/workflows/aube-audit.yml) workflow.
