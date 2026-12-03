:github_url: hide

.. _class_Trail3D:

Trail3D
=======

**Успадковує:** :ref:`LineBase3D<class_LineBase3D>` **<** :ref:`GeometryInstance3D<class_GeometryInstance3D>` **<** :ref:`VisualInstance3D<class_VisualInstance3D>` **<** :ref:`Node3D<class_Node3D>` **<** :ref:`Node<class_Node>` **<** :ref:`Object<class_Object>`

Режим використовується для малювання всіх об'єктів 3D.

.. rst-class:: classref-introduction-group

Опис
--------

Вузол **Trail3D** малює пласку лінію в просторі з необов’язковим режимом білборда.

\ **Примітка:** Цей вузол призначений для візуальних ефектів. Для суцільних ліній, труб і трубок використовуйте вузол :ref:`CSGPolygon3D<class_CSGPolygon3D>` у режимі :ref:`CSGPolygon3D.MODE_PATH<class_CSGPolygon3D_constant_MODE_PATH>`.

.. rst-class:: classref-reftable-group

Властивості
----------------------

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

Методи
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

Переліки
----------------

.. _enum_Trail3D_LimitMode:

.. rst-class:: classref-enumeration

enum **LimitMode**: :ref:`🔗<enum_Trail3D_LimitMode>`

.. _class_Trail3D_constant_LIMIT_MODE_LIFETIME:

.. rst-class:: classref-enumeration-constant

:ref:`LimitMode<enum_Trail3D_LimitMode>` **LIMIT_MODE_LIFETIME** = ``0``

Обмежує довжину сліду за часом.

.. _class_Trail3D_constant_LIMIT_MODE_MAX_LENGTH:

.. rst-class:: classref-enumeration-constant

:ref:`LimitMode<enum_Trail3D_LimitMode>` **LIMIT_MODE_MAX_LENGTH** = ``1``

Обмежує довжину сліду за розміром.

.. _class_Trail3D_constant_LIMIT_MODE_MAX:

.. rst-class:: classref-enumeration-constant

:ref:`LimitMode<enum_Trail3D_LimitMode>` **LIMIT_MODE_MAX** = ``2``

Представляємо розмір занурення :ref:`LimitMode<enum_Trail3D_LimitMode>`.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи властивостей
------------------------------------

.. _class_Trail3D_property_color:

.. rst-class:: classref-property

:ref:`Color<class_Color>` **color** = ``Color(1, 1, 1, 1)`` :ref:`🔗<class_Trail3D_property_color>`

.. rst-class:: classref-property-setget

- |void| **set_color**\ (\ value\: :ref:`Color<class_Color>`\ )
- :ref:`Color<class_Color>` **get_color**\ (\ )

Колір сліду.

\ **Примітка:** Кольори зі значеннями, більшими за ``1.0`` (надто яскраві), не підтримуються.

\ **Примітка:** Щоб ефект був помітним на :ref:`BaseMaterial3D<class_BaseMaterial3D>`, :ref:`BaseMaterial3D.vertex_color_use_as_albedo<class_BaseMaterial3D_property_vertex_color_use_as_albedo>` *повинен* мати значення ``true``. Для :ref:`ShaderMaterial<class_ShaderMaterial>` у функції ``fragment()`` шейдера необхідно вставити ``ALBEDO *= COLOR.rgb;``. В іншому випадку :ref:`color<class_Trail3D_property_color>` не матиме видимого ефекту.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_color_gradient:

.. rst-class:: classref-property

:ref:`Gradient<class_Gradient>` **color_gradient** :ref:`🔗<class_Trail3D_property_color_gradient>`

.. rst-class:: classref-property-setget

- |void| **set_color_gradient**\ (\ value\: :ref:`Gradient<class_Gradient>`\ )
- :ref:`Gradient<class_Gradient>` **get_color_gradient**\ (\ )

Колірний градієнт по всій довжині траси.

\ **Примітка:** Кольори зі значеннями вище ``1.0`` (надто яскраві) не підтримуються.

\ **Примітка:** Щоб ефект був помітним на :ref:`BaseMaterial3D<class_BaseMaterial3D>`, :ref:`BaseMaterial3D.vertex_color_use_as_albedo<class_BaseMaterial3D_property_vertex_color_use_as_albedo>` *повинен* мати значення ``true``. Для :ref:`ShaderMaterial<class_ShaderMaterial>` у функції ``fragment()`` шейдера необхідно вставити ``ALBEDO *= COLOR.rgb;``. В іншому випадку :ref:`color<class_Trail3D_property_color>` не матиме видимого ефекту.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_emitting:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **emitting** = ``true`` :ref:`🔗<class_Trail3D_property_emitting>`

.. rst-class:: classref-property-setget

- |void| **set_emitting**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **is_emitting**\ (\ )

Якщо ``true``, слід створюватиме нові точки зі своєї голови.

\ **Примітка:** Підтримується лише один активний слід. Установлення цієї властивості в ``true`` призведе до очищення наявного меша сліду.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_lifetime:

.. rst-class:: classref-property

:ref:`float<class_float>` **lifetime** = ``0.2`` :ref:`🔗<class_Trail3D_property_lifetime>`

.. rst-class:: classref-property-setget

- |void| **set_lifetime**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_lifetime**\ (\ )

Масштабування значка, коли для :ref:`limit_mode<class_Trail3D_property_limit_mode>` встановлено значення :ref:`LIMIT_MODE_LIFETIME<class_Trail3D_constant_LIMIT_MODE_LIFETIME>`.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_limit_mode:

.. rst-class:: classref-property

:ref:`LimitMode<enum_Trail3D_LimitMode>` **limit_mode** = ``0`` :ref:`🔗<class_Trail3D_property_limit_mode>`

.. rst-class:: classref-property-setget

- |void| **set_limit_mode**\ (\ value\: :ref:`LimitMode<enum_Trail3D_LimitMode>`\ )
- :ref:`LimitMode<enum_Trail3D_LimitMode>` **get_limit_mode**\ (\ )

Визначає, чи обмежувати слід за часом існування або за довжиною.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_material:

.. rst-class:: classref-property

:ref:`ShaderMaterial<class_ShaderMaterial>` **material** :ref:`🔗<class_Trail3D_property_material>`

.. rst-class:: classref-property-setget

- |void| **set_material**\ (\ value\: :ref:`ShaderMaterial<class_ShaderMaterial>`\ )
- :ref:`ShaderMaterial<class_ShaderMaterial>` **get_material**\ (\ )

Матеріал, який призначається мешу сліду, коли :ref:`material_mode<class_Trail3D_property_material_mode>` має значення :ref:`LineBase3D.MATERIAL_MODE_CUSTOM<class_LineBase3D_constant_MATERIAL_MODE_CUSTOM>`.

\ **Порада:** Щоб зберегти білбординг, використовуйте такий шейдер як основу:

::

    shader_type spatial;
    render_mode blend_mix, depth_draw_never, unshaded, skip_vertex_transform, cull_disabled;

    void vertex() {
        // Код білбордингу для слідів
        // CUSTOM0 містить дотичну сліду та ширину.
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

Матеріал, що використовується для рендерингу.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_max_length:

.. rst-class:: classref-property

:ref:`float<class_float>` **max_length** :ref:`🔗<class_Trail3D_property_max_length>`

.. rst-class:: classref-property-setget

- |void| **set_max_length**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_max_length**\ (\ )

Масштабування значка, коли для :ref:`limit_mode<class_Trail3D_property_limit_mode>` встановлено значення :ref:`LIMIT_MODE_MAX_LENGTH<class_Trail3D_constant_LIMIT_MODE_MAX_LENGTH>`.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_mesh_alignment:

.. rst-class:: classref-property

:ref:`MeshAlignment<enum_LineBase3D_MeshAlignment>` **mesh_alignment** = ``1`` :ref:`🔗<class_Trail3D_property_mesh_alignment>`

.. rst-class:: classref-property-setget

- |void| **set_mesh_alignment**\ (\ value\: :ref:`MeshAlignment<enum_LineBase3D_MeshAlignment>`\ )
- :ref:`MeshAlignment<enum_LineBase3D_MeshAlignment>` **get_mesh_alignment**\ (\ )

Вирівнювання сліду. Можливі варіанти: :ref:`LineBase3D.MESH_ALIGNMENT_LOCAL<class_LineBase3D_constant_MESH_ALIGNMENT_LOCAL>` для 3D-лінії та :ref:`LineBase3D.MESH_ALIGNMENT_BILLBOARD<class_LineBase3D_constant_MESH_ALIGNMENT_BILLBOARD>` для білборд-лінії.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_min_section_length:

.. rst-class:: classref-property

:ref:`float<class_float>` **min_section_length** = ``0.2`` :ref:`🔗<class_Trail3D_property_min_section_length>`

.. rst-class:: classref-property-setget

- |void| **set_min_section_length**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_min_section_length**\ (\ )

Мінімальна потрібна відстань перед додаванням нової секції.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_pin_uv:

.. rst-class:: classref-property

:ref:`bool<class_bool>` **pin_uv** = ``false`` :ref:`🔗<class_Trail3D_property_pin_uv>`

.. rst-class:: classref-property-setget

- |void| **set_pin_uv**\ (\ value\: :ref:`bool<class_bool>`\ )
- :ref:`bool<class_bool>` **get_pin_uv**\ (\ )

Якщо ``true``, позиція віддаленого вузла оновлюється.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_tiling_mode:

.. rst-class:: classref-property

:ref:`TilingMode<enum_LineBase3D_TilingMode>` **tiling_mode** = ``1`` :ref:`🔗<class_Trail3D_property_tiling_mode>`

.. rst-class:: classref-property-setget

- |void| **set_tiling_mode**\ (\ value\: :ref:`TilingMode<enum_LineBase3D_TilingMode>`\ )
- :ref:`TilingMode<enum_LineBase3D_TilingMode>` **get_tiling_mode**\ (\ )

Повертає довжину шляху.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_tiling_multiplier:

.. rst-class:: classref-property

:ref:`float<class_float>` **tiling_multiplier** = ``1.0`` :ref:`🔗<class_Trail3D_property_tiling_multiplier>`

.. rst-class:: classref-property-setget

- |void| **set_tiling_multiplier**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_tiling_multiplier**\ (\ )

Повертає довжину шляху.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_width:

.. rst-class:: classref-property

:ref:`float<class_float>` **width** = ``0.3`` :ref:`🔗<class_Trail3D_property_width>`

.. rst-class:: classref-property-setget

- |void| **set_width**\ (\ value\: :ref:`float<class_float>`\ )
- :ref:`float<class_float>` **get_width**\ (\ )

Назва кадру.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_property_width_curve:

.. rst-class:: classref-property

:ref:`Curve<class_Curve>` **width_curve** :ref:`🔗<class_Trail3D_property_width_curve>`

.. rst-class:: classref-property-setget

- |void| **set_width_curve**\ (\ value\: :ref:`Curve<class_Curve>`\ )
- :ref:`Curve<class_Curve>` **get_width_curve**\ (\ )

Повертає довжину шляху.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи методів
--------------------------

.. _class_Trail3D_method_clear:

.. rst-class:: classref-method

|void| **clear**\ (\ ) :ref:`🔗<class_Trail3D_method_clear>`

Очистити бібліотеку.

.. rst-class:: classref-item-separator

----

.. _class_Trail3D_method_get_current_length:

.. rst-class:: classref-method

:ref:`float<class_float>` **get_current_length**\ (\ ) |const| :ref:`🔗<class_Trail3D_method_get_current_length>`

Повертає довжину шляху.

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
