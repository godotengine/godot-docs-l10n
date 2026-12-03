:github_url: hide

.. _class_EditorContextMenuPlugin:

EditorContextMenuPlugin
=======================

**Наследует:** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Плагин для добавления пользовательских контекстных меню в редакторе.

.. rst-class:: classref-introduction-group

Описание
----------------

**EditorContextMenuPlugin** позволяет добавлять пользовательские опции в контекстное меню редактора. Зарегистрируйте их с помощью метода :ref:`EditorPlugin.add_context_menu_plugin()<class_EditorPlugin_method_add_context_menu_plugin>`.

Список доступных областей, в которых поддерживаются плагины для контекстного меню, можно найти в :ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>`.

.. rst-class:: classref-reftable-group

Методы
------------

.. table::
   :widths: auto

   +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void| | :ref:`_get_menu_options<class_EditorContextMenuPlugin_private_method__get_menu_options>`\ (\ data\: :ref:`Dictionary<class_Dictionary>`\[:ref:`StringName<class_StringName>`, :ref:`Variant<class_Variant>`\]\ ) |virtual|                                  |
   +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void| | :ref:`_popup_menu<class_EditorContextMenuPlugin_private_method__popup_menu>`\ (\ paths\: :ref:`PackedStringArray<class_PackedStringArray>`\ ) |virtual|                                                                                                     |
   +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void| | :ref:`add_context_menu_item<class_EditorContextMenuPlugin_method_add_context_menu_item>`\ (\ name\: :ref:`String<class_String>`, callback\: :ref:`Callable<class_Callable>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ )                             |
   +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void| | :ref:`add_context_menu_item_from_shortcut<class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut>`\ (\ name\: :ref:`String<class_String>`, shortcut\: :ref:`Shortcut<class_Shortcut>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ ) |
   +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void| | :ref:`add_context_submenu_item<class_EditorContextMenuPlugin_method_add_context_submenu_item>`\ (\ name\: :ref:`String<class_String>`, menu\: :ref:`PopupMenu<class_PopupMenu>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ )                         |
   +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void| | :ref:`add_menu_shortcut<class_EditorContextMenuPlugin_method_add_menu_shortcut>`\ (\ shortcut\: :ref:`Shortcut<class_Shortcut>`, callback\: :ref:`Callable<class_Callable>`\ )                                                                              |
   +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Перечисления
------------------------

.. _enum_EditorContextMenuPlugin_ContextMenuSlot:

.. rst-class:: classref-enumeration

enum **ContextMenuSlot**: :ref:`🔗<enum_EditorContextMenuPlugin_ContextMenuSlot>`

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_SCENE_TREE:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_SCENE_TREE** = ``0``

Контекстное меню панели «Сцена» (Scene dock). Данные :ref:`Dictionary<class_Dictionary>` содержат:

\ ``&"selected_nodes": Array[Node]`` — список выбранных в данный момент узлов (аналогично :ref:`EditorSelection.get_top_selected_nodes()<class_EditorSelection_method_get_top_selected_nodes>`).

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_FILESYSTEM:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_FILESYSTEM** = ``1``

Контекстное меню панели Файловая Система. Данные :ref:`Dictionary<class_Dictionary>` содержат:

\ ``&"selected_files": PackedStringArray`` — список выбранных файлов.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_SCRIPT_EDITOR:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_SCRIPT_EDITOR** = ``2``

Контекстное меню вкладок скриптов в редакторе скриптов (Script editor) и вкладок шейдеров в редакторе шейдеров (Shader editor). Данные :ref:`Dictionary<class_Dictionary>` содержат:

\ ``&"selected_resource": Resource`` — выбранный в данный момент ресурс. Это может быть :ref:`Script<class_Script>`, :ref:`Shader<class_Shader>`, текстовый файл или ``null``, если открыта страница справки.

\ ``&"path": String`` — путь к выбранному файлу. Если выбрана страница справки, путь будет представлять собой имя открытого класса с префиксом ``help:``.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_FILESYSTEM_CREATE:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_FILESYSTEM_CREATE** = ``3``

Подменю «Создать...» (Create...) в контекстном меню панели «Файловая система» (FileSystem) либо раздел «Новый» (New) в основном контекстном меню, которое появляется при щелчке по пустому пространству. Данные :ref:`Dictionary<class_Dictionary>` содержат:

\ ``&"base_directory": String`` — путь к базовой директории, в которой должен быть создан файл.

\ ``&"needs_prefix": bool`` — указывает, требуется ли для данного варианта префикс «Новый» (New) (для единообразия со стандартными опциями).

::

    func _get_menu_options(data):
        if data["needs_prefix"]:
            add_context_menu_item("New Image File...", create_image)
        else:
            add_context_menu_item("Image File...", create_image)

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_SCRIPT_EDITOR_CODE:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_SCRIPT_EDITOR_CODE** = ``4``

Контекстное меню редактора кода в редакторе скриптов. Данные :ref:`Dictionary<class_Dictionary>` содержат:

\ ``&"code_edit": CodeEdit`` — экземпляр редактора кода.

\ ``&"file_path": String`` — путь к редактируемому в данный момент файлу.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_SCENE_TABS:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_SCENE_TABS** = ``5``

Контекстное меню вкладок сцен. Данные :ref:`Dictionary<class_Dictionary>` содержат:

\ ``&"selected_scene": String`` — путь к выбранной (или той, по которой был выполнен клик) вкладке сцены. Если клик был выполнен по пустому пространству, значение будет пустым.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_2D_EDITOR:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_2D_EDITOR** = ``6``

Контекстное меню области просмотра 2D-редактора. Данные :ref:`Dictionary<class_Dictionary>` содержат:

\ ``&"hovered_nodes": Array[CanvasItem]`` — узлы :ref:`CanvasItem<class_CanvasItem>`, находящиеся под курсором.

\ ``&"mouse_position": Vector2`` — локальная позиция мыши в 2D-сцене.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_INSPECTOR_PROPERTY:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_INSPECTOR_PROPERTY** = ``7``

Контекстное меню свойства редактора в инспекторе. Данные :ref:`Dictionary<class_Dictionary>` содержат:

\ ``&"property": EditorProperty`` — объект :ref:`EditorProperty<class_EditorProperty>`, по которому был выполнен клик.

\ ``&"object": Object`` — объект, редактируемый в инспекторе.

\ ``&"property_name": StringName`` — имя свойства объекта, по которому был выполнен клик.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания метода
------------------------------

.. _class_EditorContextMenuPlugin_private_method__get_menu_options:

.. rst-class:: classref-method

|void| **_get_menu_options**\ (\ data\: :ref:`Dictionary<class_Dictionary>`\[:ref:`StringName<class_StringName>`, :ref:`Variant<class_Variant>`\]\ ) |virtual| :ref:`🔗<class_EditorContextMenuPlugin_private_method__get_menu_options>`

Вызывается при создании контекстного меню; пользовательские опции можно добавить с помощью функций :ref:`add_context_menu_item()<class_EditorContextMenuPlugin_method_add_context_menu_item>` или :ref:`add_context_menu_item_from_shortcut()<class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut>`. Параметр ``data`` содержит контекстные данные, состав которых зависит от того, для какого элемента (слота) контекстного меню выполняется вызов. Дополнительные сведения см. в описании :ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_private_method__popup_menu:

.. rst-class:: classref-method

|void| **_popup_menu**\ (\ paths\: :ref:`PackedStringArray<class_PackedStringArray>`\ ) |virtual| :ref:`🔗<class_EditorContextMenuPlugin_private_method__popup_menu>`

**Устарело:** Use :ref:`_get_menu_options()<class_EditorContextMenuPlugin_private_method__get_menu_options>` instead.

**Примечание:** При использовании этого метода обратные вызовы для сочетаний клавиш получают устаревшие данные (в целях совместимости).

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_method_add_context_menu_item:

.. rst-class:: classref-method

|void| **add_context_menu_item**\ (\ name\: :ref:`String<class_String>`, callback\: :ref:`Callable<class_Callable>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ ) :ref:`🔗<class_EditorContextMenuPlugin_method_add_context_menu_item>`

Добавляет пользовательский пункт в контекстное меню для указанного слота плагина. Параметр ``callback`` должен представлять собой метод, принимающий один аргумент типа :ref:`Dictionary<class_Dictionary>`. Этот метод будет вызван при выборе данного пункта меню; при этом в него будут переданы те же данные, что и в :ref:`_get_menu_options()<class_EditorContextMenuPlugin_private_method__get_menu_options>`.

::

    func _get_menu_options(data):
        add_context_menu_item("File Custom options", handle, ICON)

Если вы хотите назначить сочетание клавиш для пункта меню, используйте вместо этого :ref:`add_context_menu_item_from_shortcut()<class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut:

.. rst-class:: classref-method

|void| **add_context_menu_item_from_shortcut**\ (\ name\: :ref:`String<class_String>`, shortcut\: :ref:`Shortcut<class_Shortcut>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ ) :ref:`🔗<class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut>`

Добавьте пользовательский пункт в контекстное меню указанного слота плагина. Этот пункт будет связан с заданным сочетанием клавиш (``shortcut``) и использовать соответствующий ему обратный вызов (callback). Сочетание клавиш должно быть предварительно зарегистрировано с помощью метода :ref:`add_menu_shortcut()<class_EditorContextMenuPlugin_method_add_menu_shortcut>`.

::

    func _init():
        add_menu_shortcut(SHORTCUT, handle)

    func _get_menu_options(paths):
        add_context_menu_item_from_shortcut("File Custom options", SHORTCUT, ICON)

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_method_add_context_submenu_item:

.. rst-class:: classref-method

|void| **add_context_submenu_item**\ (\ name\: :ref:`String<class_String>`, menu\: :ref:`PopupMenu<class_PopupMenu>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ ) :ref:`🔗<class_EditorContextMenuPlugin_method_add_context_submenu_item>`

Добавьте подменю в контекстное меню для указанного слота плагина. Подменю не обрабатывается автоматически — вам потребуется самостоятельно подключиться к его сигналам. Кроме того, подменю удаляется при каждом открытии контекстного меню, поэтому каждый раз необходимо предоставлять новый экземпляр :ref:`PopupMenu<class_PopupMenu>`.

::

    func _get_menu_options(data):
        var popup_menu = PopupMenu.new()
        popup_menu.add_item("Blue")
        popup_menu.add_item("White")
        popup_menu.id_pressed.connect(_on_color_submenu_option)

        add_context_submenu_item("Set Node Color", popup_menu)

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_method_add_menu_shortcut:

.. rst-class:: classref-method

|void| **add_menu_shortcut**\ (\ shortcut\: :ref:`Shortcut<class_Shortcut>`, callback\: :ref:`Callable<class_Callable>`\ ) :ref:`🔗<class_EditorContextMenuPlugin_method_add_menu_shortcut>`

Регистрирует сочетание клавиш, связанное с контекстным меню плагина. Этот метод следует вызывать один раз (например, в методе :ref:`Object._init()<class_Object_private_method__init>` плагина). ``callback`` будет вызван, когда пользователь нажмет указанное сочетание клавиш (``shortcut``) в тот момент, когда контекст меню активен (например, когда в фокусе находится панель файловой системы — FileSystem dock). Обратный вызов (callback) должен принимать один аргумент — :ref:`Dictionary<class_Dictionary>` с данными; формат такой же, как в методе :ref:`add_context_menu_item()<class_EditorContextMenuPlugin_method_add_context_menu_item>`.

::

    func _init():
        add_menu_shortcut(SHORTCUT, handle)

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
