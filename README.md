# OpenStudio Measures

Open-source measures for building performance simulation with OpenStudio and EnergyPlus.
Choose a **model measure** to create or modify a building before simulation, or a **reporting measure** to analyze the results.

| Measure | What it does | Type |
| --- | --- | --- |
| [Create NECB Prototype Building](measures/create_necb_archetype/README.md) | Generate a Canadian building prototype using the selected building type, climate and NECB edition. | Model |
| [Create NECB Reference From OSM](measures/create_necb_reference/README.md) | Apply NECB rules to existing geometry to create a reference model for review. | Model |
| [CIBSE TM59 Overheating Metrics](measures/tm_59/README.md) | Calculate overheating metrics for selected rooms and export an HTML report and timestep CSV. | Reporting |

## Installation

These measures have been tested on Windows with OpenStudio SDK 3.11.0 and EnergyPlus 25.2.

1. Download and extract the [TM59 ZIP](https://github.com/andresgallar/OpenStudio-Measures/releases/download/tm59-v1.0.0/tm_59_v1.0.0.zip), NECB [prototype ZIP](https://github.com/andresgallar/OpenStudio-Measures/releases/download/v1.0.0-rc.2/create_necb_archetype_openstudio_3.11.zip) or NECB [reference ZIP](https://github.com/andresgallar/OpenStudio-Measures/releases/download/v1.0.0-rc.2/create_necb_reference_openstudio_3.11.zip).
2. Copy the entire measure folder into **My Measures** (typically `%USERPROFILE%\OpenStudio\Measures` on Windows). Keep `measure.rb`, `measure.xml` and the complete `resources` folder together.
3. Restart the OpenStudio Application and add the measure to the appropriate section of your workflow.

## CIBSE TM59 Overheating Metrics

Add this reporting measure **before running an annual simulation** so it can request the required EnergyPlus outputs. Select the edition, comfort category and thermal zones by room use and ventilation strategy.

- **TM59:2017** (default) covers criteria A and B for predominantly naturally ventilated dwellings.
- **TM59:2026** covers criteria A through D at their base temperature thresholds.

Review the per-zone results in `report.html` and the annual data in `report_tm59_timesteps.csv`. The measure reports one simulation at a time. The modeller remains responsible for weather selection, model inputs, assessment stages and compliance documentation.

[Setup and calculation details](measures/tm_59/README.md) · [Validation record](measures/tm_59/VALIDATION.md) · [License](measures/tm_59/LICENSE.md)

## NECB model measures

The [NECB 1.0.0-rc.2 prerelease](https://github.com/andresgallar/OpenStudio-Measures/releases/tag/v1.0.0-rc.2) includes both NECB packages and their SHA-256 checksums. TM59 has its [own release](https://github.com/andresgallar/OpenStudio-Measures/releases/tag/tm59-v1.0.0).
These independent adaptations are intended for public evaluation. They are not an official NRC/NREL release or a verified complete implementation of NECB Part 8.

This prerelease focuses on NECB2020 with OpenStudio Application 1.11.1 / SDK 3.11.0
on Windows. See the reference measure's [validation report](measures/create_necb_reference/VALIDATION.md)
for supported workflows, energy comparisons and remaining limitations, including
the warmup-convergence errors shared by the medium-office prototype/reference.

### Create NECB Reference From OSM

The existing-model measure is in
[`measures/create_necb_reference`](measures/create_necb_reference/README.md).
It uses your OSM's geometry and applies the NRC NECB standards routine to create
a reference-model starting point. Existing NECB classifications are accepted;
automatic reviewed mappings from 15 ASHRAE prototype families and explicit CSVs
support other Space Types. Unmatched uses receive a reported undefined fallback
and an editable review CSV. See the measure's MAPPINGS.md for partial coverage.
Missing types, zones, stories and operating profiles can be supplied.
Unclassified plenums/excluded-floor-area Spaces avoid occupied default gains;
plenum levels do not inflate inferred occupied story counts. Unique complete
reviewed public-shell matches can recover missing uses without relying on names.
The simplified workflow has independent choices to keep/replace operating
inputs and to keep/replace HVAC, water heating equipment and infiltration.
It returns one modified model; no prepared-proposed deliverable is generated.
Valid source classifications are retained. Selecting Replace for both choices
performs a complete NRC NECB prototype rebuild from the supplied Space geometry,
including window layout, automatic zoning, operating profiles and systems.
Keep choices retain source zone assignments and apply proportional FDWR changes.
Mapping templates are exported automatically when needed.
The measure's README lists supported cases and remaining Part 8 limitations.
Install it from the reference ZIP linked above.

### Create NECB Prototype Building

The prototype measure is in
[`measures/create_necb_archetype`](measures/create_necb_archetype/README.md).
It bundles the public nrcan_nrc standards branch and its supporting files for
OpenStudio Application 1.11.1 / SDK 3.11.0. No OpenStudio Server or private work
files are needed.

Extract the prototype ZIP linked above and copy its entire
`create_necb_archetype` folder into My Measures. See the measure's README for
arguments and installation, and its VALIDATION.md for test coverage.

### Packaging the NECB measures

`dependencies.lock.json` records the public source commits and gem checksums.
Both measures include their pinned runtime source. To package the verified
resources already included in the public source archive:

```powershell
$cli = 'C:\openstudioapplication-1.11.1\bin\openstudio.exe'
& $cli scripts/package_measure.rb

# Package the existing-model measure:
& $cli scripts/package_measure.rb create_necb_reference
```

The package script verifies bundled dependency hashes and refreshes measure
metadata. Runtime generation uses only the installed measure's resources and
the standard OpenStudio installation. Tests and sizing outputs are outside the
release package.

See [RELEASE.md](RELEASE.md) for NECB packaging and validation instructions and [CONTRIBUTING.md](CONTRIBUTING.md) to report issues.
