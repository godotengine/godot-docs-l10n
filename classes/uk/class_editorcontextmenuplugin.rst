:github_url: hide

.. _class_EditorContextMenuPlugin:

EditorContextMenuPlugin
=======================

**Успадковує:** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Плагін для додавання власних контекстних меню в редакторі.

.. rst-class:: classref-introduction-group

Опис
--------

**EditorContextMenuPlugin** дає змогу додавати власні пункти до контекстного меню редактора. Зареєструйте їх за допомогою :ref:`EditorPlugin.add_context_menu_plugin()<class_EditorPlugin_method_add_context_menu_plugin>`.

Список доступних областей, у яких підтримуються плагіни контекстного меню, див. у :ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>`.

.. rst-class:: classref-reftable-group

Методи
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

Переліки
----------------

.. _enum_EditorContextMenuPlugin_ContextMenuSlot:

.. rst-class:: classref-enumeration

enum **ContextMenuSlot**: :ref:`🔗<enum_EditorContextMenuPlugin_ContextMenuSlot>`

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_SCENE_TREE:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_SCENE_TREE** = ``0``

Контекстне меню панелі «Сцена». :ref:`Dictionary<class_Dictionary>` даних містить:

\ ``&"selected_nodes": Array[Node]`` — список поточних вибраних вузлів (те саме, що :ref:`EditorSelection.get_top_selected_nodes()<class_EditorSelection_method_get_top_selected_nodes>`).

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_FILESYSTEM:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_FILESYSTEM** = ``1``

Контекстне меню панелі «Файлова система». :ref:`Dictionary<class_Dictionary>` даних містить:

\ ``&"selected_files": PackedStringArray`` — список вибраних файлів.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_SCRIPT_EDITOR:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_SCRIPT_EDITOR** = ``2``

Контекстне меню вкладок скриптів редактора скриптів і вкладок шейдерів редактора шейдерів. :ref:`Dictionary<class_Dictionary>` даних містить:

\ ``&"selected_resource": Resource`` — поточний вибраний ресурс. Це може бути :ref:`Script<class_Script>`, :ref:`Shader<class_Shader>`, текстовий файл або ``null`` для сторінок довідки.

\ ``&"path": String`` — шлях до вибраного файла. Якщо вибрано сторінку довідки, шляхом буде назва відкритого класу з префіксом ``help:``.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_FILESYSTEM_CREATE:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_FILESYSTEM_CREATE** = ``3``

Підменю «Створити...» контекстного меню доку FileSystem або розділ «Нове» головного контекстного меню після клацання порожнього місця. :ref:`Dictionary<class_Dictionary>` даних містить:

\ ``&"base_directory": String`` — шлях до базового каталогу, у якому потрібно створити файл.

\ ``&"needs_prefix": bool`` — чи потрібен для пункту префікс «Новий» (для узгодженості зі вбудованими пунктами).

::

    func _get_menu_options(data):
        if data["needs_prefix"]:
            add_context_menu_item("New Image File...", create_image)
        else:
            add_context_menu_item("Image File...", create_image)

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_SCRIPT_EDITOR_CODE:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_SCRIPT_EDITOR_CODE** = ``4``

Контекстне меню редактора коду в редакторі скриптів. :ref:`Dictionary<class_Dictionary>` даних містить:

\ ``&"code_edit": CodeEdit`` — екземпляр редактора коду.

\ ``&"file_path": String`` — шлях до файла, який зараз редагується.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_SCENE_TABS:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_SCENE_TABS** = ``5``

Контекстне меню вкладок сцен. :ref:`Dictionary<class_Dictionary>` даних містить:

\ ``&"selected_scene": String`` — шлях до сцени вибраної/натиснутої вкладки сцени. Порожній, якщо було натиснуто порожній простір.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_2D_EDITOR:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_2D_EDITOR** = ``6``

Контекстне меню вікна перегляду 2D-редактора. :ref:`Dictionary<class_Dictionary>` даних містить:

\ ``&"hovered_nodes": Array[CanvasItem]`` — вузли :ref:`CanvasItem<class_CanvasItem>` під курсором.

\ ``&"mouse_position": Vector2`` — локальна позиція миші у 2D-сцені.

.. _class_EditorContextMenuPlugin_constant_CONTEXT_SLOT_INSPECTOR_PROPERTY:

.. rst-class:: classref-enumeration-constant

:ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>` **CONTEXT_SLOT_INSPECTOR_PROPERTY** = ``7``

Контекстне меню властивості редактора в інспекторі. :ref:`Dictionary<class_Dictionary>` даних містить:

\ ``&"property": EditorProperty`` — натиснутий об’єкт :ref:`EditorProperty<class_EditorProperty>`.

\ ``&"object": Object`` — об’єкт, який редагує інспектор.

\ ``&"property_name": StringName`` — назва властивості об’єкта, яку було натиснуто.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи методів
--------------------------

.. _class_EditorContextMenuPlugin_private_method__get_menu_options:

.. rst-class:: classref-method

|void| **_get_menu_options**\ (\ data\: :ref:`Dictionary<class_Dictionary>`\[:ref:`StringName<class_StringName>`, :ref:`Variant<class_Variant>`\]\ ) |virtual| :ref:`🔗<class_EditorContextMenuPlugin_private_method__get_menu_options>`

Викликається під час створення контекстного меню. Власні пункти можна додати за допомогою функцій :ref:`add_context_menu_item()<class_EditorContextMenuPlugin_method_add_context_menu_item>` або :ref:`add_context_menu_item_from_shortcut()<class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut>`. ``data`` містить дані контексту, які відрізняються залежно від слота контекстного меню. Докладніше див. в описах :ref:`ContextMenuSlot<enum_EditorContextMenuPlugin_ContextMenuSlot>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_private_method__popup_menu:

.. rst-class:: classref-method

|void| **_popup_menu**\ (\ paths\: :ref:`PackedStringArray<class_PackedStringArray>`\ ) |virtual| :ref:`🔗<class_EditorContextMenuPlugin_private_method__popup_menu>`

**Застаріло:** Use :ref:`_get_menu_options()<class_EditorContextMenuPlugin_private_method__get_menu_options>` instead.

**Примітка:** Реалізація цього методу призводить до того, що зворотні виклики скорочень отримують застарілі дані (з міркувань сумісності).

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_method_add_context_menu_item:

.. rst-class:: classref-method

|void| **add_context_menu_item**\ (\ name\: :ref:`String<class_String>`, callback\: :ref:`Callable<class_Callable>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ ) :ref:`🔗<class_EditorContextMenuPlugin_method_add_context_menu_item>`

Додає власний пункт до контекстного меню вказаного слота плагіна. ``callback`` має бути методом, який приймає один аргумент типу :ref:`Dictionary<class_Dictionary>`. Він викликається після активації пункту, а дані, отримані у зворотному виклику, ті самі, що й у :ref:`_get_menu_options()<class_EditorContextMenuPlugin_private_method__get_menu_options>`.

::

    func _get_menu_options(data):
        add_context_menu_item("File Custom options", handle, ICON)

Якщо потрібно призначити пункту меню комбінацію клавіш, натомість використовуйте :ref:`add_context_menu_item_from_shortcut()<class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut>`.

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut:

.. rst-class:: classref-method

|void| **add_context_menu_item_from_shortcut**\ (\ name\: :ref:`String<class_String>`, shortcut\: :ref:`Shortcut<class_Shortcut>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ ) :ref:`🔗<class_EditorContextMenuPlugin_method_add_context_menu_item_from_shortcut>`

Додайте спеціальну опцію в контекстне меню зазначеного слота плагіна. Параметру буде призначено ``shortcut`` і повторно використовуватиметься зворотний виклик. Ярлик потрібно попередньо зареєструвати за допомогою :ref:`add_menu_shortcut()<class_EditorContextMenuPlugin_method_add_menu_shortcut>`.

::

    func _init():
    add_menu_shortcut(SHORTCUT, marker)

    func _popup_menu(paths):
    add_context_menu_item_from_shortcut("File Custom options", SHORTCUT, ICON)

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_method_add_context_submenu_item:

.. rst-class:: classref-method

|void| **add_context_submenu_item**\ (\ name\: :ref:`String<class_String>`, menu\: :ref:`PopupMenu<class_PopupMenu>`, icon\: :ref:`Texture2D<class_Texture2D>` = null\ ) :ref:`🔗<class_EditorContextMenuPlugin_method_add_context_submenu_item>`

Додайте підменю до контекстного меню зазначеного слота плагіна. Підменю не обробляється автоматично, вам потрібно самостійно підключитися до його сигналів. Крім того, підменю звільняється при кожному спливаючому вікні, тому створюйте нове :ref:`PopupMenu<class_PopupMenu>` щоразу.

::

    func _popup_menu(paths):
    var popup_menu = PopupMenu.new()
    popup_menu.add_item("Blue")
    popup_menu.add_item("While")
    popup_menu.id_pressed.connect(_on_color_submenu_option)

    add_context_submenu_item("Set Node Color node", popup_menu)

.. rst-class:: classref-item-separator

----

.. _class_EditorContextMenuPlugin_method_add_menu_shortcut:

.. rst-class:: classref-method

|void| **add_menu_shortcut**\ (\ shortcut\: :ref:`Shortcut<class_Shortcut>`, callback\: :ref:`Callable<class_Callable>`\ ) :ref:`🔗<class_EditorContextMenuPlugin_method_add_menu_shortcut>`

Реєструє комбінацію клавіш, пов'язану з контекстним меню плагіна. Цей метод слід викликати один раз (наприклад, у :ref:`Object._init()<class_Object_private_method__init>` плагіна). ``callback`` викликається, коли користувач натискає вказану ``shortcut``, поки діє контекст меню (наприклад, док FileSystem має фокус). Зворотний виклик має приймати один аргумент даних :ref:`Dictionary<class_Dictionary>`, такий самий, як у :ref:`add_context_menu_item()<class_EditorContextMenuPlugin_method_add_context_menu_item>`.

::

    func _init():
        add_menu_shortcut(SHORTCUT, handle)

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
