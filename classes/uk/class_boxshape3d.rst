:github_url: hide

.. _class_BoxShape3D:

BoxShape3D
==========

**Успадковує:** :ref:`Shape3D<class_Shape3D>` **<** :ref:`Resource<class_Resource>` **<** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Тривимірна форма коробки, яка використовується для фізичного зіткнення.

.. rst-class:: classref-introduction-group

Опис
--------

Тривимірна форма коробки, призначена для використання у фізиці. Зазвичай використовується для надання форми для :ref:`CollisionShape3D<class_CollisionShape3D>`.

\ **Продуктивність: ** **BoxShape3D** швидко перевіряє зіткнення. Це швидше, ніж :ref:`CapsuleShape3D<class_CapsuleShape3D>` і :ref:`CylinderShape3D<class_CylinderShape3D>`, але повільніше, ніж :ref:`SphereShape3D<class_SphereShape3D>`.

.. rst-class:: classref-introduction-group

Посібники
------------------

- `Демонстрація тестів з 3D-фізики <https://store.godotengine.org/asset/godot-foundation/physics-tests-3d-demo/>`__

- `Демонстрація тривимірного кінематичного персонажа <https://store.godotengine.org/asset/godot-foundation/kinematic-character-3d-demo/>`__

- `Демонстрація 3D-платформера <https://store.godotengine.org/asset/godot-foundation/platformer-3d-demo/>`__

.. rst-class:: classref-reftable-group

Властивості
----------------------

.. table::
   :widths: auto

   +-------------------------------+---------------------------------------------+----------------------+
   | :ref:`Vector3<class_Vector3>` | :ref:`size<class_BoxShape3D_property_size>` | ``Vector3(1, 1, 1)`` |
   +-------------------------------+---------------------------------------------+----------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи властивостей
------------------------------------

.. _class_BoxShape3D_property_size:

.. rst-class:: classref-property

:ref:`Vector3<class_Vector3>` **size** = ``Vector3(1, 1, 1)`` :ref:`🔗<class_BoxShape3D_property_size>`

.. rst-class:: classref-property-setget

- |void| **set_size**\ (\ value\: :ref:`Vector3<class_Vector3>`\ )
- :ref:`Vector3<class_Vector3>` **get_size**\ (\ )

Ширина, висота і глибина ящика.

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
