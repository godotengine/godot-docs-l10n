:github_url: hide

.. _class_PhysicsGetRestInfoResult2D:

PhysicsGetRestInfoResult2D
==========================

**Наследует:** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Сохраняет информацию о ближайшем столкновении для запроса, связанного с геометрической фигурой.

.. rst-class:: classref-introduction-group

Описание
----------------

Этот класс содержит данные о столкновении, вычисленные методом :ref:`PhysicsDirectSpaceState2D.get_rest_info_into()<class_PhysicsDirectSpaceState2D_method_get_rest_info_into>`.

Если форма сталкивается с несколькими объектами, сохраняются данные только о ближайшем столкновении.

\ **Примечание:** Для достижения оптимальной производительности рекомендуется создать этот объект заранее, сохранить его и использовать повторно для каждого последующего запроса.

.. rst-class:: classref-reftable-group

Свойства
----------------

.. table::
   :widths: auto

   +-------------------------------+---------------------------------------------------------------------------------------+-------------------+
   | :ref:`int<class_int>`         | :ref:`collider_id<class_PhysicsGetRestInfoResult2D_property_collider_id>`             | ``0``             |
   +-------------------------------+---------------------------------------------------------------------------------------+-------------------+
   | :ref:`RID<class_RID>`         | :ref:`collider_rid<class_PhysicsGetRestInfoResult2D_property_collider_rid>`           | ``RID()``         |
   +-------------------------------+---------------------------------------------------------------------------------------+-------------------+
   | :ref:`int<class_int>`         | :ref:`collider_shape<class_PhysicsGetRestInfoResult2D_property_collider_shape>`       | ``0``             |
   +-------------------------------+---------------------------------------------------------------------------------------+-------------------+
   | :ref:`Vector2<class_Vector2>` | :ref:`collider_velocity<class_PhysicsGetRestInfoResult2D_property_collider_velocity>` | ``Vector2(0, 0)`` |
   +-------------------------------+---------------------------------------------------------------------------------------+-------------------+
   | :ref:`Vector2<class_Vector2>` | :ref:`normal<class_PhysicsGetRestInfoResult2D_property_normal>`                       | ``Vector2(0, 0)`` |
   +-------------------------------+---------------------------------------------------------------------------------------+-------------------+
   | :ref:`Vector2<class_Vector2>` | :ref:`point<class_PhysicsGetRestInfoResult2D_property_point>`                         | ``Vector2(0, 0)`` |
   +-------------------------------+---------------------------------------------------------------------------------------+-------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания свойств
--------------------------------

.. _class_PhysicsGetRestInfoResult2D_property_collider_id:

.. rst-class:: classref-property

:ref:`int<class_int>` **collider_id** = ``0`` :ref:`🔗<class_PhysicsGetRestInfoResult2D_property_collider_id>`

.. rst-class:: classref-property-setget

- :ref:`int<class_int>` **get_collider_id**\ (\ )

ID идентификатор сталкивающегося объекта.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsGetRestInfoResult2D_property_collider_rid:

.. rst-class:: classref-property

:ref:`RID<class_RID>` **collider_rid** = ``RID()`` :ref:`🔗<class_PhysicsGetRestInfoResult2D_property_collider_rid>`

.. rst-class:: classref-property-setget

- :ref:`RID<class_RID>` **get_collider_rid**\ (\ )

:ref:`RID<class_RID>` пересекающегося объекта.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsGetRestInfoResult2D_property_collider_shape:

.. rst-class:: classref-property

:ref:`int<class_int>` **collider_shape** = ``0`` :ref:`🔗<class_PhysicsGetRestInfoResult2D_property_collider_shape>`

.. rst-class:: classref-property-setget

- :ref:`int<class_int>` **get_collider_shape**\ (\ )

Индекс формы сталкивающегося объекта.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsGetRestInfoResult2D_property_collider_velocity:

.. rst-class:: classref-property

:ref:`Vector2<class_Vector2>` **collider_velocity** = ``Vector2(0, 0)`` :ref:`🔗<class_PhysicsGetRestInfoResult2D_property_collider_velocity>`

.. rst-class:: classref-property-setget

- :ref:`Vector2<class_Vector2>` **get_collider_velocity**\ (\ )

Скорость сталкивающегося объекта :ref:`Vector2<class_Vector2>`. Если объект является :ref:`Area2D<class_Area2D>`, результатом будет ``(0, 0)``.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsGetRestInfoResult2D_property_normal:

.. rst-class:: classref-property

:ref:`Vector2<class_Vector2>` **normal** = ``Vector2(0, 0)`` :ref:`🔗<class_PhysicsGetRestInfoResult2D_property_normal>`

.. rst-class:: classref-property-setget

- :ref:`Vector2<class_Vector2>` **get_normal**\ (\ )

Нормаль к поверхности исследуемой фигуры в точке пересечения, направленная в сторону от пересекаемого объекта.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsGetRestInfoResult2D_property_point:

.. rst-class:: classref-property

:ref:`Vector2<class_Vector2>` **point** = ``Vector2(0, 0)`` :ref:`🔗<class_PhysicsGetRestInfoResult2D_property_point>`

.. rst-class:: classref-property-setget

- :ref:`Vector2<class_Vector2>` **get_point**\ (\ )

Точка пересечения.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
