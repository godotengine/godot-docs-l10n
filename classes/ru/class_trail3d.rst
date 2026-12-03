:github_url: hide

.. _class_Trail3D:

Trail3D
=======

**Наследует:** :ref:`LineBase3D<class_LineBase3D>` **<** :ref:`GeometryInstance3D<class_GeometryInstance3D>` **<** :ref:`VisualInstance3D<class_VisualInstance3D>` **<** :ref:`Node3D<class_Node3D>` **<** :ref:`Node<class_Node>` **<** :ref:`Object<class_Object>`

Узел для отрисовки линий позади движущихся объектов.

.. rst-class:: classref-introduction-group

Описание
----------------

Узел **Trail3D** рисует в пространстве плоскую линию; также предусмотрен опциональный режим «билборда» (billboard).

\ **Примечание:** Этот узел предназначен для создания визуальных эффектов. Для построения сплошных линий, труб или полых цилиндрических форм используйте узел :ref:`CSGPolygon3D<class_CSGPolygon3D>` в режиме :ref:`CSGPolygon3D.MODE_PATH<class_CSGPolygon3D_constant_MODE_PATH>`.

.. rst-class:: classref-reftable-group

Свойства
----------------

.. table::
   :widths: auto

   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`Color<class_Color>`                           | :ref:`color<class_Trail3D_property_color>`                           | ``Color(1, 1, 1, 1)`` |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`Gradient<class_Gradient>`                     | :ref:`color_gradient<class_Trail3D_property_color_gradient>`         |                       |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`bool<class_bool>`                             | :ref:`emitting<class_Trail3D_property_emitting>`                     | ``true``              |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`float<class_float>`                           | :ref:`lifetime<class_Trail3D_property_lifetime>`                     | ``0.2``               |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`LimitMode<enum_Trail3D_LimitMode>`            | :ref:`limit_mode<class_Trail3D_property_limit_mode>`                 | ``0``                 |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`ShaderMaterial<class_ShaderMaterial>`         | :ref:`material<class_Trail3D_property_material>`                     |                       |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`MaterialMode<enum_LineBase3D_MaterialMode>`   | :ref:`material_mode<class_Trail3D_property_material_mode>`           | ``0``                 |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`float<class_float>`                           | :ref:`max_length<class_Trail3D_property_max_length>`                 |                       |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`MeshAlignment<enum_LineBase3D_MeshAlignment>` | :ref:`mesh_alignment<class_Trail3D_property_mesh_alignment>`         | ``1``                 |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`float<class_float>`                           | :ref:`min_section_length<class_Trail3D_property_min_section_length>` | ``0.2``               |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`bool<class_bool>`                             | :ref:`pin_uv<class_Trail3D_property_pin_uv>`                         | ``false``             |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`TilingMode<enum_LineBase3D_TilingMode>`       | :ref:`tiling_mode<class_Trail3D_property_tiling_mode>`               | ``1``                 |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`float<class_float>`                           | :ref:`tiling_multiplier<class_Trail3D_property_tiling_multiplier>`   | ``1.0``               |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`float<class_float>`                           | :ref:`width<class_Trail3D_property_width>`                           | ``0.3``               |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+
   | :ref:`Curve<class_Curve>`                           | :ref:`width_curve<class_Trail3D_property_width_curve>`               |                       |
   +-----------------------------------------------------+----------------------------------------------------------------------+-----------------------+

.. rst-class:: classref-reftable-group

Методы
------------

.. table::
   :widths: auto

   +---------------------------+----------------------------------------------------------------------------------+
   | |void|                    | :ref:`clear<class_Trail3D_method_clear>`\ (\ )                                   |
   +---------------------------+----------------------------------------------------------------------------------+
   | :ref:`float<class_float>` | :ref:`get_current_length<class_Trail3D_method_get_current_length>`\ (\ ) |const| |
   +---------------------------+----------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Перечисления
------------------------

.. _enum_Trail3D_LimitMode:

.. rst-class:: classref-enumeration

enum **LimitMode**: :ref:`🔗<enum_Trail3D_LimitMode>`

.. _class_Trail3D_constant_LIMIT_MODE_LIFETIME:

.. rst-class:: classref-enumeration-constant

:ref:`LimitMode<enum_Trail3D_LimitMode>` **LIMIT_MODE_LIFETIME** = ``0``

Ограничьте продолжительность следа по времени.

.. _class_Trail3D_constant_LIMIT_MODE_MAX_LENGTH:

.. rst-class:: classref-enumeration-constant

:ref:`LimitMode<enum_Trail3D_LimitMode>` **LIMIT_MODE_MAX_LENGTH** = ``1``

Ограничьте длину следа.

.. _class_Trail3D_constant_LIMIT_MODE_MAX:

.. rst-class:: classref-enumeration-constant

:ref:`LimitMode<enum_Trail3D_LimitMode>` **LIMIT_MODE_MAX** = ``2``

Определяет размер перечисления :ref:`LimitMode<enum_Trail3D_LimitMode>`.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания свойств
--------------------------------

.. _class_Trail3D_property_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **color** = ``Color(1, 1, 1, 1)`` :ref:`🔗<class_Trail3D_property_color>`

.. rst-class:: classref-property-setget

- |void| **set_color**\ (\ value\: :ref:`Color<class_Color>`\ )
- :ref:`Color<class_Color>` **get_color**\ (\ )

Цвет следа.

\ **Примечание:** Цвета со значениями выше ``1.0`` (сверхъяркие) не поддерживаются.

\ **Примечание:** Чтобы эффект был заметен в :ref:`BaseMaterial3D<class_BaseMaterial3D>`, параметр :ref:`BaseMaterial3D.vertex_color_use_as_albedo<class_BaseMaterial3D_property_vertex_color_use_as_albedo>` *должен* быть установлен в ``true``. В случае с :ref:`ShaderMaterial<class_ShaderMaterial>` в функцию ``fragment()`` шейдера необходимо добавить строку ``ALBEDO *= COLOR.rgb;``. В противном случае свойство :ref:`color<class_Trail3D_property_color>` не будет давать видимого эффекта.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_color_gradient:

.. rst-class:: classref-property

:ref:`Gradient<class_Gradient>` **color_gradient** :ref:`🔗<class_Trail3D_property_color_gradient>`

.. rst-class:: classref-property-setget

- |void| **set_color_gradient**\ (\ value\: :ref:`Gradient<class_Gradient>`\ )
- :ref:`Gradient<class_Gradient>` **get_color_gradient**\ (\ )

Цветовой градиент по всей длине следа.

\ **Примечание:** Цвета со значениями выше ``1.0`` (сверхъяркие) не поддерживаются.

\ **Примечание:** Чтобы эффект был заметен в :ref:`BaseMaterial3D<class_BaseMaterial3D>`, параметр :ref:`BaseMaterial3D.vertex_color_use_as_albedo<class_BaseMaterial3D_property_vertex_color_use_as_albedo>` *должен* быть установлен в ``true``. В случае с :ref:`ShaderMaterial<class_ShaderMaterial>` необходимо добавить строку ``ALBEDO *= COLOR.rgb;`` в функцию ``fragment()`` шейдера. В противном случае свойство :ref:`color<class_Trail3D_property_color>` не будет давать видимого эффекта.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_emitting:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **emitting** = ``true`` :ref:`🔗<class_Trail3D_property_emitting>`

.. rst-class:: classref-property-setget

- |void| **set_emitting**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_emitting**\ (\ )

Если установлено значение ``true``, след будет генерировать новые точки, начиная со своей головной части.

\ **Примечание:** Поддерживается только один активный след. Установка этого свойства в ``true`` приведет к очистке существующей сетки следа.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_lifetime:

.. rst-class:: classref-property

:ref:`float<class_float>` **lifetime** = ``0.2`` :ref:`🔗<class_Trail3D_property_lifetime>`

.. rst-class:: classref-property-setget

- |void| **set_lifetime**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_lifetime**\ (\ )

Время жизни следа, когда :ref:`limit_mode<class_Trail3D_property_limit_mode>` имеет значение :ref:`LIMIT_MODE_LIFETIME<class_Trail3D_constant_LIMIT_MODE_LIFETIME>`.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_limit_mode:

.. rst-class:: classref-property

:ref:`LimitMode<enum_Trail3D_LimitMode>` **limit_mode** = ``0`` :ref:`🔗<class_Trail3D_property_limit_mode>`

.. rst-class:: classref-property-setget

- |void| **set_limit_mode**\ (\ value\: :ref:`LimitMode<enum_Trail3D_LimitMode>`\ )
- :ref:`LimitMode<enum_Trail3D_LimitMode>` **get_limit_mode**\ (\ )

Ограничивать ли след по времени существования или по длине.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_material:

.. rst-class:: classref-property

:ref:`ShaderMaterial<class_ShaderMaterial>` **material** :ref:`🔗<class_Trail3D_property_material>`

.. rst-class:: classref-property-setget

- |void| **set_material**\ (\ value\: :ref:`ShaderMaterial<class_ShaderMaterial>`\ )
- :ref:`ShaderMaterial<class_ShaderMaterial>` **get_material**\ (\ )

Материал, который будет назначен мешу шлейфа, если :ref:`material_mode<class_Trail3D_property_material_mode>` имеет значение :ref:`LineBase3D.MATERIAL_MODE_CUSTOM<class_LineBase3D_constant_MATERIAL_MODE_CUSTOM>`.

\ **Совет:** Чтобы сохранить эффект билбординга (billboarding), используйте в качестве основы следующий шейдер:

::

    shader_type spatial;
    render_mode blend_mix, depth_draw_never, unshaded, skip_vertex_transform, cull_disabled;

    void vertex() {
        // Код для реализации билбординга (billboarding) для шлейфов
        // CUSTOM0 содержит касательную к траектории и ширину.
        if (dot(CUSTOM0.xyz, CUSTOM0.xyz) > 0.0) {
            vec3 p = (inverse(MODELVIEW_MATRIX) * vec4(0.0, 0.0, 0.0, 1.0)).xyz;
            p = VERTEX - p;
            vec3 t = CUSTOM0.xyz;
            vec3 binormal = normalize(cross(p, t));
            vec3 normal = normalize(cross(t, binormal));
            vec3 tangent = normalize(cross(binormal, normal));
            VERTEX += CUSTOM0.w * binormal;
            NORMAL = normal;
            TANGENT = tangent;
            BINORMAL = binormal;
        }
    }

    void fragment() {
        ALBEDO = COLOR.rgb;
        ALPHA = COLOR.a;
    }

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_material_mode:

.. rst-class:: classref-property

:ref:`MaterialMode<enum_LineBase3D_MaterialMode>` **material_mode** = ``0`` :ref:`🔗<class_Trail3D_property_material_mode>`

.. rst-class:: classref-property-setget

- |void| **set_material_mode**\ (\ value\: :ref:`MaterialMode<enum_LineBase3D_MaterialMode>`\ )
- :ref:`MaterialMode<enum_LineBase3D_MaterialMode>` **get_material_mode**\ (\ )

Режим материала для следа.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_max_length:

.. rst-class:: classref-property

:ref:`float<class_float>` **max_length** :ref:`🔗<class_Trail3D_property_max_length>`

.. rst-class:: classref-property-setget

- |void| **set_max_length**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_max_length**\ (\ )

Максимальная длина пути, когда :ref:`limit_mode<class_Trail3D_property_limit_mode>` имеет значение :ref:`LIMIT_MODE_MAX_LENGTH<class_Trail3D_constant_LIMIT_MODE_MAX_LENGTH>`.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_mesh_alignment:

.. rst-class:: classref-property

:ref:`MeshAlignment<enum_LineBase3D_MeshAlignment>` **mesh_alignment** = ``1`` :ref:`🔗<class_Trail3D_property_mesh_alignment>`

.. rst-class:: classref-property-setget

- |void| **set_mesh_alignment**\ (\ value\: :ref:`MeshAlignment<enum_LineBase3D_MeshAlignment>`\ )
- :ref:`MeshAlignment<enum_LineBase3D_MeshAlignment>` **get_mesh_alignment**\ (\ )

Выравнивание следа. Возможные варианты: :ref:`LineBase3D.MESH_ALIGNMENT_LOCAL<class_LineBase3D_constant_MESH_ALIGNMENT_LOCAL>` — для 3D-линии, и :ref:`LineBase3D.MESH_ALIGNMENT_BILLBOARD<class_LineBase3D_constant_MESH_ALIGNMENT_BILLBOARD>` — для линии, ориентированной как билборд (всегда обращенной к камере).

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_min_section_length:

.. rst-class:: classref-property

:ref:`float<class_float>` **min_section_length** = ``0.2`` :ref:`🔗<class_Trail3D_property_min_section_length>`

.. rst-class:: classref-property-setget

- |void| **set_min_section_length**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_min_section_length**\ (\ )

Минимально необходимое расстояние перед добавлением нового раздела.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_pin_uv:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **pin_uv** = ``false`` :ref:`🔗<class_Trail3D_property_pin_uv>`

.. rst-class:: classref-property-setget

- |void| **set_pin_uv**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_pin_uv**\ (\ )

Если задано значение ``true``, UV-координаты фиксируются в своих пространственных положениях.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_tiling_mode:

.. rst-class:: classref-property

:ref:`TilingMode<enum_LineBase3D_TilingMode>` **tiling_mode** = ``1`` :ref:`🔗<class_Trail3D_property_tiling_mode>`

.. rst-class:: classref-property-setget

- |void| **set_tiling_mode**\ (\ value\: :ref:`TilingMode<enum_LineBase3D_TilingMode>`\ )
- :ref:`TilingMode<enum_LineBase3D_TilingMode>` **get_tiling_mode**\ (\ )

Как замостить UV-координаты вдоль всей длины следа.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_tiling_multiplier:

.. rst-class:: classref-property

:ref:`float<class_float>` **tiling_multiplier** = ``1.0`` :ref:`🔗<class_Trail3D_property_tiling_multiplier>`

.. rst-class:: classref-property-setget

- |void| **set_tiling_multiplier**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_tiling_multiplier**\ (\ )

Множитель UV-излучения вдоль всей протяженности следа.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_width:

.. rst-class:: classref-property

:ref:`float<class_float>` **width** = ``0.3`` :ref:`🔗<class_Trail3D_property_width>`

.. rst-class:: classref-property-setget

- |void| **set_width**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_width**\ (\ )

Ширина следа.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_width_curve:

.. rst-class:: classref-property

:ref:`Curve<class_Curve>` **width_curve** :ref:`🔗<class_Trail3D_property_width_curve>`

.. rst-class:: classref-property-setget

- |void| **set_width_curve**\ (\ value\: :ref:`Curve<class_Curve>`\ )
- :ref:`Curve<class_Curve>` **get_width_curve**\ (\ )

Ширина на протяжении всего следа.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания метода
------------------------------

.. _class_Trail3D_method_clear:

.. rst-class:: classref-method

|void| **clear**\ (\ ) :ref:`🔗<class_Trail3D_method_clear>`

Очищает след.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_method_get_current_length:

.. rst-class:: classref-method

:ref:`float<class_float>` **get_current_length**\ (\ ) |const| :ref:`🔗<class_Trail3D_method_get_current_length>`

Возвращает текущую длину следа.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
