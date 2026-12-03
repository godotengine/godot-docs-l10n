:github_url: hide

.. _class_TextureStreaming:

TextureStreaming
================

**Експериментальний:** This class may be changed or removed in future versions.

**Успадковує:** :ref:`Object<class_Object>`

Керує динамічним потоковим завантаженням mipmap-рівнів текстур для оптимізації використання VRAM.

.. rst-class:: classref-introduction-group

Опис
--------

Синглтон TextureStreaming керує динамічним завантаженням і вивантаженням mipmap-рівнів текстур залежно від того, що видно в поточному кадрі. Це дає змогу проєктам із великою кількістю великих текстур значно зменшувати використання VRAM, зберігаючи якість видимих текстур.

Потокове завантаження текстур працює, аналізуючи зворотний зв’язок від шейдерів, щоб визначити, які текстури активно використовуються та в якій роздільній здатності вони показуються. Для текстур, далеких від камери або наразі невидимих, mipmap-рівні вищої роздільної здатності вивантажуються, а текстури, показані зблизька, завантажуються у вищій роздільній здатності.

Система містить механізм бюджету пам’яті, який автоматично керує роздільною здатністю текстур, щоб не виходити за заданий ліміт VRAM. Коли бюджет перевищено, система визначає пріоритет текстур за тим, наскільки недавно вони використовувалися та яку частину екрана займають.

\ **Примітка:** Для використання цієї функції потокове завантаження текстур має бути ввімкнено в параметрах проєкту (:ref:`ProjectSettings.rendering/textures/streaming/enabled<class_ProjectSettings_property_rendering/textures/streaming/enabled>`), а текстури мають бути імпортовані з підтримкою потокового завантаження.

.. rst-class:: classref-reftable-group

Властивості
----------------------

.. table::
   :widths: auto

   +-----------------------+---------------------------------------------------------------------------------------------+----------------+
   | :ref:`int<class_int>` | :ref:`max_lod_override<class_TextureStreaming_property_max_lod_override>`                   | ``-1``         |
   +-----------------------+---------------------------------------------------------------------------------------------+----------------+
   | :ref:`int<class_int>` | :ref:`memory_budget_mb_override<class_TextureStreaming_property_memory_budget_mb_override>` | ``4294967295`` |
   +-----------------------+---------------------------------------------------------------------------------------------+----------------+
   | :ref:`int<class_int>` | :ref:`min_lod_override<class_TextureStreaming_property_min_lod_override>`                   | ``-1``         |
   +-----------------------+---------------------------------------------------------------------------------------------+----------------+

.. rst-class:: classref-reftable-group

Методи
------------

.. table::
   :widths: auto

   +-----------------------+-------------------------------------------------------------------------------------------------------+
   | |void|                | :ref:`flush_texture_streaming<class_TextureStreaming_method_flush_texture_streaming>`\ (\ )           |
   +-----------------------+-------------------------------------------------------------------------------------------------------+
   | :ref:`int<class_int>` | :ref:`get_memory_budget_bytes_used<class_TextureStreaming_method_get_memory_budget_bytes_used>`\ (\ ) |
   +-----------------------+-------------------------------------------------------------------------------------------------------+

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Сигнали
--------------

.. _class_TextureStreaming_signal_flush_completed:

.. rst-class:: classref-signal

**flush_completed**\ (\ ) :ref:`🔗<class_TextureStreaming_signal_flush_completed>`

Випромінюється, коли операція примусового завершення потокового завантаження текстур закінчується після виклику :ref:`flush_texture_streaming()<class_TextureStreaming_method_flush_texture_streaming>` і всі керовані текстури досягли цільової роздільної здатності.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи властивостей
------------------------------------

.. _class_TextureStreaming_property_max_lod_override:

.. rst-class:: classref-property

:ref:`int<class_int>` **max_lod_override** = ``-1`` :ref:`🔗<class_TextureStreaming_property_max_lod_override>`

.. rst-class:: classref-property-setget

- |void| **set_max_lod_override**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_max_lod_override**\ (\ )

Перевизначає під час виконання максимальний LOD (mipmap-рівень), який можуть завантажувати потокові текстури. Менші значення дозволяють текстури вищої роздільної здатності. Коректні значення: від ``0`` (повна роздільна здатність) до ``13`` (найнижча роздільна здатність). Значення поза цим діапазоном скидають перевизначення й використовують типове значення з :ref:`ProjectSettings.rendering/textures/streaming/max_lod<class_ProjectSettings_property_rendering/textures/streaming/max_lod>`; якщо перевизначення неактивне, ця властивість повертає ``-1``.

.. rst-class:: classref-item-separator

----

.. _class_TextureStreaming_property_memory_budget_mb_override:

.. rst-class:: classref-property

:ref:`int<class_int>` **memory_budget_mb_override** = ``4294967295`` :ref:`🔗<class_TextureStreaming_property_memory_budget_mb_override>`

.. rst-class:: classref-property-setget

- |void| **set_memory_budget_mb_override**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_memory_budget_mb_override**\ (\ )

Перевизначає під час виконання бюджет пам’яті для потокових текстур (у мегабайтах). Коли бюджет перевищено, система зменшує роздільну здатність текстур, щоб залишатися в межах ліміту. Значення ``UINT32_MAX`` (\ ``4294967295``, максимальне беззнакове 32-бітне ціле) вимикає перевизначення й використовує типове значення з :ref:`ProjectSettings.rendering/textures/streaming/memory_budget_mb<class_ProjectSettings_property_rendering/textures/streaming/memory_budget_mb>`.

.. rst-class:: classref-item-separator

----

.. _class_TextureStreaming_property_min_lod_override:

.. rst-class:: classref-property

:ref:`int<class_int>` **min_lod_override** = ``-1`` :ref:`🔗<class_TextureStreaming_property_min_lod_override>`

.. rst-class:: classref-property-setget

- |void| **set_min_lod_override**\ (\ value\: :ref:`int<class_int>`\ )
- :ref:`int<class_int>` **get_min_lod_override**\ (\ )

Перевизначає мінімальний LOD (mipmap-рівень), із якого текстури починають завантаження. Вищі значення дають нижчу початкову роздільну здатність. Коректні значення: від ``0`` (повна роздільна здатність) до ``13`` (найнижча роздільна здатність). Значення поза цим діапазоном скидають перевизначення й використовують типове значення з :ref:`ProjectSettings.rendering/textures/streaming/min_lod<class_ProjectSettings_property_rendering/textures/streaming/min_lod>`; якщо перевизначення неактивне, ця властивість повертає ``-1``.

.. rst-class:: classref-section-separator

----

.. rst-class:: classref-descriptions-group

Описи методів
--------------------------

.. _class_TextureStreaming_method_flush_texture_streaming:

.. rst-class:: classref-method

|void| **flush_texture_streaming**\ (\ ) :ref:`🔗<class_TextureStreaming_method_flush_texture_streaming>`

Примусово завершує всі поточні операції потокового завантаження текстур із черги негайно, оминаючи звичайний поступовий перехід і обмеження I/O. Це одразу завантажує або вивантажує mipmap-рівні, щоб усі керовані текстури досягли цільової роздільної здатності, після чого випромінюється сигнал :ref:`flush_completed<class_TextureStreaming_signal_flush_completed>`. Корисно під час екранів завантаження або телепортації гравця, щоб усі текстури одразу мали оптимальну роздільну здатність без видимого переходу.

.. rst-class:: classref-item-separator

----

.. _class_TextureStreaming_method_get_memory_budget_bytes_used:

.. rst-class:: classref-method

:ref:`int<class_int>` **get_memory_budget_bytes_used**\ (\ ) :ref:`🔗<class_TextureStreaming_method_get_memory_budget_bytes_used>`

Повертає поточне використання VRAM потоковими текстурами в байтах. Це загальний обсяг пам’яті, який споживають усі потокові текстури на їхніх поточно завантажених mipmap-рівнях.

.. |virtual| replace:: :abbr:`virtual (Зазвичай, цей метод перевизначається користувачем, щоб він мав вплив.)`
.. |required| replace:: :abbr:`required (This method is required to be overridden when extending its base class.)`
.. |const| replace:: :abbr:`const (Цей метод не має побічних ефектів. Не змінює ніяку змінну екземпляра об'єкта.)`
.. |vararg| replace:: :abbr:`vararg (Цей метод приймає будь-яке число аргументів після описаних тут.)`
.. |constructor| replace:: :abbr:`constructor (Цей метод використовується для побудови типів.)`
.. |static| replace:: :abbr:`static (Цей метод не потребує екземпляра для виклику, його можна викликати безпосередньо за допомогою назви класу.)`
.. |operator| replace:: :abbr:`operator (Цей метод описує дійсний оператор для взаємодії з цим типом як з лівим операндом.)`
.. |bitfield| replace:: :abbr:`BitField (Це значення є цілим числом, складеним у вигляді бітової маски з наступних прапорів.)`
.. |void| replace:: :abbr:`void (Значення не повертається.)`
