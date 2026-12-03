:github_url: hide

.. _class_PhysicsIntersectRayResult3D:

PhysicsIntersectRayResult3D
===========================

**Успадковує:** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Представляємо результат запиту 2D.

.. rst-class:: classref-introduction-group

Опис
--------

Цей об’єкт містить відомості про перетин, створені методом :ref:`PhysicsDirectSpaceState3D.intersect_ray_into()<class_PhysicsDirectSpaceState3D_method_intersect_ray_into>`.

Після виклику :ref:`PhysicsDirectSpaceState3D.intersect_ray_into()<class_PhysicsDirectSpaceState3D_method_intersect_ray_into>` поля цього об’єкта буде заповнено відомостями про влучання, якщо промінь перетинає форму. Якщо перетину не відбулося, значення залишаються незмінними з попереднього стану.

\ **Примітка:** Для найкращої продуктивності рекомендується створити цей об’єкт заздалегідь, зберігати його й повторно використовувати для кожного наступного запиту.

.. rst-class:: classref-reftable-group

Властивості
----------------------

.. table::
   :widths: auto

   +-------------------------------+--------------------------------------------------------------------------------------------+----------------------+
   | :ref:`Object<class_Object>`   | :ref:`collider<class_PhysicsIntersectRayResult3D_property_collider>`                       |                      |
   +-------------------------------+--------------------------------------------------------------------------------------------+----------------------+
   | :ref:`int<class_int>`         | :ref:`collider_face_index<class_PhysicsIntersectRayResult3D_property_collider_face_index>` | ``-1``               |
   +-------------------------------+--------------------------------------------------------------------------------------------+----------------------+
   | :ref:`int<class_int>`         | :ref:`collider_id<class_PhysicsIntersectRayResult3D_property_collider_id>`                 | ``0``                |
   +-------------------------------+--------------------------------------------------------------------------------------------+----------------------+
   | :ref:`RID<class_RID>`         | :ref:`collider_rid<class_PhysicsIntersectRayResult3D_property_collider_rid>`               | ``RID()``            |
   +-------------------------------+--------------------------------------------------------------------------------------------+----------------------+
   | :ref:`int<class_int>`         | :ref:`collider_shape<class_PhysicsIntersectRayResult3D_property_collider_shape>`           | ``0``                |
   +-------------------------------+--------------------------------------------------------------------------------------------+----------------------+
   | :ref:`Vector3<class_Vector3>` | :ref:`normal<class_PhysicsIntersectRayResult3D_property_normal>`                           | ``Vector3(0, 0, 0)`` |
   +-------------------------------+--------------------------------------------------------------------------------------------+----------------------+
   | :ref:`Vector3<class_Vector3>` | :ref:`position<class_PhysicsIntersectRayResult3D_property_position>`                       | ``Vector3(0, 0, 0)`` |
   +-------------------------------+--------------------------------------------------------------------------------------------+----------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи властивостей
------------------------------------

.. _class_PhysicsIntersectRayResult3D_property_collider:

.. rst-class:: classref-property

:ref:`Object<class_Object>` **collider** :ref:`🔗<class_PhysicsIntersectRayResult3D_property_collider>`

.. rst-class:: classref-property-setget

- :ref:`Object<class_Object>` **get_collider**\ (\ )

Повертає об'єкт Collider.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsIntersectRayResult3D_property_collider_face_index:

.. rst-class:: classref-property

:ref:`int<class_int>` **collider_face_index** = ``-1`` :ref:`🔗<class_PhysicsIntersectRayResult3D_property_collider_face_index>`

.. rst-class:: classref-property-setget

- :ref:`int<class_int>` **get_collider_face_index**\ (\ )

Індекс грані в точці перетину.

\ **Примітка:** Повертає коректне число лише тоді, коли перетнута форма є :ref:`ConcavePolygonShape3D<class_ConcavePolygonShape3D>`. В іншому випадку повертається ``-1``.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsIntersectRayResult3D_property_collider_id:

.. rst-class:: classref-property

:ref:`int<class_int>` **collider_id** = ``0`` :ref:`🔗<class_PhysicsIntersectRayResult3D_property_collider_id>`

.. rst-class:: classref-property-setget

- :ref:`int<class_int>` **get_collider_id**\ (\ )

Режим культування для використання.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsIntersectRayResult3D_property_collider_rid:

.. rst-class:: classref-property

:ref:`RID<class_RID>` **collider_rid** = ``RID()`` :ref:`🔗<class_PhysicsIntersectRayResult3D_property_collider_rid>`

.. rst-class:: classref-property-setget

- :ref:`RID<class_RID>` **get_collider_rid**\ (\ )

Повернення об'єкта :ref:`RID<class_RID>`.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsIntersectRayResult3D_property_collider_shape:

.. rst-class:: classref-property

:ref:`int<class_int>` **collider_shape** = ``0`` :ref:`🔗<class_PhysicsIntersectRayResult3D_property_collider_shape>`

.. rst-class:: classref-property-setget

- :ref:`int<class_int>` **get_collider_shape**\ (\ )

Актуальна форма, яка належить цій формі зіткнення.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsIntersectRayResult3D_property_normal:

.. rst-class:: classref-property

:ref:`Vector3<class_Vector3>` **normal** = ``Vector3(0, 0, 0)`` :ref:`🔗<class_PhysicsIntersectRayResult3D_property_normal>`

.. rst-class:: classref-property-setget

- :ref:`Vector3<class_Vector3>` **get_normal**\ (\ )

Нормаль поверхні об’єкта в точці перетину або ``Vector3(0, 0, 0)``, якщо промінь починається всередині форми й :ref:`PhysicsRayQueryParameters3D.hit_from_inside<class_PhysicsRayQueryParameters3D_property_hit_from_inside>` має значення ``true``.

.. rst-class:: classref-item-separator

----

.. _class_PhysicsIntersectRayResult3D_property_position:

.. rst-class:: classref-property

:ref:`Vector3<class_Vector3>` **position** = ``Vector3(0, 0, 0)`` :ref:`🔗<class_PhysicsIntersectRayResult3D_property_position>`

.. rst-class:: classref-property-setget

- :ref:`Vector3<class_Vector3>` **get_position**\ (\ )

Приклад – це відбиття.

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
