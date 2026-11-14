# Code Health

Measured at coverage-health-test@e9141cf1a (`e9141cf1a`), 2026-11-14. Rebuilt on every release from the code; nothing here is edited by hand.

**How to help:** pick a task under *Pick up a cleanup*; check the *Code health* section in your pull request's checks summary, which shows what your change improves; read [how this is measured](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md).

## Scorecard

### Structure

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Upward dependencies (files)](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 180 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 90 |  | 0 |
| [Upward module pairs](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 32 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 16 |  | 0 |
| [Modules that use each other](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#modules-that-use-each-other) | 26 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 13 |  | 0 |
| [Files over 3,000 lines](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 59 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 29 |  | 0 |
| [Functions over 150 lines](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 532 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 266 |  | 0 |
| [Top-level Message variants](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 1,276 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 638 |  | lower |

### Robustness

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [unwrap/expect/panic! in production code](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html) | 671 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 335 |  | lower |
| [unwrap/expect/panic! in file import and export (src/io)](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#robustness) | 8 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 4 |  | 0 |
| [unsafe without a SAFETY note](https://rust-lang.github.io/rust-clippy/master/index.html#undocumented_unsafe_blocks) | 105 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 52 |  | 0 |

### Hygiene

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Clippy warnings](https://doc.rust-lang.org/clippy/) | 909 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 454 |  | 0 |
| [Compiler warnings](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#hygiene) | 54 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 27 |  | 0 |
| [Files rustfmt would change](https://github.com/rust-lang/rustfmt) | 158 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 79 |  | 0 |

### Tests & dependencies

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Line coverage of the core layers (%)](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#coverage) | 58.3 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 63.3 |  | 100 |
| [Test functions (#[test])](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 6,197 | — | `▱▱▱▱▱▱▱▱▱▱` 1% to 6,811 |  | higher |
| [RustSec advisories in dependencies](https://rustsec.org/) | 30 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 15 |  | 0 |
| [Crates in the dependency tree](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 790 | — | keep at or below 790 |  | lower |

### Coverage by layer

Line coverage of production code in each core layer (test code, generated files and the [excluded paths](https://github.com/travisjhughes/OpenCADStudio/blob/main/docs/architecture/health-goals.json) are left out).

| Layer | Coverage | Lines not run by tests | Since last release | Trend |
| --- | ---: | ---: | --- | --- |
| 0 Foundations | 60.2% | 519 | — |  |
| 1 Drawing model and geometry | 51.6% | 23,470 | — |  |
| 2 File formats and rendering | 68.3% | 37,900 | — |  |
| 3 Tool contract and plugin runtime | 62.9% | 1,207 | — |  |
| 4 Features (modules) | 47.1% | 42,524 | — |  |

## Thanks

Contributors whose merged work improved a measure in this release, in alphabetical order:

- [antonio42ch](https://github.com/antonio42ch): test functions (#[test]) +8 ([#2833](https://github.com/travisjhughes/OpenCADStudio/pull/2833))
- [assamaral](https://github.com/assamaral): test functions (#[test]) +25 ([#2742](https://github.com/travisjhughes/OpenCADStudio/pull/2742), [#2737](https://github.com/travisjhughes/OpenCADStudio/pull/2737), [#2741](https://github.com/travisjhughes/OpenCADStudio/pull/2741), [#2740](https://github.com/travisjhughes/OpenCADStudio/pull/2740), [#2739](https://github.com/travisjhughes/OpenCADStudio/pull/2739), [#2738](https://github.com/travisjhughes/OpenCADStudio/pull/2738), [#2736](https://github.com/travisjhughes/OpenCADStudio/pull/2736), [#2872](https://github.com/travisjhughes/OpenCADStudio/pull/2872), [#2873](https://github.com/travisjhughes/OpenCADStudio/pull/2873), [#2881](https://github.com/travisjhughes/OpenCADStudio/pull/2881), [#2886](https://github.com/travisjhughes/OpenCADStudio/pull/2886), [#2902](https://github.com/travisjhughes/OpenCADStudio/pull/2902), [#2923](https://github.com/travisjhughes/OpenCADStudio/pull/2923), [#2925](https://github.com/travisjhughes/OpenCADStudio/pull/2925), [#2926](https://github.com/travisjhughes/OpenCADStudio/pull/2926), [#2927](https://github.com/travisjhughes/OpenCADStudio/pull/2927), [#2928](https://github.com/travisjhughes/OpenCADStudio/pull/2928))
- [BjornFidder](https://github.com/BjornFidder): test functions (#[test]) +3 ([#2798](https://github.com/travisjhughes/OpenCADStudio/pull/2798), [#2887](https://github.com/travisjhughes/OpenCADStudio/pull/2887), [#2957](https://github.com/travisjhughes/OpenCADStudio/pull/2957))
- [D-Fed11](https://github.com/D-Fed11): test functions (#[test]) +2 ([#2885](https://github.com/travisjhughes/OpenCADStudio/pull/2885))
- [emrahoksak](https://github.com/emrahoksak): test functions (#[test]) +9 ([#2944](https://github.com/travisjhughes/OpenCADStudio/pull/2944), [#2976](https://github.com/travisjhughes/OpenCADStudio/pull/2976), [#2982](https://github.com/travisjhughes/OpenCADStudio/pull/2982))
- [HakanSeven12](https://github.com/HakanSeven12): test functions (#[test]) +128; functions over 150 lines −1 ([#1049](https://github.com/travisjhughes/OpenCADStudio/pull/1049), [#2774](https://github.com/travisjhughes/OpenCADStudio/pull/2774), [#2854](https://github.com/travisjhughes/OpenCADStudio/pull/2854), 20 direct commits)
- [insanedps](https://github.com/insanedps): test functions (#[test]) +27; upward module pairs −1; upward dependencies (files) −1; modules that use each other −1 ([#2818](https://github.com/travisjhughes/OpenCADStudio/pull/2818), [#2809](https://github.com/travisjhughes/OpenCADStudio/pull/2809), [#2808](https://github.com/travisjhughes/OpenCADStudio/pull/2808), [#2807](https://github.com/travisjhughes/OpenCADStudio/pull/2807), [#2810](https://github.com/travisjhughes/OpenCADStudio/pull/2810), [#2817](https://github.com/travisjhughes/OpenCADStudio/pull/2817), [#2968](https://github.com/travisjhughes/OpenCADStudio/pull/2968), [#2988](https://github.com/travisjhughes/OpenCADStudio/pull/2988), [#2991](https://github.com/travisjhughes/OpenCADStudio/pull/2991), [#2990](https://github.com/travisjhughes/OpenCADStudio/pull/2990), [#3017](https://github.com/travisjhughes/OpenCADStudio/pull/3017), [#3018](https://github.com/travisjhughes/OpenCADStudio/pull/3018), [#3030](https://github.com/travisjhughes/OpenCADStudio/pull/3030))
- [jespinolao](https://github.com/jespinolao): test functions (#[test]) +76; functions over 150 lines −1 ([#2792](https://github.com/travisjhughes/OpenCADStudio/pull/2792), [#2791](https://github.com/travisjhughes/OpenCADStudio/pull/2791), [#2790](https://github.com/travisjhughes/OpenCADStudio/pull/2790), [#2789](https://github.com/travisjhughes/OpenCADStudio/pull/2789), [#2782](https://github.com/travisjhughes/OpenCADStudio/pull/2782), [#2770](https://github.com/travisjhughes/OpenCADStudio/pull/2770), [#2830](https://github.com/travisjhughes/OpenCADStudio/pull/2830), [#2815](https://github.com/travisjhughes/OpenCADStudio/pull/2815), [#2816](https://github.com/travisjhughes/OpenCADStudio/pull/2816), [#2850](https://github.com/travisjhughes/OpenCADStudio/pull/2850), [#2866](https://github.com/travisjhughes/OpenCADStudio/pull/2866), [#2876](https://github.com/travisjhughes/OpenCADStudio/pull/2876), [#2879](https://github.com/travisjhughes/OpenCADStudio/pull/2879), [#2916](https://github.com/travisjhughes/OpenCADStudio/pull/2916), [#2922](https://github.com/travisjhughes/OpenCADStudio/pull/2922), [#2930](https://github.com/travisjhughes/OpenCADStudio/pull/2930), [#2933](https://github.com/travisjhughes/OpenCADStudio/pull/2933), [#2935](https://github.com/travisjhughes/OpenCADStudio/pull/2935), [#2954](https://github.com/travisjhughes/OpenCADStudio/pull/2954), [#2953](https://github.com/travisjhughes/OpenCADStudio/pull/2953), [#2936](https://github.com/travisjhughes/OpenCADStudio/pull/2936), [#2970](https://github.com/travisjhughes/OpenCADStudio/pull/2970), [#2985](https://github.com/travisjhughes/OpenCADStudio/pull/2985), [#2981](https://github.com/travisjhughes/OpenCADStudio/pull/2981), [#2980](https://github.com/travisjhughes/OpenCADStudio/pull/2980), [#2989](https://github.com/travisjhughes/OpenCADStudio/pull/2989), [#2997](https://github.com/travisjhughes/OpenCADStudio/pull/2997), [#2996](https://github.com/travisjhughes/OpenCADStudio/pull/2996))
- [KarimJerbi](https://github.com/KarimJerbi): test functions (#[test]) +153; unwrap/expect/panic! in production code −1 (84 direct commits)
- [MarcelP102](https://github.com/MarcelP102): test functions (#[test]) +35 ([#2724](https://github.com/travisjhughes/OpenCADStudio/pull/2724))
- [mechpanos](https://github.com/mechpanos): test functions (#[test]) +9 ([#2717](https://github.com/travisjhughes/OpenCADStudio/pull/2717), [#2753](https://github.com/travisjhughes/OpenCADStudio/pull/2753))
- [morki](https://github.com/morki): test functions (#[test]) +192; functions over 150 lines −2 ([#2826](https://github.com/travisjhughes/OpenCADStudio/pull/2826), [#2843](https://github.com/travisjhughes/OpenCADStudio/pull/2843), [#2841](https://github.com/travisjhughes/OpenCADStudio/pull/2841), [#2825](https://github.com/travisjhughes/OpenCADStudio/pull/2825), [#2824](https://github.com/travisjhughes/OpenCADStudio/pull/2824), [#2823](https://github.com/travisjhughes/OpenCADStudio/pull/2823), [#2842](https://github.com/travisjhughes/OpenCADStudio/pull/2842), [#2829](https://github.com/travisjhughes/OpenCADStudio/pull/2829), [#2844](https://github.com/travisjhughes/OpenCADStudio/pull/2844), [#2846](https://github.com/travisjhughes/OpenCADStudio/pull/2846), [#2845](https://github.com/travisjhughes/OpenCADStudio/pull/2845), [#2859](https://github.com/travisjhughes/OpenCADStudio/pull/2859), [#2883](https://github.com/travisjhughes/OpenCADStudio/pull/2883), [#2919](https://github.com/travisjhughes/OpenCADStudio/pull/2919), [#2904](https://github.com/travisjhughes/OpenCADStudio/pull/2904), [#2900](https://github.com/travisjhughes/OpenCADStudio/pull/2900), [#2893](https://github.com/travisjhughes/OpenCADStudio/pull/2893), [#2918](https://github.com/travisjhughes/OpenCADStudio/pull/2918), [#2940](https://github.com/travisjhughes/OpenCADStudio/pull/2940), [#2975](https://github.com/travisjhughes/OpenCADStudio/pull/2975), [#2964](https://github.com/travisjhughes/OpenCADStudio/pull/2964), 1 direct commit)
- [muneshtj269](https://github.com/muneshtj269): test functions (#[test]) +7 ([#2974](https://github.com/travisjhughes/OpenCADStudio/pull/2974))
- [OpenAEC-Foundation](https://github.com/OpenAEC-Foundation): test functions (#[test]) +14 ([#2768](https://github.com/travisjhughes/OpenCADStudio/pull/2768))
- [ramox81](https://github.com/ramox81): files over 3,000 lines −1; top-level Message variants −24; upward dependencies (files) −1 ([#2884](https://github.com/travisjhughes/OpenCADStudio/pull/2884), [#2899](https://github.com/travisjhughes/OpenCADStudio/pull/2899))
- [schoeller](https://github.com/schoeller): test functions (#[test]) +26; unwrap/expect/panic! in production code −3 ([#2852](https://github.com/travisjhughes/OpenCADStudio/pull/2852), [#2915](https://github.com/travisjhughes/OpenCADStudio/pull/2915), [#2983](https://github.com/travisjhughes/OpenCADStudio/pull/2983))
- [silvioteston](https://github.com/silvioteston): test functions (#[test]) +7 ([#2828](https://github.com/travisjhughes/OpenCADStudio/pull/2828))
- [surfcu](https://github.com/surfcu): test functions (#[test]) +4 ([#3025](https://github.com/travisjhughes/OpenCADStudio/pull/3025))
- [travisjhughes](https://github.com/travisjhughes): test functions (#[test]) +85; upward module pairs −1; upward dependencies (files) −58; modules that use each other −1 ([#2733](https://github.com/travisjhughes/OpenCADStudio/pull/2733), [#2765](https://github.com/travisjhughes/OpenCADStudio/pull/2765), [#2993](https://github.com/travisjhughes/OpenCADStudio/pull/2993), [#2995](https://github.com/travisjhughes/OpenCADStudio/pull/2995), [#3001](https://github.com/travisjhughes/OpenCADStudio/pull/3001), [#3002](https://github.com/travisjhughes/OpenCADStudio/pull/3002), [#3003](https://github.com/travisjhughes/OpenCADStudio/pull/3003), [#3004](https://github.com/travisjhughes/OpenCADStudio/pull/3004), [#3006](https://github.com/travisjhughes/OpenCADStudio/pull/3006), [#3007](https://github.com/travisjhughes/OpenCADStudio/pull/3007), [#3009](https://github.com/travisjhughes/OpenCADStudio/pull/3009))
- [turbuczn](https://github.com/turbuczn): test functions (#[test]) +7 ([#2760](https://github.com/travisjhughes/OpenCADStudio/pull/2760), [#2908](https://github.com/travisjhughes/OpenCADStudio/pull/2908), [#2905](https://github.com/travisjhughes/OpenCADStudio/pull/2905), [#2898](https://github.com/travisjhughes/OpenCADStudio/pull/2898), [#2897](https://github.com/travisjhughes/OpenCADStudio/pull/2897))
- [tutumomo](https://github.com/tutumomo): test functions (#[test]) +3 ([#2769](https://github.com/travisjhughes/OpenCADStudio/pull/2769))
- [yztink](https://github.com/yztink): test functions (#[test]) +11 ([#2735](https://github.com/travisjhughes/OpenCADStudio/pull/2735), [#2932](https://github.com/travisjhughes/OpenCADStudio/pull/2932))

## Pick up a cleanup

### Remove a whole upward dependency

Each of these is the only use of a higher module by a lower one. Moving the item to a lower module (or passing it in) removes the dependency. Pure moves are easiest to review.

- Move `ui::overlay::TRACKING_DASH_PX` to a lower layer (or pass it in), used at [`src/command.rs:1083`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/command.rs#L1083). Removes the `command -> ui` dependency. *Size: one file.*
- Move `ui::window::table_cell_dialog::FORMAT_KINDS` to a lower layer (or pass it in), used at [`src/entities/table.rs:5824`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/entities/table.rs#L5824). Removes the `entities -> ui` dependency. *Size: one file.*
- Move `command::WorkingPlane` to a lower layer (or pass it in), used at [`src/entity_creation.rs:1025`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/entity_creation.rs#L1025). Removes the `entity_creation -> command` dependency. *Size: one file.*
- Move `app::QSelectCondition`, `app::QSelectOp` to a lower layer (or pass it in), used at [`src/filter/qselect.rs:11`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/filter/qselect.rs#L11). Removes the `filter -> app` dependency. *Size: one file.*
- Move `io::xref_model::wildcard_match_with_digits` to a lower layer (or pass it in), used at [`src/filter/compare.rs:51`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/filter/compare.rs#L51). Removes the `filter -> io` dependency. *Size: one file.*
- Move `modules::draw::modify::explode::bake_dimension_blocks` to a lower layer (or pass it in), used at [`src/io/mod.rs:2679`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/mod.rs#L2679). Removes the `io -> modules` dependency. *Size: one file.*
- Move `patreon::civil_from_days` to a lower layer (or pass it in), used at [`src/io/step.rs:541`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/step.rs#L541). Removes the `io -> patreon` dependency. *Size: one file.*
- Move `modules::registry`, `modules::CadModule` to a lower layer (or pass it in), used at [`src/plugin/registry.rs:6`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/plugin/registry.rs#L6). Removes the `plugin -> modules` dependency. *Size: one file.*
- Move `cli::gui_config` to a lower layer (or pass it in), used at [`src/scene/pipeline/mod.rs:683`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/scene/pipeline/mod.rs#L683). Removes the `scene -> cli` dependency. *Size: one file.*
- Move `plugin::entity_labels::native_edit_disabled` to a lower layer (or pass it in), used at [`src/scene/mod.rs:13074`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/scene/mod.rs#L13074). Removes the `scene -> plugin` dependency. *Size: one file.*
- Move `command::DimensionAssociationSource`, `command::TangentObject` to a lower layer (or pass it in), used at [`src/snap.rs:14`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/snap.rs#L14). Removes the `snap -> command` dependency. *Size: one file.*
- Move `io::host_bridge::is_embed_mode`, `io::host_bridge::emit_dirty` to a lower layer (or pass it in), used at [`src/sys.rs:139`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/sys.rs#L139). Removes the `sys -> io` dependency. *Size: one file.*
- Move `scene::model::image_model::register_source`, `scene::model::image_model::has_source` to a lower layer (or pass it in), used at [`src/sys.rs:408`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/sys.rs#L408). Removes the `sys -> scene` dependency. *Size: one file.*

### Replace a panic in file import or export

8 places in `src/io` stop the app if their assumption fails. Where the value comes from a file, return an error instead and add a test with a file that triggers it. *Size: a few lines each.*

- [`src/io/crs.rs:156`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/crs.rs#L156)
- [`src/io/geopdf_export.rs:381`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/geopdf_export.rs#L381)
- [`src/io/geopdf_export.rs:397`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/geopdf_export.rs#L397)
- [`src/io/geopdf_export.rs:405`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/geopdf_export.rs#L405)
- [`src/io/paper_catalog.rs:524`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/paper_catalog.rs#L524)
- [`src/io/pdf_export.rs:2509`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/pdf_export.rs#L2509)
- [`src/io/pdf_export.rs:2520`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/pdf_export.rs#L2520)
- [`src/io/svg_export.rs:811`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/svg_export.rs#L811)

### Document an unsafe block

Add a `// SAFETY:` comment saying why the block is sound (for an `unsafe fn`, a `# Safety` doc section). *Size: comments only.*

- [`src/input/spacemouse/navlib.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/input/spacemouse/navlib.rs): 24 (first at line 102)
- [`src/io/print_to_printer.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/print_to_printer.rs): 22 (first at line 218)
- [`src/app/control/spellcheck.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/app/control/spellcheck.rs): 12 (first at line 129)
- [`src/input/spacemouse/raw_input.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/input/spacemouse/raw_input.rs): 11 (first at line 35)
- [`src/io/file_association.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/file_association.rs): 11 (first at line 192)
- [`src/bin/ocs_launcher.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/bin/ocs_launcher.rs): 5 (first at line 101)
- [`src/entities/field.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/entities/field.rs): 4 (first at line 433)
- [`src/input/spacemouse/worker.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/input/spacemouse/worker.rs): 4 (first at line 13)

### Apply an automatic clippy fix

These warnings have a fix clippy can apply. One lint per pull request keeps the diff easy to review: `cargo clippy --fix --workspace --all-targets -- -A clippy::all -W <lint>`, then check the diff. *Size: mechanical.*

| Lint | Fixable warnings |
| --- | ---: |
| `clippy::chunks_exact_to_as_chunks` | 87 |
| `clippy::unnecessary_cast` | 23 |
| `clippy::items_after_test_module` | 16 |
| `clippy::cloned_ref_to_slice_refs` | 12 |
| `clippy::bool_assert_comparison` | 11 |
| `clippy::collapsible_match` | 10 |
| `clippy::useless_vec` | 10 |
| `clippy::useless_conversion` | 9 |
| `clippy::needless_return` | 8 |
| `clippy::needless_borrows_for_generic_args` | 6 |

### Add tests here

Core-layer files with the most lines no test runs, weighted by how often the file changed in the last 28 days, so a test here protects code that is actively changing. *Size: one test or more.*

| File | Lines not run by tests | Coverage | Changes in 28 days |
| --- | ---: | ---: | ---: |
| [`src/scene/mod.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/scene/mod.rs) | 2,808 | 76.6% | 161 |
| [`src/entities/dimension.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/entities/dimension.rs) | 3,109 | 55.6% | 37 |
| [`src/entities/table.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/entities/table.rs) | 2,062 | 56.2% | 27 |
| [`src/command.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/command.rs) | 476 | 65.6% | 96 |
| [`src/modules/draw/modify/trim.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/modules/draw/modify/trim.rs) | 1,973 | 58.5% | 19 |
| [`src/entities/multileader.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/entities/multileader.rs) | 1,036 | 55.4% | 37 |
| [`src/scene/modify.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/scene/modify.rs) | 1,064 | 54.5% | 28 |
| [`src/io/mod.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/mod.rs) | 526 | 69.6% | 49 |
| [`src/entities/extended.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/entities/extended.rs) | 2,170 | 2.6% | 11 |
| [`src/scene/entity.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/scene/entity.rs) | 378 | 87.9% | 59 |

**No tests yet:** 49 core-layer files are not run by any test. The largest:

- [`src/modules/insert/pdf_import.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/modules/insert/pdf_import.rs): 1,495 lines
- [`src/io/iges_import.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/iges_import.rs): 1,113 lines
- [`src/io/step_import.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/step_import.rs): 855 lines
- [`src/modules/annotate/text_edit.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/modules/annotate/text_edit.rs): 834 lines
- [`src/modules/model/polysolid_cmd.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/modules/model/polysolid_cmd.rs): 463 lines
- [`src/io/wmf_import.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/io/wmf_import.rs): 452 lines
- [`src/modules/annotate/dim_cmd.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/modules/annotate/dim_cmd.rs): 434 lines
- [`src/modules/draw/draw/face3d.rs`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/modules/draw/draw/face3d.rs): 377 lines

### Discuss splitting a long function

Larger work: propose a split in a discussion first.

- `update_inner` in [`src/app/update/mod.rs:1244`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/app/update/mod.rs#L1244): 14,295 lines
- `dispatch_styleprops` in [`src/app/commands/styleprops.rs:68`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/app/commands/styleprops.rs#L68): 4,496 lines
- `dispatch_draw` in [`src/app/commands/draw.rs:4`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/app/commands/draw.rs#L4): 3,395 lines
- `view_main` in [`src/app/view/mod.rs:779`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/app/view/mod.rs#L779): 3,093 lines
- `control_ui_action` in [`src/app/control/actions.rs:1586`](https://github.com/travisjhughes/OpenCADStudio/blob/e9141cf1a486c6797a20f7472c914550ec8b5380/src/app/control/actions.rs#L1586): 2,873 lines

## History

| Measure | coverage-health-test@e9141cf1a |
| --- | ---: |
| Upward dependencies (files) | 180 |
| Upward module pairs | 32 |
| Modules that use each other | 26 |
| Files over 3,000 lines | 59 |
| Functions over 150 lines | 532 |
| Top-level Message variants | 1,276 |
| unwrap/expect/panic! in production code | 671 |
| unwrap/expect/panic! in file import and export (src/io) | 8 |
| unsafe without a SAFETY note | 105 |
| Clippy warnings | 909 |
| Compiler warnings | 54 |
| Files rustfmt would change | 158 |
| Line coverage of the core layers (%) | 58.3 |
| Test functions (#[test]) | 6,197 |
| RustSec advisories in dependencies | 30 |
| Crates in the dependency tree | 790 |

## Why these measures

- **Upward dependencies (files)**: Lower layers that do not reach up can be built, tested and reused without the app.
- **Upward module pairs**: Each pair is a place where a lower layer depends on a higher one.
- **Modules that use each other**: Two modules that depend on each other change together and cannot be understood apart.
- **Files over 3,000 lines**: Large files are hard to review and collect merge conflicts.
- **Functions over 150 lines**: Long functions are hard to test and to change safely.
- **Top-level Message variants**: One enum for every event couples all features to the app module.
- **unwrap/expect/panic! in production code**: A panic closes the app and can lose unsaved work; returning an error lets the user recover.
- **unwrap/expect/panic! in file import and export (src/io)**: A damaged or unusual drawing, or a failed export, should give an error message, never a crash.
- **unsafe without a SAFETY note**: A SAFETY note records why the code is sound, so later changes keep it sound.
- **Clippy warnings**: Clippy's default lints catch common mistakes and unclear code.
- **Compiler warnings**: With zero warnings, a new one is noticed.
- **Files rustfmt would change**: One format means diffs show only real changes.
- **Line coverage of the core layers (%)**: Every line a test runs is a line a change cannot silently break.
- **Test functions (#[test])**: Tests let contributors change code without fear of breaking it.
- **RustSec advisories in dependencies**: Known vulnerable or unmaintained crates.
- **Crates in the dependency tree**: Each crate adds build time and supply-chain risk.
