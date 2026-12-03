:github_url: hide

.. _class_PhysicsCollideShapeResult2D:

PhysicsCollideShapeResult2D
===========================

**Наследует:** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Сохраняет точки столкновения, полученные в результате запроса на обнаружение столкновений для фигуры.

.. rst-class:: classref-introduction-group

Описание
----------------

Этот класс содержит точки контакта, вычисленные методом :ref:`PhysicsDirectSpaceState2D.collide_shape_into()<class_PhysicsDirectSpaceState2D_method_collide_shape_into>`.

Каждое столкновение представлено парой точек: одна на проверяемой фигуре, а другая — на фигуре, с которой произошел контакт.

\ **Примечание:** Для достижения оптимальной производительности рекомендуется создавать этот объект заранее, сохранять его и использовать повторно для каждого последующего запроса.

.. rst-class:: classref-reftable-group

Свойства
----------------

.. table::
   :widths: auto

   +-----------------------+----------------------------------------------------------------------------------+--------+
   | :ref:`int<class_int>` | :ref:`max_collisions<class_PhysicsCollideShapeResult2D_property_max_collisions>` | ``32`` |
   +-----------------------+----------------------------------------------------------------------------------+--------+

.. rst-class:: classref-reftable-group

Методы
------------

.. table::
   :widths: auto

   +-------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`         | :ref:`get_collision_count<class_PhysicsCollideShapeResult2D_method_get_collision_count>`\ (\ ) |const|                                                            |
   +-------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Vector2<class_Vector2>` | :ref:`get_point_on_colliding_shape<class_PhysicsCollideShapeResult2D_method_get_point_on_colliding_shape>`\ (\ collision_index\: :ref:`int<class_int>`\ ) |const| |
   +-------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Vector2<class_Vector2>` | :ref:`get_point_on_queried_shape<class_PhysicsCollideShapeResult2D_method_get_point_on_queried_shape>`\ (\ collision_index\: :ref:`int<class_int>`\ ) |const|     |
   +-------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания свойств
--------------------------------

.. _class_PhysicsCollideShapeResult2D_property_max_collisions:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_collisions** = ``32`` :ref:`🔗<class_PhysicsCollideShapeResult2D_property_max_collisions>`

.. rst-class:: classref-property-setget

- |void| **set_max_collisions**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_collisions**\ (\ )

Максимальное количество столкновений, которое может хранить этот объект.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания метода
------------------------------

.. _class_PhysicsCollideShapeResult2D_method_get_collision_count:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_collision_count**\ (\ ) |const| :ref:`🔗<class_PhysicsCollideShapeResult2D_method_get_collision_count>`

Возвращает количество пар точек, обнаруженных в результате запроса.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsCollideShapeResult2D_method_get_point_on_colliding_shape:

.. rst-class:: classref-method

:ref:`Vector2<class_Vector2>` **get_point_on_colliding_shape**\ (\ collision_index\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_PhysicsCollideShapeResult2D_method_get_point_on_colliding_shape>`

Возвращает точку столкновения на сталкивающейся фигуре для столкновения по заданному индексу.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsCollideShapeResult2D_method_get_point_on_queried_shape:

.. rst-class:: classref-method

:ref:`Vector2<class_Vector2>` **get_point_on_queried_shape**\ (\ collision_index\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_PhysicsCollideShapeResult2D_method_get_point_on_queried_shape>`

Возвращает точку столкновения на запрашиваемой фигуре для столкновения с заданным индексом.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
