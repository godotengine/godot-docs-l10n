:github_url: hide

.. _class_PhysicsCollideShapeResult2D:

PhysicsCollideShapeResult2D
===========================

**Успадковує:** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Додає контурні точки форми як обстрункої ділянки.

.. rst-class:: classref-introduction-group

Опис
--------

Цей клас містить точки контакту, обчислені методом :ref:`PhysicsDirectSpaceState2D.collide_shape_into()<class_PhysicsDirectSpaceState2D_method_collide_shape_into>`.

Кожне зіткнення представлено парою точок: одна на формі запиту, інша — на формі, з якою відбулося зіткнення.

\ **Примітка:** Для найкращої продуктивності рекомендується створити цей об’єкт заздалегідь, зберігати його й повторно використовувати для кожного наступного запиту.

.. rst-class:: classref-reftable-group

Властивості
----------------------

.. table::
   :widths: auto

   +-----------------------+----------------------------------------------------------------------------------+--------+
   | :ref:`int<class_int>` | :ref:`max_collisions<class_PhysicsCollideShapeResult2D_property_max_collisions>` | ``32`` |
   +-----------------------+----------------------------------------------------------------------------------+--------+

.. rst-class:: classref-reftable-group

Методи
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

Описи властивостей
------------------------------------

.. _class_PhysicsCollideShapeResult2D_property_max_collisions:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_collisions** = ``32`` :ref:`🔗<class_PhysicsCollideShapeResult2D_property_max_collisions>`

.. rst-class:: classref-property-setget

- |void| **set_max_collisions**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_collisions**\ (\ )

Максимальна кількість поверхонь сітки може мати.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи методів
--------------------------

.. _class_PhysicsCollideShapeResult2D_method_get_collision_count:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_collision_count**\ (\ ) |const| :ref:`🔗<class_PhysicsCollideShapeResult2D_method_get_collision_count>`

Повертає кількість прихованих вкладок, зміщених зліва.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsCollideShapeResult2D_method_get_point_on_colliding_shape:

.. rst-class:: classref-method

:ref:`Vector2<class_Vector2>` **get_point_on_colliding_shape**\ (\ collision_index\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_PhysicsCollideShapeResult2D_method_get_point_on_colliding_shape>`

Повертає точку зіткнення на формі, що зіткнулася, для зіткнення із заданим індексом.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsCollideShapeResult2D_method_get_point_on_queried_shape:

.. rst-class:: classref-method

:ref:`Vector2<class_Vector2>` **get_point_on_queried_shape**\ (\ collision_index\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_PhysicsCollideShapeResult2D_method_get_point_on_queried_shape>`

Видаляє виняток зіткнення, щоб фігура повідомляла про зіткнення з указаним вузлом.

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
