:github_url: hide

.. _class_Skin:

Skin
====

**Наследует:** :ref:`Resource<class_Resource>` **<** :ref:`RefCounted<class_RefCounted>` **<** :ref:`Object<class_Object>`

Список обратных привязочных поз (inverse bind poses) и соответствующих им костей.

.. rst-class:: classref-introduction-group

Описание
----------------

**Skin** содержит список матриц начальной позы (bind pose matrices), а также список имён костей (если они заданы) или индексов костей (если имена отсутствуют). Матрица начальной позы — которую также называют матрицей смещения (offset matrix) или обратной матрицей привязки (inverse bind matrix) — представляет собой преобразование :ref:`Transform3D<class_Transform3D>`, которое при умножении на матрицу трансформации кости позволяет перейти из пространства вершин в пространство кости.

.. rst-class:: classref-reftable-group

Методы
------------

.. table::
   :widths: auto

   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                | :ref:`add_bind<class_Skin_method_add_bind>`\ (\ bone\: :ref:`int<class_int>`, pose\: :ref:`Transform3D<class_Transform3D>`\ )                   |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                | :ref:`add_named_bind<class_Skin_method_add_named_bind>`\ (\ name\: :ref:`String<class_String>`, pose\: :ref:`Transform3D<class_Transform3D>`\ ) |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                | :ref:`clear_binds<class_Skin_method_clear_binds>`\ (\ )                                                                                         |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                 | :ref:`get_bind_bone<class_Skin_method_get_bind_bone>`\ (\ bind_index\: :ref:`int<class_int>`\ ) |const|                                         |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>`                 | :ref:`get_bind_count<class_Skin_method_get_bind_count>`\ (\ ) |const|                                                                           |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`StringName<class_StringName>`   | :ref:`get_bind_name<class_Skin_method_get_bind_name>`\ (\ bind_index\: :ref:`int<class_int>`\ ) |const|                                         |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | :ref:`Transform3D<class_Transform3D>` | :ref:`get_bind_pose<class_Skin_method_get_bind_pose>`\ (\ bind_index\: :ref:`int<class_int>`\ ) |const|                                         |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                | :ref:`set_bind_bone<class_Skin_method_set_bind_bone>`\ (\ bind_index\: :ref:`int<class_int>`, bone\: :ref:`int<class_int>`\ )                   |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                | :ref:`set_bind_count<class_Skin_method_set_bind_count>`\ (\ bind_count\: :ref:`int<class_int>`\ )                                               |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                | :ref:`set_bind_name<class_Skin_method_set_bind_name>`\ (\ bind_index\: :ref:`int<class_int>`, name\: :ref:`StringName<class_StringName>`\ )     |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | |void|                                | :ref:`set_bind_pose<class_Skin_method_set_bind_pose>`\ (\ bind_index\: :ref:`int<class_int>`, pose\: :ref:`Transform3D<class_Transform3D>`\ )   |
   +---------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания метода
------------------------------

.. _class_Skin_method_add_bind:

.. rst-class:: classref-method

|void| **add_bind**\ (\ bone\: :ref:`int<class_int>`, pose\: :ref:`Transform3D<class_Transform3D>`\ ) :ref:`🔗<class_Skin_method_add_bind>`

Добавляет матрицу привязки ``pose`` и соответствующий ей индекс кости ``bone`` в список привязок, а также увеличивает количество привязок на 1.

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_add_named_bind:

.. rst-class:: classref-method

|void| **add_named_bind**\ (\ name\: :ref:`String<class_String>`, pose\: :ref:`Transform3D<class_Transform3D>`\ ) :ref:`🔗<class_Skin_method_add_named_bind>`

Аналогично :ref:`add_bind()<class_Skin_method_add_bind>`, но добавляет кость по имени ``name`` вместо индекса кости.

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_clear_binds:

.. rst-class:: classref-method

|void| **clear_binds**\ (\ ) :ref:`🔗<class_Skin_method_clear_binds>`

Очищает список привязанных поз (bind pose list).

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_get_bind_bone:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_bind_bone**\ (\ bind_index\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_Skin_method_get_bind_bone>`

Возвращает индекс кости, связанный с позой привязки ``bind_index``.

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_get_bind_count:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_bind_count**\ (\ ) |const| :ref:`🔗<class_Skin_method_get_bind_count>`

Возвращает количество элементов в списке привязочных поз (bind pose list).

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_get_bind_name:

.. rst-class:: classref-method

:ref:`StringName<class_StringName>` **get_bind_name**\ (\ bind_index\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_Skin_method_get_bind_name>`

Возвращает имя кости, связанной с позой привязки ``bind_index``.

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_get_bind_pose:

.. rst-class:: classref-method

:ref:`Transform3D<class_Transform3D>` **get_bind_pose**\ (\ bind_index\: :ref:`int<class_int>`\ ) |const| :ref:`🔗<class_Skin_method_get_bind_pose>`

Возвращает матрицу начальной позы (bind pose) по индексу ``bind_index``.

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_set_bind_bone:

.. rst-class:: classref-method

|void| **set_bind_bone**\ (\ bind_index\: :ref:`int<class_int>`, bone\: :ref:`int<class_int>`\ ) :ref:`🔗<class_Skin_method_set_bind_bone>`

Устанавливает индекс кости для позы привязки ``bind_index`` на указанный индекс ``bone``.

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_set_bind_count:

.. rst-class:: classref-method

|void| **set_bind_count**\ (\ bind_count\: :ref:`int<class_int>`\ ) :ref:`🔗<class_Skin_method_set_bind_count>`

Изменяет размер списка поз привязки до длины ``bind_count``.

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_set_bind_name:

.. rst-class:: classref-method

|void| **set_bind_name**\ (\ bind_index\: :ref:`int<class_int>`, name\: :ref:`StringName<class_StringName>`\ ) :ref:`🔗<class_Skin_method_set_bind_name>`

Задает имя кости в позе привязки ``bind_index`` на ``name``.

.. rst-class:: classref-item-separator

----

.. _class_Skin_method_set_bind_pose:

.. rst-class:: classref-method

|void| **set_bind_pose**\ (\ bind_index\: :ref:`int<class_int>`, pose\: :ref:`Transform3D<class_Transform3D>`\ ) :ref:`🔗<class_Skin_method_set_bind_pose>`

Устанавливает положение привязки ``bind_index`` с заданной матрицей смещения ``pose``.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
