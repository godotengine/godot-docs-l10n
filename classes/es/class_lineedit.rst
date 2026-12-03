:github_url: hide

.. meta::
	:keywords: text, input

.. _class_LineEdit:

LineEdit
========

**Hereda:** :ref:`Control<class_Control>` **<** :ref:`CanvasItem<class_CanvasItem>` **<** :ref:`Node<class_Node>` **<** :ref:`Object<class_Object>`

Un campo de entrada para texto de una sola línea.

.. rst-class:: classref-introduction-group

Descripción
----------------------

**LineEdit** proporciona un campo de entrada para editar una sola línea de texto.

- Cuando el control **LineEdit** recibe el foco mediante las teclas de flecha del teclado, solo recibe el foco, pero no entra en el modo de edición.

- Para entrar en el modo de edición, haz clic en el control con el ratón. Consulta también :ref:`keep_editing_on_text_submit<class_LineEdit_property_keep_editing_on_text_submit>`.

- Para salir del modo de edición, pulsa las acciones ``ui_text_submit`` o ``ui_cancel`` (por defecto :kbd:`Escape`).

- Consulta :ref:`edit()<class_LineEdit_method_edit>`, :ref:`unedit()<class_LineEdit_method_unedit>`, :ref:`is_editing()<class_LineEdit_method_is_editing>` y :ref:`editing_toggled<class_LineEdit_signal_editing_toggled>` para obtener más información.

Al introducir texto, es posible insertar caracteres especiales utilizando códigos Alt de Unicode, OEM o Windows:

- Para introducir puntos de código Unicode, mantén pulsada la tecla :kbd:`Alt` y escribe el punto de código en el teclado numérico. Por ejemplo, para introducir el carácter ``á`` (U+00E1), mantén pulsada la tecla :kbd:`Alt` y escribe :kbd:`+E1` en el teclado numérico (se pueden omitir los ceros iniciales).

- Para introducir puntos de código OEM, mantén pulsada la tecla :kbd:`Alt` y escribe el código en el teclado numérico. Por ejemplo, para introducir el carácter ``á`` (OEM 160), mantén pulsada la tecla :kbd:`Alt` y escribe ``160`` en el teclado numérico.

- Para introducir puntos de código de Windows, mantén pulsada la tecla :kbd:`Alt` y escribe el código en el teclado numérico. Por ejemplo, para introducir el carácter ``á`` (Windows 0225), mantén pulsada la tecla :kbd:`Alt` y escribe :kbd:`0`, :kbd:`2`, :kbd:`2` y :kbd:`5` en el teclado numérico. En este caso, el cero inicial **no** debe omitirse, ya que permite distinguir los puntos de código de Windows de los puntos de código OEM.

\ **Importante:**\ 

- Al dar el foco a **LineEdit** mediante ``ui_focus_next`` (por defecto, :kbd:`Tab`), ``ui_focus_prev`` (por defecto, :kbd:`Shift + Tab`) o :ref:`Control.grab_focus()<class_Control_method_grab_focus>`, también se entra en modo de edición (por compatibilidad).

\ **LineEdit** incluye muchos atajos integrados que siempre están disponibles (:kbd:`Ctrl` equivale aquí a :kbd:`Cmd` en macOS):

- :kbd:`Ctrl + C`: Copiar

- :kbd:`Ctrl + X`: Cortar

- :kbd:`Ctrl + V` o :kbd:`Ctrl + Y`: Pegar

- :kbd:`Ctrl + Z`: Deshacer

- :kbd:`Ctrl + ~`: Invertir la dirección de entrada

- :kbd:`Ctrl + Shift + Z`: Rehacer

- :kbd:`Ctrl + U`: Borrar el texto desde la posición del cursor hasta el principio de la línea

- :kbd:`Ctrl + K`: Borrar el texto desde la posición del cursor hasta el final de la línea

- :kbd:`Ctrl + A`: Seleccionar todo el texto

- :kbd:`Flecha arriba`/:kbd:`Flecha abajo`: Mover el cursor al principio o al final de la línea

En macOS, hay algunos atajos de teclado adicionales:

- :kbd:`Cmd + F`, igual que :kbd:`Flecha derecha`: mover el cursor un carácter a la derecha

- :kbd:`Cmd + B`, igual que :kbd:`Flecha izquierda`: mover el cursor un carácter a la izquierda

- :kbd:`Cmd + P`, igual que :kbd:`Flecha arriba`: mover el cursor a la línea anterior

- :kbd:`Cmd + N`, igual que :kbd:`Flecha abajo`: mover el cursor a la línea siguiente

- :kbd:`Cmd + D`, igual que :kbd:`Suprimir`: borrar el carácter situado a la derecha del cursor

- :kbd:`Cmd + H`, igual que :kbd:`Retroceso`: borrar el carácter situado a la izquierda del cursor

- :kbd:`Cmd + A`, igual que :kbd:`Inicio`: mover el cursor al principio de la línea

- :kbd:`Cmd + E`, igual que :kbd:`Fin`: mover el cursor al final de la línea

- :kbd:`Cmd + Flecha izquierda`, igual que :kbd:`Inicio`: mover el cursor al principio de la línea

- :kbd:`Cmd + Flecha derecha`, igual que :kbd:`Fin`: mover el cursor al final de la línea

\ **Nota:** Los atajos de movimiento del cursor indicados anteriormente no se ven afectados por :ref:`shortcut_keys_enabled<class_LineEdit_property_shortcut_keys_enabled>`.

.. classref_note::

    Los números de columna empiezan en *cero*, al igual que los índices de los elementos de un array. Por ejemplo, si :ref:`caret_column<class_LineEdit_property_caret_column>` vale ``0``, significa que el cursor está en la primera columna (es decir, antes del primer carácter).

.. rst-class:: classref-reftable-group

Propiedades
----------------------

.. table::
   :widths: auto

   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`HorizontalAlignment<enum_@GlobalScope_HorizontalAlignment>` | :ref:`alignment<class_LineEdit_property_alignment>`                                                                         | ``0``                                                                               |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`backspace_deletes_composite_character_enabled<class_LineEdit_property_backspace_deletes_composite_character_enabled>` | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`caret_blink<class_LineEdit_property_caret_blink>`                                                                     | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                                         | :ref:`caret_blink_interval<class_LineEdit_property_caret_blink_interval>`                                                   | ``0.65``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                                             | :ref:`caret_column<class_LineEdit_property_caret_column>`                                                                   | ``0``                                                                               |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`caret_force_displayed<class_LineEdit_property_caret_force_displayed>`                                                 | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`caret_mid_grapheme<class_LineEdit_property_caret_mid_grapheme>`                                                       | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`clear_button_enabled<class_LineEdit_property_clear_button_enabled>`                                                   | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`context_menu_enabled<class_LineEdit_property_context_menu_enabled>`                                                   | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`deselect_on_focus_loss_enabled<class_LineEdit_property_deselect_on_focus_loss_enabled>`                               | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`drag_and_drop_selection_enabled<class_LineEdit_property_drag_and_drop_selection_enabled>`                             | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`draw_control_chars<class_LineEdit_property_draw_control_chars>`                                                       | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`editable<class_LineEdit_property_editable>`                                                                           | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`emoji_menu_enabled<class_LineEdit_property_emoji_menu_enabled>`                                                       | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`expand_to_text_length<class_LineEdit_property_expand_to_text_length>`                                                 | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`flat<class_LineEdit_property_flat>`                                                                                   | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`FocusMode<enum_Control_FocusMode>`                          | focus_mode                                                                                                                  | ``2`` (overrides :ref:`Control<class_Control_property_focus_mode>`)                 |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`ExpandMode<enum_LineEdit_ExpandMode>`                       | :ref:`icon_expand_mode<class_LineEdit_property_icon_expand_mode>`                                                           | ``0``                                                                               |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`keep_editing_on_text_submit<class_LineEdit_property_keep_editing_on_text_submit>`                                     | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                                       | :ref:`language<class_LineEdit_property_language>`                                                                           | ``""``                                                                              |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                                             | :ref:`max_length<class_LineEdit_property_max_length>`                                                                       | ``0``                                                                               |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`middle_mouse_paste_enabled<class_LineEdit_property_middle_mouse_paste_enabled>`                                       | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`CursorShape<enum_Control_CursorShape>`                      | mouse_default_cursor_shape                                                                                                  | ``1`` (overrides :ref:`Control<class_Control_property_mouse_default_cursor_shape>`) |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                                       | :ref:`placeholder_text<class_LineEdit_property_placeholder_text>`                                                           | ``""``                                                                              |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`Texture2D<class_Texture2D>`                                 | :ref:`right_icon<class_LineEdit_property_right_icon>`                                                                       |                                                                                     |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`                                         | :ref:`right_icon_scale<class_LineEdit_property_right_icon_scale>`                                                           | ``1.0``                                                                             |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`secret<class_LineEdit_property_secret>`                                                                               | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                                       | :ref:`secret_character<class_LineEdit_property_secret_character>`                                                           | ``"•"``                                                                             |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`select_all_on_focus<class_LineEdit_property_select_all_on_focus>`                                                     | ``false``                                                                           |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`selecting_enabled<class_LineEdit_property_selecting_enabled>`                                                         | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`shortcut_keys_enabled<class_LineEdit_property_shortcut_keys_enabled>`                                                 | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`StructuredTextParser<enum_TextServer_StructuredTextParser>` | :ref:`structured_text_bidi_override<class_LineEdit_property_structured_text_bidi_override>`                                 | ``0``                                                                               |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`Array<class_Array>`                                         | :ref:`structured_text_bidi_override_options<class_LineEdit_property_structured_text_bidi_override_options>`                 | ``[]``                                                                              |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`                                       | :ref:`text<class_LineEdit_property_text>`                                                                                   | ``""``                                                                              |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`TextDirection<enum_Control_TextDirection>`                  | :ref:`text_direction<class_LineEdit_property_text_direction>`                                                               | ``0``                                                                               |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`virtual_keyboard_enabled<class_LineEdit_property_virtual_keyboard_enabled>`                                           | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`                                           | :ref:`virtual_keyboard_show_on_focus<class_LineEdit_property_virtual_keyboard_show_on_focus>`                               | ``true``                                                                            |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
   | :ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>`     | :ref:`virtual_keyboard_type<class_LineEdit_property_virtual_keyboard_type>`                                                 | ``0``                                                                               |
   +-------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+

.. rst-class:: classref-reftable-group

Métodos
--------------

.. table::
   :widths: auto

   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`apply_ime<class_LineEdit_method_apply_ime>`\ (\ )                                                                                                     |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`cancel_ime<class_LineEdit_method_cancel_ime>`\ (\ )                                                                                                   |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`clear<class_LineEdit_method_clear>`\ (\ )                                                                                                             |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`delete_char_at_caret<class_LineEdit_method_delete_char_at_caret>`\ (\ )                                                                               |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`delete_text<class_LineEdit_method_delete_text>`\ (\ from_column\: :ref:`int<class_int>`, to_column\: :ref:`int<class_int>`\ )                         |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`deselect<class_LineEdit_method_deselect>`\ (\ )                                                                                                       |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`edit<class_LineEdit_method_edit>`\ (\ hide_focus\: :ref:`bool<class_bool>` = false\ )                                                                 |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`PopupMenu<class_PopupMenu>` | :ref:`get_menu<class_LineEdit_method_get_menu>`\ (\ ) |const|                                                                                               |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`             | :ref:`get_next_composite_character_column<class_LineEdit_method_get_next_composite_character_column>`\ (\ column\: :ref:`int<class_int>`\ ) |const|         |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`             | :ref:`get_previous_composite_character_column<class_LineEdit_method_get_previous_composite_character_column>`\ (\ column\: :ref:`int<class_int>`\ ) |const| |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`float<class_float>`         | :ref:`get_scroll_offset<class_LineEdit_method_get_scroll_offset>`\ (\ ) |const|                                                                             |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`String<class_String>`       | :ref:`get_selected_text<class_LineEdit_method_get_selected_text>`\ (\ )                                                                                     |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`             | :ref:`get_selection_from_column<class_LineEdit_method_get_selection_from_column>`\ (\ ) |const|                                                             |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`             | :ref:`get_selection_to_column<class_LineEdit_method_get_selection_to_column>`\ (\ ) |const|                                                                 |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`           | :ref:`has_ime_text<class_LineEdit_method_has_ime_text>`\ (\ ) |const|                                                                                       |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`           | :ref:`has_redo<class_LineEdit_method_has_redo>`\ (\ ) |const|                                                                                               |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`           | :ref:`has_selection<class_LineEdit_method_has_selection>`\ (\ ) |const|                                                                                     |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`           | :ref:`has_undo<class_LineEdit_method_has_undo>`\ (\ ) |const|                                                                                               |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`insert_text_at_caret<class_LineEdit_method_insert_text_at_caret>`\ (\ text\: :ref:`String<class_String>`\ )                                           |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`           | :ref:`is_editing<class_LineEdit_method_is_editing>`\ (\ ) |const|                                                                                           |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>`           | :ref:`is_menu_visible<class_LineEdit_method_is_menu_visible>`\ (\ ) |const|                                                                                 |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`menu_option<class_LineEdit_method_menu_option>`\ (\ option\: :ref:`int<class_int>`\ )                                                                 |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`select<class_LineEdit_method_select>`\ (\ from\: :ref:`int<class_int>` = 0, to\: :ref:`int<class_int>` = -1\ )                                        |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`select_all<class_LineEdit_method_select_all>`\ (\ )                                                                                                   |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                            | :ref:`unedit<class_LineEdit_method_unedit>`\ (\ )                                                                                                           |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-reftable-group

Propiedades del tema
----------------------------------------

.. table::
   :widths: auto

   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`caret_color<class_LineEdit_theme_color_caret_color>`                               | ``Color(0.95, 0.95, 0.95, 1)``      |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`clear_button_color<class_LineEdit_theme_color_clear_button_color>`                 | ``Color(0.875, 0.875, 0.875, 1)``   |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`clear_button_color_pressed<class_LineEdit_theme_color_clear_button_color_pressed>` | ``Color(1, 1, 1, 1)``               |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`font_color<class_LineEdit_theme_color_font_color>`                                 | ``Color(0.875, 0.875, 0.875, 1)``   |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`font_outline_color<class_LineEdit_theme_color_font_outline_color>`                 | ``Color(0, 0, 0, 1)``               |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`font_placeholder_color<class_LineEdit_theme_color_font_placeholder_color>`         | ``Color(0.875, 0.875, 0.875, 0.6)`` |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`font_selected_color<class_LineEdit_theme_color_font_selected_color>`               | ``Color(1, 1, 1, 1)``               |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`font_uneditable_color<class_LineEdit_theme_color_font_uneditable_color>`           | ``Color(0.875, 0.875, 0.875, 0.5)`` |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Color<class_Color>`             | :ref:`selection_color<class_LineEdit_theme_color_selection_color>`                       | ``Color(0.5, 0.5, 0.5, 1)``         |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`int<class_int>`                 | :ref:`caret_width<class_LineEdit_theme_constant_caret_width>`                            | ``1``                               |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`int<class_int>`                 | :ref:`minimum_character_width<class_LineEdit_theme_constant_minimum_character_width>`    | ``4``                               |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`int<class_int>`                 | :ref:`outline_size<class_LineEdit_theme_constant_outline_size>`                          | ``0``                               |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Font<class_Font>`               | :ref:`font<class_LineEdit_theme_font_font>`                                              |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`int<class_int>`                 | :ref:`font_size<class_LineEdit_theme_font_size_font_size>`                               |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`Texture2D<class_Texture2D>`     | :ref:`clear<class_LineEdit_theme_icon_clear>`                                            |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`AudioStream<class_AudioStream>` | :ref:`caret_move_rejected_sound<class_LineEdit_theme_sound_caret_move_rejected_sound>`   |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`AudioStream<class_AudioStream>` | :ref:`caret_moved_sound<class_LineEdit_theme_sound_caret_moved_sound>`                   |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`AudioStream<class_AudioStream>` | :ref:`focus_sound<class_LineEdit_theme_sound_focus_sound>`                               |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`AudioStream<class_AudioStream>` | :ref:`text_change_rejected_sound<class_LineEdit_theme_sound_text_change_rejected_sound>` |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`AudioStream<class_AudioStream>` | :ref:`text_changed_sound<class_LineEdit_theme_sound_text_changed_sound>`                 |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`AudioStream<class_AudioStream>` | :ref:`text_submitted_sound<class_LineEdit_theme_sound_text_submitted_sound>`             |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`StyleBox<class_StyleBox>`       | :ref:`focus<class_LineEdit_theme_style_focus>`                                           |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`StyleBox<class_StyleBox>`       | :ref:`normal<class_LineEdit_theme_style_normal>`                                         |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+
   | :ref:`StyleBox<class_StyleBox>`       | :ref:`read_only<class_LineEdit_theme_style_read_only>`                                   |                                     |
   +---------------------------------------+------------------------------------------------------------------------------------------+-------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Señales
--------------

.. _class_LineEdit_signal_editing_toggled:

.. rst-class:: classref-signal

**editing_toggled**\ (\ toggled_on\: :ref:`bool<class_bool>`\ ) :ref:`🔗<class_LineEdit_signal_editing_toggled>`

Emitida cuando **LineEdit** cambia dentro o fuera del modo de edición.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_signal_text_change_rejected:

.. rst-class:: classref-signal

**text_change_rejected**\ (\ rejected_substring\: :ref:`String<class_String>`\ ) :ref:`🔗<class_LineEdit_signal_text_change_rejected>`

Emitida cuando se añade texto que supera el :ref:`max_length<class_LineEdit_property_max_length>`. El texto añadido se trunca para ajustarse a :ref:`max_length<class_LineEdit_property_max_length>`, y la parte que no cabe se pasa como argumento ``rejected_substring``.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_signal_text_changed:

.. rst-class:: classref-signal

**text_changed**\ (\ new_text\: :ref:`String<class_String>`\ ) :ref:`🔗<class_LineEdit_signal_text_changed>`

Emitida cuando el texto cambia.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_signal_text_submitted:

.. rst-class:: classref-signal

**text_submitted**\ (\ new_text\: :ref:`String<class_String>`\ ) :ref:`🔗<class_LineEdit_signal_text_submitted>`

Emitida cuando el usuario pulsa la acción ``ui_text_submit`` (por defecto: :kbd:`Enter` o :kbd:`Kp Enter`) mientras el **LineEdit** tiene el foco.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Enumeraciones
--------------------------

.. _enum_LineEdit_MenuItems:

.. rst-class:: classref-enumeration

enum **MenuItems**: :ref:`🔗<enum_LineEdit_MenuItems>`

.. _class_LineEdit_constant_MENU_CUT:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_CUT** = ``0``

Corta (copia y borra) el texto seleccionado.

.. _class_LineEdit_constant_MENU_COPY:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_COPY** = ``1``

Copia el texto seleccionado.

.. _class_LineEdit_constant_MENU_PASTE:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_PASTE** = ``2``

Pega el texto del portapapeles sobre el texto seleccionado (o en la posición del cursor).

Los caracteres de escape no imprimibles se eliminan automáticamente del portapapeles del sistema operativo a través del :ref:`String.strip_escapes()<class_String_method_strip_escapes>`.

.. _class_LineEdit_constant_MENU_CLEAR:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_CLEAR** = ``3``

Borra todo el texto **LineEdit**.

.. _class_LineEdit_constant_MENU_SELECT_ALL:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_SELECT_ALL** = ``4``

Selecciona todo el texto **LineEdit**.

.. _class_LineEdit_constant_MENU_UNDO:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_UNDO** = ``5``

Deshace la acción anterior.

.. _class_LineEdit_constant_MENU_REDO:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_REDO** = ``6``

Invierte la última acción de deshacer.

.. _class_LineEdit_constant_MENU_SUBMENU_TEXT_DIR:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_SUBMENU_TEXT_DIR** = ``7``

ID del submenú "Dirección de escritura del texto".

.. _class_LineEdit_constant_MENU_DIR_INHERITED:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_DIR_INHERITED** = ``8``

Establece la dirección del texto como heredada.

.. _class_LineEdit_constant_MENU_DIR_AUTO:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_DIR_AUTO** = ``9``

Establece la dirección del texto en automática.

.. _class_LineEdit_constant_MENU_DIR_LTR:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_DIR_LTR** = ``10``

Establece la dirección del texto de izquierda a derecha.

.. _class_LineEdit_constant_MENU_DIR_RTL:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_DIR_RTL** = ``11``

Establece la dirección del texto de derecha a izquierda.

.. _class_LineEdit_constant_MENU_DISPLAY_UCC:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_DISPLAY_UCC** = ``12``

Alterna la visualización de los caracteres de control.

.. _class_LineEdit_constant_MENU_SUBMENU_INSERT_UCC:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_SUBMENU_INSERT_UCC** = ``13``

ID del submenú "Insertar carácter de control".

.. _class_LineEdit_constant_MENU_INSERT_LRM:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_LRM** = ``14``

Inserta el carácter de marca de izquierda a derecha (LRM).

.. _class_LineEdit_constant_MENU_INSERT_RLM:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_RLM** = ``15``

Inserta el carácter de marca de derecha a izquierda (RLM).

.. _class_LineEdit_constant_MENU_INSERT_LRE:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_LRE** = ``16``

Inserta el carácter de inicio de incrustación de izquierda a derecha (LRE).

.. _class_LineEdit_constant_MENU_INSERT_RLE:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_RLE** = ``17``

Inserta el carácter de inicio de incrustación de derecha a izquierda (RLE).

.. _class_LineEdit_constant_MENU_INSERT_LRO:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_LRO** = ``18``

Inserta el carácter de inicio de sobrescritura de izquierda a derecha (LRO).

.. _class_LineEdit_constant_MENU_INSERT_RLO:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_RLO** = ``19``

Inserta el carácter de inicio de sobrescritura de derecha a izquierda (RLO).

.. _class_LineEdit_constant_MENU_INSERT_PDF:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_PDF** = ``20``

Inserta el carácter de formato de dirección emergente (PDF).

.. _class_LineEdit_constant_MENU_INSERT_ALM:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_ALM** = ``21``

Inserta el carácter de marca de letra árabe (ALM).

.. _class_LineEdit_constant_MENU_INSERT_LRI:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_LRI** = ``22``

Inserta el carácter de aislamiento de izquierda a derecha (LRI).

.. _class_LineEdit_constant_MENU_INSERT_RLI:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_RLI** = ``23``

Inserta el carácter de aislamiento de derecha a izquierda (RLI).

.. _class_LineEdit_constant_MENU_INSERT_FSI:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_FSI** = ``24``

Inserta el primer carácter de aislamiento fuerte (FSI).

.. _class_LineEdit_constant_MENU_INSERT_PDI:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_PDI** = ``25``

Inserta el carácter de aislamiento de dirección emergente (PDI).

.. _class_LineEdit_constant_MENU_INSERT_ZWJ:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_ZWJ** = ``26``

Inserta el carácter de unión de ancho cero (ZWJ).

.. _class_LineEdit_constant_MENU_INSERT_ZWNJ:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_ZWNJ** = ``27``

Inserta el carácter de no unión de ancho cero (ZWNJ).

.. _class_LineEdit_constant_MENU_INSERT_WJ:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_WJ** = ``28``

Inserta el carácter de unión de palabras (WJ).

.. _class_LineEdit_constant_MENU_INSERT_SHY:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_INSERT_SHY** = ``29``

Inserta el carácter de guion suave (SHY).

.. _class_LineEdit_constant_MENU_EMOJI_AND_SYMBOL:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_EMOJI_AND_SYMBOL** = ``30``

Abre el selector de emojis y símbolos del sistema.

.. _class_LineEdit_constant_MENU_MAX:

.. rst-class:: classref-enumeration-constant

:ref:`MenuItems<enum_LineEdit_MenuItems>` **MENU_MAX** = ``31``

Representa el tamaño del enum :ref:`MenuItems<enum_LineEdit_MenuItems>`.

.. rst-class:: classref-item-separator

----

.. _enum_LineEdit_VirtualKeyboardType:

.. rst-class:: classref-enumeration

enum **VirtualKeyboardType**: :ref:`🔗<enum_LineEdit_VirtualKeyboardType>`

.. _class_LineEdit_constant_KEYBOARD_TYPE_DEFAULT:

.. rst-class:: classref-enumeration-constant

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **KEYBOARD_TYPE_DEFAULT** = ``0``

Teclado virtual de texto por defecto.

.. _class_LineEdit_constant_KEYBOARD_TYPE_MULTILINE:

.. rst-class:: classref-enumeration-constant

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **KEYBOARD_TYPE_MULTILINE** = ``1``

Teclado virtual multilínea.

.. _class_LineEdit_constant_KEYBOARD_TYPE_NUMBER:

.. rst-class:: classref-enumeration-constant

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **KEYBOARD_TYPE_NUMBER** = ``2``

Teclado numérico virtual, útil para ingresar pines.

.. _class_LineEdit_constant_KEYBOARD_TYPE_NUMBER_DECIMAL:

.. rst-class:: classref-enumeration-constant

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **KEYBOARD_TYPE_NUMBER_DECIMAL** = ``3``

Teclado numérico virtual, útil para introducir números fraccionarios.

.. _class_LineEdit_constant_KEYBOARD_TYPE_PHONE:

.. rst-class:: classref-enumeration-constant

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **KEYBOARD_TYPE_PHONE** = ``4``

Teclado numérico de teléfono virtual.

.. _class_LineEdit_constant_KEYBOARD_TYPE_EMAIL_ADDRESS:

.. rst-class:: classref-enumeration-constant

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **KEYBOARD_TYPE_EMAIL_ADDRESS** = ``5``

Teclado virtual con teclas adicionales para ayudar a escribir direcciones de correo electrónico.

.. _class_LineEdit_constant_KEYBOARD_TYPE_PASSWORD:

.. rst-class:: classref-enumeration-constant

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **KEYBOARD_TYPE_PASSWORD** = ``6``

Teclado virtual para introducir una contraseña. En la mayoría de las plataformas, esto debería desactivar el autocompletado y la autocapitalización.

\ **Nota:** Esto no es compatible en la Web. En su lugar, se comporta de forma idéntica a :ref:`KEYBOARD_TYPE_DEFAULT<class_LineEdit_constant_KEYBOARD_TYPE_DEFAULT>`.

.. _class_LineEdit_constant_KEYBOARD_TYPE_URL:

.. rst-class:: classref-enumeration-constant

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **KEYBOARD_TYPE_URL** = ``7``

Teclado virtual con teclas adicionales para ayudar a escribir URLs.

.. rst-class:: classref-item-separator

----

.. _enum_LineEdit_ExpandMode:

.. rst-class:: classref-enumeration

enum **ExpandMode**: :ref:`🔗<enum_LineEdit_ExpandMode>`

.. _class_LineEdit_constant_EXPAND_MODE_ORIGINAL_SIZE:

.. rst-class:: classref-enumeration-constant

:ref:`ExpandMode<enum_LineEdit_ExpandMode>` **EXPAND_MODE_ORIGINAL_SIZE** = ``0``

Usa el tamaño original para el icono derecho.

.. _class_LineEdit_constant_EXPAND_MODE_FIT_TO_TEXT:

.. rst-class:: classref-enumeration-constant

:ref:`ExpandMode<enum_LineEdit_ExpandMode>` **EXPAND_MODE_FIT_TO_TEXT** = ``1``

Escala el tamaño del icono derecho para que coincida con el tamaño del texto.

.. _class_LineEdit_constant_EXPAND_MODE_FIT_TO_LINE_EDIT:

.. rst-class:: classref-enumeration-constant

:ref:`ExpandMode<enum_LineEdit_ExpandMode>` **EXPAND_MODE_FIT_TO_LINE_EDIT** = ``2``

Escala el icono derecho para que se ajuste al LineEdit.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de propiedades
--------------------------------------------------------

.. _class_LineEdit_property_alignment:

.. rst-class:: classref-property

:ref:`HorizontalAlignment<enum_@GlobalScope_HorizontalAlignment>` **alignment** = ``0`` :ref:`🔗<class_LineEdit_property_alignment>`

.. rst-class:: classref-property-setget

- |void| **set_horizontal_alignment**\ (\ value\: :ref:`HorizontalAlignment<enum_@GlobalScope_HorizontalAlignment>`\ )
- :ref:`HorizontalAlignment<enum_@GlobalScope_HorizontalAlignment>` **get_horizontal_alignment**\ (\ )

Alineación horizontal del texto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_backspace_deletes_composite_character_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **backspace_deletes_composite_character_enabled** = ``false`` :ref:`🔗<class_LineEdit_property_backspace_deletes_composite_character_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_backspace_deletes_composite_character_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_backspace_deletes_composite_character_enabled**\ (\ )

Si es ``true``, y :ref:`caret_mid_grapheme<class_LineEdit_property_caret_mid_grapheme>` es ``false``, la tecla de retroceso elimina un carácter compuesto completo como ❤️‍🩹, en lugar de eliminar parte del carácter compuesto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_caret_blink:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **caret_blink** = ``false`` :ref:`🔗<class_LineEdit_property_caret_blink>`

.. rst-class:: classref-property-setget

- |void| **set_caret_blink_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_caret_blink_enabled**\ (\ )

Si es ``true``, el cursor visual parpadea.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_caret_blink_interval:

.. rst-class:: classref-property

:ref:`float<class_float>` **caret_blink_interval** = ``0.65`` :ref:`🔗<class_LineEdit_property_caret_blink_interval>`

.. rst-class:: classref-property-setget

- |void| **set_caret_blink_interval**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_caret_blink_interval**\ (\ )

El intervalo en el que el cursor parpadea (en segundos).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_caret_column:

.. rst-class:: classref-property

:ref:`int<class_int>` **caret_column** = ``0`` :ref:`🔗<class_LineEdit_property_caret_column>`

.. rst-class:: classref-property-setget

- |void| **set_caret_column**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_caret_column**\ (\ )

Posición de la columna del cursor dentro de la **LineEdit**. Cuando se configura, el texto puede desplazarse para acomodarlo.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_caret_force_displayed:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **caret_force_displayed** = ``false`` :ref:`🔗<class_LineEdit_property_caret_force_displayed>`

.. rst-class:: classref-property-setget

- |void| **set_caret_force_displayed**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_caret_force_displayed**\ (\ )

Si es ``true``, el **LineEdit** siempre mostrará el cursor, incluso si no está en modo de edición o si se pierde el foco.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_caret_mid_grapheme:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **caret_mid_grapheme** = ``false`` :ref:`🔗<class_LineEdit_property_caret_mid_grapheme>`

.. rst-class:: classref-property-setget

- |void| **set_caret_mid_grapheme_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_caret_mid_grapheme_enabled**\ (\ )

Permite mover el cursor, seleccionar y eliminar los componentes individuales de caracteres compuestos.

\ **Nota:** :kbd:`Retroceso` siempre elimina los componentes individuales de caracteres compuestos.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_clear_button_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **clear_button_enabled** = ``false`` :ref:`🔗<class_LineEdit_property_clear_button_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_clear_button_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_clear_button_enabled**\ (\ )

Si es ``true``, el **LineEdit** mostrará un botón de borrado si :ref:`text<class_LineEdit_property_text>` no está vacío, que puede utilizarse para borrar el texto rápidamente.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_context_menu_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **context_menu_enabled** = ``true`` :ref:`🔗<class_LineEdit_property_context_menu_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_context_menu_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_context_menu_enabled**\ (\ )

Si es ``true``, el menú contextual aparecerá al hacer clic con el botón derecho del ratón.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_deselect_on_focus_loss_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **deselect_on_focus_loss_enabled** = ``true`` :ref:`🔗<class_LineEdit_property_deselect_on_focus_loss_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_deselect_on_focus_loss_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_deselect_on_focus_loss_enabled**\ (\ )

Si es ``true``, el texto seleccionado se deseleccionará cuando se pierda el foco.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_drag_and_drop_selection_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **drag_and_drop_selection_enabled** = ``true`` :ref:`🔗<class_LineEdit_property_drag_and_drop_selection_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_drag_and_drop_selection_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_drag_and_drop_selection_enabled**\ (\ )

Si es ``true``, permite arrastrar y soltar el texto seleccionado.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_draw_control_chars:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **draw_control_chars** = ``false`` :ref:`🔗<class_LineEdit_property_draw_control_chars>`

.. rst-class:: classref-property-setget

- |void| **set_draw_control_chars**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_draw_control_chars**\ (\ )

Si es ``true``, se muestran los caracteres de control.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_editable:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **editable** = ``true`` :ref:`🔗<class_LineEdit_property_editable>`

.. rst-class:: classref-property-setget

- |void| **set_editable**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_editable**\ (\ )

Si es ``false``, el texto existente no puede ser modificado y no se puede añadir un nuevo texto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_emoji_menu_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **emoji_menu_enabled** = ``true`` :ref:`🔗<class_LineEdit_property_emoji_menu_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_emoji_menu_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_emoji_menu_enabled**\ (\ )

Si es ``true``, el menú "Emojis y símbolos" está habilitado.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_expand_to_text_length:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **expand_to_text_length** = ``false`` :ref:`🔗<class_LineEdit_property_expand_to_text_length>`

.. rst-class:: classref-property-setget

- |void| **set_expand_to_text_length_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_expand_to_text_length_enabled**\ (\ )

Si es ``true``, el ancho de **LineEdit** aumentará para permanecer más tiempo que el :ref:`text<class_LineEdit_property_text>`.\ **No** se comprimirá si el :ref:`text<class_LineEdit_property_text>` se acorta.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_flat:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **flat** = ``false`` :ref:`🔗<class_LineEdit_property_flat>`

.. rst-class:: classref-property-setget

- |void| **set_flat**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_flat**\ (\ )

Si es ``true``, **LineEdit** no muestra la decoración.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_icon_expand_mode:

.. rst-class:: classref-property

:ref:`ExpandMode<enum_LineEdit_ExpandMode>` **icon_expand_mode** = ``0`` :ref:`🔗<class_LineEdit_property_icon_expand_mode>`

.. rst-class:: classref-property-setget

- |void| **set_icon_expand_mode**\ (\ value\: :ref:`ExpandMode<enum_LineEdit_ExpandMode>`\ )
- :ref:`ExpandMode<enum_LineEdit_ExpandMode>` **get_icon_expand_mode**\ (\ )

Define the scaling behavior of the :ref:`right_icon<class_LineEdit_property_right_icon>` and the :ref:`clear<class_LineEdit_theme_icon_clear>` button.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_keep_editing_on_text_submit:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **keep_editing_on_text_submit** = ``false`` :ref:`🔗<class_LineEdit_property_keep_editing_on_text_submit>`

.. rst-class:: classref-property-setget

- |void| **set_keep_editing_on_text_submit**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_editing_kept_on_text_submit**\ (\ )

Si es ``true``, el **LineEdit** no saldrá del modo de edición cuando se envíe el texto pulsando la acción ``ui_text_submit`` (por defecto: :kbd:`Enter` o :kbd:`Kp Enter`).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_language:

.. rst-class:: classref-property

:ref:`String<class_String>` **language** = ``""`` :ref:`🔗<class_LineEdit_property_language>`

.. rst-class:: classref-property-setget

- |void| **set_language**\ (\ value\: :ref:`String<class_String>`\ )
- :ref:`String<class_String>` **get_language**\ (\ )

Código de idioma utilizado para los algoritmos de salto de línea y de formación de texto. Si se deja vacío, se utiliza la configuración regional actual.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_max_length:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_length** = ``0`` :ref:`🔗<class_LineEdit_property_max_length>`

.. rst-class:: classref-property-setget

- |void| **set_max_length**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_length**\ (\ )

Maximum number of characters that can be entered inside the **LineEdit**. If ``0``, there is no limit.

When a limit is defined, characters that would exceed :ref:`max_length<class_LineEdit_property_max_length>` are truncated. This happens both for existing :ref:`text<class_LineEdit_property_text>` contents when setting the max length, or for new text inserted in the **LineEdit**, including pasting.

If any input text is truncated, the :ref:`text_change_rejected<class_LineEdit_signal_text_change_rejected>` signal is emitted with the truncated substring as a parameter:


.. tabs::

 .. code-tab:: gdscript

    text = "Hello world"
    max_length = 5
    # `text` becomes "Hello".
    max_length = 10
    text += " goodbye"
    # `text` becomes "Hello good".
    # `text_change_rejected` is emitted with "bye" as a parameter.

 .. code-tab:: csharp

    Text = "Hello world";
    MaxLength = 5;
    // `Text` becomes "Hello".
    MaxLength = 10;
    Text += " goodbye";
    // `Text` becomes "Hello good".
    // `text_change_rejected` is emitted with "bye" as a parameter.



.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_middle_mouse_paste_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **middle_mouse_paste_enabled** = ``true`` :ref:`🔗<class_LineEdit_property_middle_mouse_paste_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_middle_mouse_paste_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_middle_mouse_paste_enabled**\ (\ )

Si es ``false``, se deshabilitará el uso del botón central del ratón para pegar el contenido del portapapeles.

\ **Nota:** Este método solo está implementado en Linux.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_placeholder_text:

.. rst-class:: classref-property

:ref:`String<class_String>` **placeholder_text** = ``""`` :ref:`🔗<class_LineEdit_property_placeholder_text>`

.. rst-class:: classref-property-setget

- |void| **set_placeholder**\ (\ value\: :ref:`String<class_String>`\ )
- :ref:`String<class_String>` **get_placeholder**\ (\ )

El texto se muestra cuando la **LineEdit** está vacía. Es **no** el valor por defecto de **LineEdit** (véase el :ref:`text<class_LineEdit_property_text>`).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_right_icon:

.. rst-class:: classref-property

:ref:`Texture2D<class_Texture2D>` **right_icon** :ref:`🔗<class_LineEdit_property_right_icon>`

.. rst-class:: classref-property-setget

- |void| **set_right_icon**\ (\ value\: :ref:`Texture2D<class_Texture2D>`\ )
- :ref:`Texture2D<class_Texture2D>` **get_right_icon**\ (\ )

Establece el icono que aparecerá en el extremo derecho de la **LineEdit** si no hay :ref:`text<class_LineEdit_property_text>`, o siempre, si :ref:`clear_button_enabled<class_LineEdit_property_clear_button_enabled>` está establecido en ``false``.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_right_icon_scale:

.. rst-class:: classref-property

:ref:`float<class_float>` **right_icon_scale** = ``1.0`` :ref:`🔗<class_LineEdit_property_right_icon_scale>`

.. rst-class:: classref-property-setget

- |void| **set_right_icon_scale**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_right_icon_scale**\ (\ )

Relación de escala del icono cuando :ref:`icon_expand_mode<class_LineEdit_property_icon_expand_mode>` está configurado a :ref:`EXPAND_MODE_FIT_TO_LINE_EDIT<class_LineEdit_constant_EXPAND_MODE_FIT_TO_LINE_EDIT>`.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_secret:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **secret** = ``false`` :ref:`🔗<class_LineEdit_property_secret>`

.. rst-class:: classref-property-setget

- |void| **set_secret**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_secret**\ (\ )

Si es ``true``, cada carácter se reemplaza por el carácter secreto (véase :ref:`secret_character<class_LineEdit_property_secret_character>`).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_secret_character:

.. rst-class:: classref-property

:ref:`String<class_String>` **secret_character** = ``"•"`` :ref:`🔗<class_LineEdit_property_secret_character>`

.. rst-class:: classref-property-setget

- |void| **set_secret_character**\ (\ value\: :ref:`String<class_String>`\ )
- :ref:`String<class_String>` **get_secret_character**\ (\ )

El carácter que se usará para enmascarar la entrada secreta. Solo se puede utilizar un único carácter como carácter secreto. Si tiene más de un carácter, solo se utilizará el primero. Si está vacío, se utilizará un espacio en su lugar.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_select_all_on_focus:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **select_all_on_focus** = ``false`` :ref:`🔗<class_LineEdit_property_select_all_on_focus>`

.. rst-class:: classref-property-setget

- |void| **set_select_all_on_focus**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_select_all_on_focus**\ (\ )

Si es ``true``, el **LineEdit** seleccionará todo el texto cuando obtenga el foco.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_selecting_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **selecting_enabled** = ``true`` :ref:`🔗<class_LineEdit_property_selecting_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_selecting_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_selecting_enabled**\ (\ )

Si es ``false``, es imposible seleccionar el texto usando el ratón o el teclado.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_shortcut_keys_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **shortcut_keys_enabled** = ``true`` :ref:`🔗<class_LineEdit_property_shortcut_keys_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_shortcut_keys_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_shortcut_keys_enabled**\ (\ )

Si es ``true``, las teclas de atajo para los elementos del menú contextual están habilitadas, incluso si el menú contextual está desactivado.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_structured_text_bidi_override:

.. rst-class:: classref-property

:ref:`StructuredTextParser<enum_TextServer_StructuredTextParser>` **structured_text_bidi_override** = ``0`` :ref:`🔗<class_LineEdit_property_structured_text_bidi_override>`

.. rst-class:: classref-property-setget

- |void| **set_structured_text_bidi_override**\ (\ value\: :ref:`StructuredTextParser<enum_TextServer_StructuredTextParser>`\ )
- :ref:`StructuredTextParser<enum_TextServer_StructuredTextParser>` **get_structured_text_bidi_override**\ (\ )

Establece la sobrescritura del algoritmo BiDi para el texto estructurado.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_structured_text_bidi_override_options:

.. rst-class:: classref-property

:ref:`Array<class_Array>` **structured_text_bidi_override_options** = ``[]`` :ref:`🔗<class_LineEdit_property_structured_text_bidi_override_options>`

.. rst-class:: classref-property-setget

- |void| **set_structured_text_bidi_override_options**\ (\ value\: :ref:`Array<class_Array>`\ )
- :ref:`Array<class_Array>` **get_structured_text_bidi_override_options**\ (\ )

Establece opciones adicionales para la sobrescritura BiDi.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_text:

.. rst-class:: classref-property

:ref:`String<class_String>` **text** = ``""`` :ref:`🔗<class_LineEdit_property_text>`

.. rst-class:: classref-property-setget

- |void| **set_text**\ (\ value\: :ref:`String<class_String>`\ )
- :ref:`String<class_String>` **get_text**\ (\ )

Valor de la strting de la **LineEdit**.

\ **Nota:** Cambiar el texto usando esta propiedad no emitirá la señal :ref:`text_changed<class_LineEdit_signal_text_changed>`.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_text_direction:

.. rst-class:: classref-property

:ref:`TextDirection<enum_Control_TextDirection>` **text_direction** = ``0`` :ref:`🔗<class_LineEdit_property_text_direction>`

.. rst-class:: classref-property-setget

- |void| **set_text_direction**\ (\ value\: :ref:`TextDirection<enum_Control_TextDirection>`\ )
- :ref:`TextDirection<enum_Control_TextDirection>` **get_text_direction**\ (\ )

Dirección base de escritura del texto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_virtual_keyboard_enabled:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **virtual_keyboard_enabled** = ``true`` :ref:`🔗<class_LineEdit_property_virtual_keyboard_enabled>`

.. rst-class:: classref-property-setget

- |void| **set_virtual_keyboard_enabled**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_virtual_keyboard_enabled**\ (\ )

Si es ``true``, el teclado virtual nativo se habilitará en las plataformas que lo soporten.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_virtual_keyboard_show_on_focus:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **virtual_keyboard_show_on_focus** = ``true`` :ref:`🔗<class_LineEdit_property_virtual_keyboard_show_on_focus>`

.. rst-class:: classref-property-setget

- |void| **set_virtual_keyboard_show_on_focus**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_virtual_keyboard_show_on_focus**\ (\ )

Si es ``true``, el teclado virtual nativo se mostrará en los eventos de foco en las plataformas que lo soporten.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_property_virtual_keyboard_type:

.. rst-class:: classref-property

:ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **virtual_keyboard_type** = ``0`` :ref:`🔗<class_LineEdit_property_virtual_keyboard_type>`

.. rst-class:: classref-property-setget

- |void| **set_virtual_keyboard_type**\ (\ value\: :ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>`\ )
- :ref:`VirtualKeyboardType<enum_LineEdit_VirtualKeyboardType>` **get_virtual_keyboard_type**\ (\ )

Especifica el tipo de teclado virtual que se mostrará.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de métodos
------------------------------------------------

.. _class_LineEdit_method_apply_ime:

.. rst-class:: classref-method

|void| **apply_ime**\ (\ ) :ref:`🔗<class_LineEdit_method_apply_ime>`

Aplica texto del `Editor de Métodos de Entrada <https://en.wikipedia.org/wiki/Input_method>`__ (IME) y cierra el IME si está abierto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_cancel_ime:

.. rst-class:: classref-method

|void| **cancel_ime**\ (\ ) :ref:`🔗<class_LineEdit_method_cancel_ime>`

Cierra el `Editor de Métodos de Entrada <https://en.wikipedia.org/wiki/Input_method>`__ (IME) si está abierto. Cualquier texto en el IME se perderá.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_clear:

.. rst-class:: classref-method

|void| **clear**\ (\ ) :ref:`🔗<class_LineEdit_method_clear>`

Borra :ref:`text<class_LineEdit_property_text>` de **LineEdit**.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_delete_char_at_caret:

.. rst-class:: classref-method

|void| **delete_char_at_caret**\ (\ ) :ref:`🔗<class_LineEdit_method_delete_char_at_caret>`

Elimina un carácter en la posición actual del cursor (equivalente a presionar :kbd:`Suprimir`).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_delete_text:

.. rst-class:: classref-method

|void| **delete_text**\ (\ from_column\: :ref:`int<class_int>`, to_column\: :ref:`int<class_int>`\ ) :ref:`🔗<class_LineEdit_method_delete_text>`

Elimina una sección del :ref:`text<class_LineEdit_property_text>` que va de la posición ``from_column`` a ``to_column``. Ambos parámetros deben estar dentro de la longitud del texto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_deselect:

.. rst-class:: classref-method

|void| **deselect**\ (\ ) :ref:`🔗<class_LineEdit_method_deselect>`

Borra la selección actual.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_edit:

.. rst-class:: classref-method

|void| **edit**\ (\ hide_focus\: :ref:`bool<class_bool>` = false\ ) :ref:`🔗<class_LineEdit_method_edit>`

Permite entrar en el modo de edición tanto si el **LineEdit** está enfocado como si no. Si ``hide_focus`` es ``true``, el estado de enfoque no se mostrará (véase :ref:`Control.grab_focus()<class_Control_method_grab_focus>`).

Véase también :ref:`keep_editing_on_text_submit<class_LineEdit_property_keep_editing_on_text_submit>`.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_get_menu:

.. rst-class:: classref-method

:ref:`PopupMenu<class_PopupMenu>` **get_menu**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_get_menu>`

Returns the :ref:`PopupMenu<class_PopupMenu>` of this **LineEdit**. By default, this menu is displayed when right-clicking on the **LineEdit**.

You can add custom menu items or remove standard ones. Make sure your IDs don't conflict with the standard ones (see :ref:`MenuItems<enum_LineEdit_MenuItems>`). For example:


.. tabs::

 .. code-tab:: gdscript

    func _ready():
        var menu = get_menu()
        # Remove all items after "Redo".
        menu.item_count = menu.get_item_index(MENU_REDO) + 1
        # Add custom items.
        menu.add_separator()
        menu.add_item("Insert Date", MENU_MAX + 1)
        # Connect callback.
        menu.id_pressed.connect(_on_item_pressed)

    func _on_item_pressed(id):
        if id == MENU_MAX + 1:
            insert_text_at_caret(Time.get_date_string_from_system())

 .. code-tab:: csharp

    public override void _Ready()
    {
        var menu = GetMenu();
        // Remove all items after "Redo".
        menu.ItemCount = menu.GetItemIndex(LineEdit.MenuItems.Redo) + 1;
        // Add custom items.
        menu.AddSeparator();
        menu.AddItem("Insert Date", LineEdit.MenuItems.Max + 1);
        // Add event handler.
        menu.IdPressed += OnItemPressed;
    }

    public void OnItemPressed(int id)
    {
        if (id == LineEdit.MenuItems.Max + 1)
        {
            InsertTextAtCaret(Time.GetDateStringFromSystem());
        }
    }



\ **Warning:** This is a required internal node, removing and freeing it may cause a crash. If you wish to hide it or any of its children, use their :ref:`Window.visible<class_Window_property_visible>` property.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_get_next_composite_character_column:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_next_composite_character_column**\ (\ column\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_LineEdit_method_get_next_composite_character_column>`

Devuelve la columna correcta al final de un carácter compuesto como ❤️‍🩹 (corazón reparador; Unicode: ``U+2764 U+FE0F U+200D U+1FA79``) que está compuesto por más de un punto de código Unicode, si el cursor está al principio del carácter compuesto. También devuelve la columna correcta con el cursor a mitad de grafema y para caracteres no compuestos.

\ **Nota:** Para comprobar la ubicación del cursor, usa ``get_next_composite_character_column(get_caret_column())``

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_get_previous_composite_character_column:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_previous_composite_character_column**\ (\ column\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_LineEdit_method_get_previous_composite_character_column>`

Devuelve la columna correcta al principio de un carácter compuesto como ❤️‍🩹 (corazón reparador; Unicode: ``U+2764 U+FE0F U+200D U+1FA79``) que está compuesto por más de un punto de código Unicode, si el cursor está al final del carácter compuesto. También devuelve la columna correcta con el cursor a mitad de grafema y para caracteres no compuestos.

\ **Nota:** Para comprobar la ubicación del cursor, usa ``get_previous_composite_character_column(get_caret_column())``

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_get_scroll_offset:

.. rst-class:: classref-method

:ref:`float<class_float>` **get_scroll_offset**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_get_scroll_offset>`

Devuelve el desplazamiento debido a :ref:`caret_column<class_LineEdit_property_caret_column>`, como un número de caracteres.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_get_selected_text:

.. rst-class:: classref-method

:ref:`String<class_String>` **get_selected_text**\ (\ ) :ref:`🔗<class_LineEdit_method_get_selected_text>`

Devuelve el texto dentro de la selección.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_get_selection_from_column:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_selection_from_column**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_get_selection_from_column>`

Devuelve la columna de inicio de la selección.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_get_selection_to_column:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_selection_to_column**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_get_selection_to_column>`

Devuelve la columna de final de selección.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_has_ime_text:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **has_ime_text**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_has_ime_text>`

Devuelve ``true`` si el usuario tiene texto en el `Editor de métodos de entrada <https://en.wikipedia.org/wiki/Input_method>`__ (IME).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_has_redo:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **has_redo**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_has_redo>`

Devuelve ``true`` si una acción de "redo" está disponible.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_has_selection:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **has_selection**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_has_selection>`

Devuelve ``true`` si el usuario ha seleccionado texto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_has_undo:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **has_undo**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_has_undo>`

Devuelve ``true`` si se dispone de una acción de "deshacer".

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_insert_text_at_caret:

.. rst-class:: classref-method

|void| **insert_text_at_caret**\ (\ text\: :ref:`String<class_String>`\ ) :ref:`🔗<class_LineEdit_method_insert_text_at_caret>`

Inserta ``text`` en el cursor. Si el valor resultante es mayor que :ref:`max_length<class_LineEdit_property_max_length>`, no pasa nada.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_is_editing:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **is_editing**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_is_editing>`

Devuelve si se está editando **LineEdit**.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_is_menu_visible:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **is_menu_visible**\ (\ ) |const| :ref:`🔗<class_LineEdit_method_is_menu_visible>`

Devuelve si el menú está visible. Utiliza esto en lugar de ``get_menu().visible`` para mejorar el rendimiento (para que se evite la creación del menú).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_menu_option:

.. rst-class:: classref-method

|void| **menu_option**\ (\ option\: :ref:`int<class_int>`\ ) :ref:`🔗<class_LineEdit_method_menu_option>`

Ejecuta una acción determinada según se define en el enum :ref:`MenuItems<enum_LineEdit_MenuItems>`.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_select:

.. rst-class:: classref-method

|void| **select**\ (\ from\: :ref:`int<class_int>` = 0, to\: :ref:`int<class_int>` = -1\ ) :ref:`🔗<class_LineEdit_method_select>`

Selecciona los caracteres dentro de **LineEdit** entre ``from`` y ``to``. Por defecto, ``from`` está al principio y ``to`` al final.


.. tabs::

 .. code-tab:: gdscript

    text = "Bienvenido"
    select() # Seleccionará "Bienvenido".
    select(4) # Seleccionará "venido".
    select(2, 5) # Seleccionará "env".

 .. code-tab:: csharp

    Text = "Bienvenido";
    Select(); // Seleccionará "Bienvenido".
    Select(4); // Seleccionará "venido".
    Select(2, 5); // Seleccionará "env".



.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_select_all:

.. rst-class:: classref-method

|void| **select_all**\ (\ ) :ref:`🔗<class_LineEdit_method_select_all>`

Selecciona toda la :ref:`String<class_String>`.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_method_unedit:

.. rst-class:: classref-method

|void| **unedit**\ (\ ) :ref:`🔗<class_LineEdit_method_unedit>`

Permite salir del modo de edición conservando el foco.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Descripciones de las propiedades del tema
----------------------------------------------------------------------------------

.. _class_LineEdit_theme_color_caret_color:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **caret_color** = ``Color(0.95, 0.95, 0.95, 1)`` :ref:`🔗<class_LineEdit_theme_color_caret_color>`

El color del cursor (de texto) de **LineEdit**. Se puede establecer en un color totalmente transparente para ocultar el cursor por completo.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_color_clear_button_color:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **clear_button_color** = ``Color(0.875, 0.875, 0.875, 1)`` :ref:`🔗<class_LineEdit_theme_color_clear_button_color>`

Color utilizado como tinte predeterminado para el botón de despejar.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_color_clear_button_color_pressed:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **clear_button_color_pressed** = ``Color(1, 1, 1, 1)`` :ref:`🔗<class_LineEdit_theme_color_clear_button_color_pressed>`

Color usado para el botón de borrado cuando se presiona.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_color_font_color:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **font_color** = ``Color(0.875, 0.875, 0.875, 1)`` :ref:`🔗<class_LineEdit_theme_color_font_color>`

Color de fuente predeterminado.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_color_font_outline_color:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **font_outline_color** = ``Color(0, 0, 0, 1)`` :ref:`🔗<class_LineEdit_theme_color_font_outline_color>`

El tono del contorno del texto del **LineEdit**.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_color_font_placeholder_color:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **font_placeholder_color** = ``Color(0.875, 0.875, 0.875, 0.6)`` :ref:`🔗<class_LineEdit_theme_color_font_placeholder_color>`

Color de fuente para :ref:`placeholder_text<class_LineEdit_property_placeholder_text>`.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_color_font_selected_color:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **font_selected_color** = ``Color(1, 1, 1, 1)`` :ref:`🔗<class_LineEdit_theme_color_font_selected_color>`

Color de fuente para el texto seleccionado (dentro del rectángulo de selección).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_color_font_uneditable_color:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **font_uneditable_color** = ``Color(0.875, 0.875, 0.875, 0.5)`` :ref:`🔗<class_LineEdit_theme_color_font_uneditable_color>`

El color de la fuente cuando la edición está desactivada.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_color_selection_color:

.. rst-class:: classref-themeproperty

:ref:`Color<class_Color>` **selection_color** = ``Color(0.5, 0.5, 0.5, 1)`` :ref:`🔗<class_LineEdit_theme_color_selection_color>`

Color del rectángulo de selección.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_constant_caret_width:

.. rst-class:: classref-themeproperty

:ref:`int<class_int>` **caret_width** = ``1`` :ref:`🔗<class_LineEdit_theme_constant_caret_width>`

El ancho del cursor en píxeles. Se pueden usar valores mayores para mejorar la accesibilidad, asegurando que el cursor sea fácilmente visible, o para asegurar la consistencia con un tamaño de fuente grande.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_constant_minimum_character_width:

.. rst-class:: classref-themeproperty

:ref:`int<class_int>` **minimum_character_width** = ``4`` :ref:`🔗<class_LineEdit_theme_constant_minimum_character_width>`

Minimum horizontal space for the text (not counting the clear button and content margins). This value is measured in count of 'W' characters (i.e. this number of 'W' characters can be displayed without scrolling).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_constant_outline_size:

.. rst-class:: classref-themeproperty

:ref:`int<class_int>` **outline_size** = ``0`` :ref:`🔗<class_LineEdit_theme_constant_outline_size>`

El tamaño del contorno del texto.

\ **Nota:** Si se usa una fuente con :ref:`FontFile.multichannel_signed_distance_field<class_FontFile_property_multichannel_signed_distance_field>` habilitado, su :ref:`FontFile.msdf_pixel_range<class_FontFile_property_msdf_pixel_range>` debe establecerse en al menos *el doble* del valor de :ref:`outline_size<class_LineEdit_theme_constant_outline_size>` para que el renderizado del contorno se vea correctamente. De lo contrario, el contorno puede parecer cortado antes de lo previsto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_font_font:

.. rst-class:: classref-themeproperty

:ref:`Font<class_Font>` **font** :ref:`🔗<class_LineEdit_theme_font_font>`

Fuente usada para el texto.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_font_size_font_size:

.. rst-class:: classref-themeproperty

:ref:`int<class_int>` **font_size** :ref:`🔗<class_LineEdit_theme_font_size_font_size>`

Tamaño de fuente del texto de **LineEdit**.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_icon_clear:

.. rst-class:: classref-themeproperty

:ref:`Texture2D<class_Texture2D>` **clear** :ref:`🔗<class_LineEdit_theme_icon_clear>`

La textura para el botón de despejar. Véase :ref:`clear_button_enabled<class_LineEdit_property_clear_button_enabled>`.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_sound_caret_move_rejected_sound:

.. rst-class:: classref-themeproperty

:ref:`AudioStream<class_AudioStream>` **caret_move_rejected_sound** :ref:`🔗<class_LineEdit_theme_sound_caret_move_rejected_sound>`

Played when the caret is attempted to be moved using the arrow keys, :kbd:`Home`, :kbd:`End`, :kbd:`Page Up`, or :kbd:`Page Down`, but the caret doesn't actually move since it's already at the beginning/end of the text.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_sound_caret_moved_sound:

.. rst-class:: classref-themeproperty

:ref:`AudioStream<class_AudioStream>` **caret_moved_sound** :ref:`🔗<class_LineEdit_theme_sound_caret_moved_sound>`

Played when the caret is moved using the arrow keys, :kbd:`Home`, :kbd:`End`, :kbd:`Page Up`, :kbd:`Page Down`, or mouse clicks.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_sound_focus_sound:

.. rst-class:: classref-themeproperty

:ref:`AudioStream<class_AudioStream>` **focus_sound** :ref:`🔗<class_LineEdit_theme_sound_focus_sound>`

Played when this **LineEdit** receives keyboard or gamepad-induced focus. Mouse or touch-induced focus does not play a focus sound.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_sound_text_change_rejected_sound:

.. rst-class:: classref-themeproperty

:ref:`AudioStream<class_AudioStream>` **text_change_rejected_sound** :ref:`🔗<class_LineEdit_theme_sound_text_change_rejected_sound>`

Played when a text change is rejected (for instance, when pressing Backspace while there is no text or when :ref:`max_length<class_LineEdit_property_max_length>` is exceeded).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_sound_text_changed_sound:

.. rst-class:: classref-themeproperty

:ref:`AudioStream<class_AudioStream>` **text_changed_sound** :ref:`🔗<class_LineEdit_theme_sound_text_changed_sound>`

Played when text is successfully changed through keyboard input (physical or virtual).

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_sound_text_submitted_sound:

.. rst-class:: classref-themeproperty

:ref:`AudioStream<class_AudioStream>` **text_submitted_sound** :ref:`🔗<class_LineEdit_theme_sound_text_submitted_sound>`

Played when text is submitted using the ``ui_text_submit`` action.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_style_focus:

.. rst-class:: classref-themeproperty

:ref:`StyleBox<class_StyleBox>` **focus** :ref:`🔗<class_LineEdit_theme_style_focus>`

Fondo utilizado cuando **LineEdit** tiene el foco de la GUI. El :ref:`StyleBox<class_StyleBox>` de :ref:`focus<class_LineEdit_theme_style_focus>` se muestra *sobre* el :ref:`StyleBox<class_StyleBox>` base, por lo que se debe usar un :ref:`StyleBox<class_StyleBox>` parcialmente transparente para asegurar que el :ref:`StyleBox<class_StyleBox>` base permanezca visible. Un :ref:`StyleBox<class_StyleBox>` que representa un contorno o un subrayado funciona bien para este propósito. Para desactivar el efecto visual de foco, asigna un recurso :ref:`StyleBoxEmpty<class_StyleBoxEmpty>`. Ten en cuenta que desactivar el efecto visual de foco perjudicará la usabilidad de la navegación con teclado/controlador, por lo que no se recomienda por razones de accesibilidad.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_style_normal:

.. rst-class:: classref-themeproperty

:ref:`StyleBox<class_StyleBox>` **normal** :ref:`🔗<class_LineEdit_theme_style_normal>`

Fondo predeterminado para la **LineEdit**.

.. rst-class:: classref-item-separator

----

.. _class_LineEdit_theme_style_read_only:

.. rst-class:: classref-themeproperty

:ref:`StyleBox<class_StyleBox>` **read_only** :ref:`🔗<class_LineEdit_theme_style_read_only>`

Fondo utilizado cuando **LineEdit** está en modo de sólo lectura (:ref:`editable<class_LineEdit_property_editable>` está configurado como ``false``).

.. |virtual| replace:: :abbr:`virtual (Normalmente, este método debería ser sobreescrito por el usuario para que tenga algún efecto.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Este método no tiene efectos secundarios. No modifica ninguna de las variables miembro de la instancia.)`
.. |vararg| replace:: :abbr:`vararg (Este método permite agregar cualquier número de argumentos después de los descritos aquí.)`
.. |constructor| replace:: :abbr:`constructor (Este método se utiliza para construir un tipo.)`
.. |static| replace:: :abbr:`static (Este método no necesita una instancia para ser llamado, por lo que puede llamarse directamente utilizando el nombre de la clase.)`
.. |operator| replace:: :abbr:`operator (Este método describe un operador válido para usar con este tipo como operando izquierdo.)`
.. |bitfield| replace:: :abbr:`BitField (Este valor es un entero compuesto como una máscara de bits de las siguientes banderas.)`
.. |void| replace:: :abbr:`void (Sin valor de retorno.)`
