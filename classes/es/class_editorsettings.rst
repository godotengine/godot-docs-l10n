:github_url: hide

.. _class_EditorSettings:

EditorSettings
==============

**Hereda:** :ref:`Resource<class_Resource>` **<** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Objeto que contiene la configuración del editor independiente del proyecto.

.. rst-class:: classref-introduction-group

Descripción
----------------------

Objeto que contiene la configuración del editor independiente del proyecto. Estos ajustes son generalmente visibles en el menú **Editor > Ajustes del editor**.

Los nombres de las propiedades utilizan delimitadores de barra para distinguir las secciones. Los valores de los ajustes pueden ser de cualquier tipo :ref:`Variant<class_Variant>`. Se recomienda utilizar ``snake_case`` para que los ajustes del editor sean coherentes con el propio editor de Godot.

Los ajustes del editor se guardan automáticamente cuando cambian.

Se puede acceder a los ajustes mediante los siguientes métodos, como por ejemplo:


.. tabs::

 .. code-tab:: gdscript

    var settings = EditorInterface.get_editor_settings()
    # `settings.set("some/property", 10)` también funciona, ya que esta clase sobrescribe `_set()` internamente.
    settings.set_setting("some/property", 10)
    # `settings.get("some/property")` también funciona, ya que esta clase sobrescribe `_get()` internamente.
    settings.get_setting("some/property")
    var list_of_settings = settings.get_property_list()

 .. code-tab:: csharp

    EditorSettings settings = EditorInterface.Singleton.GetEditorSettings();
    // `settings.set("some/property", value)` también funciona, ya que esta clase sobrescribe `_set()` internamente.
    settings.SetSetting("some/property", Value);
    // `settings.get("some/property", value)` también funciona, ya que esta clase sobrescribe `_get()` internamente.
    settings.GetSetting("some/property");
    Godot.Collections.Array<Godot.Collections.Dictionary> listOfSettings = settings.GetPropertyList();



\ **Nota:** Esta clase no debe ser instanciada directamente. En su lugar, accede al singleton usando :ref:`EditorInterface.get_editor_settings()<class_EditorInterface_method_get_editor_settings>`.

.. rst-class:: classref-reftable-group

Propiedades
----------------------

.. table::
   :widths: auto

   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Dictionary<class_Dictionary>`               | :ref:`asset_store/available_urls<class_EditorSettings_property_asset_store/available_urls>`                                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`asset_store/show_incompatible_assets<class_EditorSettings_property_asset_store/show_incompatible_assets>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`asset_store/use_threads<class_EditorSettings_property_asset_store/use_threads>`                                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`debugger/auto_switch_to_remote_scene_tree<class_EditorSettings_property_debugger/auto_switch_to_remote_scene_tree>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`debugger/auto_switch_to_stack_trace<class_EditorSettings_property_debugger/auto_switch_to_stack_trace>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`debugger/max_node_selection<class_EditorSettings_property_debugger/max_node_selection>`                                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`debugger/profile_native_calls<class_EditorSettings_property_debugger/profile_native_calls>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`debugger/profiler_frame_history_size<class_EditorSettings_property_debugger/profiler_frame_history_size>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`debugger/profiler_frame_max_functions<class_EditorSettings_property_debugger/profiler_frame_max_functions>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`debugger/profiler_target_fps<class_EditorSettings_property_debugger/profiler_target_fps>`                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`debugger/remote_inspect_refresh_interval<class_EditorSettings_property_debugger/remote_inspect_refresh_interval>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`debugger/remote_scene_tree_refresh_interval<class_EditorSettings_property_debugger/remote_scene_tree_refresh_interval>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/filesystem/always_show_folders<class_EditorSettings_property_docks/filesystem/always_show_folders>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/filesystem/ask_before_moving_files<class_EditorSettings_property_docks/filesystem/ask_before_moving_files>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/filesystem/automatically_open_created_scripts<class_EditorSettings_property_docks/filesystem/automatically_open_created_scripts>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`docks/filesystem/other_file_extensions<class_EditorSettings_property_docks/filesystem/other_file_extensions>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`docks/filesystem/textfile_extensions<class_EditorSettings_property_docks/filesystem/textfile_extensions>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`docks/filesystem/thumbnail_size<class_EditorSettings_property_docks/filesystem/thumbnail_size>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`docks/property_editor/auto_refresh_interval<class_EditorSettings_property_docks/property_editor/auto_refresh_interval>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`docks/property_editor/subresource_hue_tint<class_EditorSettings_property_docks/property_editor/subresource_hue_tint>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/scene_tree/accessibility_warnings<class_EditorSettings_property_docks/scene_tree/accessibility_warnings>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/scene_tree/ask_before_deleting_related_animation_tracks<class_EditorSettings_property_docks/scene_tree/ask_before_deleting_related_animation_tracks>`                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/scene_tree/ask_before_revoking_unique_name<class_EditorSettings_property_docks/scene_tree/ask_before_revoking_unique_name>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/scene_tree/auto_expand_to_selected<class_EditorSettings_property_docks/scene_tree/auto_expand_to_selected>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/scene_tree/center_node_on_reparent<class_EditorSettings_property_docks/scene_tree/center_node_on_reparent>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/scene_tree/derive_script_globals_by_name<class_EditorSettings_property_docks/scene_tree/derive_script_globals_by_name>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/scene_tree/hide_filtered_out_parents<class_EditorSettings_property_docks/scene_tree/hide_filtered_out_parents>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`docks/scene_tree/start_create_dialog_fully_expanded<class_EditorSettings_property_docks/scene_tree/start_create_dialog_fully_expanded>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/2d/auto_resample_delay<class_EditorSettings_property_editors/2d/auto_resample_delay>`                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/bone_color1<class_EditorSettings_property_editors/2d/bone_color1>`                                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/bone_color2<class_EditorSettings_property_editors/2d/bone_color2>`                                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/bone_ik_color<class_EditorSettings_property_editors/2d/bone_ik_color>`                                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/bone_outline_color<class_EditorSettings_property_editors/2d/bone_outline_color>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/2d/bone_outline_size<class_EditorSettings_property_editors/2d/bone_outline_size>`                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/bone_selected_color<class_EditorSettings_property_editors/2d/bone_selected_color>`                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/2d/bone_width<class_EditorSettings_property_editors/2d/bone_width>`                                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/grid_color<class_EditorSettings_property_editors/2d/grid_color>`                                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/guides_color<class_EditorSettings_property_editors/2d/guides_color>`                                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/locked_selection_rectangle_color<class_EditorSettings_property_editors/2d/locked_selection_rectangle_color>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/2d/ruler_width<class_EditorSettings_property_editors/2d/ruler_width>`                                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/selection_rectangle_color<class_EditorSettings_property_editors/2d/selection_rectangle_color>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/smart_snapping_line_color<class_EditorSettings_property_editors/2d/smart_snapping_line_color>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/2d/use_integer_zoom_by_default<class_EditorSettings_property_editors/2d/use_integer_zoom_by_default>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/2d/viewport_border_color<class_EditorSettings_property_editors/2d/viewport_border_color>`                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/2d/zoom_speed_factor<class_EditorSettings_property_editors/2d/zoom_speed_factor>`                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d/active_selection_box_color<class_EditorSettings_property_editors/3d/active_selection_box_color>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/default_fov<class_EditorSettings_property_editors/3d/default_fov>`                                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/default_z_far<class_EditorSettings_property_editors/3d/default_z_far>`                                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/default_z_near<class_EditorSettings_property_editors/3d/default_z_near>`                                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/freelook/freelook_activation_modifier<class_EditorSettings_property_editors/3d/freelook/freelook_activation_modifier>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/freelook/freelook_base_speed<class_EditorSettings_property_editors/3d/freelook/freelook_base_speed>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/freelook/freelook_inertia<class_EditorSettings_property_editors/3d/freelook/freelook_inertia>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/freelook/freelook_invert_y_axis<class_EditorSettings_property_editors/3d/freelook/freelook_invert_y_axis>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/freelook/freelook_navigation_scheme<class_EditorSettings_property_editors/3d/freelook/freelook_navigation_scheme>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/freelook/freelook_sensitivity<class_EditorSettings_property_editors/3d/freelook/freelook_sensitivity>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/freelook/freelook_speed_zoom_link<class_EditorSettings_property_editors/3d/freelook/freelook_speed_zoom_link>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/grid_division_level_bias<class_EditorSettings_property_editors/3d/grid_division_level_bias>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/grid_division_level_max<class_EditorSettings_property_editors/3d/grid_division_level_max>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/grid_division_level_min<class_EditorSettings_property_editors/3d/grid_division_level_min>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/grid_size<class_EditorSettings_property_editors/3d/grid_size>`                                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/grid_xy_plane<class_EditorSettings_property_editors/3d/grid_xy_plane>`                                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/grid_xz_plane<class_EditorSettings_property_editors/3d/grid_xz_plane>`                                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/grid_yz_plane<class_EditorSettings_property_editors/3d/grid_yz_plane>`                                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/manipulator_gizmo_opacity<class_EditorSettings_property_editors/3d/manipulator_gizmo_opacity>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/manipulator_gizmo_size<class_EditorSettings_property_editors/3d/manipulator_gizmo_size>`                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/navigation/emulate_3_button_mouse<class_EditorSettings_property_editors/3d/navigation/emulate_3_button_mouse>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/navigation/emulate_numpad<class_EditorSettings_property_editors/3d/navigation/emulate_numpad>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/navigation/invert_x_axis<class_EditorSettings_property_editors/3d/navigation/invert_x_axis>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/navigation/invert_y_axis<class_EditorSettings_property_editors/3d/navigation/invert_y_axis>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/navigation/navigation_scheme<class_EditorSettings_property_editors/3d/navigation/navigation_scheme>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/navigation/orbit_mouse_button<class_EditorSettings_property_editors/3d/navigation/orbit_mouse_button>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/navigation/pan_mouse_button<class_EditorSettings_property_editors/3d/navigation/pan_mouse_button>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/navigation/show_viewport_navigation_gizmo<class_EditorSettings_property_editors/3d/navigation/show_viewport_navigation_gizmo>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/navigation/show_viewport_rotation_gizmo<class_EditorSettings_property_editors/3d/navigation/show_viewport_rotation_gizmo>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d/navigation/warped_mouse_panning<class_EditorSettings_property_editors/3d/navigation/warped_mouse_panning>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/navigation/zoom_mouse_button<class_EditorSettings_property_editors/3d/navigation/zoom_mouse_button>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/navigation/zoom_style<class_EditorSettings_property_editors/3d/navigation/zoom_style>`                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/navigation_feel/angle_snap_threshold<class_EditorSettings_property_editors/3d/navigation_feel/angle_snap_threshold>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/navigation_feel/orbit_inertia<class_EditorSettings_property_editors/3d/navigation_feel/orbit_inertia>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/navigation_feel/orbit_sensitivity<class_EditorSettings_property_editors/3d/navigation_feel/orbit_sensitivity>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/navigation_feel/translation_inertia<class_EditorSettings_property_editors/3d/navigation_feel/translation_inertia>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/navigation_feel/translation_sensitivity<class_EditorSettings_property_editors/3d/navigation_feel/translation_sensitivity>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/navigation_feel/zoom_inertia<class_EditorSettings_property_editors/3d/navigation_feel/zoom_inertia>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d/primary_grid_color<class_EditorSettings_property_editors/3d/primary_grid_color>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/primary_grid_steps<class_EditorSettings_property_editors/3d/primary_grid_steps>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d/secondary_grid_color<class_EditorSettings_property_editors/3d/secondary_grid_color>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d/selection_box_color<class_EditorSettings_property_editors/3d/selection_box_color>`                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d/show_gizmo_during_rotation<class_EditorSettings_property_editors/3d/show_gizmo_during_rotation>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d/view_plane_rotation_gizmo_scale<class_EditorSettings_property_editors/3d/view_plane_rotation_gizmo_scale>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/aabb<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/aabb>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/camera<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/camera>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/csg<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/csg>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/decal<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/decal>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/fog_volume<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/fog_volume>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/gridmap_grid<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/gridmap_grid>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/ik_chain<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/ik_chain>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/instantiated<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/instantiated>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/joint<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/joint_body_a<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint_body_a>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/joint_body_b<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint_body_b>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/lightmap_lines<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/lightmap_lines>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/lightprobe_lines<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/lightprobe_lines>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/occluder<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/occluder>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/particle_attractor<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particle_attractor>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/particle_collision<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particle_collision>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/particles<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particles>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/path_tilt<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/path_tilt>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/reflection_probe<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/reflection_probe>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/selected_bone<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/selected_bone>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/skeleton<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/skeleton>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/spring_bone_collision<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_collision>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/spring_bone_inside_collision<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_inside_collision>`                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/spring_bone_joint<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_joint>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/stream_player_3d<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/stream_player_3d>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/visibility_notifier<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/visibility_notifier>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/3d_gizmos/gizmo_colors/voxel_gi<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/voxel_gi>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d_gizmos/gizmo_settings/bone_axis_length<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/bone_axis_length>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/3d_gizmos/gizmo_settings/bone_shape<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/bone_shape>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d_gizmos/gizmo_settings/lightmap_gi_probe_size<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/lightmap_gi_probe_size>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/3d_gizmos/gizmo_settings/path3d_tilt_disk_size<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/path3d_tilt_disk_size>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/3d_gizmos/gizmo_settings/show_collision_shapes_only_when_selected<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/show_collision_shapes_only_when_selected>`                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/animation/autorename_animation_tracks<class_EditorSettings_property_editors/animation/autorename_animation_tracks>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/animation/confirm_insert_track<class_EditorSettings_property_editors/animation/confirm_insert_track>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/animation/default_animation_step<class_EditorSettings_property_editors/animation/default_animation_step>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/animation/default_create_bezier_tracks<class_EditorSettings_property_editors/animation/default_create_bezier_tracks>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/animation/default_create_reset_tracks<class_EditorSettings_property_editors/animation/default_create_reset_tracks>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/animation/default_fps_compatibility<class_EditorSettings_property_editors/animation/default_fps_compatibility>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/animation/default_fps_mode<class_EditorSettings_property_editors/animation/default_fps_mode>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/animation/insert_at_current_time<class_EditorSettings_property_editors/animation/insert_at_current_time>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/animation/onion_layers_future_color<class_EditorSettings_property_editors/animation/onion_layers_future_color>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/animation/onion_layers_past_color<class_EditorSettings_property_editors/animation/onion_layers_past_color>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/audio_buses/active_max_db_color<class_EditorSettings_property_editors/audio_buses/active_max_db_color>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/audio_buses/active_min_db_color<class_EditorSettings_property_editors/audio_buses/active_min_db_color>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/audio_buses/active_normalized_db_color<class_EditorSettings_property_editors/audio_buses/active_normalized_db_color>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/audio_buses/inactive_max_db_color<class_EditorSettings_property_editors/audio_buses/inactive_max_db_color>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/audio_buses/inactive_min_db_color<class_EditorSettings_property_editors/audio_buses/inactive_min_db_color>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/audio_buses/inactive_normalized_db_color<class_EditorSettings_property_editors/audio_buses/inactive_normalized_db_color>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/audio_buses/tint_over_color<class_EditorSettings_property_editors/audio_buses/tint_over_color>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/audio_buses/tint_under_color<class_EditorSettings_property_editors/audio_buses/tint_under_color>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/bone_mapper/handle_colors/error<class_EditorSettings_property_editors/bone_mapper/handle_colors/error>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/bone_mapper/handle_colors/missing<class_EditorSettings_property_editors/bone_mapper/handle_colors/missing>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/bone_mapper/handle_colors/set<class_EditorSettings_property_editors/bone_mapper/handle_colors/set>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/bone_mapper/handle_colors/unset<class_EditorSettings_property_editors/bone_mapper/handle_colors/unset>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/grid_map/pick_distance<class_EditorSettings_property_editors/grid_map/pick_distance>`                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/grid_map/preview_size<class_EditorSettings_property_editors/grid_map/preview_size>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/panning/2d_editor_pan_speed<class_EditorSettings_property_editors/panning/2d_editor_pan_speed>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/panning/2d_editor_panning_scheme<class_EditorSettings_property_editors/panning/2d_editor_panning_scheme>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/panning/animation_editors_panning_scheme<class_EditorSettings_property_editors/panning/animation_editors_panning_scheme>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/panning/simple_panning<class_EditorSettings_property_editors/panning/simple_panning>`                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/panning/sub_editors_panning_scheme<class_EditorSettings_property_editors/panning/sub_editors_panning_scheme>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/panning/warped_mouse_panning<class_EditorSettings_property_editors/panning/warped_mouse_panning>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/panning/zoom_style<class_EditorSettings_property_editors/panning/zoom_style>`                                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/polygon_editor/auto_bake_delay<class_EditorSettings_property_editors/polygon_editor/auto_bake_delay>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/polygon_editor/point_grab_radius<class_EditorSettings_property_editors/polygon_editor/point_grab_radius>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/polygon_editor/show_previous_outline<class_EditorSettings_property_editors/polygon_editor/show_previous_outline>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/shader_editor/behavior/files/restore_shaders_on_load<class_EditorSettings_property_editors/shader_editor/behavior/files/restore_shaders_on_load>`                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/tiles_editor/display_grid<class_EditorSettings_property_editors/tiles_editor/display_grid>`                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/tiles_editor/grid_color<class_EditorSettings_property_editors/tiles_editor/grid_color>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`editors/tiles_editor/highlight_selected_layer<class_EditorSettings_property_editors/tiles_editor/highlight_selected_layer>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/color_color<class_EditorSettings_property_editors/visual_editors/category_colors/color_color>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/conditional_color<class_EditorSettings_property_editors/visual_editors/category_colors/conditional_color>`                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/input_color<class_EditorSettings_property_editors/visual_editors/category_colors/input_color>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/output_color<class_EditorSettings_property_editors/visual_editors/category_colors/output_color>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/particle_color<class_EditorSettings_property_editors/visual_editors/category_colors/particle_color>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/scalar_color<class_EditorSettings_property_editors/visual_editors/category_colors/scalar_color>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/special_color<class_EditorSettings_property_editors/visual_editors/category_colors/special_color>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/textures_color<class_EditorSettings_property_editors/visual_editors/category_colors/textures_color>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/transform_color<class_EditorSettings_property_editors/visual_editors/category_colors/transform_color>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/utility_color<class_EditorSettings_property_editors/visual_editors/category_colors/utility_color>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/category_colors/vector_color<class_EditorSettings_property_editors/visual_editors/category_colors/vector_color>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`editors/visual_editors/color_theme<class_EditorSettings_property_editors/visual_editors/color_theme>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/connection_colors/boolean_color<class_EditorSettings_property_editors/visual_editors/connection_colors/boolean_color>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/connection_colors/sampler_color<class_EditorSettings_property_editors/visual_editors/connection_colors/sampler_color>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/connection_colors/scalar_color<class_EditorSettings_property_editors/visual_editors/connection_colors/scalar_color>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/connection_colors/transform_color<class_EditorSettings_property_editors/visual_editors/connection_colors/transform_color>`                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/connection_colors/vector2_color<class_EditorSettings_property_editors/visual_editors/connection_colors/vector2_color>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/connection_colors/vector3_color<class_EditorSettings_property_editors/visual_editors/connection_colors/vector3_color>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`editors/visual_editors/connection_colors/vector4_color<class_EditorSettings_property_editors/visual_editors/connection_colors/vector4_color>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/visual_editors/grid_pattern<class_EditorSettings_property_editors/visual_editors/grid_pattern>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/visual_editors/lines_curvature<class_EditorSettings_property_editors/visual_editors/lines_curvature>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`editors/visual_editors/minimap_opacity<class_EditorSettings_property_editors/visual_editors/minimap_opacity>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`editors/visual_editors/visual_shader/port_preview_size<class_EditorSettings_property_editors/visual_editors/visual_shader/port_preview_size>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`export/ssh/scp<class_EditorSettings_property_export/ssh/scp>`                                                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`export/ssh/ssh<class_EditorSettings_property_export/ssh/ssh>`                                                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/directories/autoscan_project_path<class_EditorSettings_property_filesystem/directories/autoscan_project_path>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/directories/default_project_path<class_EditorSettings_property_filesystem/directories/default_project_path>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/external_programs/3d_model_editor<class_EditorSettings_property_filesystem/external_programs/3d_model_editor>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/external_programs/audio_editor<class_EditorSettings_property_filesystem/external_programs/audio_editor>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/external_programs/raster_image_editor<class_EditorSettings_property_filesystem/external_programs/raster_image_editor>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/external_programs/terminal_emulator<class_EditorSettings_property_filesystem/external_programs/terminal_emulator>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/external_programs/terminal_emulator_flags<class_EditorSettings_property_filesystem/external_programs/terminal_emulator_flags>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/external_programs/vector_image_editor<class_EditorSettings_property_filesystem/external_programs/vector_image_editor>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`filesystem/file_dialog/display_mode<class_EditorSettings_property_filesystem/file_dialog/display_mode>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`filesystem/file_dialog/show_hidden_files<class_EditorSettings_property_filesystem/file_dialog/show_hidden_files>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`filesystem/file_dialog/thumbnail_size<class_EditorSettings_property_filesystem/file_dialog/thumbnail_size>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/file_server/password<class_EditorSettings_property_filesystem/file_server/password>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`filesystem/file_server/port<class_EditorSettings_property_filesystem/file_server/port>`                                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/import/blender/blender_path<class_EditorSettings_property_filesystem/import/blender/blender_path>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`filesystem/import/blender/rpc_port<class_EditorSettings_property_filesystem/import/blender/rpc_port>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`filesystem/import/blender/rpc_server_uptime<class_EditorSettings_property_filesystem/import/blender/rpc_server_uptime>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/import/fbx/fbx2gltf_path<class_EditorSettings_property_filesystem/import/fbx/fbx2gltf_path>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`filesystem/on_save/compress_binary_resources<class_EditorSettings_property_filesystem/on_save/compress_binary_resources>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`filesystem/on_save/safe_save_on_backup_then_rename<class_EditorSettings_property_filesystem/on_save/safe_save_on_backup_then_rename>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`filesystem/on_save/warn_on_saving_large_text_resources<class_EditorSettings_property_filesystem/on_save/warn_on_saving_large_text_resources>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`filesystem/quick_open_dialog/default_display_mode<class_EditorSettings_property_filesystem/quick_open_dialog/default_display_mode>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`filesystem/quick_open_dialog/enable_fuzzy_matching<class_EditorSettings_property_filesystem/quick_open_dialog/enable_fuzzy_matching>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`filesystem/quick_open_dialog/include_addons<class_EditorSettings_property_filesystem/quick_open_dialog/include_addons>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`filesystem/quick_open_dialog/instant_preview<class_EditorSettings_property_filesystem/quick_open_dialog/instant_preview>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`filesystem/quick_open_dialog/max_fuzzy_misses<class_EditorSettings_property_filesystem/quick_open_dialog/max_fuzzy_misses>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`filesystem/quick_open_dialog/max_results<class_EditorSettings_property_filesystem/quick_open_dialog/max_results>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`filesystem/quick_open_dialog/show_search_highlight<class_EditorSettings_property_filesystem/quick_open_dialog/show_search_highlight>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`filesystem/tools/oidn/oidn_denoise_path<class_EditorSettings_property_filesystem/tools/oidn/oidn_denoise_path>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`input/buffering/agile_event_flushing<class_EditorSettings_property_input/buffering/agile_event_flushing>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`input/buffering/use_accumulated_input<class_EditorSettings_property_input/buffering/use_accumulated_input>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/accessibility/accessibility_support<class_EditorSettings_property_interface/accessibility/accessibility_support>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/accessibility/property_descriptions<class_EditorSettings_property_interface/accessibility/property_descriptions>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/appearance/accept_dialog_cancel_ok_buttons<class_EditorSettings_property_interface/editor/appearance/accept_dialog_cancel_ok_buttons>`                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/appearance/collapse_main_menu<class_EditorSettings_property_interface/editor/appearance/collapse_main_menu>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/editor/appearance/custom_display_scale<class_EditorSettings_property_interface/editor/appearance/custom_display_scale>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/appearance/display_scale<class_EditorSettings_property_interface/editor/appearance/display_scale>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/appearance/editor_screen<class_EditorSettings_property_interface/editor/appearance/editor_screen>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/appearance/expand_to_title<class_EditorSettings_property_interface/editor/appearance/expand_to_title>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/appearance/max_sticky_tree_items<class_EditorSettings_property_interface/editor/appearance/max_sticky_tree_items>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/appearance/project_manager_screen<class_EditorSettings_property_interface/editor/appearance/project_manager_screen>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/appearance/show_renderer_selector<class_EditorSettings_property_interface/editor/appearance/show_renderer_selector>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/appearance/show_update_spinner<class_EditorSettings_property_interface/editor/appearance/show_update_spinner>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/appearance/use_embedded_menu<class_EditorSettings_property_interface/editor/appearance/use_embedded_menu>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/appearance/use_native_file_dialogs<class_EditorSettings_property_interface/editor/appearance/use_native_file_dialogs>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/behavior/automatically_open_screenshots<class_EditorSettings_property_interface/editor/behavior/automatically_open_screenshots>`                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/behavior/import_resources_when_unfocused<class_EditorSettings_property_interface/editor/behavior/import_resources_when_unfocused>`                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/behavior/save_each_scene_on_quit<class_EditorSettings_property_interface/editor/behavior/save_each_scene_on_quit>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/behavior/save_on_focus_loss<class_EditorSettings_property_interface/editor/behavior/save_on_focus_loss>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/behavior/separate_distraction_mode<class_EditorSettings_property_interface/editor/behavior/separate_distraction_mode>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/behavior/show_internal_errors_in_toast_notifications<class_EditorSettings_property_interface/editor/behavior/show_internal_errors_in_toast_notifications>`                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/display/keep_screen_on<class_EditorSettings_property_interface/editor/display/keep_screen_on>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/display/single_window_mode<class_EditorSettings_property_interface/editor/display/single_window_mode>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/display/update_continuously<class_EditorSettings_property_interface/editor/display/update_continuously>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/display/vsync_mode<class_EditorSettings_property_interface/editor/display/vsync_mode>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/docks/bottom_dock_tab_style<class_EditorSettings_property_interface/editor/docks/bottom_dock_tab_style>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/docks/dock_tab_style<class_EditorSettings_property_interface/editor/docks/dock_tab_style>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/docks/main_screen_dock_tab_style<class_EditorSettings_property_interface/editor/docks/main_screen_dock_tab_style>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/editor/fonts/code_font<class_EditorSettings_property_interface/editor/fonts/code_font>`                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/fonts/code_font_contextual_ligatures<class_EditorSettings_property_interface/editor/fonts/code_font_contextual_ligatures>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/editor/fonts/code_font_custom_opentype_features<class_EditorSettings_property_interface/editor/fonts/code_font_custom_opentype_features>`                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/editor/fonts/code_font_custom_variations<class_EditorSettings_property_interface/editor/fonts/code_font_custom_variations>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/fonts/code_font_size<class_EditorSettings_property_interface/editor/fonts/code_font_size>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/fonts/font_allow_msdf<class_EditorSettings_property_interface/editor/fonts/font_allow_msdf>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/fonts/font_antialiasing<class_EditorSettings_property_interface/editor/fonts/font_antialiasing>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/fonts/font_disable_embedded_bitmaps<class_EditorSettings_property_interface/editor/fonts/font_disable_embedded_bitmaps>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/fonts/font_hinting<class_EditorSettings_property_interface/editor/fonts/font_hinting>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/fonts/font_subpixel_positioning<class_EditorSettings_property_interface/editor/fonts/font_subpixel_positioning>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/editor/fonts/main_font<class_EditorSettings_property_interface/editor/fonts/main_font>`                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/editor/fonts/main_font_bold<class_EditorSettings_property_interface/editor/fonts/main_font_bold>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/editor/fonts/main_font_custom_opentype_features<class_EditorSettings_property_interface/editor/fonts/main_font_custom_opentype_features>`                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/fonts/main_font_size<class_EditorSettings_property_interface/editor/fonts/main_font_size>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/input/mouse_extra_buttons_navigate_history<class_EditorSettings_property_interface/editor/input/mouse_extra_buttons_navigate_history>`                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/input/tablet_driver<class_EditorSettings_property_interface/editor/input/tablet_driver>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/editor/localization/editor_language<class_EditorSettings_property_interface/editor/localization/editor_language>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/editor/localization/localize_settings<class_EditorSettings_property_interface/editor/localization/localize_settings>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/localization/ui_layout_direction<class_EditorSettings_property_interface/editor/localization/ui_layout_direction>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/editor/timers/dragging_hover_wait_seconds<class_EditorSettings_property_interface/editor/timers/dragging_hover_wait_seconds>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/timers/low_processor_mode_sleep_usec<class_EditorSettings_property_interface/editor/timers/low_processor_mode_sleep_usec>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/editor/timers/unfocused_low_processor_mode_sleep_usec<class_EditorSettings_property_interface/editor/timers/unfocused_low_processor_mode_sleep_usec>`                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/inspector/auto_unfold_foreign_scenes<class_EditorSettings_property_interface/inspector/auto_unfold_foreign_scenes>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/inspector/color_picker_show_intensity<class_EditorSettings_property_interface/inspector/color_picker_show_intensity>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/inspector/default_color_picker_mode<class_EditorSettings_property_interface/inspector/default_color_picker_mode>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/inspector/default_color_picker_shape<class_EditorSettings_property_interface/inspector/default_color_picker_shape>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/inspector/default_float_step<class_EditorSettings_property_interface/inspector/default_float_step>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/inspector/default_property_name_style<class_EditorSettings_property_interface/inspector/default_property_name_style>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/inspector/delimitate_all_container_and_resources<class_EditorSettings_property_interface/inspector/delimitate_all_container_and_resources>`                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/inspector/disable_folding<class_EditorSettings_property_interface/inspector/disable_folding>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/inspector/float_drag_speed<class_EditorSettings_property_interface/inspector/float_drag_speed>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/inspector/horizontal_vector2_editing<class_EditorSettings_property_interface/inspector/horizontal_vector2_editing>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/inspector/horizontal_vector_types_editing<class_EditorSettings_property_interface/inspector/horizontal_vector_types_editing>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/inspector/integer_drag_speed<class_EditorSettings_property_interface/inspector/integer_drag_speed>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/inspector/max_array_dictionary_items_per_page<class_EditorSettings_property_interface/inspector/max_array_dictionary_items_per_page>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/inspector/nested_color_mode<class_EditorSettings_property_interface/inspector/nested_color_mode>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/inspector/open_resources_in_current_inspector<class_EditorSettings_property_interface/inspector/open_resources_in_current_inspector>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PackedStringArray<class_PackedStringArray>` | :ref:`interface/inspector/resources_to_open_in_new_inspector<class_EditorSettings_property_interface/inspector/resources_to_open_in_new_inspector>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/inspector/show_low_level_opentype_features<class_EditorSettings_property_interface/inspector/show_low_level_opentype_features>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/multi_window/enable<class_EditorSettings_property_interface/multi_window/enable>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/multi_window/maximize_window<class_EditorSettings_property_interface/multi_window/maximize_window>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/multi_window/restore_windows_on_load<class_EditorSettings_property_interface/multi_window/restore_windows_on_load>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/scene_tabs/auto_select_current_scene_file<class_EditorSettings_property_interface/scene_tabs/auto_select_current_scene_file>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/scene_tabs/display_close_button<class_EditorSettings_property_interface/scene_tabs/display_close_button>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/scene_tabs/maximum_width<class_EditorSettings_property_interface/scene_tabs/maximum_width>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/scene_tabs/restore_scenes_on_load<class_EditorSettings_property_interface/scene_tabs/restore_scenes_on_load>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/scene_tabs/show_script_button<class_EditorSettings_property_interface/scene_tabs/show_script_button>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/scene_tabs/show_thumbnail_on_hover<class_EditorSettings_property_interface/scene_tabs/show_thumbnail_on_hover>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`interface/theme/accent_color<class_EditorSettings_property_interface/theme/accent_color>`                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/theme/additional_spacing<class_EditorSettings_property_interface/theme/additional_spacing>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`interface/theme/base_color<class_EditorSettings_property_interface/theme/base_color>`                                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/theme/base_spacing<class_EditorSettings_property_interface/theme/base_spacing>`                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/theme/border_size<class_EditorSettings_property_interface/theme/border_size>`                                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/theme/color_preset<class_EditorSettings_property_interface/theme/color_preset>`                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/theme/contrast<class_EditorSettings_property_interface/theme/contrast>`                                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/theme/corner_radius<class_EditorSettings_property_interface/theme/corner_radius>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/theme/custom_theme<class_EditorSettings_property_interface/theme/custom_theme>`                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/theme/draw_extra_borders<class_EditorSettings_property_interface/theme/draw_extra_borders>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/theme/draw_relationship_lines<class_EditorSettings_property_interface/theme/draw_relationship_lines>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/theme/follow_system_theme<class_EditorSettings_property_interface/theme/follow_system_theme>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/theme/icon_and_font_color<class_EditorSettings_property_interface/theme/icon_and_font_color>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/theme/icon_saturation<class_EditorSettings_property_interface/theme/icon_saturation>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/theme/relationship_line_opacity<class_EditorSettings_property_interface/theme/relationship_line_opacity>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/theme/spacing_preset<class_EditorSettings_property_interface/theme/spacing_preset>`                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`interface/theme/style<class_EditorSettings_property_interface/theme/style>`                                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/theme/use_monospace_font_for_editor_symbols<class_EditorSettings_property_interface/theme/use_monospace_font_for_editor_symbols>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/theme/use_system_accent_color<class_EditorSettings_property_interface/theme/use_system_accent_color>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/touchscreen/enable_long_press_as_right_click<class_EditorSettings_property_interface/touchscreen/enable_long_press_as_right_click>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/touchscreen/enable_pan_and_scale_gestures<class_EditorSettings_property_interface/touchscreen/enable_pan_and_scale_gestures>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/touchscreen/enable_touch_optimizations<class_EditorSettings_property_interface/touchscreen/enable_touch_optimizations>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`interface/touchscreen/haptic_on_long_press<class_EditorSettings_property_interface/touchscreen/haptic_on_long_press>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`interface/touchscreen/scale_gizmo_handles<class_EditorSettings_property_interface/touchscreen/scale_gizmo_handles>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`interface/touchscreen/touch_actions_panel<class_EditorSettings_property_interface/touchscreen/touch_actions_panel>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`network/connection/check_for_updates<class_EditorSettings_property_network/connection/check_for_updates>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`network/connection/network_mode<class_EditorSettings_property_network/connection/network_mode>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`network/debug/remote_host<class_EditorSettings_property_network/debug/remote_host>`                                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`network/debug/remote_port<class_EditorSettings_property_network/debug/remote_port>`                                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`network/http_proxy/host<class_EditorSettings_property_network/http_proxy/host>`                                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`network/http_proxy/port<class_EditorSettings_property_network/http_proxy/port>`                                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`network/language_server/enable_smart_resolve<class_EditorSettings_property_network/language_server/enable_smart_resolve>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`network/language_server/poll_limit_usec<class_EditorSettings_property_network/language_server/poll_limit_usec>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`network/language_server/remote_host<class_EditorSettings_property_network/language_server/remote_host>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`network/language_server/remote_port<class_EditorSettings_property_network/language_server/remote_port>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`network/language_server/show_native_symbols_in_editor<class_EditorSettings_property_network/language_server/show_native_symbols_in_editor>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`network/language_server/use_thread<class_EditorSettings_property_network/language_server/use_thread>`                                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`network/tls/editor_tls_certificates<class_EditorSettings_property_network/tls/editor_tls_certificates>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`network/tls/enable_tls_v1.3<class_EditorSettings_property_network/tls/enable_tls_v1.3>`                                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`project_manager/default_renderer<class_EditorSettings_property_project_manager/default_renderer>`                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`project_manager/directory_naming_convention<class_EditorSettings_property_project_manager/directory_naming_convention>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`project_manager/sorting_order<class_EditorSettings_property_project_manager/sorting_order>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`run/auto_save/save_before_running<class_EditorSettings_property_run/auto_save/save_before_running>`                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`run/bottom_panel/action_on_play<class_EditorSettings_property_run/bottom_panel/action_on_play>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`run/bottom_panel/action_on_stop<class_EditorSettings_property_run/bottom_panel/action_on_stop>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`run/output/always_clear_output_on_play<class_EditorSettings_property_run/output/always_clear_output_on_play>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`run/output/font_size<class_EditorSettings_property_run/output/font_size>`                                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`run/output/max_lines<class_EditorSettings_property_run/output/max_lines>`                                                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`run/platforms/linuxbsd/prefer_wayland<class_EditorSettings_property_run/platforms/linuxbsd/prefer_wayland>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`run/window_placement/android_window<class_EditorSettings_property_run/window_placement/android_window>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`run/window_placement/game_embed_mode<class_EditorSettings_property_run/window_placement/game_embed_mode>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`run/window_placement/rect<class_EditorSettings_property_run/window_placement/rect>`                                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Vector2<class_Vector2>`                     | :ref:`run/window_placement/rect_custom_position<class_EditorSettings_property_run/window_placement/rect_custom_position>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`run/window_placement/screen<class_EditorSettings_property_run/window_placement/screen>`                                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/caret/caret_blink<class_EditorSettings_property_text_editor/appearance/caret/caret_blink>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`text_editor/appearance/caret/caret_blink_interval<class_EditorSettings_property_text_editor/appearance/caret/caret_blink_interval>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/caret/highlight_all_occurrences<class_EditorSettings_property_text_editor/appearance/caret/highlight_all_occurrences>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/caret/highlight_current_line<class_EditorSettings_property_text_editor/appearance/caret/highlight_current_line>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/appearance/caret/type<class_EditorSettings_property_text_editor/appearance/caret/type>`                                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/drag_and_drop_info/show_drag_and_drop_info<class_EditorSettings_property_text_editor/appearance/drag_and_drop_info/show_drag_and_drop_info>`                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/enable_inline_color_picker<class_EditorSettings_property_text_editor/appearance/enable_inline_color_picker>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/appearance/guidelines/line_length_guideline_hard_column<class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_hard_column>`                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/appearance/guidelines/line_length_guideline_soft_column<class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_soft_column>`                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/guidelines/show_line_length_guidelines<class_EditorSettings_property_text_editor/appearance/guidelines/show_line_length_guidelines>`                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/gutters/highlight_type_safe_lines<class_EditorSettings_property_text_editor/appearance/gutters/highlight_type_safe_lines>`                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/gutters/line_numbers_zero_padded<class_EditorSettings_property_text_editor/appearance/gutters/line_numbers_zero_padded>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/gutters/show_info_gutter<class_EditorSettings_property_text_editor/appearance/gutters/show_info_gutter>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/gutters/show_line_numbers<class_EditorSettings_property_text_editor/appearance/gutters/show_line_numbers>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/appearance/lines/autowrap_mode<class_EditorSettings_property_text_editor/appearance/lines/autowrap_mode>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/lines/code_folding<class_EditorSettings_property_text_editor/appearance/lines/code_folding>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/appearance/lines/word_wrap<class_EditorSettings_property_text_editor/appearance/lines/word_wrap>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/appearance/minimap/minimap_width<class_EditorSettings_property_text_editor/appearance/minimap/minimap_width>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/minimap/show_minimap<class_EditorSettings_property_text_editor/appearance/minimap/show_minimap>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/whitespace/draw_spaces<class_EditorSettings_property_text_editor/appearance/whitespace/draw_spaces>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/appearance/whitespace/draw_tabs<class_EditorSettings_property_text_editor/appearance/whitespace/draw_tabs>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/appearance/whitespace/line_spacing<class_EditorSettings_property_text_editor/appearance/whitespace/line_spacing>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/diagnostics/enable_tooltips<class_EditorSettings_property_text_editor/behavior/diagnostics/enable_tooltips>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/documentation/enable_tooltips<class_EditorSettings_property_text_editor/behavior/documentation/enable_tooltips>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/files/auto_reload_and_parse_scripts_on_save<class_EditorSettings_property_text_editor/behavior/files/auto_reload_and_parse_scripts_on_save>`                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/files/auto_reload_scripts_on_external_change<class_EditorSettings_property_text_editor/behavior/files/auto_reload_scripts_on_external_change>`                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/behavior/files/autosave_interval_secs<class_EditorSettings_property_text_editor/behavior/files/autosave_interval_secs>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/files/convert_indent_on_save<class_EditorSettings_property_text_editor/behavior/files/convert_indent_on_save>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/files/drop_preload_resources_as_uid<class_EditorSettings_property_text_editor/behavior/files/drop_preload_resources_as_uid>`                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/files/open_dominant_script_on_scene_change<class_EditorSettings_property_text_editor/behavior/files/open_dominant_script_on_scene_change>`                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/files/restore_scripts_on_load<class_EditorSettings_property_text_editor/behavior/files/restore_scripts_on_load>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/files/trim_final_newlines_on_save<class_EditorSettings_property_text_editor/behavior/files/trim_final_newlines_on_save>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/files/trim_trailing_whitespace_on_save<class_EditorSettings_property_text_editor/behavior/files/trim_trailing_whitespace_on_save>`                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/general/empty_selection_clipboard<class_EditorSettings_property_text_editor/behavior/general/empty_selection_clipboard>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PackedStringArray<class_PackedStringArray>` | :ref:`text_editor/behavior/general/find_in_file_extensions<class_EditorSettings_property_text_editor/behavior/general/find_in_file_extensions>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/indent/auto_indent<class_EditorSettings_property_text_editor/behavior/indent/auto_indent>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/indent/indent_wrapped_lines<class_EditorSettings_property_text_editor/behavior/indent/indent_wrapped_lines>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/behavior/indent/size<class_EditorSettings_property_text_editor/behavior/indent/size>`                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/behavior/indent/type<class_EditorSettings_property_text_editor/behavior/indent/type>`                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`text_editor/behavior/navigation/custom_word_separators<class_EditorSettings_property_text_editor/behavior/navigation/custom_word_separators>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/navigation/drag_and_drop_selection<class_EditorSettings_property_text_editor/behavior/navigation/drag_and_drop_selection>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/navigation/move_caret_on_right_click<class_EditorSettings_property_text_editor/behavior/navigation/move_caret_on_right_click>`                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/navigation/open_script_when_connecting_signal_to_existing_method<class_EditorSettings_property_text_editor/behavior/navigation/open_script_when_connecting_signal_to_existing_method>` |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/navigation/scroll_past_end_of_file<class_EditorSettings_property_text_editor/behavior/navigation/scroll_past_end_of_file>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/navigation/smooth_scrolling<class_EditorSettings_property_text_editor/behavior/navigation/smooth_scrolling>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/navigation/stay_in_script_editor_on_node_selected<class_EditorSettings_property_text_editor/behavior/navigation/stay_in_script_editor_on_node_selected>`                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/navigation/use_custom_word_separators<class_EditorSettings_property_text_editor/behavior/navigation/use_custom_word_separators>`                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/behavior/navigation/use_default_word_separators<class_EditorSettings_property_text_editor/behavior/navigation/use_default_word_separators>`                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/behavior/navigation/v_scroll_speed<class_EditorSettings_property_text_editor/behavior/navigation/v_scroll_speed>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/add_node_path_literals<class_EditorSettings_property_text_editor/completion/add_node_path_literals>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/add_string_name_literals<class_EditorSettings_property_text_editor/completion/add_string_name_literals>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/add_type_hints<class_EditorSettings_property_text_editor/completion/add_type_hints>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/auto_brace_complete<class_EditorSettings_property_text_editor/completion/auto_brace_complete>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`text_editor/completion/code_complete_delay<class_EditorSettings_property_text_editor/completion/code_complete_delay>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/code_complete_enabled<class_EditorSettings_property_text_editor/completion/code_complete_enabled>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/colorize_suggestions<class_EditorSettings_property_text_editor/completion/colorize_suggestions>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/complete_file_paths<class_EditorSettings_property_text_editor/completion/complete_file_paths>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`text_editor/completion/idle_parse_delay<class_EditorSettings_property_text_editor/completion/idle_parse_delay>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                         | :ref:`text_editor/completion/idle_parse_delay_with_errors_found<class_EditorSettings_property_text_editor/completion/idle_parse_delay_with_errors_found>`                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/put_callhint_tooltip_below_current_line<class_EditorSettings_property_text_editor/completion/put_callhint_tooltip_below_current_line>`                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/completion/use_single_quotes<class_EditorSettings_property_text_editor/completion/use_single_quotes>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`text_editor/external/exec_flags<class_EditorSettings_property_text_editor/external/exec_flags>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`text_editor/external/exec_path<class_EditorSettings_property_text_editor/external/exec_path>`                                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/external/use_external_editor<class_EditorSettings_property_text_editor/external/use_external_editor>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/help/class_reference_examples<class_EditorSettings_property_text_editor/help/class_reference_examples>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/help/help_font_size<class_EditorSettings_property_text_editor/help/help_font_size>`                                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/help/help_source_font_size<class_EditorSettings_property_text_editor/help/help_source_font_size>`                                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/help/help_title_font_size<class_EditorSettings_property_text_editor/help/help_title_font_size>`                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/help/show_help_index<class_EditorSettings_property_text_editor/help/show_help_index>`                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/help/show_property_setters_and_getters<class_EditorSettings_property_text_editor/help/show_property_setters_and_getters>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/help/sort_functions_alphabetically<class_EditorSettings_property_text_editor/help/sort_functions_alphabetically>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/script_list/group_help_pages<class_EditorSettings_property_text_editor/script_list/group_help_pages>`                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/script_list/highlight_scene_scripts<class_EditorSettings_property_text_editor/script_list/highlight_scene_scripts>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/script_list/list_script_names_as<class_EditorSettings_property_text_editor/script_list/list_script_names_as>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/script_list/script_temperature_enabled<class_EditorSettings_property_text_editor/script_list/script_temperature_enabled>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/script_list/script_temperature_history_size<class_EditorSettings_property_text_editor/script_list/script_temperature_history_size>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/script_list/show_members_overview<class_EditorSettings_property_text_editor/script_list/show_members_overview>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`text_editor/script_list/sort_members_outline_alphabetically<class_EditorSettings_property_text_editor/script_list/sort_members_outline_alphabetically>`                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                             | :ref:`text_editor/script_list/sort_scripts_by<class_EditorSettings_property_text_editor/script_list/sort_scripts_by>`                                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`text_editor/theme/color_theme<class_EditorSettings_property_text_editor/theme/color_theme>`                                                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/background_color<class_EditorSettings_property_text_editor/theme/highlighting/background_color>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/base_type_color<class_EditorSettings_property_text_editor/theme/highlighting/base_type_color>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/bookmark_color<class_EditorSettings_property_text_editor/theme/highlighting/bookmark_color>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/brace_mismatch_color<class_EditorSettings_property_text_editor/theme/highlighting/brace_mismatch_color>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/breakpoint_color<class_EditorSettings_property_text_editor/theme/highlighting/breakpoint_color>`                                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/caret_background_color<class_EditorSettings_property_text_editor/theme/highlighting/caret_background_color>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/caret_color<class_EditorSettings_property_text_editor/theme/highlighting/caret_color>`                                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/code_folding_color<class_EditorSettings_property_text_editor/theme/highlighting/code_folding_color>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/comment_color<class_EditorSettings_property_text_editor/theme/highlighting/comment_color>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/comment_markers/critical_color<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/critical_color>`                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`text_editor/theme/highlighting/comment_markers/critical_list<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/critical_list>`                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/comment_markers/notice_color<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/notice_color>`                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`text_editor/theme/highlighting/comment_markers/notice_list<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/notice_list>`                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/comment_markers/warning_color<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/warning_color>`                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`text_editor/theme/highlighting/comment_markers/warning_list<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/warning_list>`                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/completion_background_color<class_EditorSettings_property_text_editor/theme/highlighting/completion_background_color>`                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/completion_existing_color<class_EditorSettings_property_text_editor/theme/highlighting/completion_existing_color>`                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/completion_font_color<class_EditorSettings_property_text_editor/theme/highlighting/completion_font_color>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/completion_scroll_color<class_EditorSettings_property_text_editor/theme/highlighting/completion_scroll_color>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/completion_scroll_hovered_color<class_EditorSettings_property_text_editor/theme/highlighting/completion_scroll_hovered_color>`                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/completion_selected_color<class_EditorSettings_property_text_editor/theme/highlighting/completion_selected_color>`                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/control_flow_keyword_color<class_EditorSettings_property_text_editor/theme/highlighting/control_flow_keyword_color>`                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/current_line_color<class_EditorSettings_property_text_editor/theme/highlighting/current_line_color>`                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/doc_comment_color<class_EditorSettings_property_text_editor/theme/highlighting/doc_comment_color>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/engine_type_color<class_EditorSettings_property_text_editor/theme/highlighting/engine_type_color>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/error_underline_color<class_EditorSettings_property_text_editor/theme/highlighting/error_underline_color>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/executing_line_color<class_EditorSettings_property_text_editor/theme/highlighting/executing_line_color>`                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/folded_code_region_color<class_EditorSettings_property_text_editor/theme/highlighting/folded_code_region_color>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/function_color<class_EditorSettings_property_text_editor/theme/highlighting/function_color>`                                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/gdscript/annotation_color<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/annotation_color>`                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/gdscript/function_definition_color<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/function_definition_color>`                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/gdscript/global_function_color<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/global_function_color>`                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/gdscript/node_path_color<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/node_path_color>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/gdscript/node_reference_color<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/node_reference_color>`                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/gdscript/string_name_color<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/string_name_color>`                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/keyword_color<class_EditorSettings_property_text_editor/theme/highlighting/keyword_color>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/line_length_guideline_color<class_EditorSettings_property_text_editor/theme/highlighting/line_length_guideline_color>`                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/line_number_color<class_EditorSettings_property_text_editor/theme/highlighting/line_number_color>`                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/mark_color<class_EditorSettings_property_text_editor/theme/highlighting/mark_color>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/member_variable_color<class_EditorSettings_property_text_editor/theme/highlighting/member_variable_color>`                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/number_color<class_EditorSettings_property_text_editor/theme/highlighting/number_color>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/safe_line_number_color<class_EditorSettings_property_text_editor/theme/highlighting/safe_line_number_color>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/search_result_border_color<class_EditorSettings_property_text_editor/theme/highlighting/search_result_border_color>`                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/search_result_color<class_EditorSettings_property_text_editor/theme/highlighting/search_result_color>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/selection_color<class_EditorSettings_property_text_editor/theme/highlighting/selection_color>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/string_color<class_EditorSettings_property_text_editor/theme/highlighting/string_color>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/string_placeholder_color<class_EditorSettings_property_text_editor/theme/highlighting/string_placeholder_color>`                                                             |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/symbol_color<class_EditorSettings_property_text_editor/theme/highlighting/symbol_color>`                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/text_color<class_EditorSettings_property_text_editor/theme/highlighting/text_color>`                                                                                         |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/text_selected_color<class_EditorSettings_property_text_editor/theme/highlighting/text_selected_color>`                                                                       |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/user_type_color<class_EditorSettings_property_text_editor/theme/highlighting/user_type_color>`                                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/warning_color<class_EditorSettings_property_text_editor/theme/highlighting/warning_color>`                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/warning_underline_color<class_EditorSettings_property_text_editor/theme/highlighting/warning_underline_color>`                                                               |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Color<class_Color>`                         | :ref:`text_editor/theme/highlighting/word_highlighted_color<class_EditorSettings_property_text_editor/theme/highlighting/word_highlighted_color>`                                                                 |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`version_control/ssh_private_key_path<class_EditorSettings_property_version_control/ssh_private_key_path>`                                                                                                   |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`version_control/ssh_public_key_path<class_EditorSettings_property_version_control/ssh_public_key_path>`                                                                                                     |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                       | :ref:`version_control/username<class_EditorSettings_property_version_control/username>`                                                                                                                           |
   +---------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-reftable-group

Métodos
--------------

.. table::
   :widths: auto

   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`add_property_info<class_EditorSettings_method_add_property_info>`\ (\ info\: :ref:`Dictionary<class_Dictionary>`\ )                                                                                              |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`add_shortcut<class_EditorSettings_method_add_shortcut>`\ (\ path\: :ref:`String<class_String>`, shortcut\: :ref:`Shortcut<class_Shortcut>`\ )                                                                    |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`check_changed_settings_in_group<class_EditorSettings_method_check_changed_settings_in_group>`\ (\ setting_prefix\: :ref:`String<class_String>`\ ) |const|                                                        |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`erase<class_EditorSettings_method_erase>`\ (\ property\: :ref:`String<class_String>`\ )                                                                                                                          |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PackedStringArray<class_PackedStringArray>` | :ref:`get_changed_settings<class_EditorSettings_method_get_changed_settings>`\ (\ ) |const|                                                                                                                            |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PackedStringArray<class_PackedStringArray>` | :ref:`get_favorites<class_EditorSettings_method_get_favorites>`\ (\ ) |const|                                                                                                                                          |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Variant<class_Variant>`                     | :ref:`get_project_metadata<class_EditorSettings_method_get_project_metadata>`\ (\ section\: :ref:`String<class_String>`, key\: :ref:`String<class_String>`, default\: :ref:`Variant<class_Variant>` = null\ ) |const|  |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PackedStringArray<class_PackedStringArray>` | :ref:`get_recent_dirs<class_EditorSettings_method_get_recent_dirs>`\ (\ ) |const|                                                                                                                                      |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Variant<class_Variant>`                     | :ref:`get_setting<class_EditorSettings_method_get_setting>`\ (\ name\: :ref:`String<class_String>`\ ) |const|                                                                                                          |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Shortcut<class_Shortcut>`                   | :ref:`get_shortcut<class_EditorSettings_method_get_shortcut>`\ (\ path\: :ref:`String<class_String>`\ ) |const|                                                                                                        |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PackedStringArray<class_PackedStringArray>` | :ref:`get_shortcut_list<class_EditorSettings_method_get_shortcut_list>`\ (\ )                                                                                                                                          |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`has_setting<class_EditorSettings_method_has_setting>`\ (\ name\: :ref:`String<class_String>`\ ) |const|                                                                                                          |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`has_shortcut<class_EditorSettings_method_has_shortcut>`\ (\ path\: :ref:`String<class_String>`\ ) |const|                                                                                                        |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                           | :ref:`is_shortcut<class_EditorSettings_method_is_shortcut>`\ (\ path\: :ref:`String<class_String>`, event\: :ref:`InputEvent<class_InputEvent>`\ ) |const|                                                             |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`mark_setting_changed<class_EditorSettings_method_mark_setting_changed>`\ (\ setting\: :ref:`String<class_String>`\ )                                                                                             |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`remove_shortcut<class_EditorSettings_method_remove_shortcut>`\ (\ path\: :ref:`String<class_String>`\ )                                                                                                          |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`set_builtin_action_override<class_EditorSettings_method_set_builtin_action_override>`\ (\ name\: :ref:`String<class_String>`, actions_list\: :ref:`Array<class_Array>`\[:ref:`InputEvent<class_InputEvent>`\]\ ) |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`set_favorites<class_EditorSettings_method_set_favorites>`\ (\ dirs\: :ref:`PackedStringArray<class_PackedStringArray>`\ )                                                                                        |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`set_initial_value<class_EditorSettings_method_set_initial_value>`\ (\ name\: :ref:`StringName<class_StringName>`, value\: :ref:`Variant<class_Variant>`, update_current\: :ref:`bool<class_bool>`\ )             |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`set_project_metadata<class_EditorSettings_method_set_project_metadata>`\ (\ section\: :ref:`String<class_String>`, key\: :ref:`String<class_String>`, data\: :ref:`Variant<class_Variant>`\ )                    |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`set_recent_dirs<class_EditorSettings_method_set_recent_dirs>`\ (\ dirs\: :ref:`PackedStringArray<class_PackedStringArray>`\ )                                                                                    |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                            | :ref:`set_setting<class_EditorSettings_method_set_setting>`\ (\ name\: :ref:`String<class_String>`, value\: :ref:`Variant<class_Variant>`\ )                                                                           |
   +---------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Señales
--------------

.. _class_EditorSettings_signal_settings_changed:

.. rst-class:: classref-signal

**settings_changed**\ (\ ) :ref:`🔗<class_EditorSettings_signal_settings_changed>`

Emitida después de que cualquier ajuste del editor haya cambiado.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Constantes
--------------------

.. _class_EditorSettings_constant_NOTIFICATION_EDITOR_SETTINGS_CHANGED:

.. rst-class:: classref-constant

**NOTIFICATION_EDITOR_SETTINGS_CHANGED** = ``10000`` :ref:`🔗<class_EditorSettings_constant_NOTIFICATION_EDITOR_SETTINGS_CHANGED>`

Emitida después de que cualquier ajuste del editor haya cambiado. Es usado por varios plugins de edición para actualizar sus visuales en los cambios de temas o la lógica en los cambios de configuración.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de propiedades
--------------------------------------------------------

.. _class_EditorSettings_property_asset_store/available_urls:

.. rst-class:: classref-property

:ref:`Dictionary<class_Dictionary>` **asset_store/available_urls** :ref:`🔗<class_EditorSettings_property_asset_store/available_urls>`

A list of the available URLs that can be chosen in the Asset Store to fetch asset data. With the key being the name, and the value being the URL.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_asset_store/show_incompatible_assets:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **asset_store/show_incompatible_assets** :ref:`🔗<class_EditorSettings_property_asset_store/show_incompatible_assets>`

If ``true``, the Asset Store will show asset releases that are not compatible with the current engine version.

\ **Warning:** Using such assets may result in errors and crashes.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_asset_store/use_threads:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **asset_store/use_threads** :ref:`🔗<class_EditorSettings_property_asset_store/use_threads>`

If ``true``, the Asset Store uses multiple threads for its HTTP requests. This prevents the Asset Store from blocking the main thread for every loaded asset.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/auto_switch_to_remote_scene_tree:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **debugger/auto_switch_to_remote_scene_tree** :ref:`🔗<class_EditorSettings_property_debugger/auto_switch_to_remote_scene_tree>`

Si es ``true``, cambia automáticamente al árbol de escenas **Remoto** al ejecutar el proyecto desde el editor. Si es ``false``, se mantiene en el árbol de escenas **Local** al ejecutar el proyecto desde el editor.

\ **Advertencia:** Activar este ajuste puede causar parpadeo al ejecutar un proyecto con una gran cantidad de nodos (normalmente unos pocos miles de nodos o más), incluso si la ventana del editor no está enfocada. Esto se debe a que el árbol de escenas remoto se actualiza cada segundo, independientemente de si el editor está enfocado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/auto_switch_to_stack_trace:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **debugger/auto_switch_to_stack_trace** :ref:`🔗<class_EditorSettings_property_debugger/auto_switch_to_stack_trace>`

Si es ``true``, cambia automáticamente al panel **Traza de pila** cuando el depurador alcanza un punto de interrupción o avanza paso a paso.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/max_node_selection:

.. rst-class:: classref-property

:ref:`int<class_int>` **debugger/max_node_selection** :ref:`🔗<class_EditorSettings_property_debugger/max_node_selection>`

El límite de cuántos nodos remotos se pueden seleccionar a la vez.

\ **Advertencia:** No se recomienda aumentar este valor, ya que seleccionar demasiados puede hacer que la edición e inspección de propiedades remotas no sea fiable.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/profile_native_calls:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **debugger/profile_native_calls** :ref:`🔗<class_EditorSettings_property_debugger/profile_native_calls>`

Si es ``true``, permite la recopilación de datos de creación de perfiles de funciones de Godot que no son GDScript, como los métodos de clase del motor. Habilitar esto ralentiza aún más la ejecución durante la creación de perfiles.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/profiler_frame_history_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **debugger/profiler_frame_history_size** :ref:`🔗<class_EditorSettings_property_debugger/profiler_frame_history_size>`

El tamaño del historial de fotogramas del perfilador. El valor predeterminado (3600) permite ver hasta 60 segundos de creación de perfiles si el proyecto se renderiza a 60 FPS constantes. Los valores más altos permiten ver períodos más largos de creación de perfiles en los gráficos, especialmente cuando el proyecto se ejecuta a altas velocidades de fotogramas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/profiler_frame_max_functions:

.. rst-class:: classref-property

:ref:`int<class_int>` **debugger/profiler_frame_max_functions** :ref:`🔗<class_EditorSettings_property_debugger/profiler_frame_max_functions>`

El número máximo de funciones de script que se pueden mostrar por fotograma en el perfilador. Si se llaman más funciones de script en un fotograma del perfilador dado, estas funciones se descartarán por completo de los resultados de la creación de perfiles.

\ **Nota:** Esta configuración solo se lee cuando se inicia el perfilador por primera vez, por lo que cambiarla durante la creación de perfiles no tendrá ningún efecto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/profiler_target_fps:

.. rst-class:: classref-property

:ref:`int<class_int>` **debugger/profiler_target_fps** :ref:`🔗<class_EditorSettings_property_debugger/profiler_target_fps>`

La velocidad de fotogramas objetivo que se muestra en el gráfico del perfilador visual, en fotogramas por segundo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/remote_inspect_refresh_interval:

.. rst-class:: classref-property

:ref:`float<class_float>` **debugger/remote_inspect_refresh_interval** :ref:`🔗<class_EditorSettings_property_debugger/remote_inspect_refresh_interval>`

El intervalo de actualización de las propiedades del inspector remoto (en segundos). Los valores más bajos son más reactivos, pero pueden causar parpadeos mientras el proyecto se ejecuta desde el editor y el árbol de escena **Remoto** está seleccionado en el dock del árbol de escena.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_debugger/remote_scene_tree_refresh_interval:

.. rst-class:: classref-property

:ref:`float<class_float>` **debugger/remote_scene_tree_refresh_interval** :ref:`🔗<class_EditorSettings_property_debugger/remote_scene_tree_refresh_interval>`

El intervalo de actualización del árbol de escenas remoto (en segundos). Los valores más bajos son más reactivos, pero pueden causar parpadeos mientras el proyecto se está ejecutando desde el editor y el árbol de escenas **Remoto** está seleccionado en el dock del árbol de escenas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/filesystem/always_show_folders:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/filesystem/always_show_folders** :ref:`🔗<class_EditorSettings_property_docks/filesystem/always_show_folders>`

Si es ``true``, muestra las carpetas en el panel inferior del dock del sistema de archivos cuando el modo de división está habilitado. Si es ``false``, solo se mostrarán los archivos en el panel inferior. El modo de división se puede alternar pulsando el icono situado junto a la ruta de la carpeta ``res://``.

\ **Nota:** Esta configuración no tiene ningún efecto cuando el modo de división está desactivado (que es el predeterminado).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/filesystem/ask_before_moving_files:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/filesystem/ask_before_moving_files** :ref:`🔗<class_EditorSettings_property_docks/filesystem/ask_before_moving_files>`

If ``true``, displays a confirmation dialog when moving or duplicating items in the FileSystem dock. This dialog can also be bypassed by holding :kbd:`Shift`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/filesystem/automatically_open_created_scripts:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/filesystem/automatically_open_created_scripts** :ref:`🔗<class_EditorSettings_property_docks/filesystem/automatically_open_created_scripts>`

If ``true``, scripts created in FileSystem dock will be automatically edited.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/filesystem/other_file_extensions:

.. rst-class:: classref-property

:ref:`String<class_String>` **docks/filesystem/other_file_extensions** :ref:`🔗<class_EditorSettings_property_docks/filesystem/other_file_extensions>`

Una lista separada por comas de las extensiones de archivo no soportadas que se mostrarán en el dock del Sistema de Archivos, por ejemplo, ``"ico,icns"``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/filesystem/textfile_extensions:

.. rst-class:: classref-property

:ref:`String<class_String>` **docks/filesystem/textfile_extensions** :ref:`🔗<class_EditorSettings_property_docks/filesystem/textfile_extensions>`

Una lista separada por comas de las extensiones de archivo que se consideran archivos de texto editables en el dock del Sistema de Archivos (haciendo doble clic en los archivos), por ejemplo, ``"txt,md,cfg,ini,log,json,yml,yaml,toml,xml"``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/filesystem/thumbnail_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **docks/filesystem/thumbnail_size** :ref:`🔗<class_EditorSettings_property_docks/filesystem/thumbnail_size>`

El tamaño de la miniatura que se utilizará en el dock del Sistema de Archivos (en píxeles). Véase también :ref:`filesystem/file_dialog/thumbnail_size<class_EditorSettings_property_filesystem/file_dialog/thumbnail_size>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/property_editor/auto_refresh_interval:

.. rst-class:: classref-property

:ref:`float<class_float>` **docks/property_editor/auto_refresh_interval** :ref:`🔗<class_EditorSettings_property_docks/property_editor/auto_refresh_interval>`

El intervalo de actualización que se utilizará para las propiedades del dock del Inspector. El efecto de este ajuste se nota principalmente al ajustar los gizmos en el editor 2D/3D y al mirar el inspector al mismo tiempo. Los valores más bajos hacen que el inspector se actualice más a menudo, pero consumen más tiempo de CPU.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/property_editor/subresource_hue_tint:

.. rst-class:: classref-property

:ref:`float<class_float>` **docks/property_editor/subresource_hue_tint** :ref:`🔗<class_EditorSettings_property_docks/property_editor/subresource_hue_tint>`

La intensidad del tinte que se utilizará para el fondo de los subrecursos en el dock Inspector. El tinte se utiliza para distinguir entre los diferentes subrecursos en el inspector. Los valores más altos dan como resultado una diferencia de color de fondo más notable.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/scene_tree/accessibility_warnings:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/scene_tree/accessibility_warnings** :ref:`🔗<class_EditorSettings_property_docks/scene_tree/accessibility_warnings>`

Si es ``true``, las advertencias relacionadas con la accesibilidad se muestran junto con otras advertencias de configuración.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/scene_tree/ask_before_deleting_related_animation_tracks:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/scene_tree/ask_before_deleting_related_animation_tracks** :ref:`🔗<class_EditorSettings_property_docks/scene_tree/ask_before_deleting_related_animation_tracks>`

Si es ``true``, cuando un nodo se borra con pistas de animación que lo referencian, aparece un diálogo de confirmación antes de que se borren las pistas. El diálogo aparecerá incluso cuando se utilice el atajo "Borrar (Sin Confirmar)".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/scene_tree/ask_before_revoking_unique_name:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/scene_tree/ask_before_revoking_unique_name** :ref:`🔗<class_EditorSettings_property_docks/scene_tree/ask_before_revoking_unique_name>`

Si es ``true``, muestra un diálogo de confirmación después de hacer clic con el botón izquierdo en el icono de "porcentaje" junto al nombre de un nodo en el dock del árbol de escenas. Al hacer clic, este icono revoca el nombre único de la escena del nodo, lo que puede afectar el comportamiento de los scripts que dependen de este nombre único de la escena debido a que ya no se encuentran los identificadores.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/scene_tree/auto_expand_to_selected:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/scene_tree/auto_expand_to_selected** :ref:`🔗<class_EditorSettings_property_docks/scene_tree/auto_expand_to_selected>`

Si es ``true``, el dock del árbol de escenas desplegará automáticamente los nodos cuando se seleccione un nodo que tenga padres plegados.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/scene_tree/center_node_on_reparent:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/scene_tree/center_node_on_reparent** :ref:`🔗<class_EditorSettings_property_docks/scene_tree/center_node_on_reparent>`

Si es ``true``, el nuevo nodo creado al cambiar el padre de los nodos se colocará en la posición media de los nodos seleccionados.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/scene_tree/derive_script_globals_by_name:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/scene_tree/derive_script_globals_by_name** :ref:`🔗<class_EditorSettings_property_docks/scene_tree/derive_script_globals_by_name>`

Si es ``true``, al extender un script, el nombre de clase global del script se inserta en el diálogo de creación del script, si existe. Si es ``false``, siempre se inserta la ruta del archivo del script.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/scene_tree/hide_filtered_out_parents:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/scene_tree/hide_filtered_out_parents** :ref:`🔗<class_EditorSettings_property_docks/scene_tree/hide_filtered_out_parents>`

Si es ``true``, el dock del árbol de escenas sólo mostrará los nodos que coincidan con el filtro, sin mostrar los padres que no lo hagan. Esta configuración también se puede cambiar en el menú superior del dock de la Escena.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_docks/scene_tree/start_create_dialog_fully_expanded:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **docks/scene_tree/start_create_dialog_fully_expanded** :ref:`🔗<class_EditorSettings_property_docks/scene_tree/start_create_dialog_fully_expanded>`

Si es ``true``, el diálogo Crear diálogo (Crear nuevo nodo/Crear nuevo recurso) comenzará con todas sus secciones expandidas. De lo contrario, las secciones se contraerán hasta que el usuario comience a buscar (lo que expandirá automáticamente las secciones según sea necesario).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/auto_resample_delay:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/2d/auto_resample_delay** :ref:`🔗<class_EditorSettings_property_editors/2d/auto_resample_delay>`

Tiempo de retardo para el remuestreo automático en el editor 2D (en segundos).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/bone_color1:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/bone_color1** :ref:`🔗<class_EditorSettings_property_editors/2d/bone_color1>`

La parada de "inicio" del gradiente de color que se utilizará para los huesos en el editor de esqueleto 2D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/bone_color2:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/bone_color2** :ref:`🔗<class_EditorSettings_property_editors/2d/bone_color2>`

La parada de "fin" del gradiente de color que se utilizará para los huesos en el editor de esqueleto 2D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/bone_ik_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/bone_ik_color** :ref:`🔗<class_EditorSettings_property_editors/2d/bone_ik_color>`

El color que se utilizará para los huesos habilitados para la cinemática inversa en el editor de esqueleto 2D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/bone_outline_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/bone_outline_color** :ref:`🔗<class_EditorSettings_property_editors/2d/bone_outline_color>`

El color de contorno que se utilizará para los huesos no seleccionados en el editor de esqueleto 2D. Véase también :ref:`editors/2d/bone_selected_color<class_EditorSettings_property_editors/2d/bone_selected_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/bone_outline_size:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/2d/bone_outline_size** :ref:`🔗<class_EditorSettings_property_editors/2d/bone_outline_size>`

El tamaño del contorno en el editor de esqueletos 2D (en píxeles). Véase también :ref:`editors/2d/bone_width<class_EditorSettings_property_editors/2d/bone_width>`.

\ **Nota:** Los cambios en este valor solo se aplican después de modificar un nodo :ref:`Bone2D<class_Bone2D>` de alguna manera, o cerrar y volver a abrir la escena.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/bone_selected_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/bone_selected_color** :ref:`🔗<class_EditorSettings_property_editors/2d/bone_selected_color>`

El color a utilizar para los huesos seleccionados en el editor de esqueletos 2D. Véase también :ref:`editors/2d/bone_outline_color<class_EditorSettings_property_editors/2d/bone_outline_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/bone_width:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/2d/bone_width** :ref:`🔗<class_EditorSettings_property_editors/2d/bone_width>`

El ancho del hueso en el editor de esqueletos 2D (en píxeles). Véase también :ref:`editors/2d/bone_outline_size<class_EditorSettings_property_editors/2d/bone_outline_size>`.

\ **Nota:** Los cambios en este valor solo se aplican después de modificar un nodo :ref:`Bone2D<class_Bone2D>` de alguna manera, o cerrar y volver a abrir la escena.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/grid_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/grid_color** :ref:`🔗<class_EditorSettings_property_editors/2d/grid_color>`

El color de la cuadrícula que se utilizará en el editor 2D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/guides_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/guides_color** :ref:`🔗<class_EditorSettings_property_editors/2d/guides_color>`

El color de las guías que se utilizará en el editor 2D. Las guías se pueden crear arrastrando el cursor del ratón a partir de las reglas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/locked_selection_rectangle_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/locked_selection_rectangle_color** :ref:`🔗<class_EditorSettings_property_editors/2d/locked_selection_rectangle_color>`

The color to use for the selection rectangle that surrounds selected locked nodes in the 2D editor viewport.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/ruler_width:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/2d/ruler_width** :ref:`🔗<class_EditorSettings_property_editors/2d/ruler_width>`

El grosor de la regla de coordenadas en el editor 2D. Aumentar esto también aumentará el tamaño de la fuente de la regla, mejorando la legibilidad cuando se utiliza una escala de editor más baja. El editor puede forzar un tamaño mínimo para mantener los números de la regla legibles.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/selection_rectangle_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/selection_rectangle_color** :ref:`🔗<class_EditorSettings_property_editors/2d/selection_rectangle_color>`

The color to use for the selection rectangle outlines that surrounds selected nodes in the 2D editor viewport.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/smart_snapping_line_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/smart_snapping_line_color** :ref:`🔗<class_EditorSettings_property_editors/2d/smart_snapping_line_color>`

The color to use when drawing smart snapping lines in the 2D editor. The smart snapping lines will automatically display when moving 2D nodes if smart snapping is enabled in the Snapping Options menu at the top of the 2D editor viewport.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/use_integer_zoom_by_default:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/2d/use_integer_zoom_by_default** :ref:`🔗<class_EditorSettings_property_editors/2d/use_integer_zoom_by_default>`

Si es ``true``, el editor 2D se ajustará a valores de zoom enteros cuando no se mantenga presionada la tecla :kbd:`Alt`. Si es ``false``, este comportamiento se intercambia.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/viewport_border_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/2d/viewport_border_color** :ref:`🔗<class_EditorSettings_property_editors/2d/viewport_border_color>`

El color del borde del viewport en el editor 2D. Este borde representa el tamaño del viewport en la resolución base definida en la Configuración del proyecto. Los objetos colocados fuera de este borde no serán visibles a menos que se utilice un nodo :ref:`Camera2D<class_Camera2D>`, o a menos que se cambie el tamaño de la ventana y el modo de estiramiento se establezca en ``disabled``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/2d/zoom_speed_factor:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/2d/zoom_speed_factor** :ref:`🔗<class_EditorSettings_property_editors/2d/zoom_speed_factor>`

El factor a utilizar al acercar o alejar en el editor 2D. Por ejemplo, ``1.1`` acercará en un 10% con cada paso. Si se establece en ``2.0``, el zoom solo recorrerá las potencias de dos.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/active_selection_box_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d/active_selection_box_color** :ref:`🔗<class_EditorSettings_property_editors/3d/active_selection_box_color>`

The color to use for the active selection box that surrounds selected nodes in the 3D editor viewport.

\ **Note:** The term "active" indicates that this object is the primary selection used as the basis for certain operations. This is the last selected :ref:`Node3D<class_Node3D>`, which can be reordered with :kbd:`Shift + Left mouse button`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/default_fov:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/default_fov** :ref:`🔗<class_EditorSettings_property_editors/3d/default_fov>`

El campo de visión vertical predeterminado de la cámara que se utilizará en el editor 3D (en grados). El campo de visión de la cámara se puede ajustar por escena utilizando el menú **Vista** en la parte superior del editor 3D. Si una escena ha tenido su campo de visión de la cámara ajustado usando el menú **Vista**, este ajuste se ignora en la escena en cuestión. Este ajuste también se ignora mientras que un nodo :ref:`Camera3D<class_Camera3D>` está siendo previsualizado en el editor.

\ **Nota:** La cámara del editor siempre usa el modo de aspecto **Mantener altura**.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/default_z_far:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/default_z_far** :ref:`🔗<class_EditorSettings_property_editors/3d/default_z_far>`

The default camera far clip distance to use in the 3D editor (in degrees). Higher values make it possible to view objects placed further away from the camera, at the cost of lower precision in the depth buffer (which can result in visible Z-fighting in the distance). The camera far clip distance can be adjusted on a per-scene basis using the **View** menu at the top of the 3D editor. If a scene had its camera far clip distance adjusted using the **View** menu, this setting is ignored in the scene in question. This setting is also ignored while a :ref:`Camera3D<class_Camera3D>` node is being previewed in the editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/default_z_near:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/default_z_near** :ref:`🔗<class_EditorSettings_property_editors/3d/default_z_near>`

The default camera near clip distance to use in the 3D editor (in degrees). Lower values make it possible to view objects placed closer to the camera, at the cost of lower precision in the depth buffer (which can result in visible Z-fighting in the distance). The camera near clip distance can be adjusted on a per-scene basis using the **View** menu at the top of the 3D editor. If a scene had its camera near clip distance adjusted using the **View** menu, this setting is ignored in the scene in question. This setting is also ignored while a :ref:`Camera3D<class_Camera3D>` node is being previewed in the editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/freelook/freelook_activation_modifier:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/freelook/freelook_activation_modifier** :ref:`🔗<class_EditorSettings_property_editors/3d/freelook/freelook_activation_modifier>`

La tecla modificadora que se utilizará para activar la vista libre en el editor 3D (además de pulsar el botón derecho del ratón).

\ **Nota:** Independientemente de este ajuste, el atajo de teclado para activar/desactivar la vista libre (:kbd:`Shift + F` por defecto) está siempre disponible.

\ **Nota:** En ciertos gestores de ventanas en Linux, la tecla :kbd:`Alt` será interceptada por el gestor de ventanas al hacer clic en un botón del ratón al mismo tiempo. Esto significa que Godot no verá la tecla modificadora como pulsada.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/freelook/freelook_base_speed:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/freelook/freelook_base_speed** :ref:`🔗<class_EditorSettings_property_editors/3d/freelook/freelook_base_speed>`

La velocidad base de la vista libre 3D en unidades por segundo. Esto se puede ajustar utilizando la rueda del ratón mientras se está en el modo de vista libre, o manteniendo pulsadas las teclas modificadoras "rápido" o "lento" (:kbd:`Shift` y :kbd:`Alt` por defecto, respectivamente).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/freelook/freelook_inertia:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/freelook/freelook_inertia** :ref:`🔗<class_EditorSettings_property_editors/3d/freelook/freelook_inertia>`

La inercia de la cámara de vista libre 3D. Los valores más altos hacen que la cámara empiece y se detenga más lentamente, lo que se ve más suave pero añade latencia.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/freelook/freelook_invert_y_axis:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/freelook/freelook_invert_y_axis** :ref:`🔗<class_EditorSettings_property_editors/3d/freelook/freelook_invert_y_axis>`

If ``true``, invert the vertical mouse axis when using freelook mode in the 3D editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/freelook/freelook_navigation_scheme:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/freelook/freelook_navigation_scheme** :ref:`🔗<class_EditorSettings_property_editors/3d/freelook/freelook_navigation_scheme>`

The navigation scheme to use when freelook is enabled in the 3D editor. Some of the navigation schemes below may be more convenient when designing specific levels in the 3D editor.

- **Default:** The "Freelook Forward", "Freelook Backward", "Freelook Up" and "Freelook Down" keys will move relative to the camera, taking its pitch angle into account for the movement.

- **Partially Axis-Locked:** The "Freelook Forward" and "Freelook Backward" keys will move relative to the camera, taking its pitch angle into account for the movement. The "Freelook Up" and "Freelook Down" keys will move in an "absolute" manner, *not* taking the camera's pitch angle into account for the movement.

- **Fully Axis-Locked:** The "Freelook Forward", "Freelook Backward", "Freelook Up" and "Freelook Down" keys will move in an "absolute" manner, *not* taking the camera's pitch angle into account for the movement.

See also :ref:`editors/3d/navigation/navigation_scheme<class_EditorSettings_property_editors/3d/navigation/navigation_scheme>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/freelook/freelook_sensitivity:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/freelook/freelook_sensitivity** :ref:`🔗<class_EditorSettings_property_editors/3d/freelook/freelook_sensitivity>`

La sensibilidad del ratón que se utilizará mientras el modo de vista libre está activo en el editor 3D. Véase también :ref:`editors/3d/navigation_feel/orbit_sensitivity<class_EditorSettings_property_editors/3d/navigation_feel/orbit_sensitivity>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/freelook/freelook_speed_zoom_link:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/freelook/freelook_speed_zoom_link** :ref:`🔗<class_EditorSettings_property_editors/3d/freelook/freelook_speed_zoom_link>`

Si es ``true``, la velocidad de vista libre está ligada al valor de zoom usado en el modo de órbita de cámara en el editor 3D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/grid_division_level_bias:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/grid_division_level_bias** :ref:`🔗<class_EditorSettings_property_editors/3d/grid_division_level_bias>`

El sesgo de división de la rejilla que se utilizará en el editor 3D. Los valores negativos harán que las divisiones de la rejilla pequeña aparezcan antes, mientras que los valores positivos harán que las divisiones de la rejilla pequeña aparezcan después.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/grid_division_level_max:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/grid_division_level_max** :ref:`🔗<class_EditorSettings_property_editors/3d/grid_division_level_max>`

The largest grid division to use in the 3D editor. Together with :ref:`editors/3d/primary_grid_steps<class_EditorSettings_property_editors/3d/primary_grid_steps>`, this determines how large the grid divisions can be. The grid divisions will not be able to get larger than ``primary_grid_steps ^ grid_division_level_max`` units. By default, when :ref:`editors/3d/primary_grid_steps<class_EditorSettings_property_editors/3d/primary_grid_steps>` is ``8``, this means grid divisions cannot get larger than ``64`` units each (so primary grid lines are ``512`` units apart), no matter how far away the camera is from the grid.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/grid_division_level_min:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/grid_division_level_min** :ref:`🔗<class_EditorSettings_property_editors/3d/grid_division_level_min>`

The smallest grid division to use in the 3D editor. Together with :ref:`editors/3d/primary_grid_steps<class_EditorSettings_property_editors/3d/primary_grid_steps>`, this determines how small the grid divisions can be. The grid divisions will not be able to get smaller than ``primary_grid_steps ^ grid_division_level_min`` units. By default, this means grid divisions cannot get smaller than 1 unit each, no matter how close the camera is from the grid.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/grid_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/grid_size** :ref:`🔗<class_EditorSettings_property_editors/3d/grid_size>`

The grid size in units. Higher values prevent the grid from appearing "cut off" at certain angles, but make the grid more demanding to render. Depending on the camera's position, the grid may not be fully visible since a shader is used to fade it progressively.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/grid_xy_plane:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/grid_xy_plane** :ref:`🔗<class_EditorSettings_property_editors/3d/grid_xy_plane>`

Si es ``true``, se renderiza la cuadrícula en el plano XY en perspectiva. Esto puede ser útil para juegos 3D de desplazamiento lateral.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/grid_xz_plane:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/grid_xz_plane** :ref:`🔗<class_EditorSettings_property_editors/3d/grid_xz_plane>`

Si es ``true``, representa la cuadrícula en el plano XZ en vista en perspectiva.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/grid_yz_plane:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/grid_yz_plane** :ref:`🔗<class_EditorSettings_property_editors/3d/grid_yz_plane>`

Si es ``true``, se renderiza la cuadrícula en el plano YZ en perspectiva. Esto puede ser útil para juegos 3D de desplazamiento lateral.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/manipulator_gizmo_opacity:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/manipulator_gizmo_opacity** :ref:`🔗<class_EditorSettings_property_editors/3d/manipulator_gizmo_opacity>`

Opacity of the default gizmo for moving, rotating, and scaling 3D nodes.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/manipulator_gizmo_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/manipulator_gizmo_size** :ref:`🔗<class_EditorSettings_property_editors/3d/manipulator_gizmo_size>`

Size of the default gizmo for moving, rotating, and scaling 3D nodes.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/emulate_3_button_mouse:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/navigation/emulate_3_button_mouse** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/emulate_3_button_mouse>`

If ``true``, enables 3-button mouse emulation mode. This is useful on laptops when using a trackpad.

When 3-button mouse emulation mode is enabled, the pan, zoom and orbit modifiers can always be used in the 3D editor viewport, even when not holding down any mouse button.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/emulate_numpad:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/navigation/emulate_numpad** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/emulate_numpad>`

If ``true``, allows using the top row :kbd:`0`-:kbd:`9` keys to function as their equivalent numpad keys for 3D editor navigation. This should be enabled on keyboards that have no numeric keypad available.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/invert_x_axis:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/navigation/invert_x_axis** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/invert_x_axis>`

If ``true``, invert the horizontal mouse axis when panning or orbiting in the 3D editor. This setting does *not* apply to freelook mode.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/invert_y_axis:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/navigation/invert_y_axis** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/invert_y_axis>`

If ``true``, invert the vertical mouse axis when panning or orbiting in the 3D editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/navigation_scheme:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/navigation/navigation_scheme** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/navigation_scheme>`

The navigation scheme preset to use in the 3D editor. Changing this setting will affect the mouse button and modifier keys used to navigate the 3D editor viewport.

All schemes can use :kbd:`Mouse wheel` to zoom.

- **Godot:** :kbd:`Middle mouse button` to orbit. :kbd:`Shift + Middle mouse button` to pan. :kbd:`Ctrl + Middle mouse button` to zoom.

- **Maya:** :kbd:`Alt + Left mouse button` to orbit. :kbd:`Middle mouse button` to pan, :kbd:`Shift + Middle mouse button` to pan 10 times faster. :kbd:`Alt + Right mouse button` to zoom.

- **Modo:** :kbd:`Alt + Left mouse button` to orbit. :kbd:`Alt + Shift + Left mouse button` to pan. :kbd:`Ctrl + Alt + Left mouse button` to zoom.

- **Tablet/Trackpad:** :kbd:`Alt` to orbit. :kbd:`Shift` to pan. :kbd:`Ctrl` to zoom. Enables 3-button mouse emulation mode.

See also :ref:`editors/3d/navigation/orbit_mouse_button<class_EditorSettings_property_editors/3d/navigation/orbit_mouse_button>`, :ref:`editors/3d/navigation/pan_mouse_button<class_EditorSettings_property_editors/3d/navigation/pan_mouse_button>`, :ref:`editors/3d/navigation/zoom_mouse_button<class_EditorSettings_property_editors/3d/navigation/zoom_mouse_button>`, :ref:`editors/3d/freelook/freelook_navigation_scheme<class_EditorSettings_property_editors/3d/freelook/freelook_navigation_scheme>`, and :ref:`editors/3d/navigation/emulate_3_button_mouse<class_EditorSettings_property_editors/3d/navigation/emulate_3_button_mouse>`.

\ **Note:** On certain window managers on Linux, the :kbd:`Alt` key will be intercepted by the window manager when clicking a mouse button at the same time. This means Godot will not see the modifier key as being pressed.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/orbit_mouse_button:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/navigation/orbit_mouse_button** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/orbit_mouse_button>`

El botón del ratón que debe mantenerse pulsado para orbitar en la vista del editor 3D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/pan_mouse_button:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/navigation/pan_mouse_button** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/pan_mouse_button>`

El botón del ratón que debe mantenerse pulsado para panear en la vista del editor 3D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/show_viewport_navigation_gizmo:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/navigation/show_viewport_navigation_gizmo** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/show_viewport_navigation_gizmo>`

Si es ``true``, muestra gizmos para mover y rotar la cámara en las esquinas inferiores de la vista del editor 3D. Útil para dispositivos que usan pantalla táctil.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/show_viewport_rotation_gizmo:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/navigation/show_viewport_rotation_gizmo** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/show_viewport_rotation_gizmo>`

Si es ``true``, muestra un pequeño gizmo de orientación en la esquina superior derecha de las vistas del editor 3D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/warped_mouse_panning:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d/navigation/warped_mouse_panning** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/warped_mouse_panning>`

Si es ``true``, el cursor del ratón se reposiciona al borde opuesto de la vista 3D mientras se panea en el editor 3D. Esto hace posible panear sobre un área grande sin tener que salir del modo de paneo y ajustar el cursor del ratón.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/zoom_mouse_button:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/navigation/zoom_mouse_button** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/zoom_mouse_button>`

El botón del ratón que debe mantenerse pulsado para hacer zoom en la vista del editor 3D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation/zoom_style:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/navigation/zoom_style** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation/zoom_style>`

La dirección del movimiento del cursor del ratón a usar al hacer zoom moviendo el ratón. Esto no afecta al zoom con la rueda del ratón.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation_feel/angle_snap_threshold:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/navigation_feel/angle_snap_threshold** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation_feel/angle_snap_threshold>`

El umbral de ángulo para ajustar la rotación de la cámara a ángulos de 45 grados mientras se orbita con :kbd:`Alt` presionado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation_feel/orbit_inertia:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/navigation_feel/orbit_inertia** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation_feel/orbit_inertia>`

La inercia a usar al orbitar en el editor 3D. Valores más altos hacen que la cámara arranque y se detenga más lentamente, lo que se ve más suave pero añade latencia.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation_feel/orbit_sensitivity:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/navigation_feel/orbit_sensitivity** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation_feel/orbit_sensitivity>`

La sensibilidad del ratón a usar al orbitar en el editor 3D. Véase también :ref:`editors/3d/freelook/freelook_sensitivity<class_EditorSettings_property_editors/3d/freelook/freelook_sensitivity>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation_feel/translation_inertia:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/navigation_feel/translation_inertia** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation_feel/translation_inertia>`

The inertia to use when panning in the 3D editor. Higher values make the camera start and stop slower, which looks smoother but adds latency.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation_feel/translation_sensitivity:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/navigation_feel/translation_sensitivity** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation_feel/translation_sensitivity>`

The mouse sensitivity to use when panning in the 3D editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/navigation_feel/zoom_inertia:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/navigation_feel/zoom_inertia** :ref:`🔗<class_EditorSettings_property_editors/3d/navigation_feel/zoom_inertia>`

La inercia a usar al hacer zoom en el editor 3D. Valores más altos hacen que la cámara arranque y se detenga más lentamente, lo que se ve más suave pero añade latencia.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/primary_grid_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d/primary_grid_color** :ref:`🔗<class_EditorSettings_property_editors/3d/primary_grid_color>`

El color a usar para la cuadrícula 3D principal. El canal alfa del color afecta la opacidad de la cuadrícula.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/primary_grid_steps:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/primary_grid_steps** :ref:`🔗<class_EditorSettings_property_editors/3d/primary_grid_steps>`

Si se establece por encima de 0, dónde se debe dibujar una línea de cuadrícula principal. Por defecto, las líneas principales están configuradas para ser más visibles que las líneas secundarias. Esto ayuda con las mediciones en el editor 3D. Véase también :ref:`editors/3d/primary_grid_color<class_EditorSettings_property_editors/3d/primary_grid_color>` y :ref:`editors/3d/secondary_grid_color<class_EditorSettings_property_editors/3d/secondary_grid_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/secondary_grid_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d/secondary_grid_color** :ref:`🔗<class_EditorSettings_property_editors/3d/secondary_grid_color>`

El color a usar para la cuadrícula 3D secundaria. Generalmente es un color menos visible que :ref:`editors/3d/primary_grid_color<class_EditorSettings_property_editors/3d/primary_grid_color>`. El canal alfa del color afecta la opacidad de la cuadrícula.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/selection_box_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d/selection_box_color** :ref:`🔗<class_EditorSettings_property_editors/3d/selection_box_color>`

The color to use for the selection box that surrounds selected nodes in the 3D editor viewport.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/show_gizmo_during_rotation:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d/show_gizmo_during_rotation** :ref:`🔗<class_EditorSettings_property_editors/3d/show_gizmo_during_rotation>`

Si está marcado, el gizmo de transformación permanece visible durante la rotación en ese modo de transformación.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d/view_plane_rotation_gizmo_scale:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d/view_plane_rotation_gizmo_scale** :ref:`🔗<class_EditorSettings_property_editors/3d/view_plane_rotation_gizmo_scale>`

The scale of the outer circle of the rotation gizmo as view plane rotation in the 3D editor. If set to ``2.0``, the outer circle has twice the radius of the XYZ rotation gizmo sphere.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/aabb:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/aabb** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/aabb>`

El color a usar para el gizmo AABB que muestra el :ref:`AABB<class_AABB>` personalizado de :ref:`GeometryInstance3D<class_GeometryInstance3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/camera:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/camera** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/camera>`

El color del gizmo del editor 3D para nodos :ref:`Camera3D<class_Camera3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/csg:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/csg** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/csg>`

El color del gizmo del editor 3D para nodos CSG (como :ref:`CSGShape3D<class_CSGShape3D>` o :ref:`CSGBox3D<class_CSGBox3D>`).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/decal:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/decal** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/decal>`

El color del gizmo del editor 3D para nodos :ref:`Decal<class_Decal>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/fog_volume:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/fog_volume** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/fog_volume>`

El color del gizmo del editor 3D para los nodos :ref:`FogVolume<class_FogVolume>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/gridmap_grid:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/gridmap_grid** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/gridmap_grid>`

El color del gizmo del editor 3D para la cuadrícula de :ref:`GridMap<class_GridMap>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/ik_chain:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/ik_chain** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/ik_chain>`

El color del gizmo del editor 3D para las guías de :ref:`IKModifier3D<class_IKModifier3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/instantiated:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/instantiated** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/instantiated>`

La sobrescritura de color a usar para los gizmos del editor 3D si el :ref:`Node3D<class_Node3D>` en cuestión es parte de un archivo de escena instanciado (desde la perspectiva de la escena actual).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/joint** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint>`

El color del gizmo del editor 3D para los :ref:`Joint3D<class_Joint3D>`\ s y :ref:`PhysicalBone3D<class_PhysicalBone3D>`\ s.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint_body_a:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/joint_body_a** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint_body_a>`

Color para representar :ref:`Joint3D.node_a<class_Joint3D_property_node_a>` para algunos tipos de :ref:`Joint3D<class_Joint3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint_body_b:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/joint_body_b** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/joint_body_b>`

Color para representar :ref:`Joint3D.node_b<class_Joint3D_property_node_b>` para algunos tipos de :ref:`Joint3D<class_Joint3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/lightmap_lines:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/lightmap_lines** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/lightmap_lines>`

Color de las líneas mostradas en la cuadrícula del nodo :ref:`LightmapGI<class_LightmapGI>` procesado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/lightprobe_lines:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/lightprobe_lines** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/lightprobe_lines>`

El color del gizmo del editor 3D usado para los nodos :ref:`LightmapProbe<class_LightmapProbe>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/occluder:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/occluder** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/occluder>`

El color del gizmo del editor 3D usado para los nodos :ref:`OccluderInstance3D<class_OccluderInstance3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particle_attractor:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/particle_attractor** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particle_attractor>`

El color del gizmo del editor 3D usado para los nodos :ref:`GPUParticlesAttractor3D<class_GPUParticlesAttractor3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particle_collision:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/particle_collision** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particle_collision>`

El color del gizmo del editor 3D usado para los nodos :ref:`GPUParticlesCollision3D<class_GPUParticlesCollision3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particles:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/particles** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/particles>`

El color del gizmo del editor 3D usado para los nodos :ref:`CPUParticles3D<class_CPUParticles3D>` y :ref:`GPUParticles3D<class_GPUParticles3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/path_tilt:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/path_tilt** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/path_tilt>`

El color del gizmo del editor 3D usado para los círculos de inclinación de :ref:`Path3D<class_Path3D>`, que indican la dirección hacia la que está inclinado el :ref:`Curve3D<class_Curve3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/reflection_probe:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/reflection_probe** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/reflection_probe>`

El color del gizmo del editor 3D usado para los nodos :ref:`ReflectionProbe<class_ReflectionProbe>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/selected_bone:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/selected_bone** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/selected_bone>`

El color del gizmo del editor 3D usado para el hueso :ref:`Skeleton3D<class_Skeleton3D>` actualmente seleccionado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/skeleton:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/skeleton** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/skeleton>`

El color del gizmo del editor 3D usado para los nodos :ref:`Skeleton3D<class_Skeleton3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_collision:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/spring_bone_collision** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_collision>`

El color del gizmo del editor 3D usado para los nodos :ref:`SpringBoneCollision3D<class_SpringBoneCollision3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_inside_collision:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/spring_bone_inside_collision** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_inside_collision>`

El color del gizmo del editor 3D usado para los nodos :ref:`SpringBoneCollision3D<class_SpringBoneCollision3D>` con modo interior.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_joint:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/spring_bone_joint** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/spring_bone_joint>`

El color del gizmo del editor 3D usado para los nodos :ref:`SpringBoneSimulator3D<class_SpringBoneSimulator3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/stream_player_3d:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/stream_player_3d** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/stream_player_3d>`

El color del gizmo del editor 3D usado para el ángulo de emisión de :ref:`AudioStreamPlayer3D<class_AudioStreamPlayer3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/visibility_notifier:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/visibility_notifier** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/visibility_notifier>`

El color del gizmo del editor 3D usado para los nodos :ref:`VisibleOnScreenNotifier3D<class_VisibleOnScreenNotifier3D>` y :ref:`VisibleOnScreenEnabler3D<class_VisibleOnScreenEnabler3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/voxel_gi:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/3d_gizmos/gizmo_colors/voxel_gi** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_colors/voxel_gi>`

El color del gizmo del editor 3D usado para los nodos :ref:`VoxelGI<class_VoxelGI>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/bone_axis_length:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d_gizmos/gizmo_settings/bone_axis_length** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/bone_axis_length>`

La longitud de los artilugios óseos :ref:`Skeleton3D<class_Skeleton3D>` en el editor 3D.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/bone_shape:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/3d_gizmos/gizmo_settings/bone_shape** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/bone_shape>`

The shape of :ref:`Skeleton3D<class_Skeleton3D>` bone gizmos in the 3D editor. **Wire** is a thin line, while **Octahedron** is a set of lines that represent a thicker hollow line pointing in a specific direction (similar to most 3D animation software).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/lightmap_gi_probe_size:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d_gizmos/gizmo_settings/lightmap_gi_probe_size** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/lightmap_gi_probe_size>`

Tamaño de los gizmos de sonda mostrados al editar nodos :ref:`LightmapGI<class_LightmapGI>` y :ref:`LightmapProbe<class_LightmapProbe>`. Establecer esto en ``0.0`` ocultará las esferas de sonda de :ref:`LightmapGI<class_LightmapGI>` y la estructura alámbrica de los nodos :ref:`LightmapProbe<class_LightmapProbe>`, pero mantendrá intactas las estructuras alámbricas que conectan las sondas de :ref:`LightmapGI<class_LightmapGI>` y los iconos de cartelera de :ref:`LightmapProbe<class_LightmapProbe>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/path3d_tilt_disk_size:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/3d_gizmos/gizmo_settings/path3d_tilt_disk_size** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/path3d_tilt_disk_size>`

El tamaño del gizmo de disco que se muestra al editar las manijas de inclinación de :ref:`Path3D<class_Path3D>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/show_collision_shapes_only_when_selected:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/3d_gizmos/gizmo_settings/show_collision_shapes_only_when_selected** :ref:`🔗<class_EditorSettings_property_editors/3d_gizmos/gizmo_settings/show_collision_shapes_only_when_selected>`

If ``true``, collision shapes in the 3D editor are visible only when selected. If ``false``, collision shapes are always visible.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/autorename_animation_tracks:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/animation/autorename_animation_tracks** :ref:`🔗<class_EditorSettings_property_editors/animation/autorename_animation_tracks>`

Si es ``true``, actualiza automáticamente las rutas de destino de las pistas de animación al renombrar o reemparentar nodos en el panel del árbol de escenas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/confirm_insert_track:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/animation/confirm_insert_track** :ref:`🔗<class_EditorSettings_property_editors/animation/confirm_insert_track>`

Si es ``true``, muestra un diálogo de confirmación al añadir una nueva pista a una animación presionando el icono de "llave" al lado de una propiedad. Mantener pulsado Mayús omitirá el diálogo.

Si es ``false``, el comportamiento se invierte, es decir, el diálogo solo aparecerá cuando Shift se mantiene pulsado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/default_animation_step:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/animation/default_animation_step** :ref:`🔗<class_EditorSettings_property_editors/animation/default_animation_step>`

Paso predeterminado utilizado al crear una nueva :ref:`Animation<class_Animation>` en el panel inferior de Animación. Sólo afecta a la primera animación creada en el :ref:`AnimationPlayer<class_AnimationPlayer>`. Por defecto, otras animaciones recién creadas usarán el paso de las anteriores.

Este valor siempre se expresa en segundos. Si quieres, por ejemplo, que ``10`` FPS sea el valor predeterminado, tienes que establecer el paso predeterminado en ``0.1``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/default_create_bezier_tracks:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/animation/default_create_bezier_tracks** :ref:`🔗<class_EditorSettings_property_editors/animation/default_create_bezier_tracks>`

Si es ``true``, crea una pista de Bézier en lugar de una pista estándar al presionar el icono de «llave» junto a una propiedad. Las pistas de Bézier proporcionan más control sobre las curvas de animación, pero son más difíciles de ajustar rápidamente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/default_create_reset_tracks:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/animation/default_create_reset_tracks** :ref:`🔗<class_EditorSettings_property_editors/animation/default_create_reset_tracks>`

Si es ``true``, crea una pista ``RESET`` al crear una nueva pista de animación. Esta pista se puede usar para restaurar la animación a un estado "predeterminado".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/default_fps_compatibility:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/animation/default_fps_compatibility** :ref:`🔗<class_EditorSettings_property_editors/animation/default_fps_compatibility>`

Controla si :ref:`AnimationPlayer<class_AnimationPlayer>` aplicará el ajuste a los FPS enteros más cercanos cuando el ajuste está en modo Segundos. La opción se recuerda localmente para una escena y esta opción sólo determina el valor predeterminado cuando la escena aún no tiene estado local.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/default_fps_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/animation/default_fps_mode** :ref:`🔗<class_EditorSettings_property_editors/animation/default_fps_mode>`

Modo de paso predeterminado para :ref:`AnimationPlayer<class_AnimationPlayer>` (segundos o FPS). La opción se recuerda localmente para una escena y esta opción sólo determina el valor predeterminado cuando la escena aún no tiene estado local.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/insert_at_current_time:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/animation/insert_at_current_time** :ref:`🔗<class_EditorSettings_property_editors/animation/insert_at_current_time>`

Si es ``true``, las claves de animación y los marcadores se insertan en el tiempo actual de la animación.

Si es ``false``, se insertan en la posición del cursor del ratón.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/onion_layers_future_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/animation/onion_layers_future_color** :ref:`🔗<class_EditorSettings_property_editors/animation/onion_layers_future_color>`

El color de modulación a usar para los fotogramas "futuros" mostrados en la función de \*onion skinning\* del editor de animaciones.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/animation/onion_layers_past_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/animation/onion_layers_past_color** :ref:`🔗<class_EditorSettings_property_editors/animation/onion_layers_past_color>`

The modulate color to use for "past" frames displayed in the animation editor's onion skinning feature.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/audio_buses/active_max_db_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/audio_buses/active_max_db_color** :ref:`🔗<class_EditorSettings_property_editors/audio_buses/active_max_db_color>`

The color at the top of the VU meter gradient when it is active.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/audio_buses/active_min_db_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/audio_buses/active_min_db_color** :ref:`🔗<class_EditorSettings_property_editors/audio_buses/active_min_db_color>`

The color at the bottom of the VU meter gradient when it is active.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/audio_buses/active_normalized_db_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/audio_buses/active_normalized_db_color** :ref:`🔗<class_EditorSettings_property_editors/audio_buses/active_normalized_db_color>`

The color at 0 dB of the VU meter gradient when it is active.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/audio_buses/inactive_max_db_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/audio_buses/inactive_max_db_color** :ref:`🔗<class_EditorSettings_property_editors/audio_buses/inactive_max_db_color>`

The color at the top of the VU meter gradient when it is inactive.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/audio_buses/inactive_min_db_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/audio_buses/inactive_min_db_color** :ref:`🔗<class_EditorSettings_property_editors/audio_buses/inactive_min_db_color>`

The color at the bottom of the VU meter gradient when it is inactive.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/audio_buses/inactive_normalized_db_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/audio_buses/inactive_normalized_db_color** :ref:`🔗<class_EditorSettings_property_editors/audio_buses/inactive_normalized_db_color>`

The color at 0 dB of the VU meter gradient when it is inactive.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/audio_buses/tint_over_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/audio_buses/tint_over_color** :ref:`🔗<class_EditorSettings_property_editors/audio_buses/tint_over_color>`

El color del multiplicador para el degradado del medidor VU cuando está inactivo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/audio_buses/tint_under_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/audio_buses/tint_under_color** :ref:`🔗<class_EditorSettings_property_editors/audio_buses/tint_under_color>`

El color del multiplicador para el degradado del medidor de VU cuando el audio no está llegando.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/bone_mapper/handle_colors/error:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/bone_mapper/handle_colors/error** :ref:`🔗<class_EditorSettings_property_editors/bone_mapper/handle_colors/error>`

.. container:: contribute

	There is currently no description for this property. Please help us by `contributing one <https://contributing.godotengine.org/en/latest/development/documentation/class_reference.html>`__!

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/bone_mapper/handle_colors/missing:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/bone_mapper/handle_colors/missing** :ref:`🔗<class_EditorSettings_property_editors/bone_mapper/handle_colors/missing>`

.. container:: contribute

	There is currently no description for this property. Please help us by `contributing one <https://contributing.godotengine.org/en/latest/development/documentation/class_reference.html>`__!

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/bone_mapper/handle_colors/set:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/bone_mapper/handle_colors/set** :ref:`🔗<class_EditorSettings_property_editors/bone_mapper/handle_colors/set>`

.. container:: contribute

	There is currently no description for this property. Please help us by `contributing one <https://contributing.godotengine.org/en/latest/development/documentation/class_reference.html>`__!

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/bone_mapper/handle_colors/unset:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/bone_mapper/handle_colors/unset** :ref:`🔗<class_EditorSettings_property_editors/bone_mapper/handle_colors/unset>`

.. container:: contribute

	There is currently no description for this property. Please help us by `contributing one <https://contributing.godotengine.org/en/latest/development/documentation/class_reference.html>`__!

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/grid_map/pick_distance:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/grid_map/pick_distance** :ref:`🔗<class_EditorSettings_property_editors/grid_map/pick_distance>`

La distancia máxima a la que se pueden colocar los \*tiles\* en un GridMap, relativa a la posición de la cámara (en unidades 3D).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/grid_map/preview_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/grid_map/preview_size** :ref:`🔗<class_EditorSettings_property_editors/grid_map/preview_size>`

Tamaño de la textura de las vistas previas de malla generadas para la MeshLibrary de GridMap.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/panning/2d_editor_pan_speed:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/panning/2d_editor_pan_speed** :ref:`🔗<class_EditorSettings_property_editors/panning/2d_editor_pan_speed>`

The panning speed when using the mouse wheel or touchscreen events in the 2D editor. This setting does not apply to panning by holding down the middle or right mouse buttons.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/panning/2d_editor_panning_scheme:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/panning/2d_editor_panning_scheme** :ref:`🔗<class_EditorSettings_property_editors/panning/2d_editor_panning_scheme>`

Controls whether the mouse wheel scroll zooms or pans in the 2D editor. See also :ref:`editors/panning/sub_editors_panning_scheme<class_EditorSettings_property_editors/panning/sub_editors_panning_scheme>` and :ref:`editors/panning/animation_editors_panning_scheme<class_EditorSettings_property_editors/panning/animation_editors_panning_scheme>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/panning/animation_editors_panning_scheme:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/panning/animation_editors_panning_scheme** :ref:`🔗<class_EditorSettings_property_editors/panning/animation_editors_panning_scheme>`

Controla si la rueda del ratón hace zoom o paneo en los editores de pistas de animación y de Bézier. Véase también :ref:`editors/panning/2d_editor_panning_scheme<class_EditorSettings_property_editors/panning/2d_editor_panning_scheme>` y :ref:`editors/panning/sub_editors_panning_scheme<class_EditorSettings_property_editors/panning/sub_editors_panning_scheme>` (que controla el comportamiento del paneo del editor de árboles de mezcla de animación).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/panning/simple_panning:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/panning/simple_panning** :ref:`🔗<class_EditorSettings_property_editors/panning/simple_panning>`

If ``true``, allows panning by holding down :kbd:`Space` in the 2D editor viewport (in addition to panning with the middle or right mouse buttons). If ``false``, the left mouse button must be held down while holding down :kbd:`Space` to pan in the 2D editor viewport.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/panning/sub_editors_panning_scheme:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/panning/sub_editors_panning_scheme** :ref:`🔗<class_EditorSettings_property_editors/panning/sub_editors_panning_scheme>`

Controls whether the mouse wheel scroll zooms or pans in subeditors. The list of affected subeditors is: animation blend tree editor, :ref:`Polygon2D<class_Polygon2D>` editor, tileset editor, texture region editor and visual shader editor. See also :ref:`editors/panning/2d_editor_panning_scheme<class_EditorSettings_property_editors/panning/2d_editor_panning_scheme>` and :ref:`editors/panning/animation_editors_panning_scheme<class_EditorSettings_property_editors/panning/animation_editors_panning_scheme>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/panning/warped_mouse_panning:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/panning/warped_mouse_panning** :ref:`🔗<class_EditorSettings_property_editors/panning/warped_mouse_panning>`

If ``true``, warps the mouse around the 2D viewport while panning in the 2D editor. This makes it possible to pan over a large area without having to exit panning and adjust the mouse cursor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/panning/zoom_style:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/panning/zoom_style** :ref:`🔗<class_EditorSettings_property_editors/panning/zoom_style>`

La dirección de movimiento del cursor del ratón a utilizar al hacer zoom arrastrando en cualquier editor (excepto el editor de escenas 3D) moviendo el ratón. Esto no afecta al zoom con la rueda del ratón.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/polygon_editor/auto_bake_delay:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/polygon_editor/auto_bake_delay** :ref:`🔗<class_EditorSettings_property_editors/polygon_editor/auto_bake_delay>`

The delay in seconds until more complex and performance costly polygon editors commit their outlines, e.g. the 2D navigation polygon editor rebakes the navigation mesh polygons. A negative value stops the auto bake.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/polygon_editor/point_grab_radius:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/polygon_editor/point_grab_radius** :ref:`🔗<class_EditorSettings_property_editors/polygon_editor/point_grab_radius>`

El radio en el que se pueden seleccionar puntos en los editores :ref:`Polygon2D<class_Polygon2D>` y :ref:`CollisionPolygon2D<class_CollisionPolygon2D>` (en píxeles). Valores más altos facilitan la selección rápida de puntos, pero pueden dificultar la selección del punto esperado cuando varios puntos están ubicados cerca unos de otros.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/polygon_editor/show_previous_outline:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/polygon_editor/show_previous_outline** :ref:`🔗<class_EditorSettings_property_editors/polygon_editor/show_previous_outline>`

Si es ``true``, muestra la forma anterior del polígono en los editores de polígonos 2D con un contorno gris opaco. Este contorno se muestra al arrastrar un punto hasta que se suelta el botón izquierdo del ratón.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/shader_editor/behavior/files/restore_shaders_on_load:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/shader_editor/behavior/files/restore_shaders_on_load** :ref:`🔗<class_EditorSettings_property_editors/shader_editor/behavior/files/restore_shaders_on_load>`

Si es ``true``, vuelve a abrir los archivos de shader que estaban abiertos en el editor de shaders cuando se cerró el proyecto por última vez.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/tiles_editor/display_grid:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/tiles_editor/display_grid** :ref:`🔗<class_EditorSettings_property_editors/tiles_editor/display_grid>`

Si es ``true``, muestra una cuadrícula mientras el editor TileMap está activo. Véase también :ref:`editors/tiles_editor/grid_color<class_EditorSettings_property_editors/tiles_editor/grid_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/tiles_editor/grid_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/tiles_editor/grid_color** :ref:`🔗<class_EditorSettings_property_editors/tiles_editor/grid_color>`

El color a usar para la cuadrícula del editor TileMap.

\ **Nota:** Solo es efectivo si :ref:`editors/tiles_editor/display_grid<class_EditorSettings_property_editors/tiles_editor/display_grid>` es ``true``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/tiles_editor/highlight_selected_layer:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editors/tiles_editor/highlight_selected_layer** :ref:`🔗<class_EditorSettings_property_editors/tiles_editor/highlight_selected_layer>`

Resalta la TileMapLayer seleccionada actualmente atenuando las demás en la escena.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/color_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/color_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/color_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Color".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/conditional_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/conditional_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/conditional_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Condicional".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/input_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/input_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/input_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Entrada".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/output_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/output_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/output_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Salida".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/particle_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/particle_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/particle_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Partícula".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/scalar_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/scalar_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/scalar_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Escalar".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/special_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/special_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/special_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Especial".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/textures_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/textures_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/textures_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Texturas".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/transform_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/transform_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/transform_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Transformación".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/utility_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/utility_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/utility_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Utilidad".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/category_colors/vector_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/category_colors/vector_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/category_colors/vector_color>`

El color de la cabecera de un nodo del gráfico cuando pertenece a la categoría "Vector".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/color_theme:

.. rst-class:: classref-property

:ref:`String<class_String>` **editors/visual_editors/color_theme** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/color_theme>`

El tema de color a usar en el editor de shaders visuales.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/connection_colors/boolean_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/connection_colors/boolean_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/connection_colors/boolean_color>`

El color de un puerto/conexión de tipo booleano.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/connection_colors/sampler_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/connection_colors/sampler_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/connection_colors/sampler_color>`

El color de un puerto/conexión de tipo muestreador.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/connection_colors/scalar_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/connection_colors/scalar_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/connection_colors/scalar_color>`

El color de un puerto/conexión de tipo escalar (float, int, unsigned int).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/connection_colors/transform_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/connection_colors/transform_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/connection_colors/transform_color>`

El color de un puerto/conexión de tipo transformación.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/connection_colors/vector2_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/connection_colors/vector2_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/connection_colors/vector2_color>`

El color de un puerto/conexión de tipo Vector2.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/connection_colors/vector3_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/connection_colors/vector3_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/connection_colors/vector3_color>`

El color de un puerto/conexión de tipo Vector3.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/connection_colors/vector4_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **editors/visual_editors/connection_colors/vector4_color** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/connection_colors/vector4_color>`

El color de un puerto/conexión de tipo Vector4.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/grid_pattern:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/visual_editors/grid_pattern** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/grid_pattern>`

El patrón usado para la cuadrícula de fondo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/lines_curvature:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/visual_editors/lines_curvature** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/lines_curvature>`

La curvatura a usar para las líneas de conexión en el editor de shaders visuales. Valores más altos harán que las líneas de conexión parezcan más curvas, con valores por encima de ``0.5`` resultando en giros más "angulares" en el medio de las líneas de conexión.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/minimap_opacity:

.. rst-class:: classref-property

:ref:`float<class_float>` **editors/visual_editors/minimap_opacity** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/minimap_opacity>`

La opacidad del minimapa mostrado en la esquina inferior derecha del editor de shaders visuales.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_editors/visual_editors/visual_shader/port_preview_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **editors/visual_editors/visual_shader/port_preview_size** :ref:`🔗<class_EditorSettings_property_editors/visual_editors/visual_shader/port_preview_size>`

El tamaño a usar para las previsualizaciones de puertos en las variables uniformes del shader visual (se activa haciendo clic en el icono del "ojo" junto a una salida). El valor se define en píxeles con un zoom del 100% y se escalará automáticamente con el zoom.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_export/ssh/scp:

.. rst-class:: classref-property

:ref:`String<class_String>` **export/ssh/scp** :ref:`🔗<class_EditorSettings_property_export/ssh/scp>`

Ruta al ejecutable SCP (secure copy) (utilizado para el despliegue remoto en plataformas de escritorio). Si se deja vacío, el editor intentará ejecutar ``scp`` desde ``PATH``.

\ **Nota:** SCP no es lo mismo que SFTP. Especificar el ejecutable de SFTP aquí no funcionará.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_export/ssh/ssh:

.. rst-class:: classref-property

:ref:`String<class_String>` **export/ssh/ssh** :ref:`🔗<class_EditorSettings_property_export/ssh/ssh>`

Ruta al ejecutable de SSH (usado para el despliegue remoto en plataformas de escritorio). Si se deja vacío, el editor intentará ejecutar ``ssh`` desde ``PATH``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/directories/autoscan_project_path:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/directories/autoscan_project_path** :ref:`🔗<class_EditorSettings_property_filesystem/directories/autoscan_project_path>`

La carpeta donde se deben buscar proyectos (recursivamente), de forma similar al botón **Escanear** del administrador de proyectos. Para mayor comodidad, puede establecerse al mismo valor que :ref:`filesystem/directories/default_project_path<class_EditorSettings_property_filesystem/directories/default_project_path>`.

\ **Nota:** Establecer esta ruta a una carpeta con una gran cantidad de archivos/carpetas puede ralentizar significativamente el inicio del gestor de proyectos. Para que el administrador de proyectos se inicie rápidamente, se recomienda establecer este valor en una carpeta lo más "específica" posible.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/directories/default_project_path:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/directories/default_project_path** :ref:`🔗<class_EditorSettings_property_filesystem/directories/default_project_path>`

La carpeta donde se deben crear los nuevos proyectos por defecto al hacer clic en el botón **Nuevo proyecto** del administrador de proyectos. Para mayor comodidad, puede establecerse al mismo valor que :ref:`filesystem/directories/autoscan_project_path<class_EditorSettings_property_filesystem/directories/autoscan_project_path>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/external_programs/3d_model_editor:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/external_programs/3d_model_editor** :ref:`🔗<class_EditorSettings_property_filesystem/external_programs/3d_model_editor>`

El programa que abre los archivos de escena de modelos 3D al hacer clic en la opción "Abrir en Programa Externo" en el panel del Sistema de Archivos. Si no se especifica, el archivo se abrirá en el programa predeterminado del sistema.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/external_programs/audio_editor:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/external_programs/audio_editor** :ref:`🔗<class_EditorSettings_property_filesystem/external_programs/audio_editor>`

El programa que abre los archivos de audio al hacer clic en la opción "Abrir en Programa Externo" en el panel del Sistema de Archivos. Si no se especifica, el archivo se abrirá en el programa predeterminado del sistema.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/external_programs/raster_image_editor:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/external_programs/raster_image_editor** :ref:`🔗<class_EditorSettings_property_filesystem/external_programs/raster_image_editor>`

El programa que abre los archivos de imagen ráster al hacer clic en la opción "Abrir en Programa Externo" en el panel del Sistema de Archivos. Si no se especifica, el archivo se abrirá en el programa predeterminado del sistema.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/external_programs/terminal_emulator:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/external_programs/terminal_emulator** :ref:`🔗<class_EditorSettings_property_filesystem/external_programs/terminal_emulator>`

El programa emulador de terminal a usar cuando se utiliza la acción del menú contextual **Abrir en Terminal** en el panel Sistema de Archivos. Puedes introducir una ruta absoluta a un binario del programa, o una ruta a un programa que esté presente en la variable de entorno ``PATH``.

Si se deja vacío, Godot usará el emulador de terminal por defecto para el sistema:

- **Windows:** PowerShell

- **macOS:** Terminal.app

- **Linux:** La primera terminal encontrada en el sistema en este orden: gnome-terminal, konsole, xfce4-terminal, lxterminal, kitty, alacritty, urxvt, xterm.

Para usar Símbolo del sistema (cmd) en lugar de PowerShell en Windows, introduce ``cmd`` en este campo y las banderas correctas se usarán automáticamente.

En macOS, asegúrate de apuntar al binario real del programa ubicado dentro de la carpeta ``Programs/MacOS`` del paquete .app, en lugar de al directorio del paquete .app.

Si especificas un emulador de terminal personalizado, puede que necesites sobreescribir :ref:`filesystem/external_programs/terminal_emulator_flags<class_EditorSettings_property_filesystem/external_programs/terminal_emulator_flags>` para que se abra en la carpeta correcta.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/external_programs/terminal_emulator_flags:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/external_programs/terminal_emulator_flags** :ref:`🔗<class_EditorSettings_property_filesystem/external_programs/terminal_emulator_flags>`

Los argumentos de la línea de comandos para pasar al emulador de terminal que se ejecuta al usar la acción del menú contextual **Abrir en Terminal** en el panel Sistema de Archivos. Véase también :ref:`filesystem/external_programs/terminal_emulator<class_EditorSettings_property_filesystem/external_programs/terminal_emulator>`.

Si se deja vacío, las banderas predeterminadas son ``{directory}``, que se reemplaza por la ruta absoluta al directorio que se está abriendo en la terminal.

\ **Nota:** Si el emulador de terminal está configurado como PowerShell, cmd o Konsole, Godot antepondrá automáticamente argumentos a esta lista, ya que estas terminales requieren argumentos no estándar para abrirse en la carpeta correcta.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/external_programs/vector_image_editor:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/external_programs/vector_image_editor** :ref:`🔗<class_EditorSettings_property_filesystem/external_programs/vector_image_editor>`

El programa que abre los archivos de imagen vectorial al hacer clic en la opción "Abrir en Programa Externo" en el Panel del Sistema de Archivos. Si no se especifica, el archivo se abrirá con el programa predeterminado del sistema.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/file_dialog/display_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **filesystem/file_dialog/display_mode** :ref:`🔗<class_EditorSettings_property_filesystem/file_dialog/display_mode>`

El modo de visualización a usar en los diálogos de archivo del editor.

- **Miniaturas** ocupa más espacio, pero muestra miniaturas de recursos dinámicas, haciendo más fácil la previsualización de recursos sin tener que abrirlos.

- **Lista** es más compacto pero no muestra miniaturas de recursos dinámicas. En su lugar, muestra iconos estáticos basados en la extensión del archivo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/file_dialog/show_hidden_files:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filesystem/file_dialog/show_hidden_files** :ref:`🔗<class_EditorSettings_property_filesystem/file_dialog/show_hidden_files>`

Si es ``true``, muestra los archivos ocultos en los diálogos de archivos del editor. Los archivos cuyos nombres comienzan con ``.`` se consideran ocultos (p. ej., ``.archivo_oculto``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/file_dialog/thumbnail_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **filesystem/file_dialog/thumbnail_size** :ref:`🔗<class_EditorSettings_property_filesystem/file_dialog/thumbnail_size>`

El tamaño de la miniatura a usar en los diálogos de archivos del editor (en píxeles). Véase también :ref:`docks/filesystem/thumbnail_size<class_EditorSettings_property_docks/filesystem/thumbnail_size>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/file_server/password:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/file_server/password** :ref:`🔗<class_EditorSettings_property_filesystem/file_server/password>`

Contraseña utilizada para el servidor de archivos al exportar el proyecto con un sistema de archivos remoto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/file_server/port:

.. rst-class:: classref-property

:ref:`int<class_int>` **filesystem/file_server/port** :ref:`🔗<class_EditorSettings_property_filesystem/file_server/port>`

Puerto utilizado para el servidor de archivos al exportar el proyecto con un sistema de archivos remoto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/import/blender/blender_path:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/import/blender/blender_path** :ref:`🔗<class_EditorSettings_property_filesystem/import/blender/blender_path>`

The path to the Blender executable used for converting the Blender 3D scene files ``.blend`` to glTF 2.0 format during import. Blender 3.0 or later is required.

To enable this feature for your specific project, use :ref:`ProjectSettings.filesystem/import/blender/enabled<class_ProjectSettings_property_filesystem/import/blender/enabled>`.

If this setting is empty, Blender's default paths will be detected and used automatically if present in this order:

\ **Windows:**\ 

.. code:: text

    - C:\Program Files\Blender Foundation\blender.exe
    - C:\Program Files (x86)\Blender Foundation\blender.exe

\ **macOS:**\ 

.. code:: text

    - /opt/homebrew/bin/blender
    - /opt/local/bin/blender
    - /usr/local/bin/blender
    - /usr/local/opt/blender
    - /Applications/Blender.app/Contents/MacOS/Blender

\ **Linux/\*BSD:**\ 

.. code:: text

    - /usr/bin/blender
    - /usr/local/bin/blender
    - /opt/blender/bin/blender

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/import/blender/rpc_port:

.. rst-class:: classref-property

:ref:`int<class_int>` **filesystem/import/blender/rpc_port** :ref:`🔗<class_EditorSettings_property_filesystem/import/blender/rpc_port>`

El número de puerto utilizado para la comunicación de Llamada a Procedimiento Remoto (RPC) con el proceso creado por Godot del ejecutable de Blender.

Establecerlo a 0 deshabilita efectivamente la comunicación con Godot y el proceso de Blender, haciendo que el rendimiento sea más lento.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/import/blender/rpc_server_uptime:

.. rst-class:: classref-property

:ref:`float<class_float>` **filesystem/import/blender/rpc_server_uptime** :ref:`🔗<class_EditorSettings_property_filesystem/import/blender/rpc_server_uptime>`

El tiempo máximo de actividad inactiva (en segundos) del proceso de Blender.

Esto evita que Godot tenga que crear un nuevo proceso para cada importación dentro de los segundos dados.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/import/fbx/fbx2gltf_path:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/import/fbx/fbx2gltf_path** :ref:`🔗<class_EditorSettings_property_filesystem/import/fbx/fbx2gltf_path>`

La ruta al ejecutable FBX2glTF utilizado para convertir archivos de escena 3D de Autodesk FBX ``.fbx`` al formato glTF 2.0 durante la importación.

Para habilitar esta característica para tu proyecto específico, usa :ref:`ProjectSettings.filesystem/import/fbx2gltf/enabled<class_ProjectSettings_property_filesystem/import/fbx2gltf/enabled>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/on_save/compress_binary_resources:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filesystem/on_save/compress_binary_resources** :ref:`🔗<class_EditorSettings_property_filesystem/on_save/compress_binary_resources>`

Si es ``true``, utiliza compresión sin pérdidas para los recursos binarios.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/on_save/safe_save_on_backup_then_rename:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filesystem/on_save/safe_save_on_backup_then_rename** :ref:`🔗<class_EditorSettings_property_filesystem/on_save/safe_save_on_backup_then_rename>`

Si es ``true``, al guardar un archivo, el editor renombrará el archivo antiguo a un nombre diferente, guardará un nuevo archivo y solo eliminará el archivo antiguo una vez que el nuevo archivo se haya guardado. Esto hace que la pérdida de datos sea menos probable si el editor o el sistema operativo se cierran inesperadamente mientras se guarda (por ejemplo, debido a un cuelgue o un corte de energía).

\ **Nota:** En Windows, esta característica puede interactuar negativamente con ciertos programas antivirus. En este caso, puede que tengas que establecer esto en ``false`` para evitar problemas de bloqueo de archivos.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/on_save/warn_on_saving_large_text_resources:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filesystem/on_save/warn_on_saving_large_text_resources** :ref:`🔗<class_EditorSettings_property_filesystem/on_save/warn_on_saving_large_text_resources>`

If ``true``, displays a warning toast message when saving a text-based scene or resource that is larger than 500 KiB on disk. This is typically caused by binary subresources being embedded as text, which results in slow and inefficient conversion to text. This in turn impacts scene saving and loading times.

This should usually be resolved by moving the embedded binary subresource to its own binary resource file (\ ``.res`` extension instead of ``.tres``). This is the preferred approach. Alternatively, the entire scene can be saved with the binary ``.scn`` format as opposed to ``.tscn``, but this will make it less friendly to version control systems.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/quick_open_dialog/default_display_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **filesystem/quick_open_dialog/default_display_mode** :ref:`🔗<class_EditorSettings_property_filesystem/quick_open_dialog/default_display_mode>`

Si se establece en ``Adaptativo``, el diálogo se abre en vista de lista o vista de cuadrícula dependiendo del tipo solicitado. Si se establece en ``Último usado``, el modo de visualización siempre se abrirá de la forma en que lo usaste por última vez.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/quick_open_dialog/enable_fuzzy_matching:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filesystem/quick_open_dialog/enable_fuzzy_matching** :ref:`🔗<class_EditorSettings_property_filesystem/quick_open_dialog/enable_fuzzy_matching>`

Si es ``true``, junto con las coincidencias exactas de un nombre de archivo, el diálogo incluye las coincidencias aproximadas.

Esto es útil para encontrar los archivos correctos incluso cuando hay errores tipográficos en la consulta de búsqueda; por ejemplo, buscar "nprmal" encontrará "normal". Además, te permite escribir consultas de búsqueda más cortas; por ejemplo, buscar "nml" también encontrará "normal".

Véase también :ref:`filesystem/quick_open_dialog/max_fuzzy_misses<class_EditorSettings_property_filesystem/quick_open_dialog/max_fuzzy_misses>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/quick_open_dialog/include_addons:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filesystem/quick_open_dialog/include_addons** :ref:`🔗<class_EditorSettings_property_filesystem/quick_open_dialog/include_addons>`

Si es ``true``, los resultados incluirán archivos ubicados en la carpeta ``addons``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/quick_open_dialog/instant_preview:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filesystem/quick_open_dialog/instant_preview** :ref:`🔗<class_EditorSettings_property_filesystem/quick_open_dialog/instant_preview>`

Si es ``true``, al resaltar un recurso se previsualizará rápidamente sin confirmar la selección ni cerrar el diálogo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/quick_open_dialog/max_fuzzy_misses:

.. rst-class:: classref-property

:ref:`int<class_int>` **filesystem/quick_open_dialog/max_fuzzy_misses** :ref:`🔗<class_EditorSettings_property_filesystem/quick_open_dialog/max_fuzzy_misses>`

El número de caracteres de consulta omitidos permitidos en una coincidencia cuando la coincidencia difusa está habilitada. Por ejemplo, con el valor predeterminado de ``2``, ``"normal"`` coincidiría con ``"narmal"`` y ``"norma"``, pero no con ``"nor"``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/quick_open_dialog/max_results:

.. rst-class:: classref-property

:ref:`int<class_int>` **filesystem/quick_open_dialog/max_results** :ref:`🔗<class_EditorSettings_property_filesystem/quick_open_dialog/max_results>`

Número máximo de coincidencias a mostrar en el diálogo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/quick_open_dialog/show_search_highlight:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **filesystem/quick_open_dialog/show_search_highlight** :ref:`🔗<class_EditorSettings_property_filesystem/quick_open_dialog/show_search_highlight>`

Si es ``true``, los resultados se resaltarán con sus coincidencias de búsqueda.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_filesystem/tools/oidn/oidn_denoise_path:

.. rst-class:: classref-property

:ref:`String<class_String>` **filesystem/tools/oidn/oidn_denoise_path** :ref:`🔗<class_EditorSettings_property_filesystem/tools/oidn/oidn_denoise_path>`

La ruta al directorio que contiene el ejecutable de Open Image Denoise (OIDN), usado opcionalmente para la eliminación de ruido en los lightmaps. Se puede descargar desde `openimagedenoise.org <https://www.openimagedenoise.org/downloads.html>`__.

Para habilitar esta característica para tu proyecto específico, utiliza :ref:`ProjectSettings.rendering/lightmapping/denoising/denoiser<class_ProjectSettings_property_rendering/lightmapping/denoising/denoiser>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_input/buffering/agile_event_flushing:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **input/buffering/agile_event_flushing** :ref:`🔗<class_EditorSettings_property_input/buffering/agile_event_flushing>`

Si es ``true``, los eventos de entrada se vaciarán justo antes de cada fotograma de inactividad y de físicas.

Si es ``false``, estos eventos se vaciarán solo una vez por fotograma de proceso, entre iteraciones del motor.

Habilitar esta configuración puede mejorar en gran medida la capacidad de respuesta de la entrada, especialmente en dispositivos que tienen dificultades para ejecutarse a la velocidad de fotogramas prevista del proyecto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_input/buffering/use_accumulated_input:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **input/buffering/use_accumulated_input** :ref:`🔗<class_EditorSettings_property_input/buffering/use_accumulated_input>`

Si es ``true``, los eventos de entrada similares enviados por el sistema operativo se acumulan. Cuando la acumulación de entrada está habilitada, todos los eventos de entrada generados durante un fotograma se fusionarán y se emitirán cuando el fotograma termine de renderizarse. Por lo tanto, esto limita el número de llamadas al método de entrada por segundo al FPS de renderizado.

La acumulación de entrada puede deshabilitarse para obtener una entrada ligeramente más precisa/reactiva a costa de un mayor uso de la CPU.

\ **Nota:** La acumulación de entrada está *habilitada* por defecto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/accessibility/accessibility_support:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/accessibility/accessibility_support** :ref:`🔗<class_EditorSettings_property_interface/accessibility/accessibility_support>`

Modo de soporte de accesibilidad del editor:

- **Automático** (\ ``0``): El soporte de accesibilidad está habilitado, pero las actualizaciones de la información de accesibilidad se procesan solo si una aplicación de asistencia (como un lector de pantalla o una pantalla Braille) está activa (predeterminado).

- **Siempre Activo** (\ ``1``): El soporte de accesibilidad está habilitado, y las actualizaciones de la información de accesibilidad se procesan siempre, independientemente del estado de las aplicaciones de asistencia.

- **Desactivado** (\ ``2``): El soporte de accesibilidad está completamente deshabilitado.

\ **Nota:** Las herramientas de depuración de accesibilidad, como Accessibility Insights para Windows, Accessibility Inspector (macOS) o AT-SPI Browser (Linux/BSD), no cuentan como aplicaciones de asistencia. Para probar el editor con estas herramientas, usa **Siempre Activo**.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/accessibility/property_descriptions:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/accessibility/property_descriptions** :ref:`🔗<class_EditorSettings_property_interface/accessibility/property_descriptions>`

Si ``true``, El inspector del editor usa la propiedad de la documentación como una descripción accesible de la propiedad.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/accept_dialog_cancel_ok_buttons:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/appearance/accept_dialog_cancel_ok_buttons** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/accept_dialog_cancel_ok_buttons>`

How to position the Cancel and OK buttons in the editor's :ref:`AcceptDialog<class_AcceptDialog>` windows. Different platforms have different conventions for this, which can be overridden through this setting to avoid accidental clicks when using Godot on multiple platforms.

- **Auto** follows the platform convention: OK first on Windows, KDE, and LXQt; Cancel first on macOS and other Linux desktop environments.

- **Cancel First** forces the Cancel/OK ordering.

- **OK First** forces the OK/Cancel ordering.

To check if these buttons are swapped at runtime, use :ref:`DisplayServer.get_swap_cancel_ok()<class_DisplayServer_method_get_swap_cancel_ok>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/collapse_main_menu:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/appearance/collapse_main_menu** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/collapse_main_menu>`

If ``true``, the main menu collapses into a :ref:`MenuButton<class_MenuButton>`.

\ **Note:** This setting is only applicable on macOS when :ref:`interface/editor/appearance/use_embedded_menu<class_EditorSettings_property_interface/editor/appearance/use_embedded_menu>` is ``true``.

\ **Note:** Defaults to ``true`` on the Android editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/custom_display_scale:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/editor/appearance/custom_display_scale** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/custom_display_scale>`

The custom editor scale factor to use. This can be used for displays with very high DPI where a scale factor of 200% is not sufficient.

\ **Note:** Only effective if :ref:`interface/editor/appearance/display_scale<class_EditorSettings_property_interface/editor/appearance/display_scale>` is set to **Custom**.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/display_scale:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/appearance/display_scale** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/display_scale>`

The display scale factor to use for the editor interface. Higher values are more suited to hiDPI/Retina displays.

If set to **Auto**, the editor scale is automatically determined based on the screen resolution and reported display DPI. This heuristic is not always ideal, which means you can get better results by setting the editor scale manually.

If set to **Custom**, the scaling value in :ref:`interface/editor/appearance/custom_display_scale<class_EditorSettings_property_interface/editor/appearance/custom_display_scale>` will be used.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/editor_screen:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/appearance/editor_screen** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/editor_screen>`

El monitor preferido para mostrar el editor. Si es **Automático**, el editor recordará la última pantalla en la que se mostró en múltiples sesiones.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/expand_to_title:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/appearance/expand_to_title** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/expand_to_title>`

Expande el contenido de la ventana principal del editor hasta el título, si es compatible con :ref:`DisplayServer<class_DisplayServer>`. Véase :ref:`DisplayServer.WINDOW_FLAG_EXTEND_TO_TITLE<class_DisplayServer_constant_WINDOW_FLAG_EXTEND_TO_TITLE>`.

Específico para la plataforma macOS.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/max_sticky_tree_items:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/appearance/max_sticky_tree_items** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/max_sticky_tree_items>`

The maximum number of tree items allowed to stick to the top while its children are in view. A value of ``0`` disables sticking.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/project_manager_screen:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/appearance/project_manager_screen** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/project_manager_screen>`

El monitor preferido para mostrar el administrador de proyectos.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/show_renderer_selector:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/appearance/show_renderer_selector** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/show_renderer_selector>`

If ``true``, a renderer selector that can be used to change the :ref:`ProjectSettings.rendering/renderer/rendering_method<class_ProjectSettings_property_rendering/renderer/rendering_method>` project setting will be shown in the top right of the main editor window.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/show_update_spinner:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/appearance/show_update_spinner** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/show_update_spinner>`

If enabled, displays an icon in the top-right corner of the editor that spins when the editor redraws a frame. This can be used to diagnose situations where the engine is constantly redrawing, which should be avoided as this increases CPU and GPU utilization for no good reason. To further troubleshoot these situations, start the editor with the ``--debug-canvas-item-redraw`` :doc:`command line argument <../tutorials/editor/command_line_tutorial>`.

Consider enabling this if you are developing editor plugins to ensure they only make the editor redraw when required.

The default **Auto** value will only enable this if the editor was compiled with the ``dev_build=yes`` SCons option (the default is ``dev_build=no``).

\ **Note:** If :ref:`interface/editor/display/update_continuously<class_EditorSettings_property_interface/editor/display/update_continuously>` is ``true``, the spinner icon displays in red.

\ **Note:** If the editor was started with the ``--debug-canvas-item-redraw`` :doc:`command line argument <../tutorials/editor/command_line_tutorial>`, the update spinner will *never* display regardless of this setting's value. This is to avoid confusion with what would cause redrawing in real world scenarios.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/use_embedded_menu:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/appearance/use_embedded_menu** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/use_embedded_menu>`

Si es ``true``, el menú principal del editor utiliza una :ref:`MenuBar<class_MenuBar>` incrustada en lugar del menú global del sistema.

Específico de la plataforma macOS.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/appearance/use_native_file_dialogs:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/appearance/use_native_file_dialogs** :ref:`🔗<class_EditorSettings_property_interface/editor/appearance/use_native_file_dialogs>`

Si es ``true``, la interfaz de usuario del editor utiliza los diálogos nativos del sistema operativo para la selección de archivos/directorios.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/behavior/automatically_open_screenshots:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/behavior/automatically_open_screenshots** :ref:`🔗<class_EditorSettings_property_interface/editor/behavior/automatically_open_screenshots>`

Si es ``true``, abre automáticamente las capturas de pantalla con el programa predeterminado asociado a los archivos ``.png`` después de tomar una captura de pantalla usando la acción **Editor > Tomar captura de pantalla**.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/behavior/import_resources_when_unfocused:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/behavior/import_resources_when_unfocused** :ref:`🔗<class_EditorSettings_property_interface/editor/behavior/import_resources_when_unfocused>`

Si es ``true``, (re)importa los recursos incluso si la ventana del editor no está enfocada o está minimizada. Si es ``false``, los recursos solo se (re)importan cuando la ventana del editor está enfocada. Esto se puede establecer en ``true`` para acelerar la iteración iniciando el proceso de importación antes al guardar archivos en la carpeta del proyecto. Esto también permite obtener retroalimentación visual sobre los cambios sin tener que hacer clic en la ventana del editor, lo cual es útil con configuraciones de múltiples monitores. La desventaja de establecer esto en ``true`` es que aumenta el uso de CPU en reposo y puede robar tiempo de CPU a otras aplicaciones al importar recursos.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/behavior/save_each_scene_on_quit:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/behavior/save_each_scene_on_quit** :ref:`🔗<class_EditorSettings_property_interface/editor/behavior/save_each_scene_on_quit>`

Si es ``false``, el editor guardará todas las escenas al confirmar la acción **Guardar** al salir del editor o al salir a la lista de proyectos. Si es ``true``, el editor preguntará si se guarda cada escena individualmente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/behavior/save_on_focus_loss:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/behavior/save_on_focus_loss** :ref:`🔗<class_EditorSettings_property_interface/editor/behavior/save_on_focus_loss>`

Si es ``true``, las escenas y los scripts se guardan cuando el editor pierde el foco. Dependiendo del flujo de trabajo, este comportamiento puede ser menos intrusivo que :ref:`text_editor/behavior/files/autosave_interval_secs<class_EditorSettings_property_text_editor/behavior/files/autosave_interval_secs>` o recordar guardar manualmente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/behavior/separate_distraction_mode:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/behavior/separate_distraction_mode** :ref:`🔗<class_EditorSettings_property_interface/editor/behavior/separate_distraction_mode>`

Si es ``true``, la pestaña Script del editor tendrá una opción de modo de distracción separada de las pestañas 2D/3D/Juego/Tienda de Assets. Si es ``false``, el cambio de modo sin distracciones se comparte entre todas las pestañas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/behavior/show_internal_errors_in_toast_notifications:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/behavior/show_internal_errors_in_toast_notifications** :ref:`🔗<class_EditorSettings_property_interface/editor/behavior/show_internal_errors_in_toast_notifications>`

If enabled, displays internal engine errors in toast notifications (toggleable by clicking the "bell" icon at the bottom of the editor). No matter the value of this setting, non-internal engine errors will always be visible in toast notifications.

The default **Auto** value will only enable this if the editor was compiled with the ``dev_build=yes`` SCons option (the default is ``dev_build=no``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/display/keep_screen_on:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/display/keep_screen_on** :ref:`🔗<class_EditorSettings_property_interface/editor/display/keep_screen_on>`

Si es ``true``, mantiene la pantalla encendida (incluso en caso de inactividad), por lo que el salvapantallas no toma el control. Funciona en plataformas de escritorio y móviles.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/display/single_window_mode:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/display/single_window_mode** :ref:`🔗<class_EditorSettings_property_interface/editor/display/single_window_mode>`

If ``true``, embed modal windows such as docks inside the main editor window. When single-window mode is enabled, tooltips will also be embedded inside the main editor window, which means they can't be displayed outside of the editor window. Single-window mode can be faster as it does not need to create a separate window for every popup and tooltip, which can be a slow operation depending on the operating system and rendering method in use.

This is equivalent to :ref:`ProjectSettings.display/window/subwindows/embed_subwindows<class_ProjectSettings_property_display/window/subwindows/embed_subwindows>` in the running project, except the setting's value is inverted.

\ **Note:** To query whether the editor can use multiple windows in an editor plugin, use :ref:`EditorInterface.is_multi_window_enabled()<class_EditorInterface_method_is_multi_window_enabled>` instead of querying the value of this editor setting.

\ **Note:** If ``true``, game embedding is disabled.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/display/update_continuously:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/display/update_continuously** :ref:`🔗<class_EditorSettings_property_interface/editor/display/update_continuously>`

If ``true``, redraws the editor every frame even if nothing has changed on screen. When this setting is enabled, the update spinner displays in red (see :ref:`interface/editor/appearance/show_update_spinner<class_EditorSettings_property_interface/editor/appearance/show_update_spinner>`).

\ **Warning:** This greatly increases CPU and GPU utilization, leading to increased power usage. This should only be enabled for troubleshooting purposes.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/display/vsync_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/display/vsync_mode** :ref:`🔗<class_EditorSettings_property_interface/editor/display/vsync_mode>`

Sets the V-Sync mode for the editor. Does not affect the project when run from the editor (this is controlled by :ref:`ProjectSettings.display/window/vsync/vsync_mode<class_ProjectSettings_property_display/window/vsync/vsync_mode>`).

Depending on the platform and used renderer, the engine will fall back to **Enabled** if the desired mode is not supported.

\ **Note:** V-Sync modes other than **Enabled** are only supported in the Forward+ and Mobile rendering methods, not Compatibility.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/docks/bottom_dock_tab_style:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/docks/bottom_dock_tab_style** :ref:`🔗<class_EditorSettings_property_interface/editor/docks/bottom_dock_tab_style>`

Estilo de las pestañas de los docks del editor ubicados en la parte inferior.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/docks/dock_tab_style:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/docks/dock_tab_style** :ref:`🔗<class_EditorSettings_property_interface/editor/docks/dock_tab_style>`

Estilo de las pestañas de los docks del editor, excepto los docks inferiores.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/docks/main_screen_dock_tab_style:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/docks/main_screen_dock_tab_style** :ref:`🔗<class_EditorSettings_property_interface/editor/docks/main_screen_dock_tab_style>`

Tab style of editor docks located at the editor's main screen.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/code_font:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/editor/fonts/code_font** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/code_font>`

La fuente a usar para el editor de scripts. Debe ser un recurso de tipo :ref:`Font<class_Font>` como un archivo de fuente ``.ttf`` o ``.otf``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/code_font_contextual_ligatures:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/fonts/code_font_contextual_ligatures** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/code_font_contextual_ligatures>`

Las ligaduras de fuente a habilitar para la fuente de código configurada actualmente. No todas las fuentes incluyen soporte para ligaduras.

\ **Nota:** La fuente de código predeterminada del editor (`JetBrains Mono <https://www.jetbrains.com/lp/mono/>`__) tiene ligaduras contextuales en su archivo de fuente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/code_font_custom_opentype_features:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/editor/fonts/code_font_custom_opentype_features** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/code_font_custom_opentype_features>`

Lista de características de OpenType personalizadas a usar, si se es compatible con la fuente de código configurada actualmente. No todas las fuentes incluyen soporte para características de OpenType personalizadas. La cadena debe seguir la especificación OpenType.

\ **Nota:** La fuente de código predeterminada del editor (`JetBrains Mono <https://www.jetbrains.com/lp/mono/>`__) tiene características de OpenType personalizadas en su archivo de fuente, pero aún no hay una lista documentada.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/code_font_custom_variations:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/editor/fonts/code_font_custom_variations** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/code_font_custom_variations>`

Lista de caracteres alternativos a usar, si es compatible con la fuente de código configurada actualmente. No todas las fuentes incluyen soporte para variaciones personalizadas. La cadena debe seguir la especificación de OpenType.

\ **Nota:** La fuente de código predeterminada del editor (`JetBrains Mono <https://www.jetbrains.com/lp/mono/>`__) tiene caracteres alternativos en su archivo de fuente, pero aún no hay una lista documentada.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/code_font_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/fonts/code_font_size** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/code_font_size>`

El tamaño de la fuente en el editor de scripts. Esta configuración no afecta el tamaño de la fuente del panel de Salida (véase :ref:`run/output/font_size<class_EditorSettings_property_run/output/font_size>`).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/font_allow_msdf:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/fonts/font_allow_msdf** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/font_allow_msdf>`

Si se establece en ``true``, se utilizará el renderizado de fuente MSDF para el editor visual de grafos de shaders. Es posible que debas establecer esto en ``false`` cuando uses una fuente principal personalizada, ya que algunas fuentes se verán rotas debido al uso de contornos autointersecantes en sus datos de fuente. Descargar la fuente del sitio web oficial del creador de la fuente en lugar de un servicio como Google Fonts puede ayudar a resolver este problema.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/font_antialiasing:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/fonts/font_antialiasing** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/font_antialiasing>`

FreeType's font anti-aliasing mode used to render the editor fonts. Most fonts are not designed to look good with anti-aliasing disabled, so it's recommended to leave this enabled unless you're using a pixel art font.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/font_disable_embedded_bitmaps:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/fonts/font_disable_embedded_bitmaps** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/font_disable_embedded_bitmaps>`

Si se establece en ``true``, la carga de mapas de bits de fuentes incrustados se desactiva (las fuentes solo de mapa de bits y de color ignoran esta propiedad).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/font_hinting:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/fonts/font_hinting** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/font_hinting>`

El modo de hinting de fuente a usar para las fuentes del editor. FreeType admite los siguientes modos de hinting de fuente:

- **Ninguno:** No usar hinting de fuente al rasterizar la fuente. Esto resulta en una fuente suave, pero puede verse borrosa.

- **Ligero:** Usar hinting solo en el eje X. Esto es un compromiso entre la nitidez y la suavidad de la fuente.

- **Normal:** Usar hinting en los ejes X e Y. Esto resulta en una fuente nítida, pero no se ve muy suave.

Si se establece en **Auto**, el modo de hinting de fuente se ajustará para coincidir con el sistema operativo actual en uso. Esto significa que el modo de hinting **Ligero** se utilizará en Windows y Linux, y el modo de hinting **Ninguno** se utilizará en macOS.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/font_subpixel_positioning:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/fonts/font_subpixel_positioning** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/font_subpixel_positioning>`

El modo de posicionamiento subpíxel que se usará al renderizar los glifos de la fuente del editor. Esto afecta tanto a la fuente principal como a la de código. **Deshabilitado** es el más rápido de renderizar y el que menos memoria usa. **Automático** solo usa el posicionamiento de subpíxel para tamaños de fuente pequeños (donde el beneficio es más notorio). **La mitad de un píxel** y **Un cuarto de píxel** fuerzan el mismo modo de posicionamiento subpíxel para todas las fuentes del editor, independientemente de su tamaño (siendo **Un cuarto de píxel** la opción de mayor calidad).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/main_font:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/editor/fonts/main_font** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/main_font>`

La fuente que se usará para la interfaz del editor. Debe ser un recurso de tipo :ref:`Font<class_Font>`, como un archivo de fuente ``.ttf`` o ``.otf``.

\ **Nota:** Si la fuente proporcionada es variable, se usará un peso de 400 (normal).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/main_font_bold:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/editor/fonts/main_font_bold** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/main_font_bold>`

La fuente que se usará para el texto en negrita en la interfaz del editor. Debe ser un recurso de tipo :ref:`Font<class_Font>`, como un archivo de fuente ``.ttf`` o ``.otf``.

\ **Nota:** Si la fuente proporcionada es variable, se usará un peso de 700 (negrita).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/main_font_custom_opentype_features:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/editor/fonts/main_font_custom_opentype_features** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/main_font_custom_opentype_features>`

Lista de características OpenType personalizadas a usar, si son compatibles con la fuente principal configurada actualmente. Comprueba primero qué características OpenType son compatibles con tu fuente.

La cadena debe seguir la especificación OpenType, por ejemplo, ``ss01,tnum,calt=false``. La documentación de Microsoft contiene una lista de `todas las características registradas <https://learn.microsoft.com/en-us/typography/opentype/spec/featurelist>`__.

\ **Nota:** La fuente principal predeterminada del editor (`Inter <https://rsms.me/inter>`__) tiene características OpenType personalizadas en su archivo de fuente, con ``ss04`` y ``tnum`` habilitadas y ``calt`` deshabilitada por defecto. Las características compatibles se pueden encontrar en su sitio web.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/fonts/main_font_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/fonts/main_font_size** :ref:`🔗<class_EditorSettings_property_interface/editor/fonts/main_font_size>`

El tamaño de la fuente en la interfaz del editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/input/mouse_extra_buttons_navigate_history:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/input/mouse_extra_buttons_navigate_history** :ref:`🔗<class_EditorSettings_property_interface/editor/input/mouse_extra_buttons_navigate_history>`

Si es ``true``, los botones laterales adicionales del ratón se podrán usar para navegar en el historial de archivos del editor de scripts. Establece esto en ``false`` si estás usando los botones laterales para otros propósitos (como un botón de pulsar para hablar en un programa VoIP).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/input/tablet_driver:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/input/tablet_driver** :ref:`🔗<class_EditorSettings_property_interface/editor/input/tablet_driver>`

Sobrescribe el controlador de tableta utilizado por el editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/localization/editor_language:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/editor/localization/editor_language** :ref:`🔗<class_EditorSettings_property_interface/editor/localization/editor_language>`

The language to use for the editor interface. If set to **Auto**, the language is automatically determined based on the system locale. See also :ref:`EditorInterface.get_editor_language()<class_EditorInterface_method_get_editor_language>`.

Translations are provided by the community. If you spot a mistake, `contribute to editor translations on Weblate! <https://contributing.godotengine.org/en/latest/development/translations.html>`__

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/localization/localize_settings:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/editor/localization/localize_settings** :ref:`🔗<class_EditorSettings_property_interface/editor/localization/localize_settings>`

Si es ``true``, los nombres de las configuraciones en el editor se localizan cuando es posible.

\ **Nota:** Esta configuración afecta a la mayoría de los :ref:`EditorInspector<class_EditorInspector>`\ s en la interfaz de usuario del editor, principalmente a la Configuración del Proyecto y la Configuración del Editor. Para controlar los nombres que se muestran en el panel del Inspector, usa :ref:`interface/inspector/default_property_name_style<class_EditorSettings_property_interface/inspector/default_property_name_style>` en su lugar.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/localization/ui_layout_direction:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/localization/ui_layout_direction** :ref:`🔗<class_EditorSettings_property_interface/editor/localization/ui_layout_direction>`

Dirección predeterminada del diseño de la interfaz de usuario del editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/timers/dragging_hover_wait_seconds:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/editor/timers/dragging_hover_wait_seconds** :ref:`🔗<class_EditorSettings_property_interface/editor/timers/dragging_hover_wait_seconds>`

Durante una operación de arrastrar y soltar, este es el tiempo de espera sobre un elemento de la interfaz de usuario antes de que active una reacción (por ejemplo, una sección se despliega para mostrar elementos anidados).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/timers/low_processor_mode_sleep_usec:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/timers/low_processor_mode_sleep_usec** :ref:`🔗<class_EditorSettings_property_interface/editor/timers/low_processor_mode_sleep_usec>`

The amount of sleeping between frames in the editor (in microseconds). Higher values will result in lower CPU/GPU usage, which can improve battery life on laptops. However, higher values will result in a less responsive editor. The default value is set to allow for maximum smoothness on monitors up to 144 Hz. See also :ref:`interface/editor/timers/unfocused_low_processor_mode_sleep_usec<class_EditorSettings_property_interface/editor/timers/unfocused_low_processor_mode_sleep_usec>`.

\ **Note:** This setting is ignored if :ref:`interface/editor/display/update_continuously<class_EditorSettings_property_interface/editor/display/update_continuously>` is ``true``, as enabling that setting disables low-processor mode.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/editor/timers/unfocused_low_processor_mode_sleep_usec:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/editor/timers/unfocused_low_processor_mode_sleep_usec** :ref:`🔗<class_EditorSettings_property_interface/editor/timers/unfocused_low_processor_mode_sleep_usec>`

When the editor window is unfocused, the amount of sleeping between frames when the low-processor usage mode is enabled (in microseconds). Higher values will result in lower CPU/GPU usage, which can improve battery life on laptops (in addition to improving the running project's performance if the editor has to redraw continuously). However, higher values will result in a less responsive editor. The default value is set to limit the editor to 10 FPS when the editor window is unfocused. See also :ref:`interface/editor/timers/low_processor_mode_sleep_usec<class_EditorSettings_property_interface/editor/timers/low_processor_mode_sleep_usec>`.

\ **Note:** This setting is ignored if :ref:`interface/editor/display/update_continuously<class_EditorSettings_property_interface/editor/display/update_continuously>` is ``true``, as enabling that setting disables low-processor mode.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/auto_unfold_foreign_scenes:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/inspector/auto_unfold_foreign_scenes** :ref:`🔗<class_EditorSettings_property_interface/inspector/auto_unfold_foreign_scenes>`

Si es ``true``, despliega automáticamente los grupos de propiedades del Inspector que contienen valores modificados al abrir una escena por primera vez. Solo afecta a escenas sin preferencias de plegado guardadas y solo despliega grupos con propiedades que han sido cambiadas de sus valores predeterminados.

\ **Nota:** Esta configuración solo funciona en escenarios específicos: al abrir una escena traída de otro proyecto, o al abrir una nueva escena que ya tiene propiedades modificadas (por ejemplo, desde control de versiones). Las escenas duplicadas no se consideran ajenas, por lo que esta configuración no las afectará.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/color_picker_show_intensity:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/inspector/color_picker_show_intensity** :ref:`🔗<class_EditorSettings_property_interface/inspector/color_picker_show_intensity>`

Si es ``true``, muestra el deslizador de intensidad en los :ref:`ColorPicker<class_ColorPicker>`\ s abiertos en el editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/default_color_picker_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/inspector/default_color_picker_mode** :ref:`🔗<class_EditorSettings_property_interface/inspector/default_color_picker_mode>`

El modo de selector de color predeterminado que se usará al abrir :ref:`ColorPicker<class_ColorPicker>`\ s en el editor. Este modo se puede ajustar temporalmente en el propio selector de color.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/default_color_picker_shape:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/inspector/default_color_picker_shape** :ref:`🔗<class_EditorSettings_property_interface/inspector/default_color_picker_shape>`

La forma del selector de color predeterminada que se usará al abrir :ref:`ColorPicker<class_ColorPicker>`\ s en el editor. Esta forma se puede ajustar temporalmente en el propio selector de color.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/default_float_step:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/inspector/default_float_step** :ref:`🔗<class_EditorSettings_property_interface/inspector/default_float_step>`

La precisión de punto flotante que se utilizará para las propiedades que no definen un paso de precisión explícito. Los valores más bajos permiten introducir valores más precisos.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/default_property_name_style:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/inspector/default_property_name_style** :ref:`🔗<class_EditorSettings_property_interface/inspector/default_property_name_style>`

El estilo de nombre de propiedad predeterminado que se mostrará en el dock Inspector. Este estilo se puede ajustar temporalmente en el menú del dock Inspector.

- **Raw:** Muestra las propiedades en ``snake_case``.

- **Capitalized:** Muestra las propiedades en mayúsculas.

- **Localized:** Muestra la string localizada para el idioma actual del editor si hay una traducción disponible para la propiedad dada. Si no hay traducción disponible, recurre a **Capitalized**.

\ **Nota:** Para mostrar los nombres de configuración traducidos en Configuración del proyecto y Ajustes del editor, usa :ref:`interface/editor/localize_settings<class_EditorSettings_property_interface/editor/localize_settings>` en su lugar.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/delimitate_all_container_and_resources:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/inspector/delimitate_all_container_and_resources** :ref:`🔗<class_EditorSettings_property_interface/inspector/delimitate_all_container_and_resources>`

Si es ``true``, agrega un margen alrededor de los editores de Array, Dictionary y Resource que aún no están coloreados.

\ **Nota:** Si :ref:`interface/inspector/nested_color_mode<class_EditorSettings_property_interface/inspector/nested_color_mode>` está establecido en **Contenedores y recursos**, este parámetro no tendrá efecto ya que esos editores ya estarán coloreados.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/disable_folding:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/inspector/disable_folding** :ref:`🔗<class_EditorSettings_property_interface/inspector/disable_folding>`

Si es ``true``, fuerza que todos los grupos de propiedades se expandan en el dock Inspector y evita que se contraigan.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/float_drag_speed:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/inspector/float_drag_speed** :ref:`🔗<class_EditorSettings_property_interface/inspector/float_drag_speed>`

Velocidad base para aumentar/disminuir los valores de punto flotante arrastrándolos en el inspector.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/horizontal_vector2_editing:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/inspector/horizontal_vector2_editing** :ref:`🔗<class_EditorSettings_property_interface/inspector/horizontal_vector2_editing>`

Si es ``true``, las propiedades :ref:`Vector2<class_Vector2>` y :ref:`Vector2i<class_Vector2i>` se muestran en una sola línea en el inspector en lugar de dos líneas. Esto es más compacto en general, pero puede ser más difícil ver y editar valores grandes sin expandir el inspector horizontalmente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/horizontal_vector_types_editing:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/inspector/horizontal_vector_types_editing** :ref:`🔗<class_EditorSettings_property_interface/inspector/horizontal_vector_types_editing>`

Si es ``true``, las propiedades :ref:`Vector3<class_Vector3>`, :ref:`Vector3i<class_Vector3i>`, :ref:`Vector4<class_Vector4>`, :ref:`Vector4i<class_Vector4i>`, :ref:`Rect2<class_Rect2>`, :ref:`Rect2i<class_Rect2i>`, :ref:`Plane<class_Plane>` y :ref:`Quaternion<class_Quaternion>` se muestran en una sola línea en el inspector en lugar de varias líneas. Esto es más compacto en general, pero puede ser más difícil ver y editar valores grandes sin expandir el inspector horizontalmente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/integer_drag_speed:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/inspector/integer_drag_speed** :ref:`🔗<class_EditorSettings_property_interface/inspector/integer_drag_speed>`

Velocidad base para aumentar/disminuir los valores enteros arrastrándolos en el inspector.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/max_array_dictionary_items_per_page:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/inspector/max_array_dictionary_items_per_page** :ref:`🔗<class_EditorSettings_property_interface/inspector/max_array_dictionary_items_per_page>`

El número de elementos :ref:`Array<class_Array>` o :ref:`Dictionary<class_Dictionary>` que se mostrarán en cada "página" en el inspector. Los valores más altos permiten ver más valores por página, pero tardan más en cargarse. Este mayor tiempo de carga se nota al seleccionar nodos que tienen propiedades de matriz o diccionario en el editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/nested_color_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/inspector/nested_color_mode** :ref:`🔗<class_EditorSettings_property_interface/inspector/nested_color_mode>`

Controla qué editores de propiedades se colorean cuando se abren.

- **Contenedores & Recursos:** Colorea todos los editores de Array, Dictionary y Resource.

- **Recursos:** Colorea todos los editores de Resource.

- **Recursos externos:** Colorea los editores de Resource que editan un recurso externo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/open_resources_in_current_inspector:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/inspector/open_resources_in_current_inspector** :ref:`🔗<class_EditorSettings_property_interface/inspector/open_resources_in_current_inspector>`

Si es ``true``, los subrecursos se pueden editar en la vista actual del inspector. Si el tipo de recurso está definido en :ref:`interface/inspector/resources_to_open_in_new_inspector<class_EditorSettings_property_interface/inspector/resources_to_open_in_new_inspector>` o si este ajuste es ``false``, intentar editar un subrecurso siempre abre una nueva vista del inspector.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/resources_to_open_in_new_inspector:

.. rst-class:: classref-property

:ref:`PackedStringArray<class_PackedStringArray>` **interface/inspector/resources_to_open_in_new_inspector** :ref:`🔗<class_EditorSettings_property_interface/inspector/resources_to_open_in_new_inspector>`

Lista de recursos que siempre deben abrirse en una nueva vista del inspector, incluso si :ref:`interface/inspector/open_resources_in_current_inspector<class_EditorSettings_property_interface/inspector/open_resources_in_current_inspector>` es ``true``.



.. classref_note::

    The returned array is *copied* and any changes to it will not update the original property value. See :ref:`PackedStringArray<class_PackedStringArray>` for more details.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/inspector/show_low_level_opentype_features:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/inspector/show_low_level_opentype_features** :ref:`🔗<class_EditorSettings_property_interface/inspector/show_low_level_opentype_features>`

Si es ``true``, se mostrarán las características de OpenType marcadas como ``hidden`` por el archivo de fuente en el editor de :ref:`Font<class_Font>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/multi_window/enable:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/multi_window/enable** :ref:`🔗<class_EditorSettings_property_interface/multi_window/enable>`

If ``true``, multiple window support in editor is enabled. The following panels can become dedicated windows (i.e. made floating): Docks, Script editor, Shader editor, and Game Workspace.

\ **Note:** When :ref:`interface/editor/display/single_window_mode<class_EditorSettings_property_interface/editor/display/single_window_mode>` is ``true``, the multi window support is always disabled.

\ **Note:** To query whether the editor can use multiple windows in an editor plugin, use :ref:`EditorInterface.is_multi_window_enabled()<class_EditorInterface_method_is_multi_window_enabled>` instead of querying the value of this editor setting.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/multi_window/maximize_window:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/multi_window/maximize_window** :ref:`🔗<class_EditorSettings_property_interface/multi_window/maximize_window>`

Si es ``true``, cuando los paneles se hacen flotantes, se maximizarán.

Si es ``false``, cuando los paneles se hacen flotantes, su posición y tamaño coincidirán con los de cuando están adjuntos (excluyendo el borde de la ventana) a la ventana del editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/multi_window/restore_windows_on_load:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/multi_window/restore_windows_on_load** :ref:`🔗<class_EditorSettings_property_interface/multi_window/restore_windows_on_load>`

Si es ``true``, la posición, el tamaño y la pantalla del panel flotante se guardarán al salir del editor. En el próximo inicio, los paneles que estaban flotando se harán flotantes en las posiciones, tamaños y pantallas guardados, si es posible.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/scene_tabs/auto_select_current_scene_file:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/scene_tabs/auto_select_current_scene_file** :ref:`🔗<class_EditorSettings_property_interface/scene_tabs/auto_select_current_scene_file>`

Si es ``true``, el dock del sistema de archivos navegará automáticamente a la pestaña de escena seleccionada actualmente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/scene_tabs/display_close_button:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/scene_tabs/display_close_button** :ref:`🔗<class_EditorSettings_property_interface/scene_tabs/display_close_button>`

Controla cuándo se muestra el botón Cerrar (X) en las pestañas de escena en la parte superior del editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/scene_tabs/maximum_width:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/scene_tabs/maximum_width** :ref:`🔗<class_EditorSettings_property_interface/scene_tabs/maximum_width>`

El ancho máximo de cada pestaña de escena en la parte superior del editor (en píxeles).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/scene_tabs/restore_scenes_on_load:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/scene_tabs/restore_scenes_on_load** :ref:`🔗<class_EditorSettings_property_interface/scene_tabs/restore_scenes_on_load>`

Si es ``true``, cuando se carga un proyecto, restaura las escenas que se abrieron en la última sesión del editor.

\ **Nota:** Con muchas escenas abiertas, el editor puede tardar más en ser utilizable. Si es necesario iniciar el editor rápidamente, considera establecer esto en ``false``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/scene_tabs/show_script_button:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/scene_tabs/show_script_button** :ref:`🔗<class_EditorSettings_property_interface/scene_tabs/show_script_button>`

Si es ``true``, muestra un botón al lado de cada pestaña de escena que abre el script "dominante" de la escena cuando se hace clic. El script "dominante" es el que está en el nivel más alto en la jerarquía de la escena.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/scene_tabs/show_thumbnail_on_hover:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/scene_tabs/show_thumbnail_on_hover** :ref:`🔗<class_EditorSettings_property_interface/scene_tabs/show_thumbnail_on_hover>`

Si es ``true``, muestra una miniatura generada automáticamente al pasar el mouse por encima de las pestañas de la escena. Las miniaturas de la escena se generan al guardar la escena.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/accent_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **interface/theme/accent_color** :ref:`🔗<class_EditorSettings_property_interface/theme/accent_color>`

El color que se usará para los elementos de la interfaz de usuario "resaltados" en el editor (elementos presionados y sobre los que se pasa el mouse).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/additional_spacing:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/theme/additional_spacing** :ref:`🔗<class_EditorSettings_property_interface/theme/additional_spacing>`

El espacio adicional que se añadirá a varios elementos de la GUI en el editor (en píxeles). Aumentar este valor es útil para mejorar la usabilidad en pantallas táctiles, a costa de reducir la cantidad de espacio útil en la pantalla.

Véase también :ref:`interface/theme/spacing_preset<class_EditorSettings_property_interface/theme/spacing_preset>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/base_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **interface/theme/base_color** :ref:`🔗<class_EditorSettings_property_interface/theme/base_color>`

El color base que se usará para los elementos de la interfaz de usuario en el editor. Los colores secundarios (como las variantes más oscuras/claras) se derivan de este color.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/base_spacing:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/theme/base_spacing** :ref:`🔗<class_EditorSettings_property_interface/theme/base_spacing>`

El espaciado base utilizado por varios elementos de la GUI en el editor (en píxeles). Véase también :ref:`interface/theme/spacing_preset<class_EditorSettings_property_interface/theme/spacing_preset>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/border_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/theme/border_size** :ref:`🔗<class_EditorSettings_property_interface/theme/border_size>`

El tamaño del borde que se usará para los elementos de la interfaz (en píxeles).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/color_preset:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/theme/color_preset** :ref:`🔗<class_EditorSettings_property_interface/theme/color_preset>`

El ajuste preestablecido de color del editor a utilizar.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/contrast:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/theme/contrast** :ref:`🔗<class_EditorSettings_property_interface/theme/contrast>`

The contrast factor to use when deriving the editor theme's base color (see :ref:`interface/theme/base_color<class_EditorSettings_property_interface/theme/base_color>`). When using positive values, the derived colors will be *darker* than the base color. This contrast factor can be set to a negative value, which will make the derived colors *brighter* than the base color. Negative contrast rates often look better for light themes.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/corner_radius:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/theme/corner_radius** :ref:`🔗<class_EditorSettings_property_interface/theme/corner_radius>`

El radio de las esquinas que se utilizará para los elementos de la interfaz (en píxeles). ``0`` es cuadrado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/custom_theme:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/theme/custom_theme** :ref:`🔗<class_EditorSettings_property_interface/theme/custom_theme>`

El recurso de tema personalizado que se utilizará para el editor. Debe ser un recurso de tema de Godot en formato ``.tres`` o ``.res``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/draw_extra_borders:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/theme/draw_extra_borders** :ref:`🔗<class_EditorSettings_property_interface/theme/draw_extra_borders>`

Si es ``true``, dibuja bordes adicionales alrededor de los elementos interactivos de la interfaz de usuario en el editor. Esto se habilita automáticamente cuando se utiliza el tema preestablecido **Negro (OLED)**, ya que este tema preestablecido utiliza un fondo completamente negro.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/draw_relationship_lines:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/theme/draw_relationship_lines** :ref:`🔗<class_EditorSettings_property_interface/theme/draw_relationship_lines>`

Qué líneas de relación dibujar en las GUIs basadas en :ref:`Tree<class_Tree>` del editor (como el dock del árbol de escenas).

- **Ninguno** hará que no se dibujen líneas de relación.

- **Solo Seleccionados** solo las dibujará para los elementos seleccionados.

- **Todos** siempre las dibujará para todos los elementos.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/follow_system_theme:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/theme/follow_system_theme** :ref:`🔗<class_EditorSettings_property_interface/theme/follow_system_theme>`

Si es ``true``, el tema preestablecido del editor intentará coincidir automáticamente con el tema del sistema.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/icon_and_font_color:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/theme/icon_and_font_color** :ref:`🔗<class_EditorSettings_property_interface/theme/icon_and_font_color>`

El esquema de color de iconos y fuentes a utilizar en el editor.

- **Auto** determina el esquema de color a utilizar automáticamente según :ref:`interface/theme/base_color<class_EditorSettings_property_interface/theme/base_color>`.

- **Oscuro** hace que las fuentes y los iconos sean oscuros (adecuado para temas claros). Los colores de los iconos son convertidos automáticamente por el editor siguiendo el conjunto de reglas definido en `este archivo <https://github.com/godotengine/godot/blob/master/editor/themes/editor_theme_manager.cpp>`__.

- **Claro** hace que las fuentes y los iconos sean claros (adecuado para temas oscuros).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/icon_saturation:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/theme/icon_saturation** :ref:`🔗<class_EditorSettings_property_interface/theme/icon_saturation>`

La saturación que se usará para los iconos del editor. Los valores más altos dan como resultado colores más vibrantes.

\ **Nota:** La saturación predeterminada de los iconos del editor se incrementó en un 30% en Godot 4.0 y posteriores. Para recuperar la saturación de iconos de Godot 3.x, establece :ref:`interface/theme/icon_saturation<class_EditorSettings_property_interface/theme/icon_saturation>` a ``0.77``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/relationship_line_opacity:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/theme/relationship_line_opacity** :ref:`🔗<class_EditorSettings_property_interface/theme/relationship_line_opacity>`

La opacidad que se usará al dibujar líneas de relación en las GUI basadas en :ref:`Tree<class_Tree>` del editor (como el dock del árbol de escenas).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/spacing_preset:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/theme/spacing_preset** :ref:`🔗<class_EditorSettings_property_interface/theme/spacing_preset>`

El preajuste de espaciado del tema del editor que se utilizará. Véase también :ref:`interface/theme/base_spacing<class_EditorSettings_property_interface/theme/base_spacing>` y :ref:`interface/theme/additional_spacing<class_EditorSettings_property_interface/theme/additional_spacing>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/style:

.. rst-class:: classref-property

:ref:`String<class_String>` **interface/theme/style** :ref:`🔗<class_EditorSettings_property_interface/theme/style>`

El estilo del tema del editor a usar.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/use_monospace_font_for_editor_symbols:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/theme/use_monospace_font_for_editor_symbols** :ref:`🔗<class_EditorSettings_property_interface/theme/use_monospace_font_for_editor_symbols>`

If ``true``, use the monospace font for some labels in the editor that display code symbols, such as signals, properties, and methods.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/theme/use_system_accent_color:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/theme/use_system_accent_color** :ref:`🔗<class_EditorSettings_property_interface/theme/use_system_accent_color>`

Si es ``true``, establece el color de acento según la configuración del sistema.

\ **Nota:** Esta configuración solo tiene efecto en Windows, macOS, Linux y Android.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/touchscreen/enable_long_press_as_right_click:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/touchscreen/enable_long_press_as_right_click** :ref:`🔗<class_EditorSettings_property_interface/touchscreen/enable_long_press_as_right_click>`

Si es ``true``, una pulsación larga en la pantalla táctil se trata como un clic derecho.

\ **Nota:** El valor predeterminado es ``true`` en dispositivos con pantalla táctil.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/touchscreen/enable_pan_and_scale_gestures:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/touchscreen/enable_pan_and_scale_gestures** :ref:`🔗<class_EditorSettings_property_interface/touchscreen/enable_pan_and_scale_gestures>`

Si es ``true``, habilita los gestos de desplazamiento y escala con dos dedos en dispositivos con pantalla táctil.

\ **Nota:** El valor predeterminado es ``true`` en dispositivos con pantalla táctil.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/touchscreen/enable_touch_optimizations:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/touchscreen/enable_touch_optimizations** :ref:`🔗<class_EditorSettings_property_interface/touchscreen/enable_touch_optimizations>`

Si es ``true``, aumenta el área táctil de la barra de desplazamiento, habilita un arrastrador más grande para los contenedores divididos y aumenta la separación vertical del PopupMenu para mejorar la usabilidad en dispositivos con pantalla táctil.

\ **Nota:** El valor predeterminado es ``true`` en dispositivos con pantalla táctil.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/touchscreen/haptic_on_long_press:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **interface/touchscreen/haptic_on_long_press** :ref:`🔗<class_EditorSettings_property_interface/touchscreen/haptic_on_long_press>`

If ``true``, the device will vibrate when a long-press gesture triggers a right-click context menu in the editor.

\ **Note:** Only has an effect on devices with haptic feedback hardware. Defaults to ``true`` on touchscreen devices.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/touchscreen/scale_gizmo_handles:

.. rst-class:: classref-property

:ref:`float<class_float>` **interface/touchscreen/scale_gizmo_handles** :ref:`🔗<class_EditorSettings_property_interface/touchscreen/scale_gizmo_handles>`

Especifica el multiplicador que se aplicará a la escala de los manejadores del gizmo del editor para mejorar la usabilidad en dispositivos con pantalla táctil.

\ **Nota:** El valor predeterminado es ``1`` en dispositivos sin pantalla táctil.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_interface/touchscreen/touch_actions_panel:

.. rst-class:: classref-property

:ref:`int<class_int>` **interface/touchscreen/touch_actions_panel** :ref:`🔗<class_EditorSettings_property_interface/touchscreen/touch_actions_panel>`

Un panel táctil que proporciona fácil acceso a acciones comunes como guardar, eliminar, deshacer y rehacer sin necesidad de un teclado.

\ **Nota:** Solo disponible en el editor de Android y XR.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/connection/check_for_updates:

.. rst-class:: classref-property

:ref:`int<class_int>` **network/connection/check_for_updates** :ref:`🔗<class_EditorSettings_property_network/connection/check_for_updates>`

Specifies how the engine should check for updates.

- **Disable Update Checks** will block the engine from checking updates (see also :ref:`network/connection/network_mode<class_EditorSettings_property_network/connection/network_mode>`).

- **Auto** (default) will check for newest stable or unstable version, depending on which version are you currently using. Switch to another option if you want to lock in.

- **Check Newest Preview** will check for the newest available development snapshot.

- **Check Newest Stable** will check for the newest available stable version.

- **Check Newest Patch** will check for the latest available stable version, but only within the same minor version. E.g. if your version is ``4.3.stable``, you will be notified about ``4.3.1.stable``, but not ``4.4.stable``.

All update modes will ignore builds with different major versions (e.g. Godot 4 -> Godot 5).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/connection/network_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **network/connection/network_mode** :ref:`🔗<class_EditorSettings_property_network/connection/network_mode>`

Determines whether online features, such as the Asset Store or update checks, are enabled in the editor. If this is a privacy concern, disabling these online features prevents the editor from making HTTP requests to the Godot website or third-party platforms hosting assets from the Asset Store.

Editor plugins and tool scripts are recommended to follow this setting. However, Godot can't prevent them from violating this rule.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/debug/remote_host:

.. rst-class:: classref-property

:ref:`String<class_String>` **network/debug/remote_host** :ref:`🔗<class_EditorSettings_property_network/debug/remote_host>`

La dirección a la que escuchar al iniciar el depurador remoto. Esto se puede establecer en la dirección IP local de este dispositivo para permitir que clientes externos se conecten al depurador remoto (en lugar de restringir el depurador remoto a las conexiones desde ``localhost``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/debug/remote_port:

.. rst-class:: classref-property

:ref:`int<class_int>` **network/debug/remote_port** :ref:`🔗<class_EditorSettings_property_network/debug/remote_port>`

El puerto a escuchar al iniciar el depurador remoto. Godot intentará usar números de puerto por encima del número configurado si el número configurado ya está siendo utilizado por otra aplicación.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/http_proxy/host:

.. rst-class:: classref-property

:ref:`String<class_String>` **network/http_proxy/host** :ref:`🔗<class_EditorSettings_property_network/http_proxy/host>`

El host a utilizar para contactar con el proxy HTTP y HTTPS en el editor (para la Tienda de assets y las descargas de plantillas de exportación). Véase también :ref:`network/http_proxy/port<class_EditorSettings_property_network/http_proxy/port>`.

\ **Nota:** Godot actualmente no utiliza automáticamente la configuración del proxy del sistema, por lo que tienes que introducirlos manualmente aquí si es necesario.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/http_proxy/port:

.. rst-class:: classref-property

:ref:`int<class_int>` **network/http_proxy/port** :ref:`🔗<class_EditorSettings_property_network/http_proxy/port>`

El número de puerto a utilizar para contactar con el proxy HTTP y HTTPS en el editor (para la Tienda de assets y las descargas de plantillas de exportación). Véase también :ref:`network/http_proxy/host<class_EditorSettings_property_network/http_proxy/host>`.

\ **Nota:** Godot actualmente no utiliza automáticamente la configuración del proxy del sistema, por lo que tienes que introducirlos manualmente aquí si es necesario.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/language_server/enable_smart_resolve:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **network/language_server/enable_smart_resolve** :ref:`🔗<class_EditorSettings_property_network/language_server/enable_smart_resolve>`

If ``true`` the language server will try to provide additional results when resolving symbols at the cost of showing wrong results. All symbols in the project are checked and resolved just based on their name, without taking context into account.

::

    func untyped(param):
        param.print() # Will resolve to the global print method for e.g. hover hints.

When using static typing it is recommended to disable this setting, since it will mostly add false positives for typed code.

\ **Note:** This setting also influences how symbols are resolved when using renaming capabilities.

\ **Note:** The default value of this setting might change in future versions.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/language_server/poll_limit_usec:

.. rst-class:: classref-property

:ref:`int<class_int>` **network/language_server/poll_limit_usec** :ref:`🔗<class_EditorSettings_property_network/language_server/poll_limit_usec>`

The upper limit of time, that the language server spends for IO each poll.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/language_server/remote_host:

.. rst-class:: classref-property

:ref:`String<class_String>` **network/language_server/remote_host** :ref:`🔗<class_EditorSettings_property_network/language_server/remote_host>`

El host utilizado para escuchar clientes del servidor de idiomas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/language_server/remote_port:

.. rst-class:: classref-property

:ref:`int<class_int>` **network/language_server/remote_port** :ref:`🔗<class_EditorSettings_property_network/language_server/remote_port>`

The port used to listen for language server clients.

\ **Note:** A port configured with command-line options will take priority over this setting: ``--lsp-port <port>``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/language_server/show_native_symbols_in_editor:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **network/language_server/show_native_symbols_in_editor** :ref:`🔗<class_EditorSettings_property_network/language_server/show_native_symbols_in_editor>`

The declaration of native symbols can't be resolved to a position in the file system. If ``true`` the language server will instead open the documentation for native symbols in the editor.

\ **Note:** The VSCode plugin adds additional functionality which allows viewing Godot documentation directly in VSCode, so this option is usually not needed in VSCode.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/language_server/use_thread:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **network/language_server/use_thread** :ref:`🔗<class_EditorSettings_property_network/language_server/use_thread>`

If ``true`` the language server will run in a separate thread, if ``false`` it will run on the main thread.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/tls/editor_tls_certificates:

.. rst-class:: classref-property

:ref:`String<class_String>` **network/tls/editor_tls_certificates** :ref:`🔗<class_EditorSettings_property_network/tls/editor_tls_certificates>`

The TLS certificate bundle to use for HTTP requests made within the editor (e.g. from the Asset Store tab). If left empty, the `included Mozilla certificate bundle <https://github.com/godotengine/godot/blob/master/thirdparty/certs/ca-bundle.crt>`__ will be used.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_network/tls/enable_tls_v1.3:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **network/tls/enable_tls_v1.3** :ref:`🔗<class_EditorSettings_property_network/tls/enable_tls_v1.3>`

Si es ``true``, habilita la negociación TLSv1.3.

\ **Nota:** Solo se admite cuando se utiliza Mbed TLS 3.0 o posterior (los paquetes de distribución de Linux pueden compilarse con paquetes Mbed TLS del sistema más antiguos); de lo contrario, la versión máxima de TLS admitida es siempre TLSv1.2.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_project_manager/default_renderer:

.. rst-class:: classref-property

:ref:`String<class_String>` **project_manager/default_renderer** :ref:`🔗<class_EditorSettings_property_project_manager/default_renderer>`

El tipo de renderizador que se marcará por defecto al crear un nuevo proyecto. Las cadenas aceptadas son "forward_plus", "mobile" o "gl_compatibility".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_project_manager/directory_naming_convention:

.. rst-class:: classref-property

:ref:`int<class_int>` **project_manager/directory_naming_convention** :ref:`🔗<class_EditorSettings_property_project_manager/directory_naming_convention>`

Convención de nomenclatura de directorios para el administrador de proyectos. Las opciones son "Sin convención" (el nombre del proyecto es el nombre del directorio), "kebab-case" (predeterminado), "snake_case", "camelCase", "PascalCase" o "Title Case".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_project_manager/sorting_order:

.. rst-class:: classref-property

:ref:`int<class_int>` **project_manager/sorting_order** :ref:`🔗<class_EditorSettings_property_project_manager/sorting_order>`

El orden de clasificación que se utilizará en el administrador de proyectos. Al cambiar el orden de clasificación en el administrador de proyectos, esta configuración se establece permanentemente en la configuración del editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/auto_save/save_before_running:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **run/auto_save/save_before_running** :ref:`🔗<class_EditorSettings_property_run/auto_save/save_before_running>`

Si es ``true``, guarda todas las escenas y scripts automáticamente antes de ejecutar el proyecto. Establecer esto en ``false`` evita que el editor guarde si no hay cambios, lo que puede acelerar ligeramente el inicio del proyecto, pero permite ejecutar un proyecto que tiene cambios sin guardar. (Los cambios sin guardar no serán visibles en el proyecto en ejecución).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/bottom_panel/action_on_play:

.. rst-class:: classref-property

:ref:`int<class_int>` **run/bottom_panel/action_on_play** :ref:`🔗<class_EditorSettings_property_run/bottom_panel/action_on_play>`

La acción a ejecutar en el panel inferior al ejecutar el proyecto.

\ **Nota:** Esta opción no hará nada si el cambio de panel inferior está bloqueado mediante el botón de pin en la esquina del panel inferior.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/bottom_panel/action_on_stop:

.. rst-class:: classref-property

:ref:`int<class_int>` **run/bottom_panel/action_on_stop** :ref:`🔗<class_EditorSettings_property_run/bottom_panel/action_on_stop>`

La acción a ejecutar en el panel inferior al detener el proyecto.

\ **Nota:** Esta opción no hará nada si el cambio de panel inferior está bloqueado mediante el botón de pin en la esquina del panel inferior.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/output/always_clear_output_on_play:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **run/output/always_clear_output_on_play** :ref:`🔗<class_EditorSettings_property_run/output/always_clear_output_on_play>`

Si es ``true``, el editor borrará el panel de salida al ejecutar el proyecto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/output/font_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **run/output/font_size** :ref:`🔗<class_EditorSettings_property_run/output/font_size>`

The size of the font in the **Output** panel at the bottom of the editor. This setting does not impact the font size of the script editor (see :ref:`interface/editor/fonts/code_font_size<class_EditorSettings_property_interface/editor/fonts/code_font_size>`).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/output/max_lines:

.. rst-class:: classref-property

:ref:`int<class_int>` **run/output/max_lines** :ref:`🔗<class_EditorSettings_property_run/output/max_lines>`

Número máximo de líneas que se mostrarán a la vez en el panel de salida.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/platforms/linuxbsd/prefer_wayland:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **run/platforms/linuxbsd/prefer_wayland** :ref:`🔗<class_EditorSettings_property_run/platforms/linuxbsd/prefer_wayland>`

Si es ``true``, en Linux/BSD, el editor comprobará primero Wayland en lugar de X11 (si está disponible).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/window_placement/android_window:

.. rst-class:: classref-property

:ref:`int<class_int>` **run/window_placement/android_window** :ref:`🔗<class_EditorSettings_property_run/window_placement/android_window>`

Specifies how the Play window is launched relative to the Android editor.

- **Auto (based on screen size)** (default) will automatically choose how to launch the Play window based on the device and screen metrics. Defaults to **Same as Editor** on phones and **Side-by-side with Editor** on tablets.

- **Same as Editor** will launch the Play window in the same window as the Editor.

- **Side-by-side with Editor** will launch the Play window side-by-side with the Editor window.

\ **Note:** Only available in the Android editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/window_placement/game_embed_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **run/window_placement/game_embed_mode** :ref:`🔗<class_EditorSettings_property_run/window_placement/game_embed_mode>`

Sobrescribe la configuración de incrustación de juego para todos los proyectos recién abiertos. Si está habilitada, la configuración de incrustación de juego no se guarda.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/window_placement/rect:

.. rst-class:: classref-property

:ref:`int<class_int>` **run/window_placement/rect** :ref:`🔗<class_EditorSettings_property_run/window_placement/rect>`

El modo de ventana que se utilizará para mostrar el proyecto al iniciar el proyecto desde el editor.

\ **Nota:** La incrustación de juegos no está disponible para **"Forzar Maximizado"** o **"Forzar Pantalla Completa"**.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/window_placement/rect_custom_position:

.. rst-class:: classref-property

:ref:`Vector2<class_Vector2>` **run/window_placement/rect_custom_position** :ref:`🔗<class_EditorSettings_property_run/window_placement/rect_custom_position>`

La posición personalizada que se usará al iniciar el proyecto desde el editor (en píxeles desde la esquina superior izquierda). Solo es efectivo si :ref:`run/window_placement/rect<class_EditorSettings_property_run/window_placement/rect>` se establece en **Posición personalizada**.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_run/window_placement/screen:

.. rst-class:: classref-property

:ref:`int<class_int>` **run/window_placement/screen** :ref:`🔗<class_EditorSettings_property_run/window_placement/screen>`

El monitor en el que se mostrará el proyecto al iniciar el proyecto desde el editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/caret/caret_blink:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/caret/caret_blink** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/caret/caret_blink>`

Si es ``true``, hace que el cursor parpadee de acuerdo con :ref:`text_editor/appearance/caret/caret_blink_interval<class_EditorSettings_property_text_editor/appearance/caret/caret_blink_interval>`. Deshabilitar esta configuración puede mejorar la duración de la batería en los portátiles si pasas mucho tiempo en el editor de scripts, ya que reducirá la frecuencia con la que el editor necesita ser redibujado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/caret/caret_blink_interval:

.. rst-class:: classref-property

:ref:`float<class_float>` **text_editor/appearance/caret/caret_blink_interval** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/caret/caret_blink_interval>`

El intervalo de tiempo en que el cursor parpadeará (en segundos). Véase también :ref:`text_editor/appearance/caret/caret_blink<class_EditorSettings_property_text_editor/appearance/caret/caret_blink>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/caret/highlight_all_occurrences:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/caret/highlight_all_occurrences** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/caret/highlight_all_occurrences>`

Si es ``true``, se resaltarán todas las ocurrencias del texto seleccionado en el editor de scripts. Véase también :ref:`text_editor/theme/highlighting/word_highlighted_color<class_EditorSettings_property_text_editor/theme/highlighting/word_highlighted_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/caret/highlight_current_line:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/caret/highlight_current_line** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/caret/highlight_current_line>`

Si es ``true``, colorea el fondo de la línea en la que se encuentra actualmente el cursor con :ref:`text_editor/theme/highlighting/current_line_color<class_EditorSettings_property_text_editor/theme/highlighting/current_line_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/caret/type:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/appearance/caret/type** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/caret/type>`

La forma del cursor que se utilizará en el editor de scripts. **Línea** muestra una línea vertical a la izquierda del carácter actual, mientras que **Bloque** muestra un contorno sobre el carácter actual.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/drag_and_drop_info/show_drag_and_drop_info:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/drag_and_drop_info/show_drag_and_drop_info** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/drag_and_drop_info/show_drag_and_drop_info>`

If ``true``, shows an info label listing available drop options when dragging an object into the script text editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/enable_inline_color_picker:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/enable_inline_color_picker** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/enable_inline_color_picker>`

Si es ``true``, muestra un botón de color antes de cualquier constructor :ref:`Color<class_Color>` en el editor de scripts. Al hacer clic en ellos se puede modificar el color a través de un selector de color.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_hard_column:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/appearance/guidelines/line_length_guideline_hard_column** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_hard_column>`

La columna en la que se mostrará una línea sutil como guía de longitud de línea para los scripts. Esto generalmente debe ser mayor que :ref:`text_editor/appearance/guidelines/line_length_guideline_soft_column<class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_soft_column>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_soft_column:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/appearance/guidelines/line_length_guideline_soft_column** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_soft_column>`

La columna en la que se mostrará una línea *muy* sutil como guía de longitud de línea para los scripts. Esto generalmente debe ser menor que :ref:`text_editor/appearance/guidelines/line_length_guideline_hard_column<class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_hard_column>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/guidelines/show_line_length_guidelines:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/guidelines/show_line_length_guidelines** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/guidelines/show_line_length_guidelines>`

Si es ``true``, muestra las guías de longitud de línea para ayudarte a mantener las longitudes de línea bajo control. Véase también :ref:`text_editor/appearance/guidelines/line_length_guideline_soft_column<class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_soft_column>` y :ref:`text_editor/appearance/guidelines/line_length_guideline_hard_column<class_EditorSettings_property_text_editor/appearance/guidelines/line_length_guideline_hard_column>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/gutters/highlight_type_safe_lines:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/gutters/highlight_type_safe_lines** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/gutters/highlight_type_safe_lines>`

If ``true``, highlights type-safe lines by displaying their line number color with :ref:`text_editor/theme/highlighting/safe_line_number_color<class_EditorSettings_property_text_editor/theme/highlighting/safe_line_number_color>` instead of :ref:`text_editor/theme/highlighting/line_number_color<class_EditorSettings_property_text_editor/theme/highlighting/line_number_color>`. Type-safe lines are lines of code where the type of all variables is known at compile-time. These type-safe lines may run faster thanks to typed instructions.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/gutters/line_numbers_zero_padded:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/gutters/line_numbers_zero_padded** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/gutters/line_numbers_zero_padded>`

Si es ``true``, muestra los números de línea con relleno de ceros (por ejemplo, ``007`` en lugar de ``7``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/gutters/show_info_gutter:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/gutters/show_info_gutter** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/gutters/show_info_gutter>`

Si es ``true``, muestra un margen a la izquierda con iconos para los métodos con conexiones de señal y para los métodos sobrescritos.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/gutters/show_line_numbers:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/gutters/show_line_numbers** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/gutters/show_line_numbers>`

Si es ``true``, muestra los números de línea en un margen a la izquierda.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/lines/autowrap_mode:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/appearance/lines/autowrap_mode** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/lines/autowrap_mode>`

Si :ref:`text_editor/appearance/lines/word_wrap<class_EditorSettings_property_text_editor/appearance/lines/word_wrap>` está establecido en ``1``, establece el modo de ajuste de texto. Para ver cómo se comporta cada modo, véase :ref:`AutowrapMode<enum_TextServer_AutowrapMode>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/lines/code_folding:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/lines/code_folding** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/lines/code_folding>`

Si es ``true``, muestra las flechas de plegado junto a las secciones de código indentado y permite el plegado de código. Si es ``false``, oculta las flechas de plegado junto a las secciones de código indentado e impide el plegado de código.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/lines/word_wrap:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/appearance/lines/word_wrap** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/lines/word_wrap>`

Si es ``true``, envuelve las líneas largas en varias líneas para evitar el desplazamiento horizontal. Esta es una función de solo visualización; en realidad no inserta saltos de línea en tus scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/minimap/minimap_width:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/appearance/minimap/minimap_width** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/minimap/minimap_width>`

El ancho del minimapa en el editor de scripts (en píxeles).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/minimap/show_minimap:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/minimap/show_minimap** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/minimap/show_minimap>`

Si es ``true``, dibuja una vista general del script cerca de la barra de desplazamiento. Se puede hacer clic izquierdo en el minimapa para desplazarse directamente a una ubicación de manera "absoluta".

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/whitespace/draw_spaces:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/whitespace/draw_spaces** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/whitespace/draw_spaces>`

Si es ``true``, dibuja los espacios como puntos centrados.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/whitespace/draw_tabs:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/appearance/whitespace/draw_tabs** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/whitespace/draw_tabs>`

Si es ``true``, dibuja los tabuladores como cheurones.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/appearance/whitespace/line_spacing:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/appearance/whitespace/line_spacing** :ref:`🔗<class_EditorSettings_property_text_editor/appearance/whitespace/line_spacing>`

The space to add between lines (in pixels). Greater line spacing can help improve readability at the cost of displaying fewer lines on screen. Negative values allow for even more compact text, but may look broken with certain fonts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/diagnostics/enable_tooltips:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/diagnostics/enable_tooltips** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/diagnostics/enable_tooltips>`

If ``true``, warning and error messages will appear in tooltips when hovering over code.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/documentation/enable_tooltips:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/documentation/enable_tooltips** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/documentation/enable_tooltips>`

Si es ``true``, aparecerá información sobre herramientas de documentación al pasar el cursor sobre un símbolo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/auto_reload_and_parse_scripts_on_save:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/files/auto_reload_and_parse_scripts_on_save** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/auto_reload_and_parse_scripts_on_save>`

Si es ``true``, los scripts de herramientas se volverán a cargar automáticamente después de ser guardados.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/auto_reload_scripts_on_external_change:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/files/auto_reload_scripts_on_external_change** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/auto_reload_scripts_on_external_change>`

Si es ``true``, recarga automáticamente los scripts y los shaders basados en texto en el editor cuando han sido modificados y guardados por editores o herramientas externas y el editor recupera el foco. Los cambios externos se pueden descartar utilizando la función Deshacer después de haber sido cargados en el editor.

Si es ``false``, siempre se mostrará un diálogo de conflicto de archivos cuando el editor recupere el foco. Este diálogo te permite elegir si quieres mantener los cambios locales o descartarlos.

\ **Nota:** Incluso cuando este ajuste es ``true``, todavía se muestra un diálogo de conflicto de archivos en ciertas situaciones. Por ejemplo, se mostrará cuando el editor de scripts tenga cambios sin guardar de los que el editor externo no dio cuenta.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/autosave_interval_secs:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/behavior/files/autosave_interval_secs** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/autosave_interval_secs>`

Si se establece en un valor mayor que ``0``, guarda automáticamente el script actual siguiendo el intervalo especificado (en segundos). Esto se puede utilizar para evitar la pérdida de datos si el editor se bloquea.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/convert_indent_on_save:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/files/convert_indent_on_save** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/convert_indent_on_save>`

Si es ``true``, convierte la indentación para que coincida con la configuración de indentación del editor de scripts al guardar un script. Véase también :ref:`text_editor/behavior/indent/type<class_EditorSettings_property_text_editor/behavior/indent/type>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/drop_preload_resources_as_uid:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/files/drop_preload_resources_as_uid** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/drop_preload_resources_as_uid>`

Si es ``true``, al soltar un archivo :ref:`Resource<class_Resource>` en el editor de scripts mientras se mantiene pulsado :kbd:`Ctrl`, el recurso se precargará con un UID. Si es ``false``, el recurso se precargará con una ruta.

Cuando mantienes pulsado :kbd:`Ctrl+Shift`, el comportamiento se invierte.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/open_dominant_script_on_scene_change:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/files/open_dominant_script_on_scene_change** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/open_dominant_script_on_scene_change>`

Si es ``true``, al abrir una escena se abre automáticamente el script adjunto al nodo raíz, o el nodo superior si la raíz no tiene script.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/restore_scripts_on_load:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/files/restore_scripts_on_load** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/restore_scripts_on_load>`

Si es ``true``, vuelve a abrir los scripts que se abrieron en la última sesión cuando se vuelve a abrir el editor en un proyecto dado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/trim_final_newlines_on_save:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/files/trim_final_newlines_on_save** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/trim_final_newlines_on_save>`

Si es ``true``, elimina todas las líneas nuevas vacías después de la última línea nueva al guardar un script. Las líneas nuevas finales se refieren a las líneas nuevas vacías que se encuentran al final de los archivos. Dado que no tienen ningún propósito práctico, se pueden y deben eliminar para que las diferencias de control de versiones sean menos ruidosas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/files/trim_trailing_whitespace_on_save:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/files/trim_trailing_whitespace_on_save** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/files/trim_trailing_whitespace_on_save>`

Si es ``true``, elimina los espacios en blanco finales al guardar un script. Los espacios en blanco finales se refieren a los caracteres de tabulación y espacio colocados al final de las líneas. Dado que no tienen ningún propósito práctico, se pueden y deben eliminar para que las diferencias de control de versiones sean menos ruidosas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/general/empty_selection_clipboard:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/general/empty_selection_clipboard** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/general/empty_selection_clipboard>`

Si es ``true``, copiar o cortar sin una selección se realiza en todas las líneas con un cursor. De lo contrario, copiar y cortar requieren una selección.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/general/find_in_file_extensions:

.. rst-class:: classref-property

:ref:`PackedStringArray<class_PackedStringArray>` **text_editor/behavior/general/find_in_file_extensions** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/general/find_in_file_extensions>`

Extensiones de archivo basadas en texto para incluir en la función «Buscar en archivos» del editor de scripts. Puedes añadir, por ejemplo, ``tscn`` si deseas analizar también los archivos de la escena, especialmente si utilizas scripts incorporados que se serializan en los archivos de la escena.



.. classref_note::

    The returned array is *copied* and any changes to it will not update the original property value. See :ref:`PackedStringArray<class_PackedStringArray>` for more details.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/indent/auto_indent:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/indent/auto_indent** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/indent/auto_indent>`

Si es ``true``, indenta automáticamente el código al presionar la tecla :kbd:`Enter` basándose en los bloques sobre la nueva línea.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/indent/indent_wrapped_lines:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/indent/indent_wrapped_lines** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/indent/indent_wrapped_lines>`

Si es ``true``, todas las líneas ajustadas mantienen la misma sangría que la línea sin ajustar.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/indent/size:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/behavior/indent/size** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/indent/size>`

Cuando se usa la indentación con tabulaciones, determina la longitud de cada tabulación. Cuando se usa la indentación con espacios, determina cuántos espacios se insertan al presionar :kbd:`Tab` y cuando se realiza la indentación automática.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/indent/type:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/behavior/indent/type** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/indent/type>`

El estilo de indentación a utilizar (tabulaciones o espacios).

\ **Nota:** La :doc:`guía de estilo de GDScript <../tutorials/scripting/gdscript/gdscript_styleguide>` recomienda usar tabulaciones para la indentación. Se aconseja cambiar este ajuste solo si necesitas trabajar en un proyecto que actualmente usa espacios para la indentación.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/custom_word_separators:

.. rst-class:: classref-property

:ref:`String<class_String>` **text_editor/behavior/navigation/custom_word_separators** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/custom_word_separators>`

Los caracteres que se considerarán como delimitadores de palabras si :ref:`text_editor/behavior/navigation/use_custom_word_separators<class_EditorSettings_property_text_editor/behavior/navigation/use_custom_word_separators>` es ``true``. Esto se suma a los caracteres predeterminados si :ref:`text_editor/behavior/navigation/use_default_word_separators<class_EditorSettings_property_text_editor/behavior/navigation/use_default_word_separators>` es ``true``. Los caracteres deben definirse sin separación, por ejemplo ``_♥=``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/drag_and_drop_selection:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/navigation/drag_and_drop_selection** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/drag_and_drop_selection>`

Si es ``true``, permite arrastrar y soltar texto en el editor de scripts para mover texto. Desactiva esto si te encuentras arrastrando y soltando texto accidentalmente en el editor de scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/move_caret_on_right_click:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/navigation/move_caret_on_right_click** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/move_caret_on_right_click>`

Si es ``true``, el cursor se moverá al hacer clic derecho en algún lugar del editor de scripts (como cuando se hace clic izquierdo o se hace clic con el botón central). Si es ``false``, el cursor solo se moverá al hacer clic izquierdo o con el botón central en algún lugar.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/open_script_when_connecting_signal_to_existing_method:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/navigation/open_script_when_connecting_signal_to_existing_method** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/open_script_when_connecting_signal_to_existing_method>`

Si es ``true``, abre el editor de scripts al conectar una señal a un método de script existente desde el panel de Señales.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/scroll_past_end_of_file:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/navigation/scroll_past_end_of_file** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/scroll_past_end_of_file>`

Si es ``true``, permite desplazarse más allá del final del archivo.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/smooth_scrolling:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/navigation/smooth_scrolling** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/smooth_scrolling>`

Si es ``true``, activa una animación de desplazamiento suave al usar la rueda del ratón para desplazarse. Véase :ref:`text_editor/behavior/navigation/v_scroll_speed<class_EditorSettings_property_text_editor/behavior/navigation/v_scroll_speed>` para la velocidad de esta animación.

\ **Nota:** :ref:`text_editor/behavior/navigation/smooth_scrolling<class_EditorSettings_property_text_editor/behavior/navigation/smooth_scrolling>` se comporta mal en proyectos donde :ref:`ProjectSettings.physics/common/physics_ticks_per_second<class_ProjectSettings_property_physics/common/physics_ticks_per_second>` se ha aumentado significativamente de su valor predeterminado (\ ``60``). En este caso, se recomienda desactivar esta configuración.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/stay_in_script_editor_on_node_selected:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/navigation/stay_in_script_editor_on_node_selected** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/stay_in_script_editor_on_node_selected>`

Si es ``true``, evita cambiar automáticamente entre las pantallas Script y 2D/3D al seleccionar un nodo en el dock del árbol de escena.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/use_custom_word_separators:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/navigation/use_custom_word_separators** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/use_custom_word_separators>`

If ``true``, uses the characters in :ref:`text_editor/behavior/navigation/custom_word_separators<class_EditorSettings_property_text_editor/behavior/navigation/custom_word_separators>` as word separators for word navigation and operations. This is in addition to the default characters if :ref:`text_editor/behavior/navigation/use_default_word_separators<class_EditorSettings_property_text_editor/behavior/navigation/use_default_word_separators>` is also enabled. Word navigation and operations include double-clicking on a word or holding :kbd:`Ctrl` (:kbd:`Cmd` on macOS) while pressing :kbd:`left`, :kbd:`right`, :kbd:`backspace`, or :kbd:`delete`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/use_default_word_separators:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/behavior/navigation/use_default_word_separators** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/use_default_word_separators>`

If ``true``, uses the characters in ``!"#$%&'()*+,-./:;<=>?@[\]^`{|}~``, the Unicode General Punctuation table, and the Unicode CJK Punctuation table as word separators for word navigation and operations. If ``false``, a subset of these characters are used and does not include the characters ``<>$~^=+|``. This is in addition to custom characters if :ref:`text_editor/behavior/navigation/use_custom_word_separators<class_EditorSettings_property_text_editor/behavior/navigation/use_custom_word_separators>` is also enabled. These characters are used to determine where a word stops. Word navigation and operations include double-clicking on a word or holding :kbd:`Ctrl` (:kbd:`Cmd` on macOS) while pressing :kbd:`left`, :kbd:`right`, :kbd:`backspace`, or :kbd:`delete`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/behavior/navigation/v_scroll_speed:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/behavior/navigation/v_scroll_speed** :ref:`🔗<class_EditorSettings_property_text_editor/behavior/navigation/v_scroll_speed>`

La velocidad de desplazamiento en líneas por segundo cuando :ref:`text_editor/behavior/navigation/smooth_scrolling<class_EditorSettings_property_text_editor/behavior/navigation/smooth_scrolling>` es ``true``. Los valores más altos hacen que el script se desplace más rápido al usar la rueda del ratón.

\ **Nota:** Puedes mantener pulsado :kbd:`Alt` mientras usas la rueda del ratón para desplazarte temporalmente 5 veces más rápido.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/add_node_path_literals:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/add_node_path_literals** :ref:`🔗<class_EditorSettings_property_text_editor/completion/add_node_path_literals>`

Si es ``true``, utiliza :ref:`NodePath<class_NodePath>` en lugar de :ref:`String<class_String>` cuando es apropiado para la autocompletación de código o para arrastrar y soltar propiedades de objetos en el editor de scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/add_string_name_literals:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/add_string_name_literals** :ref:`🔗<class_EditorSettings_property_text_editor/completion/add_string_name_literals>`

Si es ``true``, usa :ref:`StringName<class_StringName>` en lugar de :ref:`String<class_String>` cuando sea apropiado para el completado automático de código.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/add_type_hints:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/add_type_hints** :ref:`🔗<class_EditorSettings_property_text_editor/completion/add_type_hints>`

If ``true``, automatically adds :doc:`GDScript static typing <../tutorials/scripting/gdscript/static_typing>` (such as ``-> void`` and ``: int``) in many situations where it's possible to, including when:

- Accepting a suggestion from code autocompletion;

- Creating a new script from a template;

- Connecting signals from the Signals dock;

- Creating variables prefixed with :ref:`@GDScript.@onready<class_@GDScript_annotation_@onready>`, by dropping nodes from the Scene dock into the script editor while holding :kbd:`Ctrl`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/auto_brace_complete:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/auto_brace_complete** :ref:`🔗<class_EditorSettings_property_text_editor/completion/auto_brace_complete>`

If ``true``, automatically inserts the matching closing brace when the opening brace is inserted by typing or autocompletion. Also automatically removes the closing brace when pressing :kbd:`Backspace` on the opening brace. This includes brackets (\ ``()``, ``[]``, ``{}``), string quotation marks (\ ``''``, ``""``), and comments (\ ``/**/``) if the language supports it.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/code_complete_delay:

.. rst-class:: classref-property

:ref:`float<class_float>` **text_editor/completion/code_complete_delay** :ref:`🔗<class_EditorSettings_property_text_editor/completion/code_complete_delay>`

The delay in seconds after which autocompletion suggestions should be displayed when the user stops typing.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/code_complete_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/code_complete_enabled** :ref:`🔗<class_EditorSettings_property_text_editor/completion/code_complete_enabled>`

If ``true``, code completion will be triggered automatically after :ref:`text_editor/completion/code_complete_delay<class_EditorSettings_property_text_editor/completion/code_complete_delay>`. Even if ``false``, code completion can be triggered manually with the ``ui_text_completion_query`` action (by default :kbd:`Ctrl + Space` or :kbd:`Cmd + Space` on macOS).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/colorize_suggestions:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/colorize_suggestions** :ref:`🔗<class_EditorSettings_property_text_editor/completion/colorize_suggestions>`

If ``true`` enables the coloring for some items in the autocompletion suggestions, like vector components.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/complete_file_paths:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/complete_file_paths** :ref:`🔗<class_EditorSettings_property_text_editor/completion/complete_file_paths>`

Si es ``true``, proporciona sugerencias de completado automático para las rutas de archivo en métodos como ``load()`` y ``preload()``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/idle_parse_delay:

.. rst-class:: classref-property

:ref:`float<class_float>` **text_editor/completion/idle_parse_delay** :ref:`🔗<class_EditorSettings_property_text_editor/completion/idle_parse_delay>`

El retardo en segundos después del cual el editor de scripts debe buscar errores cuando el usuario deja de escribir.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/idle_parse_delay_with_errors_found:

.. rst-class:: classref-property

:ref:`float<class_float>` **text_editor/completion/idle_parse_delay_with_errors_found** :ref:`🔗<class_EditorSettings_property_text_editor/completion/idle_parse_delay_with_errors_found>`

El retardo utilizado en lugar de :ref:`text_editor/completion/idle_parse_delay<class_EditorSettings_property_text_editor/completion/idle_parse_delay>`, cuando el analizador ha encontrado errores. Un valor más bajo debería sentirse más receptivo al corregir el código, pero puede causar tartamudeo (stuttering) notable y aumentar el uso de la CPU.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/put_callhint_tooltip_below_current_line:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/put_callhint_tooltip_below_current_line** :ref:`🔗<class_EditorSettings_property_text_editor/completion/put_callhint_tooltip_below_current_line>`

Si es ``true``, la información sobre herramientas de completado automático de código aparecerá debajo de la línea actual a menos que no haya espacio en la pantalla debajo de la línea actual. Si es ``false``, la información sobre herramientas de completado automático de código aparecerá encima de la línea actual.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/completion/use_single_quotes:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/completion/use_single_quotes** :ref:`🔗<class_EditorSettings_property_text_editor/completion/use_single_quotes>`

Si es ``true``, realiza el completado automático de cadenas con comillas simples. Si es ``false``, realiza el completado automático de cadenas con comillas dobles (que coincide con la :doc:`guía de estilo de GDScript <../tutorials/scripting/gdscript/gdscript_styleguide>`).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/external/exec_flags:

.. rst-class:: classref-property

:ref:`String<class_String>` **text_editor/external/exec_flags** :ref:`🔗<class_EditorSettings_property_text_editor/external/exec_flags>`

Los argumentos de la línea de comandos para pasar al editor de texto externo que se ejecuta cuando :ref:`text_editor/external/use_external_editor<class_EditorSettings_property_text_editor/external/use_external_editor>` es ``true``. Véase también :ref:`text_editor/external/exec_path<class_EditorSettings_property_text_editor/external/exec_path>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/external/exec_path:

.. rst-class:: classref-property

:ref:`String<class_String>` **text_editor/external/exec_path** :ref:`🔗<class_EditorSettings_property_text_editor/external/exec_path>`

La ruta al ejecutable del editor de texto utilizado para editar archivos de texto si :ref:`text_editor/external/use_external_editor<class_EditorSettings_property_text_editor/external/use_external_editor>` es ``true``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/external/use_external_editor:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/external/use_external_editor** :ref:`🔗<class_EditorSettings_property_text_editor/external/use_external_editor>`

Si es ``true``, utiliza un editor externo en lugar del editor de scripts integrado. Consulta también :ref:`text_editor/external/exec_path<class_EditorSettings_property_text_editor/external/exec_path>` y :ref:`text_editor/external/exec_flags<class_EditorSettings_property_text_editor/external/exec_flags>`.

.. classref_note::

    Aunque esta opción esté desactivada, es posible abrir archivos concretos con el editor externo configurado en los ajustes anteriores haciendo clic derecho sobre un archivo en el panel Sistema de archivos y seleccionando **Abrir en programa externo**.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/help/class_reference_examples:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/help/class_reference_examples** :ref:`🔗<class_EditorSettings_property_text_editor/help/class_reference_examples>`

Controla qué bloques de código multi-línea deben mostrarse en la ayuda del editor. Este ajuste no afecta a los literales de código de una sola línea en la ayuda del editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/help/help_font_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/help/help_font_size** :ref:`🔗<class_EditorSettings_property_text_editor/help/help_font_size>`

El tamaño de la fuente a utilizar para la ayuda del editor (referencia de clase incorporada).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/help/help_source_font_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/help/help_source_font_size** :ref:`🔗<class_EditorSettings_property_text_editor/help/help_source_font_size>`

El tamaño de la fuente a utilizar para los ejemplos de código en la ayuda del editor (referencia de clase incorporada).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/help/help_title_font_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/help/help_title_font_size** :ref:`🔗<class_EditorSettings_property_text_editor/help/help_title_font_size>`

El tamaño de la fuente que se utilizará para los encabezados en la ayuda del editor (referencia de clase incorporada).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/help/show_help_index:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/help/show_help_index** :ref:`🔗<class_EditorSettings_property_text_editor/help/show_help_index>`

Si es ``true``, muestra una tabla de contenido a la izquierda de la ayuda del editor (en la ubicación donde aparecería la vista general de los miembros al editar un script).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/help/show_property_setters_and_getters:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/help/show_property_setters_and_getters** :ref:`🔗<class_EditorSettings_property_text_editor/help/show_property_setters_and_getters>`

If ``true``, shows property setters and getters from the editor help.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/help/sort_functions_alphabetically:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/help/sort_functions_alphabetically** :ref:`🔗<class_EditorSettings_property_text_editor/help/sort_functions_alphabetically>`

Si es ``true``, la lista de métodos del script en el Editor de Scripts se ordena alfabéticamente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/script_list/group_help_pages:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/script_list/group_help_pages** :ref:`🔗<class_EditorSettings_property_text_editor/script_list/group_help_pages>`

Si es ``true``, las páginas de referencia de clase se agrupan en la parte inferior de la lista de scripts del Editor de Scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/script_list/highlight_scene_scripts:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/script_list/highlight_scene_scripts** :ref:`🔗<class_EditorSettings_property_text_editor/script_list/highlight_scene_scripts>`

Si es ``true``, los scripts que se utilizan en la escena actual se resaltan en la lista de scripts del Editor de Scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/script_list/list_script_names_as:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/script_list/list_script_names_as** :ref:`🔗<class_EditorSettings_property_text_editor/script_list/list_script_names_as>`

Especifica cómo deben mostrarse las rutas de los scripts en la lista de scripts del Editor de Scripts. Si utilizas la opción "Nombre" y algunos scripts comparten el mismo nombre de archivo, se revelan más partes de sus rutas para evitar conflictos.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/script_list/script_temperature_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/script_list/script_temperature_enabled** :ref:`🔗<class_EditorSettings_property_text_editor/script_list/script_temperature_enabled>`

Si es ``true``, los nombres de los scripts abiertos recientemente en el Editor de Scripts se resaltan con el color de acento, con su intensidad basada en la frecuencia con la que se abrieron recientemente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/script_list/script_temperature_history_size:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/script_list/script_temperature_history_size** :ref:`🔗<class_EditorSettings_property_text_editor/script_list/script_temperature_history_size>`

Cuántos nombres de script se pueden resaltar como máximo, si :ref:`text_editor/script_list/script_temperature_enabled<class_EditorSettings_property_text_editor/script_list/script_temperature_enabled>` es ``true``. Los scripts más antiguos que este valor utilizan el color de fuente predeterminado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/script_list/show_members_overview:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/script_list/show_members_overview** :ref:`🔗<class_EditorSettings_property_text_editor/script_list/show_members_overview>`

If ``true``, displays an overview of the current script's member functions at the left of the script editor. See also :ref:`text_editor/script_list/sort_members_outline_alphabetically<class_EditorSettings_property_text_editor/script_list/sort_members_outline_alphabetically>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/script_list/sort_members_outline_alphabetically:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **text_editor/script_list/sort_members_outline_alphabetically** :ref:`🔗<class_EditorSettings_property_text_editor/script_list/sort_members_outline_alphabetically>`

Si es ``true``, ordena el esquema de los miembros (ubicado a la izquierda del editor de scripts) usando el orden alfabético. Si es ``false``, ordena el esquema de los miembros dependiendo del orden en que se encuentran los miembros en el script.

\ **Nota:** Solo es efectivo si :ref:`text_editor/script_list/show_members_overview<class_EditorSettings_property_text_editor/script_list/show_members_overview>` es ``true``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/script_list/sort_scripts_by:

.. rst-class:: classref-property

:ref:`int<class_int>` **text_editor/script_list/sort_scripts_by** :ref:`🔗<class_EditorSettings_property_text_editor/script_list/sort_scripts_by>`

Especifica la clasificación utilizada para la lista de scripts abiertos del Editor de Scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/color_theme:

.. rst-class:: classref-property

:ref:`String<class_String>` **text_editor/theme/color_theme** :ref:`🔗<class_EditorSettings_property_text_editor/theme/color_theme>`

El tema de sintaxis a utilizar en el editor de scripts.

Puedes guardar tu propio tema de sintaxis desde tu configuración actual utilizando **Archivo > Tema > Guardar como...** en la parte superior del editor de scripts. El tema de sintaxis estará entonces disponible localmente en la lista de temas de color.

Puedes encontrar temas de sintaxis adicionales para instalar en el `repositorio godot-syntax-themes <https://github.com/godotengine/godot-syntax-themes>`__.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/background_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/background_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/background_color>`

El color de fondo del editor de scripts. Si se establece en un color translúcido, el color base del tema del editor será visible detrás.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/base_type_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/base_type_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/base_type_color>`

El color del tipo base del editor de scripts (utilizado para tipos como :ref:`Vector2<class_Vector2>`, :ref:`Vector3<class_Vector3>`, :ref:`Color<class_Color>`, ...).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/bookmark_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/bookmark_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/bookmark_color>`

El color del icono de marcador del editor de scripts (que se muestra en el margen).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/brace_mismatch_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/brace_mismatch_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/brace_mismatch_color>`

El color de discordancia de llaves del editor de scripts. Se usa cuando el cursor se encuentra sobre una llave, paréntesis o corchete que no coincide.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/breakpoint_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/breakpoint_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/breakpoint_color>`

El color del icono de punto de interrupción del editor de scripts (que se muestra en el margen).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/caret_background_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/caret_background_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/caret_background_color>`

El color de fondo del cursor del editor de scripts.

\ **Nota:** Esta configuración no tiene efecto, ya que actualmente no se utiliza.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/caret_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/caret_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/caret_color>`

El color del cursor del editor de scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/code_folding_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/code_folding_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/code_folding_color>`

El color del editor de scripts para el icono de plegado de código (que se muestra en el margen).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/comment_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/comment_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/comment_color>`

El color de los comentarios del editor de scripts.

\ **Nota:** En GDScript, a diferencia de Python, las cadenas multilínea no se consideran comentarios y, en su lugar, utilizarán el color de resaltado de cadenas.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/critical_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/comment_markers/critical_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/critical_color>`

El color del texto del marcador de comentario crítico del editor de scripts. Estos marcadores están determinados por :ref:`text_editor/theme/highlighting/comment_markers/critical_list<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/critical_list>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/critical_list:

.. rst-class:: classref-property

:ref:`String<class_String>` **text_editor/theme/highlighting/comment_markers/critical_list** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/critical_list>`

Una lista separada por comas de palabras sensibles a mayúsculas y minúsculas para resaltar en los comentarios. El texto se resaltará en el editor de scripts con el color :ref:`text_editor/theme/highlighting/comment_markers/critical_color<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/critical_color>`. Estos no deben incluir espacios ni símbolos o no se resaltarán.

\ **Nota:** Esto solo se implementa en el resaltador de sintaxis GDScript.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/notice_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/comment_markers/notice_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/notice_color>`

El color del texto del marcador de comentario de aviso del editor de scripts. Estos marcadores están determinados por :ref:`text_editor/theme/highlighting/comment_markers/notice_list<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/notice_list>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/notice_list:

.. rst-class:: classref-property

:ref:`String<class_String>` **text_editor/theme/highlighting/comment_markers/notice_list** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/notice_list>`

Una lista separada por comas de palabras sensibles a mayúsculas y minúsculas para resaltar en los comentarios. El texto se resaltará en el editor de scripts con el color :ref:`text_editor/theme/highlighting/comment_markers/notice_color<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/notice_color>`. Estos no deben incluir espacios ni símbolos o no se resaltarán.

\ **Nota:** Esto solo se implementa en el resaltador de sintaxis GDScript.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/warning_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/comment_markers/warning_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/warning_color>`

El color del texto del marcador de comentario de advertencia del editor de scripts. Estos marcadores están determinados por :ref:`text_editor/theme/highlighting/comment_markers/warning_list<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/warning_list>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/warning_list:

.. rst-class:: classref-property

:ref:`String<class_String>` **text_editor/theme/highlighting/comment_markers/warning_list** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/warning_list>`

Una lista separada por comas de palabras sensibles a mayúsculas y minúsculas para resaltar en los comentarios. El texto se resaltará en el editor de scripts con el color :ref:`text_editor/theme/highlighting/comment_markers/warning_color<class_EditorSettings_property_text_editor/theme/highlighting/comment_markers/warning_color>`. Estos no deben incluir espacios ni símbolos o no se resaltarán.

\ **Nota:** Esto solo se implementa en el resaltador de sintaxis GDScript.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/completion_background_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/completion_background_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/completion_background_color>`

Color de fondo del cuadro de autocompletado del editor de scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/completion_existing_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/completion_existing_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/completion_existing_color>`

El color de fondo del cuadro de completado automático del editor de scripts para resaltar los caracteres existentes en los resultados de la finalización. Debe ser un color translúcido para que :ref:`text_editor/theme/highlighting/completion_selected_color<class_EditorSettings_property_text_editor/theme/highlighting/completion_selected_color>` se pueda ver detrás.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/completion_font_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/completion_font_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/completion_font_color>`

El color del texto del cuadro de completado automático del editor de scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/completion_scroll_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/completion_scroll_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/completion_scroll_color>`

El color de la barra de desplazamiento del cuadro de completado automático del editor de scripts.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/completion_scroll_hovered_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/completion_scroll_hovered_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/completion_scroll_hovered_color>`

El color de la barra de desplazamiento del cuadro de completado automático del editor de scripts cuando se pasa el ratón por encima o se presiona con el ratón.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/completion_selected_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/completion_selected_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/completion_selected_color>`

El color de fondo del cuadro de completado automático del editor de scripts para la línea actualmente seleccionada.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/control_flow_keyword_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/control_flow_keyword_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/control_flow_keyword_color>`

El color de la palabra clave de flujo de control del editor de scripts (utilizado para palabras clave como ``if``, ``for``, ``return``, ...).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/current_line_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/current_line_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/current_line_color>`

El color de fondo del editor de scripts para la línea en la que se encuentra actualmente el cursor. Debe establecerse en un color translúcido para que pueda mostrarse sobre otros modificadores del color de la línea, como :ref:`text_editor/theme/highlighting/mark_color<class_EditorSettings_property_text_editor/theme/highlighting/mark_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/doc_comment_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/doc_comment_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/doc_comment_color>`

El color del comentario de documentación del editor de scripts. En GDScript, esto se utiliza para los comentarios que comienzan con ``##``. En C#, esto se utiliza para los comentarios que comienzan con ``///`` o ``/**``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/engine_type_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/engine_type_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/engine_type_color>`

El color del tipo de motor del editor de scripts (:ref:`Object<class_Object>`, :ref:`Mesh<class_Mesh>`, :ref:`Node<class_Node>`, ...).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/error_underline_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/error_underline_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/error_underline_color>`

The script editor's color for the squiggly lines shown under code producing errors.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/executing_line_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/executing_line_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/executing_line_color>`

El color del editor de scripts para el icono de la línea de ejecución del depurador (que se muestra en el margen).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/folded_code_region_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/folded_code_region_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/folded_code_region_color>`

El color de resaltado de la línea de fondo del editor de scripts para la región de código plegado.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/function_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/function_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/function_color>`

El color de llamada a función del editor de scripts.

\ **Nota:** Cuando se utiliza el resaltador de sintaxis GDScript, esto solo se usa al llamar a algunas funciones, ya que las definiciones de función y las funciones globales tienen sus propios colores :ref:`text_editor/theme/highlighting/gdscript/function_definition_color<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/function_definition_color>` y :ref:`text_editor/theme/highlighting/gdscript/global_function_color<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/global_function_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/gdscript/annotation_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/gdscript/annotation_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/annotation_color>`

El color del texto del resaltador de sintaxis GDScript para las anotaciones (p. ej., ``@export``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/gdscript/function_definition_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/gdscript/function_definition_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/function_definition_color>`

El color del texto del resaltador de sintaxis GDScript para las definiciones de función (p. ej., el ``_ready`` en ``func _ready():``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/gdscript/global_function_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/gdscript/global_function_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/global_function_color>`

El color del texto del resaltador de sintaxis GDScript para las funciones globales, como las de :ref:`@GlobalScope<class_@GlobalScope>` (p. ej., ``preload()``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/gdscript/node_path_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/gdscript/node_path_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/node_path_color>`

The GDScript syntax highlighter text color for :ref:`NodePath<class_NodePath>` literals (e.g. ``^"position:x"``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/gdscript/node_reference_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/gdscript/node_reference_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/node_reference_color>`

El color del texto del resaltador de sintaxis GDScript para los literales de referencia a nodos (p. ej. ``$"Sprite"`` y ``%"Sprite"``].

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/gdscript/string_name_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/gdscript/string_name_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/gdscript/string_name_color>`

El color del texto del resaltador de sintaxis GDScript para los literales de :ref:`StringName<class_StringName>` (p. ej. ``&"example"``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/keyword_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/keyword_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/keyword_color>`

El color de las palabras clave que no son de flujo de control del editor de scripts (utilizado para palabras clave como ``var``, ``func``, ``extends``, ...).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/line_length_guideline_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/line_length_guideline_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/line_length_guideline_color>`

El color del editor de scripts para la guía de longitud de línea. La guía de longitud de línea "dura" se dibujará con este color, mientras que la guía de longitud de línea "suave" se dibujará con la mitad de su opacidad.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/line_number_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/line_number_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/line_number_color>`

El color del editor de scripts para los números de línea. Véase también :ref:`text_editor/theme/highlighting/safe_line_number_color<class_EditorSettings_property_text_editor/theme/highlighting/safe_line_number_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/mark_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/mark_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/mark_color>`

El color de fondo del editor de scripts para las líneas con errores. Debe establecerse en un color translúcido para que pueda mostrarse sobre otros modificadores del color de la línea, como :ref:`text_editor/theme/highlighting/current_line_color<class_EditorSettings_property_text_editor/theme/highlighting/current_line_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/member_variable_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/member_variable_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/member_variable_color>`

El color del editor de scripts para las variables miembro de los objetos (p. ej., ``self.alguna_propiedad``).

\ **Nota:** Este color no se utiliza para la declaración y el acceso a variables locales.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/number_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/number_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/number_color>`

El color del editor de scripts para los números (enteros y de punto flotante).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/safe_line_number_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/safe_line_number_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/safe_line_number_color>`

El color del editor de scripts para los números de línea type-safe. Véase también :ref:`text_editor/theme/highlighting/line_number_color<class_EditorSettings_property_text_editor/theme/highlighting/line_number_color>`.

\ **Nota:** Solo se muestra si :ref:`text_editor/appearance/gutters/highlight_type_safe_lines<class_EditorSettings_property_text_editor/appearance/gutters/highlight_type_safe_lines>` es ``true``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/search_result_border_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/search_result_border_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/search_result_border_color>`

El color del editor de scripts para el borde de los resultados de búsqueda. Este borde ayuda a resaltar el resultado. Establezca la opacidad de este color en 0 para desactivar el borde.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/search_result_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/search_result_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/search_result_color>`

El color de fondo del editor de scripts para los resultados de búsqueda.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/selection_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/selection_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/selection_color>`

El color de fondo del editor de scripts para el texto seleccionado actualmente.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/string_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/string_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/string_color>`

El color del editor de scripts para strings de texto (de una o varias líneas).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/string_placeholder_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/string_placeholder_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/string_placeholder_color>`

The script editor's color for string placeholders, such as ``%s`` and ``{_}``. Refer to the :doc:`GDScript format strings documentation <../tutorials/scripting/gdscript/gdscript_format_string>` for more details.

\ **Note:** Only the default ``{_}`` placeholder patterns are highlighted for the :ref:`String.format()<class_String_method_format>` method. Custom patterns still appear as plain strings.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/symbol_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/symbol_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/symbol_color>`

El color del editor de scripts para los operadores (\ ``( ) [ ] { } + - * /``, ...).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/text_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/text_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/text_color>`

El color del editor de scripts para el texto no resaltado por ninguna regla de resaltado de sintaxis.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/text_selected_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/text_selected_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/text_selected_color>`

El color de fondo del editor de scripts para el texto. Debe establecerse en un color translúcido para que pueda mostrarse sobre otros modificadores de color de línea, como :ref:`text_editor/theme/highlighting/current_line_color<class_EditorSettings_property_text_editor/theme/highlighting/current_line_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/user_type_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/user_type_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/user_type_color>`

El color del editor de scripts para tipos definidos por el usuario (usando ``class_name``).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/warning_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/warning_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/warning_color>`

El color de fondo del editor de scripts para las líneas con advertencias. Debe establecerse en un color translúcido para que pueda mostrarse sobre otros modificadores de color de línea, como :ref:`text_editor/theme/highlighting/current_line_color<class_EditorSettings_property_text_editor/theme/highlighting/current_line_color>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/warning_underline_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/warning_underline_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/warning_underline_color>`

The script editor's color for the squiggly lines shown under code producing warnings.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_text_editor/theme/highlighting/word_highlighted_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **text_editor/theme/highlighting/word_highlighted_color** :ref:`🔗<class_EditorSettings_property_text_editor/theme/highlighting/word_highlighted_color>`

El color del editor de scripts para las palabras resaltadas al seleccionarlas. Solo es visible si :ref:`text_editor/appearance/caret/highlight_all_occurrences<class_EditorSettings_property_text_editor/appearance/caret/highlight_all_occurrences>` es ``true``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_version_control/ssh_private_key_path:

.. rst-class:: classref-property

:ref:`String<class_String>` **version_control/ssh_private_key_path** :ref:`🔗<class_EditorSettings_property_version_control/ssh_private_key_path>`

Ruta al archivo de clave SSH privada para las credenciales de integración del Control de Versiones del editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_version_control/ssh_public_key_path:

.. rst-class:: classref-property

:ref:`String<class_String>` **version_control/ssh_public_key_path** :ref:`🔗<class_EditorSettings_property_version_control/ssh_public_key_path>`

Ruta al archivo de clave SSH pública para las credenciales de integración del Control de Versiones del editor.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_property_version_control/username:

.. rst-class:: classref-property

:ref:`String<class_String>` **version_control/username** :ref:`🔗<class_EditorSettings_property_version_control/username>`

Nombre de usuario predeterminado para la integración del Control de Versiones del editor.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de métodos
------------------------------------------------

.. _class_EditorSettings_method_add_property_info:

.. rst-class:: classref-method

|void| **add_property_info**\ (\ info\: :ref:`Dictionary<class_Dictionary>`\ ) :ref:`🔗<class_EditorSettings_method_add_property_info>`

Adds a custom property info to a property. The dictionary must contain:

- ``name``: :ref:`String<class_String>` (the name of the property)

- ``type``: :ref:`int<class_int>` (see :ref:`Variant.Type<enum_@GlobalScope_Variant.Type>`)

- optionally ``hint``: :ref:`int<class_int>` (see :ref:`PropertyHint<enum_@GlobalScope_PropertyHint>`) and ``hint_string``: :ref:`String<class_String>`\ 


.. tabs::

 .. code-tab:: gdscript

    var settings = EditorInterface.get_editor_settings()
    settings.set("category/property_name", 0)

    var property_info = {
        "name": "category/property_name",
        "type": TYPE_INT,
        "hint": PROPERTY_HINT_ENUM,
        "hint_string": "one,two,three"
    }

    settings.add_property_info(property_info)

 .. code-tab:: csharp

    var settings = GetEditorInterface().GetEditorSettings();
    settings.Set("category/property_name", 0);

    var propertyInfo = new Godot.Collections.Dictionary
    {
        { "name", "category/propertyName" },
        { "type", Variant.Type.Int },
        { "hint", PropertyHint.Enum },
        { "hint_string", "one,two,three" },
    };

    settings.AddPropertyInfo(propertyInfo);



.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_add_shortcut:

.. rst-class:: classref-method

|void| **add_shortcut**\ (\ path\: :ref:`String<class_String>`, shortcut\: :ref:`Shortcut<class_Shortcut>`\ ) :ref:`🔗<class_EditorSettings_method_add_shortcut>`

Adds a ``shortcut`` whose path is specified by ``path``.

The ``path`` determines how the shortcut is organized and displayed in the editor's shortcut settings. The path format affects the display as follows:

- ``"name"`` (no slash): Creates a category named ``name`` with the shortcut displayed as ``name``.

- ``"category/name"`` (single slash): Displays as ``name`` in the ``category`` section.

- ``"category/name/extra"`` (multiple slashes): Extra path components are ignored, so this behaves the same as ``"category/name"``.

\ **Note:** Shortcuts are only saved to the editor settings if they differ from their original/default state. This means empty shortcuts that were originally empty will not persist between editor sessions and must be re-added. If a shortcut with the same ``path`` already exists, this method will update it with the new ``shortcut`` instead of creating a duplicate.

::

    # Add a custom shortcut for a plugin action.
    var my_shortcut = Shortcut.new()
    var input_event = InputEventKey.new()
    input_event.keycode = KEY_F5
    input_event.ctrl_pressed = true
    my_shortcut.events.append(input_event)

    # This will appear under the "My Plugin" category as "Reload Data".
    EditorInterface.get_editor_settings().add_shortcut("my_plugin/reload_data", my_shortcut)

    # This will appear under the "Test Action" category as "Test Action".
    EditorInterface.get_editor_settings().add_shortcut("test_action", my_shortcut)

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_check_changed_settings_in_group:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **check_changed_settings_in_group**\ (\ setting_prefix\: :ref:`String<class_String>`\ ) |const| :ref:`🔗<class_EditorSettings_method_check_changed_settings_in_group>`

Comprueba si existe algún ajuste con el prefijo ``setting_prefix`` en el conjunto de ajustes modificados. Véase también :ref:`get_changed_settings()<class_EditorSettings_method_get_changed_settings>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_erase:

.. rst-class:: classref-method

|void| **erase**\ (\ property\: :ref:`String<class_String>`\ ) :ref:`🔗<class_EditorSettings_method_erase>`

Borra el ajuste cuyo nombre se especifica en ``property``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_get_changed_settings:

.. rst-class:: classref-method

:ref:`PackedStringArray<class_PackedStringArray>` **get_changed_settings**\ (\ ) |const| :ref:`🔗<class_EditorSettings_method_get_changed_settings>`

Obtiene un array de los ajustes que se han modificado desde el último guardado. Ten en cuenta que internamente ``changed_settings`` se borra después de un guardado exitoso, por lo que generalmente el lugar más apropiado para usar este método es al procesar :ref:`NOTIFICATION_EDITOR_SETTINGS_CHANGED<class_EditorSettings_constant_NOTIFICATION_EDITOR_SETTINGS_CHANGED>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_get_favorites:

.. rst-class:: classref-method

:ref:`PackedStringArray<class_PackedStringArray>` **get_favorites**\ (\ ) |const| :ref:`🔗<class_EditorSettings_method_get_favorites>`

Devuelve la lista de archivos y directorios favoritos para este proyecto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_get_project_metadata:

.. rst-class:: classref-method

:ref:`Variant<class_Variant>` **get_project_metadata**\ (\ section\: :ref:`String<class_String>`, key\: :ref:`String<class_String>`, default\: :ref:`Variant<class_Variant>` = null\ ) |const| :ref:`🔗<class_EditorSettings_method_get_project_metadata>`

Devuelve los metadatos específicos del proyecto para la ``section`` y la ``key`` especificadas. Si los metadatos no existen, se devolverá ``default`` en su lugar. Véase también :ref:`set_project_metadata()<class_EditorSettings_method_set_project_metadata>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_get_recent_dirs:

.. rst-class:: classref-method

:ref:`PackedStringArray<class_PackedStringArray>` **get_recent_dirs**\ (\ ) |const| :ref:`🔗<class_EditorSettings_method_get_recent_dirs>`

Devuelve la lista de carpetas visitadas recientemente en el diálogo de archivos de este proyecto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_get_setting:

.. rst-class:: classref-method

:ref:`Variant<class_Variant>` **get_setting**\ (\ name\: :ref:`String<class_String>`\ ) |const| :ref:`🔗<class_EditorSettings_method_get_setting>`

Devuelve el valor del ajuste especificado por ``name``. Esto es equivalente a usar :ref:`Object.get()<class_Object_method_get>` en la instancia EditorSettings.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_get_shortcut:

.. rst-class:: classref-method

:ref:`Shortcut<class_Shortcut>` **get_shortcut**\ (\ path\: :ref:`String<class_String>`\ ) |const| :ref:`🔗<class_EditorSettings_method_get_shortcut>`

Returns the shortcut specified by ``path``. Tries to find a built-in action if no shortcut with the provided path is found in the shortcut list. If found, adds it to the list and returns it, otherwise returns ``null``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_get_shortcut_list:

.. rst-class:: classref-method

:ref:`PackedStringArray<class_PackedStringArray>` **get_shortcut_list**\ (\ ) :ref:`🔗<class_EditorSettings_method_get_shortcut_list>`

Returns the list of stored shortcut paths.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_has_setting:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **has_setting**\ (\ name\: :ref:`String<class_String>`\ ) |const| :ref:`🔗<class_EditorSettings_method_has_setting>`

Devuelve ``true`` si el ajuste especificado por ``name`` existe, ``false`` en caso contrario.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_has_shortcut:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **has_shortcut**\ (\ path\: :ref:`String<class_String>`\ ) |const| :ref:`🔗<class_EditorSettings_method_has_shortcut>`

Returns ``true`` if the shortcut specified by ``path`` exists, ``false`` otherwise.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_is_shortcut:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **is_shortcut**\ (\ path\: :ref:`String<class_String>`, event\: :ref:`InputEvent<class_InputEvent>`\ ) |const| :ref:`🔗<class_EditorSettings_method_is_shortcut>`

Devuelve ``true`` si el atajo especificado por ``path`` coincide con el evento especificado por ``event``, o ``false`` en caso contrario.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_mark_setting_changed:

.. rst-class:: classref-method

|void| **mark_setting_changed**\ (\ setting\: :ref:`String<class_String>`\ ) :ref:`🔗<class_EditorSettings_method_mark_setting_changed>`

Marca el ajuste del editor pasado como modificado, véase :ref:`get_changed_settings()<class_EditorSettings_method_get_changed_settings>`. Solo se aceptarán los ajustes que existan (véase :ref:`has_setting()<class_EditorSettings_method_has_setting>`).

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_remove_shortcut:

.. rst-class:: classref-method

|void| **remove_shortcut**\ (\ path\: :ref:`String<class_String>`\ ) :ref:`🔗<class_EditorSettings_method_remove_shortcut>`

Elimina el atajo especificado por ``path``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_set_builtin_action_override:

.. rst-class:: classref-method

|void| **set_builtin_action_override**\ (\ name\: :ref:`String<class_String>`, actions_list\: :ref:`Array<class_Array>`\[:ref:`InputEvent<class_InputEvent>`\]\ ) :ref:`🔗<class_EditorSettings_method_set_builtin_action_override>`

Reemplaza la acción del editor incorporada ``name`` con las acciones de entrada definidas en ``actions_list``.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_set_favorites:

.. rst-class:: classref-method

|void| **set_favorites**\ (\ dirs\: :ref:`PackedStringArray<class_PackedStringArray>`\ ) :ref:`🔗<class_EditorSettings_method_set_favorites>`

Establece la lista de archivos y directorios favoritos para este proyecto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_set_initial_value:

.. rst-class:: classref-method

|void| **set_initial_value**\ (\ name\: :ref:`StringName<class_StringName>`, value\: :ref:`Variant<class_Variant>`, update_current\: :ref:`bool<class_bool>`\ ) :ref:`🔗<class_EditorSettings_method_set_initial_value>`

Sets the initial value of the setting specified by ``name`` to ``value``. This is used to provide a value for the Revert button in the Editor Settings. If ``update_current`` is ``true``, the setting is reset to ``value`` as well.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_set_project_metadata:

.. rst-class:: classref-method

|void| **set_project_metadata**\ (\ section\: :ref:`String<class_String>`, key\: :ref:`String<class_String>`, data\: :ref:`Variant<class_Variant>`\ ) :ref:`🔗<class_EditorSettings_method_set_project_metadata>`

Establece metadatos específicos del proyecto con ``section``, ``key`` y ``data`` especificados. Estos metadatos se almacenan fuera de la carpeta del proyecto y, por lo tanto, no se incluirán en el control de versiones. Véase también :ref:`get_project_metadata()<class_EditorSettings_method_get_project_metadata>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_set_recent_dirs:

.. rst-class:: classref-method

|void| **set_recent_dirs**\ (\ dirs\: :ref:`PackedStringArray<class_PackedStringArray>`\ ) :ref:`🔗<class_EditorSettings_method_set_recent_dirs>`

Establece la lista de carpetas visitadas recientemente en el diálogo de archivos de este proyecto.

.. rst-class:: classref-item-separator

----

.. _class_EditorSettings_method_set_setting:

.. rst-class:: classref-method

|void| **set_setting**\ (\ name\: :ref:`String<class_String>`, value\: :ref:`Variant<class_Variant>`\ ) :ref:`🔗<class_EditorSettings_method_set_setting>`

Establece el ``value`` del ajuste especificado por ``name``. Esto es equivalente a usar :ref:`Object.set()<class_Object_method_set>` en la instancia EditorSettings.

.. |virtual| replace:: :abbr:`virtual (Normalmente, este método debería ser sobreescrito por el usuario para que tenga algún efecto.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Este método no tiene efectos secundarios. No modifica ninguna de las variables miembro de la instancia.)`
.. |vararg| replace:: :abbr:`vararg (Este método permite agregar cualquier número de argumentos después de los descritos aquí.)`
.. |constructor| replace:: :abbr:`constructor (Este método se utiliza para construir un tipo.)`
.. |static| replace:: :abbr:`static (Este método no necesita una instancia para ser llamado, por lo que puede llamarse directamente utilizando el nombre de la clase.)`
.. |operator| replace:: :abbr:`operator (Este método describe un operador válido para usar con este tipo como operando izquierdo.)`
.. |bitfield| replace:: :abbr:`BitField (Este valor es un entero compuesto como una máscara de bits de las siguientes banderas.)`
.. |void| replace:: :abbr:`void (Sin valor de retorno.)`
