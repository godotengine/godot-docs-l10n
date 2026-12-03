:github_url: hide

.. _class_OpenXRSpatialContainerSelfRenderingExtension:

OpenXRSpatialContainerSelfRenderingExtension
============================================

**Наследует:** :ref:`OpenXRExtensionWrapper<class_OpenXRExtensionWrapper>` **<** :ref:`Object<class_Object>`

Расширение OpenXR, определяющее «самостоятельный рендеринг» для пространственных контейнеров.

.. rst-class:: classref-introduction-group

Описание
----------------

Расширение OpenXR, определяющее «самостоятельную отрисовку» пространственных контейнеров. Пиксели самостоятельно отрисованного пространственного контейнера генерируются приложением и передаются в среду выполнения с использованием стандартных цепочек обмена OpenXR и слоев композиции.

.. rst-class:: classref-reftable-group

Методы
------------

.. table::
   :widths: auto

   +-------------------------+-------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>` | :ref:`is_enabled<class_OpenXRSpatialContainerSelfRenderingExtension_method_is_enabled>`\ (\ ) |const| |
   +-------------------------+-------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описания метода
------------------------------

.. _class_OpenXRSpatialContainerSelfRenderingExtension_method_is_enabled:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **is_enabled**\ (\ ) |const| :ref:`🔗<class_OpenXRSpatialContainerSelfRenderingExtension_method_is_enabled>`

Возвращает ``true``, если в настройках проекта включён самостоятельный рендеринг пространственного контейнера и эта функция доступна в текущей среде выполнения.

.. |virtual| replace:: :abbr:`virtual (Этот метод обычно должен быть переопределен пользователем, чтобы иметь какой-либо эффект.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Этот метод не имеет побочных эффектов. Он не изменяет ни одну из переменных-членов экземпляра.)`
.. |vararg| replace:: :abbr:`vararg (Этот метод принимает любое количество аргументов после описанных здесь.)`
.. |constructor| replace:: :abbr:`constructor (Этот метод используется для создания типа.)`
.. |static| replace:: :abbr:`static (Этот метод не нуждается в вызове экземпляра, поэтому его можно вызвать напрямую, используя имя класса.)`
.. |operator| replace:: :abbr:`operator (Этот метод описывает допустимый оператор для использования с этим типом в качестве левого операнда.)`
.. |bitfield| replace:: :abbr:`BitField (Это значение является целым числом, составленным как битовая маска следующих флагов.)`
.. |void| replace:: :abbr:`void (Нет возвращаемого значения.)`
