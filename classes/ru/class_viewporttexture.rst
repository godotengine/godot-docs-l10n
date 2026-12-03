:github_url: hide

.. _class_ViewportTexture:

ViewportTexture
===============

**Наследует:** :ref:`Texture2D<class_Texture2D>` **<** :ref:`Texture<class_Texture>` **<** :ref:`Resource<class_Resource>` **<** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Предоставляет содержимое :ref:`Viewport<class_Viewport>` в виде динамической текстуры.

.. rst-class:: classref-introduction-group

Описание
----------------

**ViewportTexture** предоставляет содержимое :ref:`Viewport<class_Viewport>` в виде динамического :ref:`Texture2D<class_Texture2D>`. Это позволяет объединять отрисовку узлов типов :ref:`Control<class_Control>`, :ref:`Node2D<class_Node2D>` и :ref:`Node3D<class_Node3D>`. Например, с помощью этой текстуры можно отобразить 3D-сцену внутри :ref:`TextureRect<class_TextureRect>` или 2D-элементы поверх 3D-сцены с помощью :ref:`Sprite3D<class_Sprite3D>`.

Чтобы получить **ViewportTexture** программно, воспользуйтесь методом :ref:`Viewport.get_texture()<class_Viewport_method_get_texture>` для целевого объекта :ref:`Viewport<class_Viewport>`.

\ **Примечание:** **ViewportTexture** всегда является локальным для своей сцены (см. :ref:`Resource.resource_local_to_scene<class_Resource_property_resource_local_to_scene>`). Если корневой узел сцены еще не готов, объект может вернуть некорректные данные (см. :ref:`Node.ready<class_Node_signal_ready>`).

\ **Примечание:** Создание экземпляров сцен, содержащих **ViewportTexture** высокого разрешения, может вызывать заметные «фризы» (задержки) при отрисовке.

\ **Примечание:** Если для :ref:`Viewport<class_Viewport>` задан параметр :ref:`Viewport.use_hdr_2d<class_Viewport_property_use_hdr_2d>` со значением ``true``, то возвращаемая текстура будет представлять собой HDR-изображение с линейным кодированием. При прямом выводе на экран такое изображение может выглядеть темнее обычного. Чтобы преобразовать его в нелинейное кодирование sRGB, используйте метод :ref:`Image.linear_to_srgb()<class_Image_method_linear_to_srgb>`.

\ **Примечание:** Некоторые узлы, такие как :ref:`Decal<class_Decal>`, :ref:`Light3D<class_Light3D>` и :ref:`PointLight2D<class_PointLight2D>`, не поддерживают прямое использование **ViewportTexture**. Чтобы применить данные из **ViewportTexture** в таких узлах, необходимо создать :ref:`ImageTexture<class_ImageTexture>`: вызовите :ref:`Texture2D.get_image()<class_Texture2D_method_get_image>` для **ViewportTexture**, а затем передайте полученный результат в метод :ref:`ImageTexture.create_from_image()<class_ImageTexture_method_create_from_image>`. Поскольку это преобразование выполняется медленно, его не следует производить в каждом кадре.

.. rst-class:: classref-introduction-group

Обучающие материалы
--------------------------------------

- `Демонстрация графического интерфейса пользователя в 3D-окне просмотра <https://store.godotengine.org/asset/godot-foundation/gui-in-3d-demo/>`__

- `Демонстрация 3D в 2D-виде <https://store.godotengine.org/asset/godot-foundation/viewport-3d-in-2d-demo/>`__

- `Демонстрация 2D в 3D-виде <https://store.godotengine.org/asset/godot-foundation/viewport-2d-in-3d-demo/>`__

- `Демонстрация масштабирования 3D-разрешения <https://store.godotengine.org/asset/godot-foundation/viewport-3d-resolution-scaling-demo/>`__

.. rst-class:: classref-reftable-group

Свойства
----------------

.. table::
   :widths: auto

   +---------------------------------+--------------------------------------------------------------------+------------------+
   | :ref:`NodePath<class_NodePath>` | :ref:`viewport_path<class_ViewportTexture_property_viewport_path>` | ``NodePath("")`` |
   +---------------------------------+--------------------------------------------------------------------+------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания свойств
--------------------------------

.. _class_ViewportTexture_property_viewport_path:

.. rst-class:: classref-property

:ref:`NodePath<class_NodePath>` **viewport_path** = ``NodePath("")`` :ref:`🔗<class_ViewportTexture_property_viewport_path>`

.. rst-class:: classref-property-setget

- |void| **set_viewport_path_in_scene**\ (\ value\: :ref:`NodePath<class_NodePath>`\ )
- :ref:`NodePath<class_NodePath>` **get_viewport_path_in_scene**\ (\ )

Путь к узлу :ref:`Viewport<class_Viewport>` для отображения. Это относительно локального корня сцены (см. :ref:`Resource.get_local_scene()<class_Resource_method_get_local_scene>`), **не** к узлам, которые используют эту текстуру.

\ **Примечание:** В редакторе этот путь автоматически обновляется, когда целевой viewport или один из его предков переименовывается или перемещается. Во время выполнения этот путь может не обновляться автоматически, если корень сцены не может быть найден.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
