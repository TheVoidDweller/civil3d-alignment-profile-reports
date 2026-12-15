# Alignment and Profile Reports for Civil 3D

**Horizontal and vertical geometry reports read directly from the model, in Brazilian format.**

Two Dynamo tools for Autodesk Civil 3D that write the geometry of an alignment and of its design profile as formatted Excel workbooks. Developed by **Filipe Berbert**, a civil engineer working on road design and engineering automation.

[Connect on LinkedIn](https://www.linkedin.com/in/filipe-b-6b13359a/) · [See my road design toolkit](https://github.com/TheVoidDweller/road-geometric-design-tool)

![Horizontal report: spiral and circular curve blocks with stations, coordinates and curve elements](assets/horizontal-report.png)

The reports are in **Portuguese**, because they are project deliverables in Brazil. The alignment shown here is fictional.

This repository presents the project, its method and worked verification examples. The source code is not included.

## Why I built this

Brazilian road projects deliver tables with every tangent, spiral, circular curve, grade and vertical curve of the alignment. I needed these reports in a fixed layout, with Brazilian number formats and 20 m stations.

The tools went through two generations:

1. **Excel and VBA.** Data was copied from the Civil 3D Project Explorer into a workbook, and a macro calculated the missing elements and formatted the report.
2. **Dynamo and Python.** The current version reads the alignment and the profile from the drawing and writes the workbook. There is no copying and no macro, and Excel does not need to be open.

Removing the copy step also removed a source of error. The copied text was rounded to three decimals, and the macro had to rebuild values from it. The current version works with the full precision of the model.

## Current features

| Report | Content |
| --- | --- |
| Horizontal: tangents | Start and end stations, coordinates, length and azimuth. |
| Horizontal: spirals | Stations and coordinates of the main points, length, radius, spiral angle, Xc, Yc, long and short tangents, p, q, total deflection, total tangent, chord and chord azimuth. |
| Horizontal: circular curves | Stations, coordinates including PI and centre, central angle, direction, radius, length, tangent, mid-ordinate, external distance, chord and deflection for 20 m. |
| Vertical: grades | Stations, elevations, length and grade. |
| Vertical: vertical curves | Crest or sag, start, PVI and end points, high or low point, grades, length, K value and offset at the PVI. |
| Format | Decimal comma, angles in degrees, minutes and seconds, stations in 20 m or kilometre format. |
| Unsupported elements | Written as a visible warning in the report, never skipped in silence. |

## For readers outside Brazil

| In the report | Meaning |
| --- | --- |
| TE, EC, CE, ET | TS, SC, CS, ST |
| EPI, CC | Spiral point of intersection, curve centre |
| Sc, Θ, AC | Spiral angle, central angle of the circular curve, total deflection |
| TL, TC, TT | Long tangent, short tangent, total tangent |
| Flecha, Afastamento | Mid-ordinate, external distance |
| d20 | Deflection angle for a 20 m arc |
| Rampa, PIV | Grade, PVI |
| Convexa, Côncava | Crest, sag |

## Worked verification examples

The inputs are fictional. The hand calculation was compared with the generated reports.

### Case H-01: spiral curve

Inputs: R = 460 m, spiral length Ls = 60 m, circular arc = 160 m, incoming azimuth 60°.

| Item | Hand calculation | Report |
| --- | --- | --- |
| Spiral angle | 60 / (2 × 460) rad = 3° 44' 12.05" | 3° 44' 12.0526" |
| Central angle | 160 / 460 rad = 19° 55' 44.28" | 19° 55' 44.2804" |
| Total deflection | 19° 55' 44.28" + 2 × 3° 44' 12.05" = 27° 24' 8.39" | 27° 24' 8.3856" |
| Total tangent | (460 + 0.326) × tan(27° 24' 8.39" / 2) + 29.996 = 142.221 m | 142.221 |
| Spiral chord | √(59.974² + 1.304²) = 59.989 m | 59.989 |
| Chord azimuth | 60° + atan(1.304 / 59.974) = 61° 14' 44" | 61° 14' 43.8561" |
| Deflection for 20 m | 10 / 460 rad = 1° 14' 44.02" | 1° 14' 44.0175" |

As a second check, the intersection of the incoming and outgoing tangents, taken from the reported coordinates, lies 142.22 m from the TS. This agrees with the total tangent.

<details>
<summary>View the vertical curve case</summary>

### Case V-01: crest curve

Inputs: PVI at 0+300, elevation 106.000 m, grades +2.0 % and −2.5 %, L = 160 m.

![Vertical report: grade and crest curve blocks](assets/vertical-report.png)

| Item | Hand calculation | Report |
| --- | --- | --- |
| Start of curve | 106 − 0.02 × 80 = 104.400 m at 0+220 | 104.400 |
| End of curve | 106 − 0.025 × 80 = 104.000 m at 0+380 | 104.000 |
| High point, station | 220 + 160 × 2.0 / 4.5 = 0+291.111 | 0+291.111 |
| High point, elevation | 104.4 + 0.02 × 71.111 / 2 = 105.111 m | 105.111 |
| K value | 160 / 4.5 = 35.556 | 35.556 |
| Offset at PVI | 0.045 × 160 / 8 = 0.900 m, negative for a crest | −0.900 |

</details>

Many of these elements are properties that Civil 3D supplies. The tool itself calculates the total deflection, the total tangent, the spiral chord and its azimuth, the PI coordinates of the circular curve and the 20 m deflection. This is a consistency check, not an independent certification.

## Engineering workflow

1. **Open the drawing** that contains the alignment and its design profile.
2. **Set the alignment name**, the station format and the output file in the Dynamo node.
3. **Run** the horizontal report, the vertical report or both.
4. **Read the log** and resolve any warning about unsupported elements.
5. **Compare a few values** with the model before issuing the report.

## How it is built

Python on Dynamo for Civil 3D, using the Civil 3D .NET API. Each report is a single self-contained node, with no extra packages. The workbook is written directly in the Excel file format.

## Technical scope and status

- The example reports on this page were generated outside Civil 3D, from simulated alignment and profile objects. The first use on a real alignment should be compared with another report.
- Tangents, simple curves and symmetric or asymmetric spiral curves are covered. Compound and reverse spiral groups are flagged as unsupported.
- Vertical curves are symmetric parabolas.

Results must be verified by the responsible engineer. The project makes no claim of certification or measured productivity gains.

## Roadmap

These are possible next steps, not commitments:

- A window to choose the alignment and the profile from the drawing.
- English report headings.
- Support for compound and reverse curve groups.

## About the developer

**Filipe Berbert Miranda**  
**Road Design Engineer | Digital Engineering | Automation | Computational Workflows**

I am a Brazilian civil engineer with experience in road geometric design and infrastructure projects. I build tools that reduce repetitive engineering tasks, and I am interested in opportunities in road design, digital engineering and automation, including international roles and relocation.

[LinkedIn](https://www.linkedin.com/in/filipe-b-6b13359a/) · [GitHub](https://github.com/TheVoidDweller)

## Feedback

Technical feedback is welcome, especially on curve elements that other countries include in these reports. Please use fictional or anonymized examples when describing a workflow.

---

*Independent project. Autodesk, AutoCAD and Civil 3D are trademarks of Autodesk, Inc., which has no connection with this tool.*
