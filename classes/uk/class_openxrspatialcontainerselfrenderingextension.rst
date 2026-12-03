:github_url: hide

.. _class_OpenXRSpatialContainerSelfRenderingExtension:

OpenXRSpatialContainerSelfRenderingExtension
============================================

**Успадковує:** :ref:`OpenXRExtensionWrapper<class_OpenXRExtensionWrapper>` **<** :ref:`Object<class_Object>`

Розширення OpenXR, яке обробляє просторові об'єкти.

.. rst-class:: classref-introduction-group

Опис
--------

Розширення OpenXR, яке визначає «самостійний рендеринг» для просторових контейнерів. У просторовому контейнері із самостійним рендерингом усі пікселі створюються застосунком і передаються середовищу виконання через стандартні swapchain OpenXR та шари композиції.

.. rst-class:: classref-reftable-group

Методи
------------

.. table::
   :widths: auto

   +-------------------------+-------------------------------------------------------------------------------------------------------+
   | :ref:`bool<class_bool>` | :ref:`is_enabled<class_OpenXRSpatialContainerSelfRenderingExtension_method_is_enabled>`\ (\ ) |const| |
   +-------------------------+-------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи методів
--------------------------

.. _class_OpenXRSpatialContainerSelfRenderingExtension_method_is_enabled:

.. rst-class:: classref-method

:ref:`bool<class_bool>` **is_enabled**\ (\ ) |const| :ref:`🔗<class_OpenXRSpatialContainerSelfRenderingExtension_method_is_enabled>`

Повертає ``true``, якщо просторовий контекст завершено створення та готовий до використання.

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
