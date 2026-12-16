# Desktop Application Profile

**Normative status:** Approved 0.9.0 — integrated approval candidate
**Primary scope:** C#/.NET desktop applications on Windows, especially WinForms and WPF

The Desktop Application Profile adds UI, UX, accessibility, lifecycle, packaging and support requirements to the technology-independent Core and the C#/.NET Profile.

## Normative documents

1. [Desktop Profile](DESKTOP-PROFILE.md)
2. [UI Architecture](UI-ARCHITECTURE.md)
3. [User Experience](USER-EXPERIENCE.md)
4. [Application Lifecycle](APPLICATION-LIFECYCLE.md)

## Informative guidance

- [Desktop Reference Baseline](DESKTOP-REFERENCE-BASELINE.md)
- [Windows Forms Guidance](WINDOWS-FORMS-GUIDANCE.md)
- [WPF Guidance](WPF-GUIDANCE.md)
- [Desktop Project Sizing Guide](DESKTOP-PROJECT-SIZING-GUIDE.md)
- [Desktop Quality Level Matrix](DESKTOP-QUALITY-LEVEL-MATRIX.md)
- [Desktop Requirements Index](DESKTOP-REQUIREMENTS-INDEX.md)
- [Historical Desktop Profile Review 0.5.0](DESKTOP-PROFILE-REVIEW-0.5.0.md)
- [Integrated Normative Review 0.9.0](../../40-governance/NORMATIVE-BASELINE-REVIEW-0.9.0.md)

## Screen Design Philosophy

**Informative, technology-independent adoption guidance.** The independent SASD Screen Design Philosophy (SDP) begins with version 0.1, Philosophical Foundation, and is developed iteratively. It is not a new normative profile, and does not replace the Approved desktop UX or architecture requirements.

> Wir wollen die Komplexität beherrschbar machen, nicht die Leistungsfähigkeit reduzieren.  
> We aim to make complexity manageable, not to reduce capability.

For every new graphical desktop application, including small tools and desktop technologies outside the current .NET profile, raise this guidance during project classification and before the first UI design. Human developers and AI-assisted project initialization should explicitly surface it rather than wait for a separate request. Revisit it for material UI changes or demonstrated usability problems in existing applications.

Consider, proportionately to the project:

- a clear primary task, orientation, current state and discoverable next actions;
- dashboards as useful entry points without exposing the entire feature set;
- progressive disclosure and manageable information volume, without merely moving complexity into navigation or configuration;
- consistent controls, keyboard access, accessibility, helpful validation and recovery;
- optional expert views and configurable presentation where useful, with predictable interaction and user control;
- appropriate window and workspace architecture based on actual workflows.

Record relevant decisions, the consulted SDP revision or its unavailability, and open questions briefly in the project brief, requirements, existing architecture notes or review evidence. A short note is sufficient for a small project. Do not prescribe dashboards, expert modes, adaptive interfaces, eye tracking or new architecture components for every project. Research ideas are not established requirements. Existing good interfaces need no blanket redesign; prioritize demonstrated usability problems and appropriate development cycles.

**Reference status:** the standalone SDP 0.1 documentation has been prepared, but the intended repository `Robin-Goerlach/SASD-Screen-Design-Philosophy` was not accessible when this guidance was introduced. Until a canonical published revision is available, use this summary and record that the full source could not be consulted. Replace this notice with a verified link and version reference once available; do not claim SDP conformance based on this summary alone.

This guidance creates no new normative requirement, release blocker, mandatory research tooling, or external runtime dependency. Existing Approved requirements remain authoritative. See [User Experience](USER-EXPERIENCE.md) and [UI Architecture](UI-ARCHITECTURE.md).

## Adoption path

1. Select the Core quality level.
2. Apply the C#/.NET Profile.
3. Document UI technology and supported Windows matrix.
4. Select a proportional project size model.
5. Complete the Desktop adoption checklist.
6. Review UI architecture, UX, accessibility and lifecycle evidence.
7. Run the Desktop profile validator.

## Tooling

```bash
python tooling/validate-desktop-profile.py
python tooling/generate-desktop-requirements-index.py --check
```
