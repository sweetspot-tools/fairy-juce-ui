# fairy-juce-ui

Fairy Tapes look and feel for JUCE 8 apps: rack `LookAndFeel`, seeded panel wear (scratches, stains, tape, screws) and its drawing layer. Extracted from Swingers; the visual rules are those of `fairy-tapes/docs/DESIGN_SYSTEM.md`.

Use as a submodule. The consumer adds JUCE first, then this directory, and links `fairy_juce_ui::fairy_juce_ui`. If Catch2 is present, `fairy_juce_ui_tests` is built too. Namespace: `fairy_juce`. License: AGPL-3.0 (font: Apache-2.0, see `assets/fonts`).
