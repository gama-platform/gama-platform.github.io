---
title: "Preference changes from GAMA 2025-06"
---


## Versions and scope

This page compares the final 2025-06 release, [`2025.06.4`](https://github.com/gama-platform/gama/blob/ab35ccb69a12b3e2ac9e0b902662f24a82367995/gama.core/src/gama/core/common/preferences/GamaPreferences.java) (3 July 2025), with the `main` snapshot at [`0d062a5f`](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.api/src/gama/api/utils/prefs/GamaPreferences.java) (2 December 2026). At the time of this comparison, the latest published version was the **prerelease** [`2026.11.1`](https://github.com/gama-platform/gama/releases/tag/2026.11.1) (23 November 2026); its preference declarations match this snapshot except that `pref_navigator_hidden_folders` was added afterwards. It is marked **Added (main only)** below.

The inventory covers GAMA's registered `Pref` settings at the pinned snapshots, including hidden settings, optional UI/plugin settings and the per-theme preferences generated for syntax highlighting. Registration of some entries depends on the corresponding UI or plugin being initialized. It does not claim to inventory arbitrary Eclipse, operating-system or third-party plug-in preferences. A registration with no application use in either snapshot is omitted from the tables; two hidden color preferences remain listed because they were used in 2025.

There are **188** registered keys in 2025, **297** in 2026.11.1, and **297** in the `main` snapshot: **117 added**, **8 deleted**, and **180 retained** compared with 2025. Of the retained keys, **42** have changed defaults (including 33 syntax colors), **41** have changed names, and **14** changed hidden/visible status in the full preferences dialog. No retained key changed its GAML exposure flag. In 2026.11.1, one fewer key is added than in this `main` snapshot.

For practical upgrade choices, see [Preferences and defaults in the migration guide](Migrating-from-2025-06#preferences-and-defaults). The [detailed CSV](https://raw.githubusercontent.com/wiki/gama-platform/gama/Preference-changes-2025-06-to-2026.csv) includes types, raw expressions and source-use evidence.

## How to read the tables

* **Code** is the persistent key and, when exposed, the GAML name in `gama.<code>`. It is not the Java field name.
* **Name** is the current label, or the 2025 label for a deleted preference. **Former name** is populated only when the label of a retained key changed. Labels containing `<number>` or `<dark or light>` are determined at runtime.
* **Default** means the declared fallback, not the value currently stored on a user's machine. An unchanged value appears once; otherwise the cell shows `2025 → current`. A dash means the key was not registered in that version. `Default changed` is only evaluated for retained keys. Color values are RGB hex; `null`, theme-derived values and OS/JVM-dependent values are identified explicitly.
* **UI** refers to the full GAMA preferences dialog: **V** visible, **v** visible in the full application but excluded from Player, **H** hidden from that dialog, **B** exposed through a syntax bold/italic button despite its hidden registry flag, and **—** not registered. Hidden settings may still be accessible elsewhere, e.g. in editor or navigator menus. Visible controls can also be disabled conditionally. Player availability is shown only for the current snapshot.
* **GAML** is the preference's `inGaml` flag: **Y** exposed, **N** not exposed, **—** not registered. Actual availability also depends on initialization.
* **Use** is a static source audit: **Y** a production-code or dynamic editor reference was found; **C** a change callback was found but no direct field read; **?** no application reference was found; **—** not registered. This is not proof of dead code: indirect access, optional plug-ins and external GAML models can use a key. The companion CSV includes representative source evidence.

## Migration observations

* A stored value takes precedence over a newly declared default. In 2025, saving the preferences dialog wrote every displayed preference, including values the user may never have changed. The startup migration therefore removes a saved value only when it exactly matches that key's 2025 default; a deliberately chosen value identical to the old default cannot be distinguished and will also adopt the new default. Customized values are retained, and JVM `-D` overrides continue to take precedence.
* The current API already captures the declared default in [`Pref.getDefaultValue()`](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.api/src/gama/api/utils/prefs/Pref.java#L569-L575). The GAML [`reset_preference`](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.api/src/gama/api/kernel/PlatformAgent.java#L566-L583) action is restricted to GAML-exposed preferences; the preferences dialog also provides per-setting reversion. These are building blocks, not an automatic migration plan.
* `pref_date_custom_formatter` changed from `yyyy-MM-dd HH:mm:ss` to `uuuu-MM-dd HH:mm:ss`, even though both declarations refer to a constant named `DEFAULT_FORMAT`. `pref_chart_quality` changed from `0.8` to `1.5` and its label now describes a raster scale. The simulation palette changed from `Diverging (11 colors)` to `Swiss`; the current palette-selection code still recognizes legacy names beginning with `Diverging`.
* `pref_workspace_path` and `pref_workspace_remember` are **newly registered** in 2026 but their keys were already used directly by the 2025 workspace chooser, with fallbacks of `~/Gama_Workspace` and `false`, respectively. They are not entirely new persisted settings. The unregistered `pref_workspace_list` key also persists recent workspace paths in both versions, with an empty-string fallback; it is not included in the registered-key counts.
* The startup migration compares saved syntax colors with their 2025 defaults separately for each theme. If any color differs, it keeps that theme's saved colors and sets its hidden `pref_syntax_use_default_colors_*` switch to `false`; otherwise, matching old defaults are removed so the GAMA 2026 palette applies. An existing `false` switch is retained when the saved colors match the old defaults.
* The hidden error and warning text-color preferences were used by the 2025 error view but had no current application references. They are removed from the current source, and remain documented here as historical settings; the error view now uses its normal theme styling. A separate unused declaration with no application use in either snapshot is omitted from the tables and removed from the source.
* `pref_menu_operators_sort2` is declared as `IType.STRING` despite its Java field and default being boolean in both versions. Do not assume its declared type and default are mutually compatible when designing a reset.

## Complete inventory

### Interface

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `dialog_location` | Location of the preferences dialog on screen |  | Retained | `{-1, -1}` | No | H → H | N → N | Y → Y |
| `dialog_size` | Size of the preferences dialog on screen |  | Retained | `{-1, -1}` | No | H → H | N → N | Y → Y |
| `dialog_tab` | Tab selected in the preferences dialog |  | Retained | `-1` | No | H → H | N → N | Y → Y |
| `pref_append_simulation_name` | Append the name of simulations to their outputs |  | Retained | `false` | No | V → V | Y → Y | Y → Y |
| `pref_ask_outdated` | Ask before using a workspace created by another version |  | Retained | `true` | No | V → v | N → N | Y → Y |
| `pref_ask_rebuild` | Ask before rebuilding a corrupted workspace |  | Retained | `true` | No | V → v | N → N | Y → Y |
| `pref_confirm_clean_and_update` | Confirm before cleaning and updating the workspace |  | Added | — → `true` | — | — → v | — → N | — → Y |
| `pref_console_buffer` | Max. number of characters to keep when paused (-1 = unlimited) |  | Retained | `20000` | No | V → V | Y → Y | Y → Y |
| `pref_console_size` | Max. number of characters to display (-1 = unlimited) |  | Retained | `20000` | No | V → V | Y → Y | Y → Y |
| `pref_console_wrap` | Wrap long lines (can slow down output) |  | Retained | `false` | No | V → V | Y → Y | Y → Y |
| `pref_default_experiment` | Experiment to run |  | Retained | `""` | No | V → v | N → N | Y → Y |
| `pref_default_model` | Model to open |  | Retained | `file placeholder: "Enter path"` | No | V → v | N → N | Y → Y |
| `pref_editors_highlight` | Highlight in yellow the title of value editors when they change |  | Retained | `true` | No | H → H | N → N | Y → Y |
| `pref_image_background_color` | Image viewer background color |  | Retained | `white` | No | H → H | N → N | Y → Y |
| `pref_keep_console` | Keep the console contents between experiments |  | Added | — → `true` | — | — → V | — → Y | — → Y |
| `pref_keep_navigator_state` | Maintain the state of the navigator across sessions |  | Retained | `true` | No | H → H | N → N | Y → Y |
| `pref_menu_colors_group` | Group colors |  | Retained | `false` | No | H → H | N → N | Y → Y |
| `pref_menu_colors_reverse` | Reverse order |  | Retained | `false` | No | H → H | N → N | Y → Y |
| `pref_menu_colors_sort` | Sort colors menu by |  | Retained | `"RGB value"` | No | V → H | N → N | Y → Y |
| `pref_menu_operators_sort2` | Sort operators menu by |  | Retained | `true` | No | H → H | N → N | Y → Y |
| `pref_menu_size` | Break down agents in menus every |  | Retained | `50` | No | V → H | N → N | Y → Y |
| `pref_navigator_display_date` | Display modification dates in navigator |  | Added | — → `false` | — | — → H | — → N | — → Y |
| `pref_navigator_display_hidden` | Display hidden files in navigator |  | Retained | `false` | No | H → H | N → N | Y → Y |
| `pref_navigator_display_metadata` | Display metadata in navigator |  | Retained | `true` | No | H → H | N → N | Y → Y |
| `pref_navigator_display_outline` | Display the outline of GAML files in navigator |  | Retained | `false` | No | H → H | N → N | Y → Y |
| `pref_navigator_display_plugin` | Display contributing plugin in navigator |  | Added | — → `false` | — | — → H | — → N | — → Y |
| `pref_navigator_hidden_folders` | Top-level folders hidden in navigator |  | Added (main only) | — → `""` | — | — → H | — → N | — → Y |
| `pref_navigator_icon_set` | Navigator icons |  | Added | — → `"Outline"` | — | — → v | — → N | — → Y |
| `pref_navigator_link_with_editor` | Keep the navigator in sync with the editor |  | Added | — → `true` | — | — → H | — → N | — → Y |
| `pref_navigator_recent_first` | Sort most recent resources first in navigator |  | Added | — → `false` | — | — → H | — → N | — → Y |
| `pref_navigator_search_models_only` | Restrict navigator title search to models |  | Added | — → `false` | — | — → H | — → N | — → Y |
| `pref_navigator_search_titles` | Search only titles in navigator |  | Added | — → `true` | — | — → H | — → N | — → Y |
| `pref_shapefile_background_color` | Shapefile viewer fill color |  | Retained | `lightgray` | No | H → H | N → N | Y → Y |
| `pref_shapefile_line_color` | Shapefile viewer line color |  | Retained | `black` | No | H → H | N → N | Y → Y |
| `pref_show_model_export_confirmation` | Show model export confirmation |  | Added | — → `true` | — | — → H | — → N | — → Y |
| `pref_simulation_color` | Pivot color of simulations |  | Retained | `#40E0D0` | No | V → V | Y → Y | Y → Y |
| `pref_simulation_colors` | Default color scheme for simulations in UI |  | Retained | `"Diverging (11 colors)"` → `"Swiss"` | Yes | V → V | Y → Y | Y → Y |
| `pref_startup_model` | Open a model |  | Retained | `false` | No | V → v | N → N | Y → Y |
| `pref_theme_background_dark` | Dark theme background (requires restart) |  | Added | — → `#262B2A` | — | — → V | — → N | — → Y |
| `pref_theme_background_light` | Light theme background (requires restart) |  | Added | — → `#F8F6F0` | — | — → V | — → N | — → Y |
| `pref_theme_custom_backgrounds` | Use custom theme backgrounds (requires restart) |  | Added | — → `false` | — | — → V | — → N | — → Y |
| `pref_theme_follow` | Follow the theme of the OS (currently &lt;dark or light&gt;) |  | Retained | `Eclipse/system setting; fallback true` | No | V → V | N → N | Y → Y |
| `pref_theme_light` | Theme to apply (requires restart) |  | Retained | `true` | No | V → V | N → N | Y → Y |
| `pref_workspace_path` | Workspace directory to use |  | Added | — → `last workspace; fallback ~/Gama_Workspace` | — | — → v | — → N | — → Y |
| `pref_workspace_remember` | Remember previously launched workspace |  | Added | — → `false` | — | — → v | — → N | — → Y |

### Editors

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `pref_editor_ask_save` | Ask before saving each file |  | Retained | `false` | No | V → v | N → N | Y → Y |
| `pref_editor_background_color` | Background color of editors |  | Retained | `null (theme default)` | No | V → H | N → N | Y → Y |
| `pref_editor_close_curly` | Automatically close curly brackets — &#123;..} |  | Retained | `true` | No | V → H | N → N | Y → Y |
| `pref_editor_close_double` | Automatically close double quotes — ".." |  | Retained | `true` | No | V → H | N → N | Y → Y |
| `pref_editor_close_parentheses` | Automatically close parentheses — (..) |  | Retained | `true` | No | V → H | N → N | Y → Y |
| `pref_editor_close_quote` | Automatically close single quotes — '..' |  | Retained | `true` | No | V → H | N → N | Y → Y |
| `pref_editor_close_square` | Automatically close square brackets — [..] |  | Retained | `true` | No | V → H | N → N | Y → Y |
| `pref_editor_collapse_buttons` | Use a menu when the buttons exceed the width of the editor |  | Retained | `true on Linux; false elsewhere` | No | V → v | N → N | Y → Y |
| `pref_editor_drag_resources` | Drag files and resources as references in GAML files |  | Retained | `true` | No | V → v | N → N | Y → Y |
| `pref_editor_enable_infos` | Show information markers in the editor |  | Retained | `true` | No | H → H | N → N | Y → Y |
| `pref_editor_enable_warnings` | Show warning markers in the editor |  | Retained | `true` | No | H → H | N → N | Y → Y |
| `pref_editor_experiment_menu` | Display experiments as |  | Retained | `false` | No | V → v | N → N | Y → Y |
| `pref_editor_font` | Font of editors |  | Retained | `null (system default)` | No | V → v | N → N | Y → Y |
| `pref_editor_mark_occurrences` | Mark occurrences of symbols |  | Retained | `true` | No | V → H | N → N | Y → Y |
| `pref_editor_mining` | Inline errors, warnings and information messages |  | Retained | `true` | No | V → v | N → N | Y → Y |
| `pref_editor_perspective_hide` | Hide editors when switching to simulation perspective |  | Retained | `true` | No | V → v | N → N | Y → Y |
| `pref_editor_perspective_save` | Save editors when switching perspectives |  | Retained | `true` | No | V → v | N → N | Y → Y |
| `pref_editor_recompile_delay` | Wait before rereading code and updating the model (ms) |  | Added | — → `0` | — | — → v | — → N | — → Y |
| `pref_editor_save_all` | Save editors before lauching an experiment |  | Retained | `true` | No | V → v | N → N | Y → Y |
| `pref_editor_save_format` | Apply formatting on save |  | Retained | `false` | No | V → v | N → N | Y → Y |
| `pref_editor_surround_selected` | Surround selected text with the matching character when &#123; [ ( " ' &lt; is pressed |  | Retained | `true` | No | V → H | N → N | Y → Y |
| `pref_editor_validation_delay` | Additional wait before checking for errors (ms) |  | Added | — → `0` | — | — → v | — → N | — → Y |

### Execution

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `pref_check_memory` | Emit a warning when memory is low |  | Retained | `true` | No | H → H | Y → Y | Y → Y |
| `pref_display_show_errors` | Show errors thrown in displays and outputs |  | Retained | `false` | No | V → V | Y → Y | Y → Y |
| `pref_display_synchronized` | Synchronize outputs with the simulation |  | Retained | `false` | No | V → H | Y → Y | Y → Y |
| `pref_error_text_color` | Text color of errors |  | Retained | `theme-derived error color` | No | H → H | N → N | Y → ? |
| `pref_errors_display` | Show execution errors |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_errors_in_editor` | Show errors in editors |  | Retained | `true` | No | V → v | Y → Y | Y → Y |
| `pref_errors_number` | Number of errors to display |  | Retained | `10` | No | V → V | Y → Y | Y → Y |
| `pref_errors_recent_first` | Display most recent first |  | Retained | `true` | No | H → H | Y → Y | Y → Y |
| `pref_errors_stop` | Stop simulation at first error |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_errors_warnings_errors` | Treat warnings as errors |  | Retained | `false` | No | V → v | Y → Y | Y → Y |
| `pref_experiment_ask_closing` | Ask to close the previous experiment when launching a new one |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_experiment_auto_run` | Auto-run experiments when they are launched |  | Retained | `false` | No | V → H | Y → Y | Y → Y |
| `pref_experiment_expand_params` | Automatically expand the parameters categories |  | Retained | `false` → `true` | Yes | V → V | Y → Y | Y → Y |
| `pref_experiment_type_slider` | Scale of the step duration slider | Incrementation of the step duration slider | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_failed_tests` | Only display unsuccessful tests | Only display failed and aborted tests | Retained | `false` | No | V → v | Y → Y | Y → Y |
| `pref_isolated_tests` | Run tests in a separate headless process |  | Added | — → `false` | — | — → v | — → N | — → Y |
| `pref_memory_action` | When running out of memory in an experiment, GAMA should |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_memory_frequency` | Interval (in seconds) at which memory should be monitored |  | Retained | `2` | No | V → V | Y → Y | Y → Y |
| `pref_memory_max` | "The max. memory allocated in Megabytes. It can be modified in Eclipse (developer version) or in Gama.ini file" / "Maximum memory allocated in Mb (requires to restart GAMA)" |  | Retained | `GAMA.ini maximum heap, or JVM maximum heap` | No | V → v | N → N | Y → Y |
| `pref_memory_threshold` | Emit a warning when the percentage of available memory is under |  | Retained | `20` | No | V → V | Y → Y | Y → Y |
| `pref_monitors_in_parameters` | Display monitors in the parameters view |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_parallel_threads` | Max. number of threads to use (available processors: &lt;number&gt;) |  | Retained | `4` | No | V → V | Y → Y | Y → Y |
| `pref_rng_in_parameters` | Include random number generation parameters in the parameters view |  | Retained | `false` | No | V → V | Y → Y | Y → Y |
| `pref_start_tests` | Run tests at each start of the platform |  | Retained | `false` | No | V → v | N → N | Y → Y |
| `pref_test_timeout` | Test experiment timeout (seconds) |  | Added | — → `10` | — | — → v | — → Y | — → Y |
| `pref_tests_sorted` | Sorts the results of tests by severity |  | Retained | `false` | No | V → v | N → N | Y → Y |
| `pref_tests_use_ui_console` | Show test output in the UI console |  | Added | — → `false` | — | — → v | — → N | — → Y |
| `pref_user_tests` | Include user-defined tests in the tests suite |  | Retained | `false` | No | V → v | N → N | Y → Y |
| `pref_warning_text_color` | Text color of warnings |  | Retained | `theme-derived warning color` | No | H → H | N → N | Y → ? |

### Displays

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `pref_chart_background_color` | Custom default chart background color |  | Added | — → `#F8F6F0` | — | — → V | — → Y | — → Y |
| `pref_chart_color_palette` | Default color palette for chart series |  | Added | — → `"Swiss"` | — | — → V | — → Y | — → Y |
| `pref_chart_continue_drawing` | Continue to draw charts when in Modeling perspective |  | Added | — → `true` | — | — → v | — → Y | — → Y |
| `pref_chart_grid_color` | Default chart axes and gridlines color |  | Added | — → `#D2D7DC` | — | — → V | — → Y | — → Y |
| `pref_chart_label_font` | Default chart label font face |  | Added | — → `"SansSerif"` | — | — → V | — → Y | — → Y |
| `pref_chart_label_font_size` | Default chart label font size |  | Added | — → `11` | — | — → V | — → Y | — → Y |
| `pref_chart_line_thickness` | Default thickness of series lines |  | Added | — → `2.0` | — | — → V | — → Y | — → Y |
| `pref_chart_match_display_bg` | Chart background follows default display background |  | Added | — → `true` | — | — → V | — → Y | — → Y |
| `pref_chart_pivot_color` | Pivot color when using 'Based on pivot color' scheme |  | Added | — → `#1F78B4` | — | — → V | — → Y | — → Y |
| `pref_chart_quality` | Chart raster scale (1 = native resolution, 2 = supersampling; higher uses more resources) | Graphical resolution of the charts in OpenGL (from 0, small and fast, to 1, best but consuming lots of resources) | Retained | `0.8` → `1.5` | Yes | V → V | Y → Y | Y → Y |
| `pref_chart_series_style` | Default style for chart series |  | Added | — → `"line"` | — | — → V | — → Y | — → Y |
| `pref_chart_show_gridlines` | Display grid lines on charts |  | Added | — → `true` | — | — → V | — → Y | — → Y |
| `pref_chart_show_markers` | Display markers on chart series |  | Added | — → `true` | — | — → V | — → Y | — → Y |
| `pref_chart_text_color` | Default chart text color |  | Added | — → `#2C3E50` | — | — → V | — → Y | — → Y |
| `pref_chart_title_font` | Default chart title font face |  | Added | — → `"SansSerif"` | — | — → V | — → Y | — → Y |
| `pref_chart_title_font_size` | Default chart title font size |  | Added | — → `14` | — | — → V | — → Y | — → Y |
| `pref_display_antialias` | Apply antialiasing |  | Retained | `false` | No | V → V | Y → Y | Y → Y |
| `pref_display_background_color` | Default background color ('background' facet of 'display') |  | Retained | `#FFFFFF` → `#F8F6F0` | Yes | V → V | Y → Y | Y → Y |
| `pref_display_camera` | Default camera to use when none is specified |  | Retained | `"From above"` | No | V → V | Y → Y | Y → Y |
| `pref_display_cap_fps` | Limit the number of frames per second if you experience stuttering in the rendering |  | Retained | `false` | No | V → v | Y → Y | Y → Y |
| `pref_display_continue_drawing` | Continue to draw displays when in Modeling perspective |  | Retained | `false` | No | V → v | Y → Y | Y → Y |
| `pref_display_default2` | Default rendering method |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_display_default_color` | Default color of agents |  | Retained | `yellow` → `#28516A` | Yes | V → V | Y → Y | Y → Y |
| `pref_display_default_font` | Default font to use in 'draw' |  | Retained | `Helvetica, plain, 12` | No | V → V | Y → Y | Y → Y |
| `pref_display_default_shape` | Defaut shape of agents |  | Retained | `"shape"` | No | V → V | Y → Y | Y → Y |
| `pref_display_default_size` | Default size of agents |  | Retained | `1.0` | No | V → V | Y → Y | Y → Y |
| `pref_display_fast_snapshot` | Enable fast snapshots (uncomplete when the display is obscured by others but much faster) |  | Retained | `false` | No | V → V | Y → Y | Y → Y |
| `pref_display_highlight_color` | Default highlight color |  | Retained | `#00C8C8` → `#C75D36` | Yes | V → V | Y → Y | Y → Y |
| `pref_display_keyboard_factor` | Set the sensitivity of the keyboard movements  (0 for slow, 1 for fast) |  | Retained | `0.5` | No | V → V | Y → Y | Y → Y |
| `pref_display_light_intensity` | Set the default intensity of the lights (from 0, dark, to 255, light) |  | Retained | `160` → `180` | Yes | V → V | Y → Y | Y → Y |
| `pref_display_line_width` | Default line width (facet 'width' of 'draw'). Note that this attribute is not supported by all OpenGL implementations |  | Retained | `1` | No | V → V | Y → Y | Y → Y |
| `pref_display_max_fps` | Max. number of frames per second |  | Retained | `60` | No | V → v | Y → Y | Y → Y |
| `pref_display_memorize_charts` | Keep chart values in memory (to save them as CSV) or not (to lower memory usage) |  | Retained | `true` | No | V → v | Y → Y | Y → Y |
| `pref_display_mesh_max_cells` | Max. number of cells of a field displayed in OpenGL (larger fields are downsampled; 0 = no limit) |  | Added | — → `2000000` | — | — → V | — → Y | — → Y |
| `pref_display_mouse_factor` | Set the sensitivity of the mouse/trackpad movements  (0 for slow, 1 fast) |  | Retained | `0.5` | No | V → V | Y → Y | Y → Y |
| `pref_display_no_java2d_acceleration` | Disable acceleration for Java2D (necessary on some configurations) |  | Retained | `false` | No | V → v | Y → Y | Y → Y |
| `pref_display_numkeyscam` | Use Numeric Keypad (2,4,6,8) for camera interaction |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_display_preparation_diagnostics` | Log display preparation diagnostics |  | Added | — → `false` | — | — → v | — → Y | — → Y |
| `pref_display_show_border` | Display a border around display views |  | Retained | `false` | No | H → H | Y → Y | Y → Y |
| `pref_display_show_overlay` | Show the display bottom overlay |  | Retained | `false` | No | H → H | Y → Y | Y → Y |
| `pref_display_show_referential` | Draw 3D axes |  | Retained | `true` | No | H → H | Y → Y | Y → Y |
| `pref_display_show_rotation` | Draw rotation axes |  | Retained | `true` | No | H → V | Y → Y | Y → Y |
| `pref_display_show_toolbar` | Show the display top toolbar |  | Retained | `true` | No | H → H | Y → Y | Y → Y |
| `pref_display_slice_number` | Number of slices of circular geometries in OpenGL (the higher the more resources consuming) |  | Retained | `16` | No | V → v | Y → Y | Y → Y |
| `pref_display_use_cache` | Use GAMA image cache when building textures in OpenGL (potentially faster when running several simulations, but uses more memory) |  | Retained | `true` | No | V → v | Y → Y | Y → Y |
| `pref_display_view_layout` | Default layout of display views |  | Retained | `"Split"` | No | V → V | Y → Y | Y → Y |
| `pref_display_visible_agents` | Only display visible agents in OpenGL (faster, may create visual oddities) |  | Retained | `false` | No | V → v | Y → Y | Y → Y |
| `pref_display_visible_faces` | Draw only the 'external' faces of objects in OpenGL |  | Retained | `false` | No | V → v | Y → Y | Y → Y |
| `pref_display_zoom_factor` | Set the zoom factor (0 for slow, 1 fast) |  | Retained | `0.5` | No | V → V | Y → Y | Y → Y |
| `pref_opengl_diagnostics` | Log OpenGL rendering diagnostics |  | Added | — → `false` | — | — → v | — → Y | — → Y |
| `pref_opengl_map_order` | In OpenGL, draw world layers in map order instead of using 3D depth |  | Added | — → `false` | — | — → v | — → Y | — → Y |
| `pref_opengl_z_factor` | Increment factor (from 0, none, to 1, max) |  | Retained | `0.05` | No | V → v | Y → Y | Y → Y |
| `pref_opengl_z_fighting` | In OpenGL, add a small increment to the z ordinate of objects and layers to fight visual artefacts |  | Retained | `true` | No | V → v | Y → Y | Y → Y |
| `pref_texture_orientation` | In OpenGL, orient the textures according to the geometry on which they are displayed (may create visual oddities) |  | Retained | `true` | No | V → v | Y → Y | Y → Y |

### Network

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `pref_enable_server` | Enable GAMA server mode | Enable GAMA Server mode | Retained | `true` → `false` | Yes | V → V | Y → Y | Y → Y |
| `pref_external_browser` | Browser to open to display web links (in documentation or text statements) |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_http_connect_timeout` | Connection timeout (in ms) |  | Retained | `20000` | No | V → V | Y → Y | Y → Y |
| `pref_http_empty_cache` | Empty the local cache of files downloaded from the web |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_http_read_timeout` | Read timeout (in ms) |  | Retained | `20000` | No | V → V | Y → Y | Y → Y |
| `pref_http_retry_number` | Number of times to retry if connection cannot be established |  | Retained | `3` | No | V → V | Y → Y | Y → Y |
| `pref_server_command_queue_size` | Maximum number of simultaneous commands an experiment can accept through GAMA server. |  | Added | — → `50` | — | — → V | — → Y | — → Y |
| `pref_server_console` | Send console outputs to clients |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_server_log` | Log all GAMA server exchanges |  | Added | — → `false` | — | — → V | — → Y | — → Y |
| `pref_server_log_directory` | Server exchange log directory (restart required) |  | Added | — → `~/.gama/server-logs` | — | — → V | — → Y | — → Y |
| `pref_server_no_delay` | Sets the TCP_NODELAY option to true for GAMA server | Sets the TCP_NODELAY option to true for gama server | Retained | `false` | No | V → V | Y → Y | Y → Y |
| `pref_server_ping` | Interval between two pings (-1 to disable) |  | Retained | `10000` | No | V → V | Y → Y | Y → Y |
| `pref_server_port` | Port to which GAMA server is listening | Port to which GAMA Server is listening | Retained | `1000` | No | V → V | Y → Y | Y → Y |

### Data and Operators

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `pref_csv_separator` | Default separator for fields |  | Retained | `","` | No | V → V | Y → Y | Y → Y |
| `pref_csv_string_qualifier` | Default separator for strings |  | Retained | `"\""` | No | V → V | Y → Y | Y → Y |
| `pref_date_custom_formatter` | Custom date pattern (https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#patterns) |  | Retained | `"yyyy-MM-dd HH:mm:ss"` → `"uuuu-MM-dd HH:mm:ss"` | Yes | V → V | Y → Y | Y → Y |
| `pref_date_default_formatter` | Default date pattern for writing dates (i.e. string(date1)) |  | Retained | `"CUSTOM"` | No | V → V | Y → Y | C → C |
| `pref_date_starting_date` | Default starting date of models |  | Retained | `Unix epoch at the current system UTC offset` | No | V → V | Y → Y | Y → Y |
| `pref_date_time_step` | Default time step of models |  | Retained | `1` | No | V → V | Y → Y | Y → Y |
| `pref_gis_auto_crs` | Let GAMA find which CRS to use to project GIS data |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_gis_default_crs` | ...or use the following EPSG code (the one that will also be used if no projection information is found) |  | Retained | `32648` | No | V → V | Y → Y | Y → Y |
| `pref_gis_initial_crs` | ...or use the following CRS (EPSG code) |  | Retained | `4326` | No | V → V | Y → Y | Y → Y |
| `pref_gis_output_crs` | ... or use this following CRS (EPSG code) |  | Retained | `4326` | No | V → V | Y → Y | Y → Y |
| `pref_gis_same_crs` | When no .prj file or CRS is supplied, consider GIS data to be already projected in this CRS |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_gis_save_crs` | When no CRS is provided, save the GIS data with the current CRS |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_json_infinity_as_string` | Write and parse #infinity as |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_json_int_overflow_as_double` | In case of an int overflow, parse the item as a |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_json_nan_as_string` | Write and parse #nan as |  | Retained | `true` | No | V → V | Y → Y | Y → Y |
| `pref_optimize_quadtree` | Create spatial indexes lazily (experimental) | Optimize spatial queries: add agents only when necessary in the quadtree (still experimental) | Retained | `false` | No | V → v | Y → Y | Y → Y |
| `pref_rng_default_seed` | Default seed value (0 is undefined) |  | Retained | `1` | No | V → V | Y → Y | Y → Y |
| `pref_rng_define_seed` | Define a default seed |  | Retained | `false` | No | V → V | Y → Y | Y → Y |
| `pref_rng_name` | Default random number generator |  | Retained | `"mersenne"` | No | V → V | Y → Y | Y → Y |
| `pref_save_buffering_strategy` | Default buffering strategy for the save statement |  | Retained | `"no_buffering"` | No | V → v | Y → Y | Y → Y |
| `pref_shapefiles_in_memory` | Mapping and caching of shapefiles in memory (optimises access to shapefile data in exchange for increased memory usage). Disable this property if you are dealing with shapefiles that change frequently |  | Retained | `true` | No | V → v | Y → Y | Y → Y |
| `pref_write_buffering_strategy` | Default buffering strategy for the write statement |  | Retained | `"no_buffering"` | No | V → v | Y → Y | Y → Y |

### Advanced

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `pref_cast_container_contents` | Cast container elements to their declared type |  | Added | — → `true by default; JVM flag may override` | — | — → H | — → Y | — → C |
| `pref_optimize_constant_expressions` | Optimize constant expressions (experimental, performs a rebuild of models) |  | Retained | `false` | No | H → H | Y → Y | Y → Y |
| `pref_point_tolerance` | Tolerance for the comparison of points |  | Retained | `0.0` | No | V → H | Y → Y | Y → Y |
| `pref_required_plugins` | Automatically add the plugins required to compile and run a model when editing it |  | Retained | `false` | No | H → H | N → N | Y → Y |

### Editor syntax highlighting

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `pref_assignment_bold_dark` | Assignment sign bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_assignment_bold_light` | Assignment sign bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_assignment_color_dark` | Assignment sign | dark theme Assignment sign color | Retained | `#FFFFFF` → `#A0A6AD` | Yes | V → v | N → N | Y → Y |
| `pref_assignment_color_light` | Assignment sign | light theme Assignment sign color | Retained | `#323232` → `#57606A` | Yes | V → v | N → N | Y → Y |
| `pref_assignment_italic_dark` | Assignment sign italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_assignment_italic_light` | Assignment sign italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_background_color_dark` | Background |  | Added | — → `#1E2227 (or legacy/selected theme)` | — | — → v | — → N | — → Y |
| `pref_background_color_light` | Background |  | Added | — → `#FFFFFF (or legacy/selected theme)` | — | — → v | — → N | — → Y |
| `pref_binary_bold_dark` | Operator & action call bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_binary_bold_light` | Operator & action call bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_binary_color_dark` | Operator & action call | dark theme Operator & action call color | Retained | `#A3E622` → `#61AFEF` | Yes | V → v | N → N | Y → Y |
| `pref_binary_color_light` | Operator & action call | light theme Operator & action call color | Retained | `#2E5D4E` → `#0550AE` | Yes | V → v | N → N | Y → Y |
| `pref_binary_italic_dark` | Operator & action call italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_binary_italic_light` | Operator & action call italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_comment_bold_dark` | Comment bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_comment_bold_light` | Comment bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_comment_color_dark` | Comment | dark theme Comment color | Retained | `#388EC1` → `#7F8C8D` | Yes | V → v | N → N | Y → Y |
| `pref_comment_color_light` | Comment | light theme Comment color | Retained | `#3F7F5F` → `#6E7781` | Yes | V → v | N → N | Y → Y |
| `pref_comment_italic_dark` | Comment italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_comment_italic_light` | Comment italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_default_bold_dark` | Default bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_default_bold_light` | Default bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_default_color_dark` | Default | dark theme Default color | Retained | `#FFFFFF` → `#ABB2BF` | Yes | V → v | N → N | Y → Y |
| `pref_default_color_light` | Default | light theme Default color | Retained | `#000000` → `#1F2328` | Yes | V → v | N → N | Y → Y |
| `pref_default_italic_dark` | Default italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_default_italic_light` | Default italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_facet_bold_dark` | Facet key bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_facet_bold_light` | Facet key bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_facet_color_dark` | Facet key | dark theme Facet key color | Retained | `#F39F3E` → `#E06C75` | Yes | V → v | N → N | Y → Y |
| `pref_facet_color_light` | Facet key | light theme Facet key color | Retained | `#9A4847` → `#B03A84` | Yes | V → v | N → N | Y → Y |
| `pref_facet_italic_dark` | Facet key italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_facet_italic_light` | Facet key italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_field_bold_dark` | Field bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_field_bold_light` | Field bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_field_color_dark` | Field | dark theme Field color | Retained | `#5EC6A3` | No | V → v | N → N | Y → Y |
| `pref_field_color_light` | Field | light theme Field color | Retained | `#7D7D00` → `#2C5D63` | Yes | V → v | N → N | Y → Y |
| `pref_field_italic_dark` | Field italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_field_italic_light` | Field italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_keyword_bold_dark` | Statement keyword bold |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_keyword_bold_light` | Statement keyword bold |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_keyword_color_dark` | Statement keyword | dark theme Statement keyword color | Retained | `#CC6C1D` → `#C678DD` | Yes | V → v | N → N | Y → Y |
| `pref_keyword_color_light` | Statement keyword | light theme Statement keyword color | Retained | `#7F0055` → `#8E44AD` | Yes | V → v | N → N | Y → Y |
| `pref_keyword_italic_dark` | Statement keyword italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_keyword_italic_light` | Statement keyword italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_number_bold_dark` | Literal constant bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_number_bold_light` | Literal constant bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_number_color_dark` | Literal constant | dark theme Literal constant color | Retained | `#6796BA` → `#D19A66` | Yes | V → v | N → N | Y → Y |
| `pref_number_color_light` | Literal constant | light theme Literal constant color | Retained | `#7D7D7D` → `#B55309` | Yes | V → v | N → N | Y → Y |
| `pref_number_italic_dark` | Literal constant italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_number_italic_light` | Literal constant italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_pragma_bold_dark` | Pragma bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_pragma_bold_light` | Pragma bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_pragma_color_dark` | Pragma | dark theme Pragma color | Retained | `#FFFFFF` → `#8B949E` | Yes | V → v | N → N | Y → Y |
| `pref_pragma_color_light` | Pragma | light theme Pragma color | Retained | `#7A7A7A` → `#8C959F` | Yes | V → v | N → N | Y → Y |
| `pref_pragma_italic_dark` | Pragma italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_pragma_italic_light` | Pragma italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_punctuation_bold_dark` | Punctuation character bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_punctuation_bold_light` | Punctuation character bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_punctuation_color_dark` | Punctuation character | dark theme Punctuation character color | Retained | `#B4B4B4` → `#A0A6AD` | Yes | V → v | N → N | Y → Y |
| `pref_punctuation_color_light` | Punctuation character | light theme Punctuation character color | Retained | `#000000` → `#57606A` | Yes | V → v | N → N | Y → Y |
| `pref_punctuation_italic_dark` | Punctuation character italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_punctuation_italic_light` | Punctuation character italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_reserved_bold_dark` | Reserved symbol bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_reserved_bold_light` | Reserved symbol bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_reserved_color_dark` | Reserved symbol | dark theme Reserved symbol color | Retained | `#A6A6A6` → `#C678DD` | Yes | V → v | N → N | Y → Y |
| `pref_reserved_color_light` | Reserved symbol | light theme Reserved symbol color | Retained | `#000000` → `#8E44AD` | Yes | V → v | N → N | Y → Y |
| `pref_reserved_italic_dark` | Reserved symbol italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_reserved_italic_light` | Reserved symbol italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_string_bold_dark` | String bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_string_bold_light` | String bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_string_color_dark` | String | dark theme String color | Retained | `#8DDAF8` → `#98C379` | Yes | V → v | N → N | Y → Y |
| `pref_string_color_light` | String | light theme String color | Retained | `#74A7FB` → `#116329` | Yes | V → v | N → N | Y → Y |
| `pref_string_italic_dark` | String italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_string_italic_light` | String italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_syntax_configuration` | Configuration |  | Added | — → `"GAMA 2026"` | — | — → v | — → N | — → Y |
| `pref_syntax_use_default_colors_dark` | Use default syntax colors |  | Added | — → `true` | — | — → H | — → N | — → Y |
| `pref_syntax_use_default_colors_light` | Use default syntax colors |  | Added | — → `true` | — | — → H | — → N | — → Y |
| `pref_task_bold_dark` | Task bold |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_task_bold_light` | Task bold |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_task_color_dark` | Task | dark theme Task color | Retained | `#808080` → `#E5C07B` | Yes | V → v | N → N | Y → Y |
| `pref_task_color_light` | Task | light theme Task color | Retained | `#96846A` → `#B55309` | Yes | V → v | N → N | Y → Y |
| `pref_task_italic_dark` | Task italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_task_italic_light` | Task italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_typeDef_bold_dark` | Type bold |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_typeDef_bold_light` | Type bold |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_typeDef_color_dark` | Type | dark theme Type color | Retained | `#CC6C1D` → `#4EC9B0` | Yes | V → v | N → N | Y → Y |
| `pref_typeDef_color_light` | Type | light theme Type color | Retained | `#004F74` → `#0969DA` | Yes | V → v | N → N | Y → Y |
| `pref_typeDef_italic_dark` | Type italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_typeDef_italic_light` | Type italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_unit_bold_dark` | Unit & constant bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_unit_bold_light` | Unit & constant bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_unit_color_dark` | Unit & constant | dark theme Unit & constant color | Retained | `#A6A6A6` → `#56B6C2` | Yes | V → v | N → N | Y → Y |
| `pref_unit_color_light` | Unit & constant | light theme Unit & constant color | Retained | `#000000` → `#007080` | Yes | V → v | N → N | Y → Y |
| `pref_unit_italic_dark` | Unit & constant italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_unit_italic_light` | Unit & constant italic |  | Added | — → `true` | — | — → B | — → N | — → Y |
| `pref_varDef_bold_dark` | Variable definition bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_varDef_bold_light` | Variable definition bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_varDef_color_dark` | Variable definition | dark theme Variable definition color | Retained | `#E2E105` → `#E5C07B` | Yes | V → v | N → N | Y → Y |
| `pref_varDef_color_light` | Variable definition | light theme Variable definition color | Retained | `#000099` → `#1B4965` | Yes | V → v | N → N | Y → Y |
| `pref_varDef_italic_dark` | Variable definition italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_varDef_italic_light` | Variable definition italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_variable_bold_dark` | Variable bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_variable_bold_light` | Variable bold |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_variable_color_dark` | Variable | dark theme Variable color | Retained | `#5EC6A3` → `#8EA6DB` | Yes | V → v | N → N | Y → Y |
| `pref_variable_color_light` | Variable | light theme Variable color | Retained | `#1C7DB4` → `#485291` | Yes | V → v | N → N | Y → Y |
| `pref_variable_italic_dark` | Variable italic |  | Added | — → `false` | — | — → B | — → N | — → Y |
| `pref_variable_italic_light` | Variable italic |  | Added | — → `false` | — | — → B | — → N | — → Y |

### Deleted preferences

| Code | Name | Former name | Change | Default: 2025 → current | Default changed | UI: 2025 → current | GAML: 2025 → current | Use: 2025 → current |
|---|---|---|---|---|---|---|---|---|
| `pref_optimize_path_computation` | Optimize the path computation operators and goto action (but with possible 'jump' issues) |  | Deleted | `false` → — | — | V → — | Y → — | Y → — |
| `pref_parallel_grids` | Allow grids to schedule their agents in parallel (prevents the reproducibility of simulations) |  | Deleted | `false` → — | — | V → — | Y → — | Y → — |
| `pref_parallel_simulations` | Allow experiments to run simulations in parallel |  | Deleted | `true` → — | — | V → — | Y → — | Y → — |
| `pref_parallel_simulations_all` | In batch, allow to run simulations with all available processors[WARNING: disables reflexes and permanent displays of batch experiments] |  | Deleted | `false` → — | — | V → — | Y → — | Y → — |
| `pref_parallel_species` | Make species schedule their agents in parallel (prevents the reproducibility of simulations) |  | Deleted | `false` → — | — | V → — | Y → — | Y → — |
| `pref_parallel_threshold` | Size under which populations are executed sequentially |  | Deleted | `20` → — | — | V → — | Y → — | Y → — |
| `pref_synchronize_quadtree` | Forces the spatial index to synchronize its operations. Useful for interactive models where the users interfere or parallel models with concurrency errors. Note that it may slow down simulations with a lot of mobile agents |  | Deleted | `true` → — | — | V → — | Y → — | Y → — |
| `pref_use_pooling` | Use object pooling to reduce memory usage (still experimental) |  | Deleted | `false` → — | — | V → — | Y → — | Y → — |

## Source references

* [2025 preference registry](https://github.com/gama-platform/gama/blob/ab35ccb69a12b3e2ac9e0b902662f24a82367995/gama.core/src/gama/core/common/preferences/GamaPreferences.java) and [2026 preference registry](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.api/src/gama/api/utils/prefs/GamaPreferences.java).
* [2025 syntax registration](https://github.com/gama-platform/gama/blob/ab35ccb69a12b3e2ac9e0b902662f24a82367995/gama.ui.editor/src/gaml/compiler/ui/highlight/DelegateHighlightingConfiguration.java#L190-L204), [2026 syntax registration](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.ui.shared/src/gama/ui/shared/utils/SyntaxHighlightingPreferences.java#L70-L98), [2026 built-in styles](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.ui.shared/syntax/gama-2026.properties), and [2025 styles for comparison](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.ui.shared/syntax/gama-2025.properties).
* [2025 preference saving](https://github.com/gama-platform/gama/blob/ab35ccb69a12b3e2ac9e0b902662f24a82367995/gama.core/src/gama/core/common/preferences/GamaPreferences.java#L1169-L1177) and [current override precedence](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.api/src/gama/api/utils/prefs/GamaPreferenceStore.java#L248-L254).
* [2025 workspace keys](https://github.com/gama-platform/gama/blob/ab35ccb69a12b3e2ac9e0b902662f24a82367995/gama.ui.application/src/gama/ui/application/workspace/WorkspacePreferences.java#L42-L49) and [current workspace keys](https://github.com/gama-platform/gama/blob/0d062a5fd2c7974a8c5089362bf1d7a0dcf25fe5/gama.api/src/gama/api/runtime/IWorkspaceManager.java#L81-L90).

The [companion CSV](https://raw.githubusercontent.com/wiki/gama-platform/gama/Preference-changes-2025-06-to-2026.csv) includes declared types, raw default expressions, current Player availability, source paths and static usage evidence for each registered key.
